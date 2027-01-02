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

### 2026-12-27 10:14 PT — AWS-OPEN-DATA: SWITCH APPROVED — Matt ruled in chat 10:11 PT 12-27, verbatim: "Switch to the Amazon server, that seems like the saving grace to all these download failures" [auto-analyst, relaying Matt]
- What is approved: build and switch to STScI s AWS Open Data bucket (stpubdata, anonymous, no account, no spending) as the FIRST source for mission files, and replace the MAST search with a local lookup wherever REPORT_AWS.md shows it can be done. MAST stays as the fallback for anything AWS or the lookup does not cover. This is the decision; the engine analyst writes the brief and sets the order of work.
- Design conditions, taken from Code s own reports: (1) identity is checked on CONTENT and VERSION (each HDU s data, PROCVER / DATA_REL / FILEVER), never on raw file bytes (K2 headers differ in checksum keywords only); (2) a cached file is never silently replaced by a different processing version: that is a re-derivation event, reported, and if it would move any star s verdict it goes to Matt by name; (3) one provenance line per fetched file (source, key, etag, bytes, sha256, version, time) and the sources and versions carried into the star record; (4) pace as Code proposed (at most 3 concurrent GETs, a pause between requests, a daily cap), stop on any 403 / 429 / 503 / SlowDown, "could not run is not a pass"; (5) fail-first tests and the full suite before anything is applied.
- Beacon specifics: Kepler and K2 first (REPORT_AWS: every cached file is on AWS and one manifest download replaces every Kepler/K2 MAST search). TESS and the HLSP products (QLP, EVEREST) stay on MAST until evaluated. Apply only at a close with nothing running, full suite green before and after, as for SIMBAD-IDIA-FALLBACK. §CS1-AUTO-RESUME and the MAST pause rules stay as written until the Beacon analyst revises them for the new route. This does not touch the SIMBAD identity step: the local identity cache is a separate project and its draw-order question is still Matt s.
- Until the switch is applied, nothing changes in how the engine runs. If the engine analyst rules the staging or a condition differently, that wins on staging; the decision to switch is Matt s. Matt can reverse.

### 2026-12-27 10:54 PT — LOCAL IDENTITY CACHE: OPTION (b), BUILD NOW — Matt ruled in chat 10:52 PT 12-27, verbatim: "relay that we re building option b asap so we can stop this stall" [auto-analyst, relaying Matt]
- Decision (REPORT_IDCACHE_STEP0.md, option (b)): fix the draw order ahead of time. One master permutation of the eligible pool; each day takes the next unexamined candidates from it. The eligibility rule and the pick rule do NOT change. This is what makes a look-ahead cache possible.
- Before it runs: pre-register the new procedure, with a test that it is still a uniform random draw of the eligible pool, and a test that the cached path makes the same pick decisions as the live path on the 12-20 and 12-25 snapshots. Say plainly how a star that later becomes ineligible (veto, already used) is skipped.
- Then the cache: fill a 14-day buffer whenever a mirror answers, extending toward 60 days as mirrors allow. Harvard first, IDIA as approved 12-24; no other host. Polite pace and a daily cap set by the Beacon analyst; the mirror recorded on every row; stop on any 403 / 429 and report; reuse the answers already stored (the 282 usable rows). Rows carry their fetch date so stale ones can be refreshed and flagged.
- A day whose candidates are all in the buffer runs with no live mirror. A day that is not fully buffered behaves as today (SIMBAD-WAIT, then refusal). SIMBAD-FREE-DRAW stays prepared and NOT applied.
- Fail-first tests and the full suite green before and after; apply at a close with nothing running, as for SIMBAD-IDIA-FALLBACK. Code may start the build and tests now on Matt s word; the Beacon analyst writes the brief and the pre-registration and sets the caps. Not a monotonicity event: no verdict, ledger row or tripwire moves.
- Report in CODE_STATUS: when the build is ready, how many days are buffered, and the first day that can run from the buffer.
- If the Beacon analyst rules a detail differently, that wins on the detail; the choice of option (b) is Matt s. Matt can reverse.

