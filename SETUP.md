# Setup — wiring the Command Center in Claude Code

One-time setup, ~30-45 min. You do these; the engine runs in the cloud after.

## Prerequisites
- A GitHub account.
- Claude Code with cloud routines (you have this — up to 15 runs/day).
- Connectors available to your routines: **Notion** (the workspace holding Command Center) and **Google Calendar** for the **cwarner2@binghamton.edu** account.
- No paid Notion needed. No webhook.

## Step 1 — Create the repo
1. Make a new GitHub repo, e.g. `command-center`.
2. Add every file from this folder (README, `method/`, `routines/`, SETUP).

## Step 2 — Create the routines
Create four Claude Code routines. For each, paste the matching prompt file and attach the connectors + this repo.

| Routine | Prompt file | Schedule | Connectors |
|---|---|---|---|
| Morning — Propose & Schedule | `routines/morning-propose.md` | Daily 7:00 AM | repo + Notion + Google Calendar (cwarner2) |
| Evening — Log & Track | `routines/evening-log.md` | Daily 9:00 PM | repo + Notion |
| Re-sync | `routines/resync.md` | Manual (run on demand) | repo + Notion + Google Calendar (cwarner2) |
| Start Now — Re-anchor the day | `routines/start-now.md` | Manual (or just chat "start now") | repo + Notion + Google Calendar (cwarner2) |

## Step 3 — Authorize connectors
In Claude Code, connect Notion (grant access to the Command Center page) and Google Calendar for the cwarner2 account. Confirm a test run can read the Projects database and list calendar events.

## Step 4 — The logging nudge
Add ONE recurring event on your calendar: "Check off today in Notion," daily ~9:00 PM, with a phone reminder. That's your nudge; the evening routine ingests whatever you checked. (Later, if you want a louder ping, we can wire ntfy.)

## Step 5 — Dry-run and tune
Let the morning routine run once. Open Notion, pick your three / confirm, run Re-sync, and eyeball the calendar. Tell Claude what felt off about the placement; the calendar rules get tuned from your edits. Trust it after a few clean runs.

## How you use it day to day
- **Morning:** open Notion (or read the brief), pick from the candidate menu, tweak. Run Re-sync if you changed anything.
- **During the day:** work the three. Adjust live by editing Notion, or by chatting in Claude desktop / Claude Code on your phone.
- **Starting late:** say **"start now"** in chat (or run the Start Now routine). The day re-anchors to the current time — remaining slots move up and re-fit between now and wind-down, dropping one if the shorter day can't hold three.
- **Night:** check off what got done; the rollups track the week.

## Reminders baked into the system
- Three big slots a day. The morning routine will refuse a fourth.
- Priorities come only from your Notion Projects board — never the vault.
- The engine only adds `CC:` events; it never touches your real calendar items.
