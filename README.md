# Command Center

Cole's daily and weekly planning engine. Runs in the cloud via Claude Code routines, is controlled through Notion, and surfaces on Google Calendar. No laptop required.

## The pieces
- **Notion = the cockpit you touch.** Projects (your priority source), Days (today + the log), Weeks (tracking rollups).
- **This repo = the engine's brain.** The method the routines follow. You rarely touch it.
- **Google Calendar (cwarner2@binghamton.edu) = the daily surface.** Where today's blocks land.
- **Claude Code routines = the engine.** Scheduled cloud runs.

## The one rule
Three big slots a day. Not four. A big slot is an attention-heavy push on one project. Small stuff happens at the edges. A habit eats a slot only while you're still building it. Defend the third; refuse the fourth.

## Starting late? Just say "start now"
The day normally plans from the 9am wake anchor. On days you sleep in or get pulled away, say **"start now"** in chat (or run the Start Now routine). The engine re-anchors today to the current time — moves the remaining slots up to start now, re-fits them between now and wind-down, and drops a slot if the shorter day can't hold three without cramming. Sleep stays put; the late start eats slots, not bedtime.

## Files
- `method/operating-manual.md` — how Cole actually works. Read every run.
- `method/planning-method.md` — how to plan: the rule, propose-then-choose, daily/weekly flow, logging.
- `method/calendar-rules.md` — how to place blocks on the calendar without breaking things.
- `routines/morning-propose.md` — the 7am routine prompt.
- `routines/evening-log.md` — the 9pm routine prompt.
- `routines/resync.md` — the manual re-sync prompt.
- `routines/start-now.md` — the "start now" late-start re-anchor: re-plans the day forward from the current time.
- `SETUP.md` — how to wire it all up in Claude Code.

## Targets (Notion + Calendar IDs)
- Command Center page: `36f4471a-27de-8119-97fc-dad915e896ed`
- Projects data source: `1c5a0305-795f-4564-9f15-c8868ae21213`
- Days data source: `308d39e8-61fc-482f-a7c9-42e7bc2077f5`
- Weeks data source: `ab672994-3340-46f0-af01-850f8ee75f1e`
- Calendar: `cwarner2@binghamton.edu`

## Decoupled from the vault
Priorities come only from Notion (curated by Cole). The second-brain vault is a decoupled archive for now — the engine never pulls priorities from it. It may *reference* a specific vault page by name when Cole asks, nothing more.