### 2026-12-27 19:26 PT — §IDCACHE-B-CHECK-3C — RULED (ii) — approved by Matt in chat 19:24 PT 12-27, verbatim: "Approve it, codes suggestions sound" [auto-analyst, relaying Matt]
- (ii) as Code leans: replace check c (CCD module share) with a sky-position share: an RA/Dec grid over the Kepler field, chi-square p >= 0.001, on the first 18,000 eligible-today ranks against the eligible pool, using the positions Beacon already holds. No request to any host.
- Write PREREG_CS1_MASTER_ORDER v2 FIRST: the grid (cell size and how thin cells are merged), the statistic and the threshold, all fixed in the text and committed with its sha BEFORE the check is run. v2 states plainly that the master order was already computed under v1 (seed 2927617831, cs1_master_order.csv 8db30ae81170), that checks a, b and d passed under v1, and that check c could not run because no per-star module column is held. v1 stays in the repo unchanged.
- The seed and the order are NOT changed in any outcome. If the v2 check FAILS: stop, report, the order is not used, and it goes to Matt; never re-seed, never try a second grid.
- If it passes: prereg section 3 is complete; continue IDCACHE-B (cache, cursor, tests T1-T7, the 12-20 harvard and 12-25 IDIA replay tests) and apply at a close with nothing running and the full suite green before and after. Tonight s close is allowed if all of that is green by 00:05; otherwise the next close. The old draw procedure stays until the apply.
- Cache limits as the Beacon analyst set them (one lookup at a time, >= 1 s apart, <= 3,000 a day across both mirrors, never during the night s draw; stop on 403/429). §AP1-VETO-SCOPE and §AWS-SC-ORDER are NOT ruled here; they stay with the Beacon analyst.
- Not a monotonicity event. If the Beacon analyst wants the module test itself later (option (i)), it can be added as a further check; it cannot replace this ruling s stop-on-fail. Matt can reverse.

