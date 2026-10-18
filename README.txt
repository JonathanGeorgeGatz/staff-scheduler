THE STAFF SCHEDULER — free giveaway from "Build It With AI", Episode 15
A Google Sheets + Apps Script tool: the week's draft schedule, built from who can work
and who already has — with overtime flagged BEFORE it happens, not on the paycheck.

WHAT IT DOES
- Reads three tabs you already keep: Team (roles, pay rate, max hours, availability),
  Time Clock (the hours already worked this workweek, from your punch clock export),
  Shifts Needed (the shifts you need covered).
- Writes a Schedule tab: every shift filled with someone qualified, available for the WHOLE
  shift, never double-booked, and never pushed past 40 hours or their own max —
  projected as worked-so-far PLUS scheduled, on your workweek.
- Shifts it cannot fill legally stay LOUD: "only at overtime — Ruth Nakamura would land
  at 41.50 h". It never invents staff and never hides a gap.
- Refuses what it can't read, with the row and the reason (missing clock-outs, overnight
  single rows, unknown names, duplicate rows, unreadable availability).
- Audits itself on every run: shifts needed = filled + uncovered; clock rows in = counted +
  outside-this-week + refused; scheduled minutes tie to the minute. On failure it prints
  DO NOT TRUST THIS SCHEDULE and says why.
- It drafts. It publishes nothing. You decide.

SETUP (about five minutes)
1. Make a Google Sheet with four tabs named exactly: Team, Time Clock, Shifts Needed, Settings.
2. Paste the three sample CSVs in (File > Import, or copy-paste) — or your own data with the
   same headers. Sample business is fictional (Pinehollow Pet Lodge).
3. Settings tab, two columns:
     Week starts                         | Mon
     Overtime after (hours)              | 40
     Unpaid break (min, shifts over 6h)  | 30
     Warn within (hours)                 | 2
     Schedule days                       | 2026-11-06, 2026-11-07, 2026-11-08
   (Set "Schedule days" to the dates YOU are drafting.)
4. Extensions > Apps Script, paste scheduler.gs, save, run buildSchedule (authorize when asked).
5. Read the Schedule tab. The banner is the audit; the bottom is every refused row.

FILES
- scheduler.gs ......... the tool (final engine + Sheets wrapper)
- engine_v1.gs ......... the FIRST build from the episode, defects and all (for comparison)
- engine_v2.gs ......... the second build the independent checker caught
- checker.py ........... the independent Python checker (same spec, no shared code)
- team.csv, clock.csv, needs.csv ... the fictional sample business
- PROMPTS.txt .......... the exact three prompts, word for word

NOTES
- Overtime rules differ by state and country (daily overtime, double time). This tool
  projects a single weekly threshold. It is a drafting aid, not legal or payroll advice.
- Sample data is fictional. Every number in the episode is this engine's real output.
