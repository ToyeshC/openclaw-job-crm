# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

### Google Workspace (gws)
- Installed at: `gws` (available on PATH)
- Auth: pre-configured for toyesh.c@gmail.com
- Can execute via shell/exec

#### Gmail (read-only)
- List labels: `gws gmail users labels list --params '{"userId": "me"}'`
- Search messages: `gws gmail users messages list --params '{"userId": "me", "maxResults": 5, "q": "is:unread"}'`
- Get message: `gws gmail users messages get --params '{"userId": "me", "id": "MESSAGE_ID", "format": "full"}'`

#### Calendar (read-only)
- List calendars: `gws calendar calendarList list --params '{"maxResults": 5}'`
- List events: `gws calendar events list --params '{"calendarId": "primary", "maxResults": 10, "orderBy": "startTime", "singleEvents": true, "timeMin": "2026-01-01T00:00:00Z"}'`

#### Sheets (read-write)
- Get sheet: `gws sheets spreadsheets get --params '{"spreadsheetId": "SHEET_ID"}'`
- Read range: `gws sheets spreadsheets values get --params '{"spreadsheetId": "SHEET_ID", "range": "Sheet1!A1:J10"}'`
- Append row: `gws sheets spreadsheets values append --params '{"spreadsheetId": "SHEET_ID", "range": "Sheet1!A1", "valueInputOption": "USER_ENTERED"}' --json '{"values": [["col1", "col2"]]}'`

#### Important notes
- Always use `--params` for query parameters
- Output is always JSON
- Do not use --account flag; single account is auto-selected

---

Add whatever helps you do your job. This is your cheat sheet.
