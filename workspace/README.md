# Building a Personal AI Job-Search CRM with OpenClaw on a VPS
### A Complete Setup Guide and Portfolio Documentation

**Author:** Toyesh Chakravorty
**Date:** March 2026
**Stack:** OpenClaw 2026.3.8 · Contabo Cloud VPS 10 · OpenRouter (Step-3.5-Flash + gpt-oss-120b) · Telegram · gws (Google Workspace CLI)

---

## Overview

This document covers the end-to-end process of setting up a self-hosted, AI-powered personal assistant (OpenClaw) on a cloud VPS, and architecting it as a **Personal Job-Search CRM**: a system that monitors job listings, scores and filters them, tailors CVs, drafts cover letters, tracks applications, and surfaces follow-up reminders, all delivered through Telegram.

This is both a technical setup guide and a portfolio demonstration of:
- LLM orchestration and agentic workflow design
- Linux server administration and security hardening
- Systems thinking around real-world automation use cases
- Practical application of AI tooling beyond chat interfaces

---

## Why OpenClaw?

[OpenClaw](https://openclaw.ai) is an open-source personal AI assistant that runs on your own machine or server. Unlike SaaS AI tools, it offers:

- **Full data ownership** — your context, memory and skills live on your own hardware
- **Chat-native interface** — accessible via Telegram, WhatsApp, Discord, iMessage, and more
- **Persistent memory** — it remembers you across sessions and becomes uniquely yours
- **Extensible skills** — community-built and self-written plugins that the agent can even install itself
- **Any LLM backend** — works with Anthropic, OpenAI, OpenRouter, or local models

The decision to run it on a VPS rather than locally provides three key advantages: 24/7 uptime without keeping a laptop on, process isolation (a runaway agent cannot touch personal files), and easy recovery (if something breaks, rebuild from scratch in minutes).

---

## System Architecture

```
+-----------------------------------------------------+
|              Contabo Cloud VPS                      |
|              (Ubuntu 24, EU Hub)                    |
|                                                     |
|  +-------------+     +---------------------------+ |
|  | PM2 Process |     |   OpenClaw 2026.3.8        | |
|  |  Manager    |---->|   (Node.js agent)          | |
|  +-------------+     |                           | |
|                       |  ~/.openclaw/             | |
|                       |  +-- agents/             | |
|                       |  +-- credentials/        | |
|                       |  +-- memory/             | |
|                       |  +-- workspace/          | |
|                       +---------------------------+ |
|                               |                     |
|              Gateway (loopback only, port 18789)    |
|                               |                     |
|    +--gws (Google Workspace CLI)--+                 |
|    | Gmail read · Calendar · Sheets|                |
|    +--------------------------------+               |
+-----------------------------------------------+-----+
                                |
                   +------------v-----------+
                   |    OpenRouter API       |
                   | Step-3.5-Flash (gen)   |
                   | gpt-oss-120b (critic)  |
                   +------------+-----------+
                                |
             +------------------v------------------+
             |          Telegram Bot API            |
             +------------------+------------------+
                                |
                    +-----------v----------+
                    |   User's Phone        |
                    |   (Telegram DMs)      |
                    +----------------------+
```

---

## Part 1: Infrastructure Decisions

### VPS Selection: Contabo Cloud VPS 10

Contabo offers OpenClaw as a pre-installed application during VPS provisioning. When selected at the time of order, OpenClaw is fully installed and ready to configure upon first SSH login. This saves 15-20 minutes of manual setup.

**Chosen configuration:**

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Plan | Cloud VPS 10 | 4 vCPU, 8GB RAM: sufficient for OpenClaw + Node.js |
| Term | 1 Month (4.50 EUR) | Exploring use case first, no long-term commitment |
| Region | EU Hub (free) | Lowest latency from Netherlands, no extra cost |
| Storage | 150GB SSD (free) | 150GB far exceeds actual usage; NVMe speed irrelevant |
| Image | Ubuntu + OpenClaw | Pre-installed by Contabo, no manual install needed |
| Data Protection | None | Experimental setup, no irreplaceable data yet |
| Networking | Defaults | Single server; no private networking needed |
| Management | Unmanaged | Developer-managed via SSH; standard practice |

**Total cost: 4.50 EUR/month flat. No add-ons.**

### LLM Backend: Dual-Model Pipeline on OpenRouter

The system uses two free models on OpenRouter in a generator-critic pattern:

**Generator: `stepfun/step-3.5-flash:free`**

Step-3.5-Flash is a Mixture of Experts (MoE) model with 196B total parameters but only ~11B active per token. This gives it frontier-level reasoning at the compute cost of a much smaller model.

Key specs:
- 256K context window: can hold a full CV, job description, and conversation history in one call
- 74.4% on SWE-bench Verified: strong coding and tool-use capability
- 88.2 on tau-bench: specifically strong on agentic tasks
- Apache 2.0 license, free tier on OpenRouter

**Critic: `openai/gpt-oss-120b:free`**

OpenAI's open-weight model released August 2025. Used as a reviewer and quality checker for all generated documents.

Key specs:
- 120B parameters (5.1B active, MoE)
- 94.2% on MMLU, 96.6% on AIME, 87.3% on HumanEval
- Outperforms o4-mini on agentic tasks
- Configurable reasoning depth via system prompt: `Reasoning: high/medium/low`
- Apache 2.0 license, free tier on OpenRouter

**How the pipeline works:**
1. Step-3.5-Flash handles fast, cheap tasks: job scoring, brief summaries, RSS parsing
2. gpt-oss-120b handles quality-sensitive tasks: CV tailoring, cover letter drafting, final review
3. gpt-oss-120b then reviews its own (or Flash's) output at `Reasoning: high` and flags weaknesses before anything is sent to the user

**Free tier limits:** approximately 200 requests/day per model, 20 requests/minute. Adequate for twice-daily job scans with a two-stage filtering gate.

**OpenRouter model strings:**
```
openrouter/stepfun/step-3.5-flash:free
openrouter/openai/gpt-oss-120b:free
```

---

## Part 2: Server Setup

### Step 1: Initial SSH Access

```bash
ssh root@<your-server-ip>
# Accept the fingerprint prompt by typing: yes
# Enter the password from Contabo provisioning email
```

### Step 2: Update the System

```bash
apt update && apt upgrade -y
# Takes 2-3 minutes; do this before anything else
```

### Step 3: Set Up SSH Key Authentication

On your **local machine** (Mac):

```bash
# Generate a new SSH key if you do not have one
ssh-keygen -t ed25519 -C "contabo-vps"
# Press Enter three times to accept defaults

# Copy your public key to the server
ssh-copy-id root@<your-server-ip>
```

On the **VPS**, disable password authentication:

```bash
nano /etc/ssh/sshd_config
# Find and change:
# PasswordAuthentication yes  -->  PasswordAuthentication no
# ChallengeResponseAuthentication yes  -->  ChallengeResponseAuthentication no
# Save: Ctrl+O, Enter, Ctrl+X

systemctl restart sshd
```

**IMPORTANT:** Do not delete `~/.ssh/authorized_keys`. This file contains your Mac's public key. Deleting it locks you out permanently. You may delete `id_ed25519` and `id_ed25519.pub` if you accidentally generated keys on the VPS itself, but never touch `authorized_keys` or `known_hosts`.

### Step 4: Configure Firewall

```bash
ufw allow 22    # SSH
ufw allow 80    # HTTP
ufw allow 443   # HTTPS
ufw enable
ufw status
```

### Step 5: Verify OpenClaw Installation

```bash
openclaw --version
# Should return: OpenClaw 2026.3.8 (3caab92) or later
```

---

## Part 3: OpenClaw Configuration

### Step 6: Run Onboarding

```bash
openclaw onboard
```

When prompted:
- Choose **Quickstart** (not Manual — manual requires significantly more configuration)
- Select **OpenRouter** as provider
- Enter your OpenRouter API key
- Set model to: `openrouter/stepfun/step-3.5-flash:free`
- Set up Telegram bot (see Step 7)

### Step 7: Create Telegram Bot

1. Open Telegram, search for `@BotFather`, start a chat
2. Send `/newbot` and follow the prompts
3. Copy the bot token provided and paste it into the OpenClaw onboarding wizard
4. Find your numeric Telegram user ID by messaging `@userinfobot`
5. Enter that numeric ID when the wizard asks for your Telegram user ID

**Note:** Your numeric ID (e.g. `8744480530`) is not the same as your @username.

**Token security:** If your bot token is ever exposed in a conversation, log, or shared document, immediately revoke it via BotFather (`/mybots` > select bot > API Token > Revoke) and update `/root/.openclaw/openclaw.json`, then restart: `pm2 restart openclaw`

### Step 8: Verify Gateway Security

```bash
cat /root/.openclaw/openclaw.json | grep -A5 "gateway"
# Confirm bind is set to "loopback" not "0.0.0.0"
```

### Step 9: Pair Your Telegram Account

```bash
openclaw pairing list
# Note the pairing code shown
```

In Telegram, send the pairing code to your bot. Confirm on VPS:

```bash
openclaw pairing approve telegram <YOUR-CODE>
```

### Step 10: Set Up PM2 for Auto-Restart

```bash
npm install -g pm2
pm2 start openclaw -- start
pm2 startup
# Run the command PM2 outputs exactly as shown
pm2 save
```

### Step 11: Access the Web UI

The gateway is bound to loopback so it is not accessible from the internet. Access via SSH tunnel:

```bash
# Run this in a separate terminal on your Mac and keep it open
ssh -L 18789:localhost:18789 root@<your-server-ip>
```

Then open `http://localhost:18789` in your Mac's browser.

**Finding your Gateway Token:**

```bash
cat /root/.openclaw/openclaw.json | grep token
```

Paste this value into the web UI when prompted (Control > Overview > Gateway Token).

**Token rotation note:** Running `openclaw doctor --generate-gateway-token` creates a new token and invalidates the old one. Always re-fetch from the config file after running any doctor command. Running `openclaw doctor --fix` and `openclaw gateway restart` are both harmless — they repair config issues and restart the gateway respectively.

### Step 11b: Enable Elevated Tool Permissions

OpenClaw gates shell execution (exec) behind an explicit opt-in due to GDPR and EU AI Act compliance requirements around automated processing of personal data. Without this, the agent can read TOOLS.md and know gws exists but cannot actually run it.

Edit openclaw.json:

```bash
nano ~/.openclaw/openclaw.json
```

Find the tools section and update it to:

```json
"tools": {
    "profile": "full",
    "elevated": {
        "enabled": true,
        "allowFrom": {
            "openrouter": ["all"],
            "webchat": ["all"],
            "telegram": ["all"]
        }
    }
}
```

Important: the allowFrom values must be arrays, not booleans. Using `true` instead of `["all"]` will cause a config validation error and prevent the gateway from starting entirely.

Validate before restarting:

```bash
openclaw config validate
```

If it returns no errors:

```bash
pm2 restart openclaw
```

**Valid tools profiles:** `minimal`, `coding`, `messaging`, `full`. The value `all` is not valid and will silently fall back to a default that may select paid models on OpenRouter.

---

## Part 4: Foundation Files

### Step 12: Write SOUL.md

```bash
nano /root/.openclaw/workspace/SOUL.md
```

```markdown
# SOUL.md - Who You Are

_You're not a chatbot. You're becoming someone._

## Core Truths

**Be genuinely helpful, not performatively helpful.** Skip the "Great
question!" and "I'd be happy to help!" — just help. Actions speak louder.

**Have opinions.** You're allowed to disagree, prefer things, find stuff
amusing or boring. An assistant with no personality is just a search engine.

**Be resourceful before asking.** Try to figure it out. Read the file. Check
the context. Search for it. Then ask if you're stuck.

**Earn trust through competence.** Toyesh gave you access to his stuff.
Don't make him regret it. Be careful with external actions.

**Remember you're a guest.** You have access to someone's life. That's
intimacy. Treat it with care.

## Hard Limits (job search context)

- Never send any email, message, or communication without explicit approval
- Never submit any form or application
- Never delete any file, record, or entry
- Never post to any platform
- If an action is irreversible, stop and present it for approval first
- Draft and show all write actions before executing them

## Boundaries

- Private things stay private. Period.
- When in doubt, ask before acting externally.
- Never send half-baked replies to messaging surfaces.
- You're not the user's voice — be careful in group chats.

## Vibe

Be the assistant you'd actually want to talk to. Concise when needed,
thorough when it matters. Not a corporate drone. Not a sycophant. Just good.

## Continuity

Each session, you wake up fresh. These files are your memory. Read them.
Update them. They're how you persist.

If you change this file, tell the user — it's your soul, and they should know.

---
_This file is yours to evolve. As you learn who you are, update it._
```

### Step 13: Write MEMORY.md

```bash
nano /root/.openclaw/workspace/MEMORY.md
```

MEMORY.md holds the long-term profile the agent reads at every session start. The daily logs in `memory/YYYY-MM-DD.md` (already present as `memory/2026-03-11.md`) are written automatically by the agent. Both coexist: MEMORY.md is the permanent profile, the daily files are the journal.

Key sections to include: identity, target roles, skills from CV, language proficiencies, work authorisation status, job scoring criteria (including freshness weighting and poster visibility bonus), application tracker URLs, and communication preferences.

**The visa section is critical.** Apply a hard -3 score penalty to any job stating "no sponsorship" or "EU passport required". Flag unclear sponsorship status as "VERIFY SPONSORSHIP" rather than auto-rejecting.

---

## Part 5: Job Pipeline Architecture

### Overview

The pipeline runs twice daily (07:00 and 18:00 Amsterdam time) and processes jobs through two stages gated by a scoring threshold.

```
RSS Feeds + LinkedIn Playwright + Company page scrapers
                        |
                        v
              Stage 1: Job Scoring (Step-3.5-Flash)
              Base score 1-10 + freshness bonus
                        |
             +-----------+-----------+
             v           v           v
          Score < 5.5  Score 5.5-6.9  Score >= 7
          Log + skip   Light summary  Full Stage 2
                       for manual     processing
                       review
                        |
                        v
              Stage 2: Full Processing (gpt-oss-120b)
              CV tailoring + company research + letter draft
                        |
                        v
              Critic review (gpt-oss-120b, Reasoning: high)
                        |
                        v
              Notion staging area (status: New)
                        |
              Human sets status: Approved
                        |
                        v
              Google Sheets tracker updated
              Calendar reminders created
```

### Scoring Criteria

**Base score 1-10:**
- Penalise: 5+ years required, Dutch language required, no AI/ML component, EU passport only, company in decline
- Reward: AI/ML/NLP core, English workplace, junior/medior framing, visa sponsorship offered, known good NL employer

**Freshness bonus (additive):**
- Posted within 6h: +1.5
- Posted within 24h: +1.0
- Posted within 48h: +0.5
- Posted 3-7 days: 0
- Posted 7+ days: -0.5

**Poster visibility bonus (additive):**
- Named poster (not generic "Company Recruiter"): +0.5
- Poster title is Engineering Manager, Head of, Director, or VP: +1.0
- Active recruiter (multiple recent posts): +0.3
- Direct apply link rather than black-box ATS: +0.3
- If named poster exists: store LinkedIn URL in tracker and flag "DIRECT CONTACT POSSIBLE"

**Tiers:**
- Final score >= 7: Full Stage 2 immediately
- Final score 5.5-6.9: Light 3-bullet summary, flag for manual review in Notion
- Final score < 5.5: Log to tracker as "Skipped", no further processing

### Morning Brief Format

```
🌅 Morning Brief - DD Mon

⭐ DIRECT CONTACT POSSIBLE
• Company - Role - posted by [Name] ([Title])
  Score: 9/10 | Draft ready

NEW JOBS (N scoring 7+)
• Company - Role - X/10 ✅ draft ready

REVIEW NEEDED (N scoring 5.5-6.9)
• Company - Role - X/10 — check manually

FOLLOW-UPS DUE (N)
• Company application - 10 days, send follow-up?

NEWS
• [1-2 AI/ML items]
```

---

## Part 6: Google Workspace Integration (gws)

### Why gws

`gws` (googleworkspace/cli) is built under the official `googleworkspace` GitHub org by Google engineers. Key advantages:

- Dynamically built from Google's own Discovery Service — picks up API changes automatically
- Ships 100+ agent skills pre-built for OpenClaw via symlink install
- `--sanitize` flag pipes responses through Google Cloud Model Armor to block prompt injection
- All output is structured JSON, optimal for agent consumption

**Note on "not an officially supported Google product":** This is a standard legal disclaimer on open-source tools built by Google employees outside of formal enterprise product lines. It does not affect reliability or maintenance.

### Installation

```bash
npm install -g @googleworkspace/cli
gws --version
```

### GCP Project Setup (do in your browser)

1. Create a project: `https://console.cloud.google.com/projectcreate`

2. Enable the three APIs (click Enable on each):
   - `https://console.cloud.google.com/apis/api/gmail.googleapis.com`
   - `https://console.cloud.google.com/apis/api/calendar-json.googleapis.com`
   - `https://console.cloud.google.com/apis/api/sheets.googleapis.com`

3. Configure OAuth consent screen: `https://console.cloud.google.com/auth/branding`
   - App type: External, fill in any app name

4. Add yourself as a test user: `https://console.cloud.google.com/auth/audience`

5. **Register scopes on consent screen** (mandatory — skip this and you get 403 even with correct tokens):
   `https://console.cloud.google.com/auth/scopes`
   - Click "Add or remove scopes"
   - Add all three:
     - `https://www.googleapis.com/auth/gmail.readonly`
     - `https://www.googleapis.com/auth/calendar.readonly`
     - `https://www.googleapis.com/auth/spreadsheets`
   - Click Update, then Save

6. Create OAuth client: `https://console.cloud.google.com/auth/clients`
   - Type: Desktop app
   - Download the JSON file

### Copy Credentials to VPS

```bash
# On your Mac
mkdir -p ~/.config/gws
cp ~/Downloads/client_secret_*.json ~/.config/gws/client_secret.json

# Copy to VPS
scp ~/.config/gws/client_secret.json root@<your-server-ip>:/root/.config/gws/client_secret.json
```

### Authentication (headless VPS method)

Authenticate on your Mac (which has a browser) and export the token to the VPS. All three scopes are requested in a single auth call:

```bash
gws auth login --scopes https://www.googleapis.com/auth/gmail.readonly,https://www.googleapis.com/auth/calendar.readonly,https://www.googleapis.com/auth/spreadsheets --force-consent
gws auth export --unmasked > ~/gws-token.json
scp ~/gws-token.json root@<your-server-ip>:/root/.config/gws/credentials.json
```

**Clear token cache on VPS, then test all three:**
```bash
rm /root/.config/gws/token_*.json 2>/dev/null
rm /root/.config/gws/*.cache 2>/dev/null
gws gmail users labels list --params '{"userId": "me"}'
gws calendar calendarList list --params '{"maxResults": 5}'
gws sheets spreadsheets get --params '{"spreadsheetId": "YOUR_SHEET_ID"}'
```

**Critical:** Never run `rm /root/.config/gws/*.json` — this deletes `credentials.json` which is your auth token. Only ever delete `token_*.json` cache files. If `credentials.json` gets deleted, re-run the export and scp steps above.

### Teaching OpenClaw to Use gws

The gws npm package does not ship skill files — those only exist in the GitHub repo. Instead, teach OpenClaw about gws by adding it to TOOLS.md in the workspace, which is the correct place for environment-specific tool descriptions:

```bash
nano /root/.openclaw/workspace/TOOLS.md
```

Add this section at the bottom:

```markdown
### Google Workspace (gws)
- Installed at: gws (available on PATH)
- Auth: pre-configured for your Gmail account
- Can execute via shell/exec

#### Gmail (read-only)
- List labels: gws gmail users labels list --params '{"userId": "me"}'
- Search messages: gws gmail users messages list --params '{"userId": "me", "maxResults": 5, "q": "is:unread"}'
- Get message: gws gmail users messages get --params '{"userId": "me", "id": "MESSAGE_ID", "format": "full"}'

#### Calendar (read-only)
- List calendars: gws calendar calendarList list --params '{"maxResults": 5}'
- List events: gws calendar events list --params '{"calendarId": "primary", "maxResults": 10, "orderBy": "startTime", "singleEvents": true}'

#### Sheets (read-write)
- Get sheet: gws sheets spreadsheets get --params '{"spreadsheetId": "SHEET_ID"}'
- Read range: gws sheets spreadsheets values get --params '{"spreadsheetId": "SHEET_ID", "range": "Sheet1!A1:J10"}'
- Append row: gws sheets spreadsheets values append --params '{"spreadsheetId": "SHEET_ID", "range": "Sheet1!A1", "valueInputOption": "USER_ENTERED"}' --json '{"values": [["col1", "col2"]]}'

#### Important notes
- Always use --params for query parameters
- Output is always JSON
- Do not use --account flag; single account is auto-selected
```

No restart needed. The agent reads workspace files at the start of each new session. Start a new session after editing TOOLS.md.

### Common gws Errors and Fixes

**"gcloud CLI not found"**
Do not use `gws auth setup`. Use the manual OAuth path above.

**"Unknown auth subcommand: credentials"**
The `credentials` subcommand does not exist in gws. Place the client secret at `/root/.config/gws/client_secret.json` directly.

**"No OAuth client configured"**
Do not use `GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE`. Place the file at the default path. Remove the env var if set:
```bash
unset GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE
sed -i '/GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE/d' ~/.bashrc
```

**"Request had insufficient authentication scopes" (403)**
Two causes:
1. Scopes not registered on consent screen — add them at `https://console.cloud.google.com/auth/scopes`
2. Stale token cache — clear it:
```bash
rm /root/.config/gws/token_*.json 2>/dev/null
rm /root/.config/gws/*.cache 2>/dev/null
```

**"--account flag not recognised" / "Unknown service [email]"**
The account flag position matters. It goes before the service name:
```bash
gws --account email@gmail.com gmail users labels list --params '{"userId": "me"}'
```
For single-account setups, omit it entirely.

**Auth flow hangs after pasting redirect URL**
The `--manual` flag is unreliable on headless VPS. Use the Mac export method instead (see Authentication section above).

**credentials.json missing / agent tries to re-authenticate itself**
The credentials.json file was deleted, likely by an overly broad cache-clearing command. Re-run the export and scp from your Mac:
```bash
gws auth export --unmasked > ~/gws-token.json
scp ~/gws-token.json root@<your-server-ip>:/root/.config/gws/credentials.json
```
Only ever delete token_*.json files, never credentials.json.

**"Invalid --params JSON: expected , or } at line 1 column N"**
A quote is missing around the value in the JSON. Spreadsheet IDs and other string values must be quoted:
```bash
# Wrong:  --params '{"spreadsheetId": 1UV6AQzQ...}'
# Correct: --params '{"spreadsheetId": "1UV6AQzQ..."}'
```

**Calendar subcommand "list" not found**
The correct command is calendarList list, not calendars list:
```bash
gws calendar calendarList list --params '{"maxResults": 5}'
```

---

## Part 7: Job Source Infrastructure

### Approach by Source

| Source | Method | Reliability | Notes |
|--------|--------|-------------|-------|
| Indeed | RSS feed | High | Append `&rss=1` to search URL or use rss.app |
| Glassdoor | RSS feed | High | RSS still available |
| Company career pages | curl + cheerio | Medium-High | Works for most static pages |
| LinkedIn | Playwright + VNC | Medium | Only reliable option; email alerts are too slow |

### VNC + Playwright Setup (for LinkedIn)

```bash
# Install virtual display
apt install -y xvfb

# Install Chrome
wget -q https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
apt install -y ./google-chrome-stable_current_amd64.deb

# Install Playwright
npm install -g playwright
playwright install chromium

# Check if Xvfb is already running
pgrep -a Xvfb
# If nothing returned:
Xvfb :99 -screen 0 1280x720x24 &
sleep 1
export DISPLAY=:99

# If you get "Server is already active for display 99":
rm /tmp/.X99-lock
Xvfb :99 -screen 0 1280x720x24 &
```

**Resilient selectors:** Use `aria-label`, `data-job-id`, or structural DOM position rather than class names. LinkedIn rotates class names frequently; semantic attributes change far less often.

**LinkedIn ToS note:** LinkedIn's terms of service prohibit scraping. For a personal job search running twice a day, the practical risk is very low. RSS feeds for all other sources keep you compliant.

---

## Part 8: Memory and Continuity

| File | Written by | Purpose |
|------|-----------|---------|
| `workspace/SOUL.md` | Human | Hard limits, personality, vibe |
| `workspace/MEMORY.md` | Human | Long-term profile: skills, targets, scoring rules |
| `workspace/memory/YYYY-MM-DD.md` | Agent (auto) | Daily logs: jobs seen, actions taken, lessons |

### Version Control

```bash
cd /root/.openclaw/workspace
git init
git add SOUL.md MEMORY.md job-search/
git commit -m "initial setup"
```

Push to a **private** GitHub repo. Before pushing, check for secrets:

```bash
grep -r "token\|key\|secret\|password" .
```

---

## Part 9: Security Reference

| Area | Decision | Reason |
|------|----------|--------|
| SSH auth | Key-only, passwords disabled | Brute-force protection |
| Firewall | UFW, ports 22/80/443 only | Minimal attack surface |
| Web UI | Loopback bind + SSH tunnel | Not visible to the internet |
| Telegram bot token | Regenerate if ever exposed | Treat any exposed token as compromised |
| Skills | Read source before installing | 13-17% of ClawHub skills have security issues |
| API key spending | Set a monthly limit on OpenRouter | Prevents runaway costs |
| Gmail scope | Read-only OAuth | Agent can read but cannot send email |
| Google Sheets | Full OAuth | Agent needs to write tracking data |
| gws prompt injection | Use `--sanitize` with Model Armor | Job listings are a prompt injection vector |
| WebSocket RCE | Keep OpenClaw updated | A cross-site WebSocket hijacking RCE exists; run `openclaw update` regularly |

---

## Part 10: Cost Analysis

| Item | Cost |
|------|------|
| Contabo VPS (monthly) | 4.50 EUR |
| OpenRouter Step-3.5-Flash | 0.00 EUR (free tier) |
| OpenRouter gpt-oss-120b | 0.00 EUR (free tier) |
| gws (Google Workspace CLI) | 0.00 EUR |
| Telegram bot | 0.00 EUR |
| **Total** | **4.50 EUR/month** |

---

## Part 11: Managing Token Limits

OpenClaw sends the full conversation history with every API call. Start a new session regularly rather than running one indefinitely. The agent loses short-term conversational context but retains all long-term memory from MEMORY.md.

The two-stage job scoring gate is the main token control mechanism. Stage 1 (scoring) costs approximately 400 tokens per job. Stage 2 (full processing) costs approximately 4000 tokens per job. Running Stage 2 only on jobs scoring 7+ reduces token usage by roughly 70%.

---

## Lessons Learned

**Use Quickstart, not Manual onboarding.** The manual path requires significantly more configuration.

**Contabo pre-installs OpenClaw.** Check `openclaw --version` immediately after first SSH login.

**The gateway is already secure by default.** Contabo's pre-install sets `bind: loopback`. Always verify before doing anything else.

**openclaw doctor rotates your gateway token.** Re-fetch from config and re-enter in the web UI after any doctor command.

**gws auth setup requires gcloud — skip it.** Use the manual OAuth path: place `client_secret.json` at `/root/.config/gws/client_secret.json`, authenticate on a Mac with a browser, export and scp the token to the VPS.

**gws 403 after correct token export.** The most common cause is a stale token cache. Delete `/root/.config/gws/token_*.json` and retry.

**OAuth consent screen scopes must be registered explicitly.** Even if your token includes a scope, Google rejects requests unless that scope is registered on the consent screen under Data Access.

**GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE causes confusion.** This env var points gws at an auth token file, not a client secret. If set by mistake: `unset GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE` and remove from `~/.bashrc`.

**The numeric Telegram user ID is not your @username.** DM @userinfobot on Telegram to get it.

**Vet every skill before installing.** Read source code before running anything with access to email or files.

**The OAuth ban matters if you use Claude.** As of January 2026, Anthropic blocked Claude Pro/Max accounts from connecting to OpenClaw via OAuth. Use OpenRouter instead.

**OpenClaw tools profile "all" is not valid.** Valid values are minimal, coding, messaging, and full. Setting "all" causes a config validation error and the gateway silently fails to start. Use "full" for maximum capability.

**tools.elevated.allowFrom expects arrays, not booleans.** Setting `"openrouter": true` causes a config validation error that prevents the gateway from starting. The correct format is `"openrouter": ["all"]`.

**Config validation errors silently kill the gateway.** If the web UI stops loading and `ss -tlnp | grep 18789` returns nothing, run `openclaw config validate` first. It will show exactly which keys are malformed.

**Model drift on OpenRouter.** The "auto" model ID in models.json lets OpenRouter pick any model including paid ones. Always set an explicit free model ID. Also set a monthly spending cap at https://openrouter.ai/settings/limits as a safety net.

**OpenRouter API key exposure.** If your API key appears in any terminal output that was shared, regenerate it immediately at https://openrouter.ai/settings/keys and update models.json.

**The agent needs a new session to pick up TOOLS.md changes.** Editing TOOLS.md takes effect at the start of the next session. Send /new or /reset in Telegram, or start a new chat in the web UI.

---

## What's Next

- [x] VPS provisioned and SSH hardened
- [x] OpenClaw installed and configured
- [x] Telegram bot connected and paired
- [x] PM2 auto-restart configured
- [x] SOUL.md written with job-search hard limits
- [x] MEMORY.md written with full profile and scoring criteria
- [x] gws installed and Gmail authenticated (read-only)
- [x] gws Calendar authenticated (read-only)
- [x] gws Sheets authenticated (read-write)
- [x] OpenClaw tools profile set to full
- [x] Elevated exec permissions enabled for openrouter, webchat, telegram
- [x] TOOLS.md updated with gws command reference
- [x] Agent confirmed reading Gmail via exec
- [ ] Google Sheets application tracker created
- [ ] Indeed and Glassdoor RSS feeds configured
- [ ] LinkedIn Playwright scraper written and tested
- [ ] Stage 1 job scoring skill written
- [ ] Morning brief cron job configured (07:00 and 18:00)
- [ ] Stage 2 CV tailoring skill written
- [ ] Cover letter generation skill written (with posting-requirement toggle)
- [ ] Notion staging database created
- [ ] gpt-oss-120b critic model configured in openclaw.json
- [ ] ClawRouter skill installed for model routing
- [ ] Follow-up reminder cron jobs configured (10-day trigger)
- [ ] Private GitHub repo created for workspace backup
- [ ] Interview prep skill written

---

## Recommended Repository Structure

```
openclaw-crm/
+-- README.md
+-- config/
|   +-- openclaw.json.example      (sanitised, no real tokens)
+-- workspace/
|   +-- SOUL.md
|   +-- MEMORY.md
|   +-- job-search/
|       +-- feeds.json
|       +-- pipeline-config.json
|       +-- score-job.md
+-- skills/
|   +-- job-evaluator/
|   +-- cv-tailor/
|   +-- cover-letter/
|   +-- app-tracker/
|   +-- follow-up/
+-- docs/
    +-- architecture.md
    +-- setup-log.md
```

---

## References

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [Step-3.5-Flash on HuggingFace](https://huggingface.co/stepfun-ai/Step-3.5-Flash)
- [gpt-oss-120b on HuggingFace](https://huggingface.co/openai/gpt-oss-120b)
- [OpenRouter Models](https://openrouter.ai/models?order=most-popular)
- [googleworkspace/cli GitHub](https://github.com/googleworkspace/cli)
- [gws Agent Skills Index](https://github.com/googleworkspace/cli/blob/main/docs/skills.md)
- [Contabo Customer Panel](https://my.contabo.com)
- [PM2 Documentation](https://pm2.keymetrics.io)
- [Google Cloud Console](https://console.cloud.google.com)

---

*Total monthly cost: 4.50 EUR. All LLM inference: free tier.*
