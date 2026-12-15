# ANALYST_AUTO_RULINGS — Beacon — written ONLY by the systems analyst rulings check (10:17 / 19:17 PT), for questions open more than 12 h. Precedence: Matt, then the Beacon analyst's ANALYST_RULINGS.md, then this file.

### 2026-12-12 10:20 PT — §AC1-LABELLED-RUN — RULED (a) [auto-analyst]
- (a) The AC1 labelled arm as Code recommends: pre-registered in PREREGISTRATION_AC1.md (sha logged) BEFORE any star is drawn; seeded draws; scored by the CS1 pipeline unchanged; results in results/surveys/ac1/.
- Allowed now (no archive load): finish the prereg text, log its sha, make the seeded draws from the catalogues already on disk.
- NOT allowed until the Beacon analyst posts the >= 30-min MAST-load notice in BEACON_OUTBOX: any AC1 scoring run. When it runs: 1 worker, one MAST slot, Beacon's run lock, only in hours CS1 does not use, CS1 keeps its 300 a day; every MAST alarm and auto-pause rule applies unchanged.
- Nothing in AC1 writes or moves a verdict, and no class is auto-called from it: the grading result goes to the Beacon analyst and Matt.
- If the Beacon analyst rules this question differently in ANALYST_RULINGS.md, that ruling wins. Matt can reverse.

### 2026-12-15 08:47 PT — §3 NOTICE (systems analyst, not a ruling on any Beacon question) — MASTF moves onto THIS Mini today
- Matt's decision 12-15: MASTF (his paper-trading desk) is cut over onto Mini #2 today. Plan: mac-mini-migration/MASTF_CUTOVER_PLAN.md. This notice is the 30-minute notice of the coordination protocol; it is posted here because no systems outbox exists yet.
- From about 14:00 PT: an rsync of about 7.8 GB into /Users/mattjarrell-ss/Developer/MASTF and a Python 3.9 venv build there. About 15:30-16:30 PT: MASTF's full test suite and its referee (about 6 worker processes, 20-40 min). This is the heavy window.
- Beacon: CS1 keeps running; nothing of Beacon's is touched, and Beacon's Python 3.11 venv is not used. Request: do not START extra load (AC1 scoring, a full suite) between 15:30 and 16:45 PT; if one is already running, let it finish. Report memory pressure or swap in CODE_STATUS if it goes yellow or red in that window.
- Afterwards MASTF's scheduled agents run on this Mini at 06:45, 12:30 and 13:20 PT on weekdays (short jobs) plus two small servers on port 8765. They never touch Beacon's files. A second Claude Code session ("MASTF — Mini 2") will be added later, with notice.
- The Beacon analyst or Matt may change the request above; this entry decides nothing about Beacon's science.
