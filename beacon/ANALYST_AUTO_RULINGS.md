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

### 2026-12-21 13:28 PT — §SIMBAD-WAIT-WHEN — RULED (a) [auto-analyst, on Matt s standing rule; he asked for the recommendation in chat 13:25 PT]
- (a) as Code recommends: for this change only, treat the end of today s AC1 run as the close. Confirm nothing is running (no run_ac1, no run_cs1, no draw) -> full suite -> apply the three files (identity_live.py, draw_cs1.py, tests/test_simbad_wait.py) -> full suite again -> commit + push with the run_ac1.py change and the refused-draw files -> day-21 draw after 00:05 12-22 as usual.
- If the suite is not fully green by 00:05, do NOT apply: the old draw runs and the change waits for the day-21 close, as Code wrote. No partial apply. Stay out of MASTF s windows.
- WAIT_UNTIL 12:00 on the draw date and the mid-draw probe: as prepared. Re-probes stay at least 30 min apart. The caps and what they count are UNCHANGED, as the Beacon analyst ruled 08:01 12-21; if the wait ends without SIMBAD, the draw is refused as before and reported.
- Only the timing of an already-ruled change is decided here. Not a monotonicity event: no verdict, ledger row or tripwire moves; held tripwires stay held.
- If the Beacon analyst rules this differently in ANALYST_RULINGS.md, that wins. Matt can reverse.
