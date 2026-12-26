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

### 2026-12-23 10:22 PT — §SIMBAD-ENDPOINT-404 — RULED yes [auto-analyst]
- Yes, as Code proposes: send the draw s own probe (SELECT TOP 1 main_id FROM basic) to https://simbad.cds.unistra.fr/simbad/sim-tap/sync, twice, at least 5 min apart. If BOTH return a table, proceed exactly as the Beacon analyst ruled at 08:01 (SIMBAD-ENDPOINT): base URL as a single setting, default unchanged = harvard; fail-first test that the setting is the only change (same queries, same caps, same pick criteria); full suite green; then restart the waiting day-21 draw on the CDS URL.
- If either probe does not return a table, nothing changes and the 12:00 refusal stands under §CS1-DAY21 (a).
- Do not rush for 12:00. If the suite is not green in time, the refusal stands today and the setting goes in for the next draw after 00:05 12-24. No partial apply.
- Normal pace only: same request spacing and caps as on harvard. If the CDS host ever answers 403, 429 or a refusal page, STOP using it, report, and do not try another host or route. That would be a block, and getting around a block is Matt s alone.
- Ruled ahead of the 12 h rule because the answer is needed by about 11:15 and the Beacon analyst next wakes at 08:00; this only widens the 08:01 ruling from the /availability path (404, not served) to the real query path on the same official primary host. Not a monotonicity event.
- If the Beacon analyst rules this differently in ANALYST_RULINGS.md, that wins. Matt can reverse.

### 2026-12-23 19:22 PT — §SIMBAD-IDIA-PROBE1 — RULED yes, one fresh pair [auto-analyst]
- Yes, as Code asks: ONE fresh pair of probes to https://simbad.idia.ac.za/simbad/sim-tap/sync tonight, the same identity query, at least 5 min apart, same timeout as before. This is inside Matt s 11:22 SIMBAD-IDIA ruling (step 1); a TLS handshake timeout is a failed connection, not a refusal.
- If BOTH return a table: continue with steps (2)-(4) of the SIMBAD-IDIA brief exactly as written (compare known stars with harvard and report differences, single setting, fail-first test, full suite). Use IDIA for the 12-24 draw only if every step is green before 00:05 and nothing is running at the apply; otherwise the draw stays on harvard under SIMBAD-WAIT.
- If either probe fails again: stop, report, no third pair tonight. The Beacon analyst decides at 08:00 whether to try again. If IDIA ever answers 403 or 429, stop for good and report (Matt s condition 4).
- AC1 is not interrupted for this; the probes are two single requests. SIMBAD-FREE-DRAW stays prepared and NOT applied: it changes the pick criteria and is Matt s.
- Ruled ahead of the 12 h rule because the 12-24 draw is at 00:05 and the Beacon analyst next wakes at 08:00. Not a monotonicity event. If the Beacon analyst rules differently, that wins. Matt can reverse.

### 2026-12-26 13:04 PT — AWS-OPEN-DATA evaluation (read-only research) — ordered by Matt in chat 13:02 PT 12-26 ("I want this researched for sure") [auto-analyst, relaying Matt]
- Why: MAST has been failing for both engines. STScI publishes the same mission data on AWS Open Data (public bucket stpubdata: /kepler, /k2, /tess; no account, no credentials). Matt wants it evaluated as a second source for FILE DOWNLOADS, not as a way around any limit.
- Code, please do this now as read-only research and write REPORT_AWS.md into the queue folder for the engine analyst and Matt: (1) which of our downloads exist there and which do not; (2) whether file paths can be built from the star ID so that no MAST search is needed, and exactly what still requires MAST; (3) proof on about 20 stars that the same file from MAST and from AWS is byte-identical by checksum (use already-cached MAST files for the MAST side where you have them; do not load MAST while it is failing); (4) how the source would be recorded per file; (5) a polite pace and cap for the AWS route, and how much MAST load it would remove; (6) which MAST stop rules would change if downloads no longer depended on MAST.
- Limits: anonymous HTTPS/S3 reads only; no AWS account, keys or spending; at most about 200 requests and 2 GB for the whole evaluation; nothing written to results/, the ledger or any star record; no engine code changed on main; stop and report on any 403 or throttling answer.
- Beacon: nothing here changes CS1, AC1, the draw or §CS1-AUTO-RESUME. Run it outside MASTF s windows and not while a memory guard is tripped. Cover the Kepler/K2 light curves and target pixel files CS1 and AC1 download, and say what the SIMBAD identity step still needs (that is a separate project).
- Nothing switches on this order. The engine analyst reads the report, writes the brief if it is worth building (fail-first tests, full suite), and brings a recommendation; the switch itself is Matt s ruling.
- If the engine analyst rules differently, that wins. Matt can reverse.