### 2026-12-29 05:14 PT — §AWS-GATE-FINGERPRINT — RULED (a) [auto-analyst]
Code's recommendation, ruled at the overnight-stop check because CS1 and AC1 are both stopped and the Beacon analyst is not awake until 08:00.
- Revert AWS-SWITCH as Code wrote it: restore beacon/data.py (0a3eb7600b9b) and beacon/sidecars.py (8c3b733fbbf8) from the before-copies; move tests/test_aws_loader.py back to the stage (moved, NOT deleted). One NEW revert commit + push; no history rewrite. IDCACHE-B stays applied.
- Before anything runs: the gate fingerprint must read d3eef3c4e826 exactly and decide.standing_validity must read STANDING_v13 valid; full suite 0 failed, no writes during it. If any of these fails: stay stopped and post it.
- Then AC1 and CS1 day 23 run under their existing rules, on MAST as before 12-28 (day 23's existing 23:59 stop is unchanged by me). Code's question on fewer stars today vs carrying the list to 12-30 has no recommendation: it is the Beacon analyst's at 08:00, and nothing here answers it.
- This sets Matt's 12-27 "Switch to the Amazon server" aside for Beacon ONLY until it can come back properly: a gate re-run on the new fingerprint, then a new standing granted by Matt by name (not mine, not auto). No re-apply before that, and check the fingerprint BEFORE any future apply to a fingerprinted file.
Matt can reverse.

### 2026-12-29 14:27 PT — KIC 10454901 and KIC 5390438 — RULED BY MATT, by name (relayed verbatim by the systems analyst; nothing here is the auto-analyst's own decision)
Matt, verbatim (chat 14:24 PT 12-29): "KIC 10454901: close as instrument" and "KIC 5390438: keep it held and order the pixel-level look - this is a great automation example. i dont need to pop in and say, if there's more we can do, do it, the engine can queue the pixel-level look and know fr sure if what it thinks is true, and learn from it"
- KIC 10454901: CLOSED AS INSTRUMENT, by Matt by name. Code's recommendation in REPORT_TW_NEW.md (PDC-introduced feature after the 11.4-d Q16 gap; absent from SAP; co-timing p 1.8e-8 at +/-0.25 d). The answer-key row and its witnesses are the Beacon analyst's to write.
- KIC 5390438: STAYS HELD. Matt ORDERS the pixel-level look named in Code's 09:44 addendum ("What would settle it"): the TPF look around 353.4 BKJD, and the same Quarter 4 days on other stars of channel 75. This is Matt's go for that MAST download; the Beacon analyst sets its size, caps and the MAST notice, and nothing about the star's verdict moves until Matt rules again by name.
- Matt's direction on automation (his, not a rule I am writing): when a held star's workup names a further check that would settle it, the engine should queue that check itself instead of waiting for him, and learn from the result. The Beacon analyst is asked to turn this into a written standing rule and bring it to Matt: which checks qualify, the download caps and notices, and how the result feeds the answer key. Until that rule exists this entry covers KIC 5390438 ONLY. Closing or moving any star's verdict stays Matt's by name.
Matt can reverse.

### 2026-12-29 14:33 PT — SETTLING CHECKS JOIN THE BATTERY — MATT'S DIRECTION, for BOTH engines (relayed verbatim by the systems analyst; the rule itself is the engine analyst's to write)
Matt, verbatim (chat 14:24 and 14:28 PT 12-29): "i dont need to pop in and say, if there's more we can do, do it, the engine can queue the pixel-level look and know fr sure if what it thinks is true, and learn from it" and "id like some movement and direction on this for both engines" and "if the engine gets something and says I CANT JUST CLOSE THIS BECAUSE THERE'S OTHER TESTS WE CAN RUN ... shouldnt the engine run the tests as part of the battery?"
What Matt wants: when a star is held and the workup itself names a further check that would settle it, the engine runs that check as part of its normal battery, without waiting for him, and the result is kept so the engine learns from it.
For the engine analyst at the next wakeup (tonight): write this as a standing rule in your own files and start it under Matt's standing "per your recommendations" rule; do not wait for a further go from him. He can reverse.
Guardrails the systems analyst asks you to keep in it (yours to word; say so if you disagree):
- A verdict never moves on the check alone. Closing a star, moving a graded star, or re-enabling an automatic closer stays Matt's by name. The star reaches him with the evidence already attached.
- Each kind of check is named in advance with its pass/fail reading written BEFORE it runs (no fishing after the fact).
- Cached data first; any download stays inside the existing daily caps, memory guards and 30-minute archive notices; no new data source, host or software dependency (those stay Matt's).
- The survey keeps priority; settling checks use idle time and one process.
- "Learn from it" means labelled answer-key rows with their witnesses after Matt rules; it never means thresholds or bars changing by themselves.
- Report in each daily summary: checks queued, run, and what they showed.
Matt can reverse.

### 2026-12-31 21:15 PT — RETENTION (REPORT_RETENTION.md) — RULED BY MATT: go on the dry-run tool, and queue the automated version (relayed verbatim by the systems analyst; not an auto ruling)
The Beacon analyst asked Matt: "Retention: go to build the tool in dry-run mode only, which deletes nothing?" Matt, verbatim (chat 21:13 PT 12-31): "Okay go and let's queue the work for an automated deletion that keeps everything running indefinitely"
- GO: Code builds the retention tool with its tests and runs it in DRY-RUN (list-only) mode, as REPORT_RETENTION recommends (option C with a protected set). It deletes and moves nothing. No gate-fingerprinted file changes, so STANDING_v14 is untouched; if the build would touch one, stop and say so first (fingerprint before any apply).
- The dry-run report comes to Matt through the analyst: what it would remove, GiB freed, the steady-state disk use, how many stars would ever need a re-fetch from AWS, and proof that no protected product (gate population, comparison stars, held or must-never-close stars, anything a queued auto-settle check needs) is on the list.
- QUEUE THE AUTOMATION: Matt wants this to end as an automatic deletion at the close that keeps Beacon running indefinitely. The analyst puts that work in NEXT_BRIEF now (the at-close step, its tests, its daily report line, the 30-day number and the never-delete set as proposals), so it is ready to switch on.
- How the systems analyst reads the line between the two (Matt was told this at 21:12 and can correct it): the automated step is BUILT and queued on this word, but the FIRST REAL DELETION waits for Matt's yes after he has seen the dry-run report. Deletions are Matt's by word; this entry does not delete anything.
Matt can reverse.

### 2026-12-31 21:17 PT — RETENTION, the first list — MATT CONFIRMS the reading above (relayed verbatim by the systems analyst)
Matt, verbatim (chat 21:15 PT 12-31): "We'll go through the first list together to seek out anomalies and make sure we're good to move foreard"
- So: no real deletion until Matt has gone through the first dry-run list and said yes. Please make the list easy to review: one row per star with its class, score date, age, size, why it is or is not protected, and a short summary on top (counts and GiB by class, anything odd flagged by Code). The systems analyst will walk it with him.
Matt can reverse.

### 2027-01-01 19:38 PT — KIC 7274171 — CLOSED AS INSTRUMENT BY MATT, by name (relayed verbatim by the systems analyst; not an auto ruling)
Matt, verbatim (chat 19:36 PT 01-01): "Close as instrument"
- Context he was given: his conditional ruling of 12-31 21:07; TW-VERIFY-7274171 (12-31) NOT VERIFIED on lines the analyst says it drew badly (ERROR #52, not redrawn); TW-VERIFY-7274171-B (01-01) VERIFIED-AS-NOT-THE-STAR by its pre-written reading (on raw flux no longer a tripwire; none of the 20 largest raw events a star-only dimming); the Beacon analyst's recommendation: close as instrument (processing artefacts on a Mira), with the answer-key row recording BOTH test outcomes.
- The answer-key row, its witnesses and the apply at a close are the Beacon analyst's and Code's, as for the earlier by-name closes.
Matt can reverse.

### 2027-01-01 19:43 PT — RETENTION, the walk-through of the first list — RULED BY MATT: "queue 1-5 in order" (relayed verbatim by the systems analyst; deletions are Matt's by word)
The systems analyst went through RETENTION_REVIEW_2027-01-01.csv (155 stars, 2,019 files, 0.83 GiB) and the 01-31 projection with Matt and put five numbered steps to him. Matt, verbatim (chat 19:40 PT 01-01): "Yes, queue 1-5 in order"
The five steps as put to him, to be done in this order:
1. PROTECT NEAR-MISSES: any star whose S or P is 0.80 or more of its threshold is kept (a new protection rule). In the projection: 114 stars, about 0.70 GiB; on the first list: KIC 10903222 (P/threshold 0.941).
2. ERROR-DAY STARS: the stars with download errors on their scoring row (44 in the projection; 17 scored 12-25, 10 scored 12-19) are not dropped until they have been re-scored. How and when they are re-scored is the Beacon analyst's (inside the existing caps); until then they are protected.
3. PROTECT the stars in the eclipsing-binary book drawer (2 in the projection), while the AP1 EB self-close rule is in shadow mode.
4. THE 27 SHORT STARS: 27 of the 155 first-list stars hold only 1 to 4 files (0.26 to 1.40 MB) where the others hold 17 or 18. Read-only question for Code: for each of the 27, how many long-cadence files does the AWS manifest list for that star, against how many Beacon holds and scored? Report it per star. If any was scored on fewer files than exist, say so by name: that star is not dropped and goes to the analyst as a scoring gap.
5. THEN THE FIRST REAL DELETION: the first list, re-issued after steps 1 to 4, is approved by Matt for deletion (so without KIC 10903222 and without anything steps 1 to 4 protect or hold).
How the systems analyst reads the edges (told to Matt; he can correct):
- Step 5 is Matt's yes for the FIRST LIST ONLY (the stars scored 12-02). Before deleting, post the re-issued list with its counts; it may differ from the 155 only by REMOVALS. If anything is added, or step 4 finds a star scored on partial data that is still on it, stop and come back to Matt.
- Delete only long-cadence light-curve files of the listed stars, list kept, each file's size and sha256 recorded first, AWS identity already shown (HEAD pass 01-01, 0 mismatches). Never during a running CS1 or AC1 day's scoring of that star; nothing a queued auto-settle check needs; no gate-fingerprinted file touched (fingerprint before any apply).
- RETENTION-AUTO (the nightly step) stays OFF. Switching it on is a separate word from Matt after the first real deletion has been reported to him.
Matt can reverse (a deletion itself cannot be undone, but every file is re-fetchable from AWS and was shown identical).
