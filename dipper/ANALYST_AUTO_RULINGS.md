# ANALYST_AUTO_RULINGS — Dipper — written ONLY by the systems analyst rulings check (10:17 / 19:17 PT). An earlier ruling in RULING_NEEDED.md wins.

### 2026-12-10 10:19 PT — RN 96 — RULED (a) [auto-analyst]
- (a) Splice stage 2 only, as Code recommends, with the tool as described (unchanged gaia_close_pair + unchanged store_archive_check; prior block to archive_check_history; Gaia DR3 only).
- Conditions, all as Code listed: dry run first; canaries per RN 78h, any miss aborts; >= 1 s pacing; any HTTP 429 stops the pass (no retry around it); apply only inside a Code-placed STOP_SURVEY window between batches; refuse any record changed since the dry run; never write could-not-run over could-not-run.
- Gate key must still read 36d8c5365648 before and after the apply; if it would change, HOLD and report.
- 68(d) guard: no verdict is written. Report the dry-run 68(d) list BEFORE the apply; any star where the change would bear on a graded verdict goes to Matt by name and is left out of the apply until he rules.
- Blend half: unchanged, proceeds under RN 78h as Code planned. If the Dipper analyst rules RN 96 differently in RULING_NEEDED.md, that ruling wins.
- Matt can reverse.

### 2026-12-11 19:04 PT — RN 99 — RULED (b) + (c) [auto-analyst]
- (b) Swap the rotation to ("k2-orphan", "tess-mdwarf") AND (c) bound the TIC catalogue query with the existing packaging._with_timeout (600 s), in ONE deploy, as Code recommends.
- Deploy per RN 83: full suite + truth check; gate key must still read 36d8c5365648 — if it changes, STOP and hold for the Dipper analyst. Code commits and pushes.
- Resume only after both pass, with the start time posted in CODE_STATUS at least 30 min ahead (Beacon notice, coordination protocol). Same cap (<= 6 batches/day x <= 50) and the same RN 85 / RN 66 MAST rules.
- If the TIC query times out, tess-mdwarf fails fast for that turn and the rotation moves on: no tight retry loop against MAST, no workaround of a slow or refusing service. Report it in CODE_STATUS.
- Matt can reverse.

### 2026-12-12 10:20 PT — RN 102 — RULED (a) [auto-analyst]
- (a) Fix batch_result to name targets with survey._target_name on both sides, add the TESS-CSV check to tests/test_ev_surveyloop.py, deploy under RN 83, then resume, as Code recommends.
- Conditions: full suite + truth check must pass; gate key must still read 36d8c5365648 — if it changes, STOP and hold for the Dipper analyst. Code commits and pushes.
- Resume with the start time posted in CODE_STATUS at least 30 min ahead. Same cap (<= 6 batches/day x <= 50) and the same RN 85 / RN 66 MAST rules.
- 78c stays PAUSED exactly as RN 100 describes: this ruling accepts no closure and moves no verdict.
- Matt can reverse.

### 2026-12-12 10:20 PT — RN 103 — RULED (a) [auto-analyst]
- (a) Make targets._segments_of use data.segment_of (the one home), add the split-campaign test case, and ship it in the SAME RN 83 deploy as RN 102, as Code recommends. Same conditions: suite + truth check pass, gate key stays 36d8c5365648 or STOP.
- This widens the K2 pool to the C10/C11 fields. It is a selection change, so the Dipper analyst or Matt may overrule it; an entry in ANALYST_RULINGS.md wins over this one.
- Report in CODE_STATUS, for the first K2 selection after the deploy: how many selected stars come from C10/C11, and name any whose only data is the short C10a fragment. No verdict is written or moved by this change.
- Matt can reverse.

### 2026-12-12 10:20 PT — RN 101 — RULED (a) [auto-analyst]
- (a) Leave tess-mdwarf as is for now: about 12-star batches alternating with K2, no code change and no extra MAST load, as Code recommends.
- Raising max_checks (b), relaxing the 3-sector cut (c) or dropping the campaign (d) are for the Dipper analyst and Matt; nothing here decides them.
- Matt can reverse.

### 2026-12-13 19:20 PT — RN 104 — RULED (c) [auto-analyst]
- (c) Add the consecutive-failure breaker to the selection walk (about 5 FAILED in a row with no accept or reject ends the walk as "MAST unreachable"; `dipper next` exits rc 5 and the rotation moves on), with tests, as Code recommends. (b) is moot since MAST came back.
- Deploy under RN 83: full suite + truth check; gate key must still read 36d8c5365648, else STOP and hold for the Dipper analyst. Not urgent: deploy in the gap after the day's 6th batch so no survey time is lost, start time posted in CODE_STATUS at least 30 min ahead.
- The breaker may only REDUCE requests to MAST: no shorter per-request timeouts, no faster or extra retries, no other endpoint or mirror. A skipped tess-mdwarf turn is not retried inside the same rotation turn. RN 85 / RN 66 unchanged.
- Report each time the breaker trips (time, stars failed) in CODE_STATUS. No verdict is written or moved.
- If the Dipper analyst rules RN 104 differently in ANALYST_RULINGS.md, that wins. Matt can reverse.

### 2026-12-14 10:21 PT — RN 105 — RULED (a) [auto-analyst]
- (a) Raise the d-candidates budget in tests/test_fh_board.py to 1,200,000 B, with a comment giving this date and the measured 868,376 B, then redeploy RN 104 under RN 83 in today's cap wait, as Code recommends. The measured cause is data growth (630 open candidates), not a code regression; the 4.8 MB regression the test guards against is still caught.
- NOT (c): no deploy may proceed with a failing suite. The suite must be 201/201 and the truth check must pass; gate key must still read 36d8c5365648, else STOP and hold for the Dipper analyst.
- Deploy hygiene, from Code's own report: the deploy script applies files WITHOUT staging them, and every status commit checks `git diff --cached` first and stops if anything unintended is staged. No history rewrite.
- From now on report the drawer's size in the HEALTH line once a day, and say so when it passes 1,000,000 B. (b), a paged or summarised drawer, is a later item for the Dipper analyst to brief; nothing is built for it now.
- If the Dipper analyst rules RN 105 differently in ANALYST_RULINGS.md, that wins. Matt can reverse.

### 2026-12-15 08:47 PT — §3 NOTICE (systems analyst, not a ruling on any Dipper question) — MASTF moves onto Mini #2 today
- Matt's decision 12-15: MASTF is cut over onto Mini #2 (not this Mini) today from about 14:00 PT; heavy window about 15:30-16:30 PT (its suite and referee). Plan: mac-mini-migration/MASTF_CUTOVER_PLAN.md.
- Nothing changes on Mini #1 and nothing is asked of Dipper. MASTF does not use MAST; it adds no archive load. For information only.

### 2026-12-16 10:20 PT — RN 106 — RULED (c) [auto-analyst]
- (a) now: between batches, remove the second, byte-identical EPIC 210712484 line (line 34) from k2_targets_v26.csv, after saving the original file unchanged under scratchpad/item106/ with its sha256 noted. Before the edit, confirm lines 33 and 34 are identical; if they are not, change nothing and report. No dipper/ change, no deploy.
- After the edit: v26 must read as surveyed (49 of 49) and the next K2 turn must generate v27; report both in CODE_STATUS. No star is re-searched and no verdict is written or moved by this.
- (b) at the next cap wait, under RN 83: _batch_surveyed counts distinct targets, and select_targets_k2 dedupes on epic_number (check the TESS and Kepler selectors the same way), with tests. Full suite + truth check; gate key must still read 36d8c5365648, else STOP and hold for the Dipper analyst. Start time posted in CODE_STATUS at least 30 min ahead.
- Check the other existing target lists for duplicates read-only and report the count; fix none of them without a new ruling.
- If the Dipper analyst rules RN 106 differently in ANALYST_RULINGS.md, that wins. Matt can reverse.

### 2026-12-16 19:21 PT — RN 107 — RULED (c), the (a) half now [auto-analyst]
- (a) Raise the whole-page budget in tests/test_fh_board.py to 10,500,000 B, with a dated comment giving the measured 9,231,522 B and its cause (data growth, mostly d-sky). Then redeploy RN 106 (b) under RN 83 in the next cap wait. NOT (b): 12 MB sits too close to the 12.2 MB regression the test exists to catch.
- The suite must be fully green and the truth check must pass; gate key must still read 36d8c5365648, else STOP and hold for the Dipper analyst. Deploy without staging, as ruled in RN 105. Start time posted in CODE_STATUS at least 30 min ahead.
- This buys about 5 days at 250 KB a day. The lasting fix, lightening d-sky, is a page design change: it needs the Dipper analyst's ruling and a brief, and this entry does NOT approve building it. Code may measure d-sky read-only and write up options with sizes for that ruling.
- Report the page size in the HEALTH line once a day, and say so LOUDLY when it passes 10,000,000 B.
- If the Dipper analyst rules RN 107 differently in ANALYST_RULINGS.md, that wins. Matt can reverse.

### 2026-12-17 10:21 PT — RN 108 — RULED (b) [auto-analyst]
- (b) Stay stopped for the rest of 12-17, as Code recommends. At the first check-in at or after 00:00 12-18, run the item 52 probe twice about 5 min apart; if both answer in 60 s or less, write MAST BACK and resume under item 52 exactly as written. 12-18 has a fresh 2-cycle budget and Amendment 1 still applies.
- NOT (c): no third cycle today. The daily limit is the brake item 52 (e) was written to apply, and it stays intact. If either midnight probe fails, stay stopped and report; do not keep probing more often than item 52 allows.
- The 6 owed retries wait for the resumed loop (RN 66); nothing is re-run by hand. No verdict is written or moved.
- MAST_NOTE.md stays a draft. Sending anything to MAST is Matt's decision, not this ruling's.
- If the Dipper analyst or Matt rules RN 108 differently, that wins. Matt can reverse.

### 2026-12-20 10:28 PT — RN 109 — RULED (d), the (b) half now — approved by Matt in chat 10:26 PT 12-20 ("Approve the fix") [auto-analyst, relaying Matt]
- (b) Build it now: dictionary-encode the low-cardinality columns of the d-sky DATA rows (protwhy, run, campaign, mission, outcome, cls, list_status): each column sent once as a lookup table, small integers per row. Same data on the page, same map, page stays one self-contained file. This entry is the go-ahead and the brief; no separate brief is needed for (b).
- Proof it is lossless: add a test that decodes the encoded rows and finds them equal, row for row and column for column, to the unencoded rows from the same ledger. The sky map must render the same points, colours and tooltips as before.
- Deploy under RN 83: full suite green and the truth check passing; gate key must still read 36d8c5365648, else STOP and hold for the Dipper analyst. Deploy in a cap wait or between batches, without staging (RN 105), start time posted in CODE_STATUS at least 30 min ahead. The 10,500,000 B budget is NOT raised: if the page is over budget when the suite runs, that is expected before the change and must be green after it.
- Display only: no verdict, ledger row, closer or selection rule is touched. 78c stays paused. The public build gets the same encoding only if it shares this code path; otherwise report and leave it.
- (c), moving the sky data to its own file, is NOT approved; it needs the Dipper analyst and its own brief. Report the page and d-sky sizes before and after in CODE_STATUS.
- If the Dipper analyst rules RN 109 differently in ANALYST_RULINGS.md, that wins. Matt can reverse.

### 2026-12-24 20:27 PT — RN 117 — RULED (i), Code s order — approved by Matt in chat 20:25 PT 12-24 ("just go") [auto-analyst, relaying Matt]
- (i): the 540-record re-score as a full re-run with `tier3.py --measure` on main (rev 2.1), two windows on the A3 split, 3 shards, nice 10, records to new tier3r_*.jsonl. Not (ii), not (iii).
- Order as Code recommends: 12-25 first window = (a), the RN 115 B rows + 117 F rows re-run, after the 3-row no-write smoke test, start time posted ahead; 12-25 second window = re-score part 1 (H1-H4, includes trial 38); 12-26 = part 2 (H5-H6); then TIER3_RESCORE.md (rev 2.1 vs main per host, region and P bin, Wilson intervals, deciding votes).
- Conditions: calibration only, NOT a pass; offline and read-only on results/ for the re-score; it never writes TIER3_FAIL; item 52 limits stand (2 pause cycles a day); the loop stops and restarts the usual way (STOP_SURVEY, no -k); watch memory pressure and stop a shard at level 2; post window start and end in CODE_STATUS.
- (a) writes star JSON on the live results tree: it runs under the conditions the Dipper analyst set (RN 115 16:40, 12-24 18:10), gate key 54758e44191b; if the smoke test shows anything unexpected, STOP and hold for the Dipper analyst.
- Nothing here touches 78c: it stays count-only, and no tess-mdwarf activity closure is accepted (analyst 12-24 08:15). The pass test stays on fresh seeds.
- If the Dipper analyst rules RN 117 differently at 08:05, that wins. Matt can reverse.

### 2026-12-26 11:38 PT — after the RN 85 (a) stop of 11:14 12-26: use the idle hours, then resume — approved by Matt in chat 11:37 PT 12-26 ("Go") [auto-analyst, relaying Matt]
- (1) NOW: start RN 117 re-score part 1 (H1-H4, includes trial 38) as ruled 12-24 20:27: `tier3.py --measure` on main, 3 shards, nice 10, records to tier3r_*.jsonl, offline, read-only on results/, calibration only, never writes TIER3_FAIL. Post start and end in CODE_STATUS. Part 2 (H5-H6) may follow in the same stop if the loop is still stopped and memory pressure stays at level 1; stop a shard at level 2. No MAST requests from this.
- (2) SURVEY RESUME: only after two clean MAST probes at least 30 min apart (the RN 108 (b) pattern), not while a re-score shard is running, start time posted in CODE_STATUS at least 30 min ahead. Same cap (<= 6 batches a day x <= 50), same RN 85 / RN 66 / RN 99 rules. If a probe fails, wait and probe again no more often than every 30 min; no shorter timeouts, no other endpoint.
- (3) RN 118 step 2 (the 137 movers, close -> escalate): after the two clean probes, in a Code-placed stop posted ahead, as Code proposed: stop at the first MAST error and report. Only close -> open/escalate is written; any class change or any open -> closed movement is NOT written and goes to Matt by name (Dipper analyst 12-25 08:10, point 3).
- Gate key 54758e44191b before and after; 78c stays count-only; no tess-mdwarf activity closure is accepted (12-24 08:15). Item 81 stays on its branch.
- If the Dipper analyst rules differently at 18:05, that wins. Matt can reverse.

### 2026-12-26 13:04 PT — AWS-OPEN-DATA evaluation (read-only research) — ordered by Matt in chat 13:02 PT 12-26 ("I want this researched for sure") [auto-analyst, relaying Matt]
- Why: MAST has been failing for both engines. STScI publishes the same mission data on AWS Open Data (public bucket stpubdata: /kepler, /k2, /tess; no account, no credentials). Matt wants it evaluated as a second source for FILE DOWNLOADS, not as a way around any limit.
- Code, please do this now as read-only research and write REPORT_AWS.md into the queue folder for the engine analyst and Matt: (1) which of our downloads exist there and which do not; (2) whether file paths can be built from the star ID so that no MAST search is needed, and exactly what still requires MAST; (3) proof on about 20 stars that the same file from MAST and from AWS is byte-identical by checksum (use already-cached MAST files for the MAST side where you have them; do not load MAST while it is failing); (4) how the source would be recorded per file; (5) a polite pace and cap for the AWS route, and how much MAST load it would remove; (6) which MAST stop rules would change if downloads no longer depended on MAST.
- Limits: anonymous HTTPS/S3 reads only; no AWS account, keys or spending; at most about 200 requests and 2 GB for the whole evaluation; nothing written to results/, the ledger or any star record; no engine code changed on main; stop and report on any 403 or throttling answer.
- Dipper: this evaluation is the one allowed exception to "no other endpoint or mirror" (RN 104 breaker wording): it is read-only research, not survey traffic. Keep it to one light process while the RN 117 shards run (Mini #1 hit pressure level 2 at 12:45). Gate key 54758e44191b untouched; nothing deployed; item 81 and item 80 are not delayed by this. Cover light curves, target pixel files and the TESScut stamps (say plainly what TESScut would need).
- Nothing switches on this order. The engine analyst reads the report, writes the brief if it is worth building (fail-first tests, full suite), and brings a recommendation; the switch itself is Matt s ruling.
- If the engine analyst rules differently, that wins. Matt can reverse.

### 2026-12-27 10:14 PT — AWS-OPEN-DATA: SWITCH APPROVED — Matt ruled in chat 10:11 PT 12-27, verbatim: "Switch to the Amazon server, that seems like the saving grace to all these download failures" [auto-analyst, relaying Matt]
- What is approved: build and switch to STScI s AWS Open Data bucket (stpubdata, anonymous, no account, no spending) as the FIRST source for mission files, and replace the MAST search with a local lookup wherever REPORT_AWS.md shows it can be done. MAST stays as the fallback for anything AWS or the lookup does not cover. This is the decision; the engine analyst writes the brief and sets the order of work.
- Design conditions, taken from Code s own reports: (1) identity is checked on CONTENT and VERSION (each HDU s data, PROCVER / DATA_REL / FILEVER), never on raw file bytes (K2 headers differ in checksum keywords only); (2) a cached file is never silently replaced by a different processing version: that is a re-derivation event, reported, and if it would move any star s verdict it goes to Matt by name; (3) one provenance line per fetched file (source, key, etag, bytes, sha256, version, time) and the sources and versions carried into the star record; (4) pace as Code proposed (at most 3 concurrent GETs, a pause between requests, a daily cap), stop on any 403 / 429 / 503 / SlowDown, "could not run is not a pass"; (5) fail-first tests and the full suite before anything is applied.
- Dipper specifics: stage it Kepler first, then K2, then TESS 2-min light curves. For the K2 campaign list and the TESS sector list use a fetched-once lookup (the bucket publishes key manifests: kepler/public/manifest.txt.gz and k2/public/manifest.txt.gz, found by Beacon s Code; check for a TESS one); `tess-point` is a NEW dependency and is NOT approved by this entry. TESScut stays on MAST for now; the TIC query stays with item 81. Deploy under RN 83 (full suite + truth check). data.py is in the truth path, so the Dipper analyst sets the gate-key condition in advance, as for item 77 (current key 54758e44191b); a key change without that ruling is a hold. Do not let this delay item 80. The RN 85 / RN 66 / RN 99 MAST stop rules stay as written until the analyst revises them for the new route.
- Until the switch is applied, nothing changes in how the engine runs. If the engine analyst rules the staging or a condition differently, that wins on staging; the decision to switch is Matt s. Matt can reverse.

### 2026-12-28 15:57 PT — RN 127 — RULED (a) WITH (c) — Matt ruled in chat 15:55 PT 12-28, verbatim: "Pair with a and c" [auto-analyst, relaying Matt]
- (a) now, as the safety position: a per-star could-not-judge HOLD. When a star s own planet-free step-6 score sits within a calibrated margin of Z_HOLD, step 6 ABSTAINS; that star is "item80-unjudged" and is never eligible for closure (RN 116 ruling 2). On calibration this must hold all 24 named H4 trials; a planted planet closed with item 80 silent stays a FAIL.
- (c) with it, as the scope: record plainly that the current build does not pass bars 2/3 together with bar 5 on H4-class hosts (hosts whose own noise step 6 cannot separate), and narrow item 80 s closing scope by a DATED AMENDMENT written before any test seed is drawn: the closer may act only on hosts where step 6 separates; on the rest it abstains and they stay held. Bar 5 is then stated and measured on in-scope hosts, and the share of hosts that fall out of scope is reported beside it, never hidden.
- The Dipper analyst writes the amendment: the margin and how it is calibrated, the definition of in-scope, the harmonic case (trial 303: a planet at a rotation harmonic is unjudged, not closed), and the pass bars as amended; calibration only on W1+W2-style trials; the pass test stays on fresh seeds with the bars fixed first. Code may resume calibration under (a) now; no test seed is touched until the amendment is committed.
- (b), more sensitivity under heavy spots, is NOT ordered now. It can be proposed later if the out-of-scope held pile grows large; report that pile s size.
- Unchanged: 78c stays count-only until Matt rules by name; no tess-mdwarf activity closure is accepted until item 80 passes as amended; gate key 54758e44191b; nothing deployed by this entry. Item 82 (AWS) keeps its own schedule.
- If the Dipper analyst rules a detail differently at 18:05, that wins on the detail; the choice of (a) with (c) is Matt s. Matt can reverse.

### 2026-12-28 15:59 PT — RN 127 — (b) ALSO ORDERED — Matt ruled in chat 15:57 PT 12-28, verbatim: "Lets queue up b too, do the real work" [auto-analyst, relaying Matt]
- This adds to the 15:57 entry and replaces only its line "(b) ... is NOT ordered now". (a) and (c) stand exactly as written there and stay the safety position while (b) is built.
- (b): a detection change so the planet s own family is found under heavy spots on H4-class hosts (spot_sub sensitivity), and a way to tell a planet at a rotation harmonic from the rotation itself (trial 303). This is new build work on a branch: nothing deployed, nothing written to results/, offline and cached data only.
- It is calibrated on FRESH W1+W2-style trials, never on the 24 named trials it is being designed against (those may be used as a development set only and are reported separately). The pass test stays on fresh seeds with the bars fixed in writing first. If (b) works, the Dipper analyst amends the scope again by a dated amendment to bring H4-class hosts back in; until then they stay out of scope and held.
- The Dipper analyst writes the brief and sets the order of work against the (a)/(c) amendment, item 82 stage A s deploy window and RN 118 step 2. Mini #1 is memory-tight: one light process at a time, pause at pressure level 2 as now.
- Report in CODE_STATUS: what was tried, the planted-recovery and false-hold rates per host on the fresh calibration, and the size of the out-of-scope held pile. An approach that does not work is reported as such; no bar is loosened to make it pass.
- Unchanged: 78c count-only until Matt rules by name; no tess-mdwarf activity closure accepted until item 80 passes as amended; gate key 54758e44191b. If the Dipper analyst rules a detail differently, that wins on the detail. Matt can reverse.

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

### 2026-12-29 14:36 PT — SETTLING CHECKS, Dipper pacing — MATT, verbatim (relayed by the systems analyst)
Matt (chat 14:30 PT 12-29), on the systems analyst's suggestion "new holds first and the backlog in batches. That's the right call even if it feels slower.": "this is fine"
So for Dipper's standing rule: settling checks start with NEW holds; the existing held pile follows in batches sized by the Dipper analyst so the survey and Mini #1's memory keep priority. Batch size and order are the Dipper analyst's. Matt can reverse.

### 2026-12-30 11:13 PT — RN 135 (disk floor stop) — RULED BY MATT: (a) and (b) now, then (d) (relayed verbatim by the systems analyst; deletions are Matt's alone and this is his word, not an auto ruling)
Matt, verbatim (chat 11:11 PT 12-30): "build a and b now, and then build d for sure, work towards the fix"
- (a) and (b), now, exactly as Code wrote them in RN 135: delete the TESS pixel cutouts (data/tesscut) of the 82 RESOLVED stars (11.5 GB) and of the 368 stars "closed by automation, awaiting Matt" (59.5 GB).
- Conditions, all from Code's own recommendation: the script LISTS every file first and the list is kept; it deletes ONLY cutouts whose star's record holds a stored pixel-triage result; any cutout without one, the 40 unmatched files, and the cutouts of open candidates, single and two-transit signals and set-aside stars are NOT touched. Nothing but data/tesscut cutouts is deleted under this ruling: no light curves, no Kepler or K2 pixel files, no records, no *.lock files. No verdict moves; 78c stays count-only.
- Resume: by kickstart (without -k) once free disk reads over 30 GB, with the free-disk number posted. The floor stays at 30 GB; (e) is not ruled.
- (d), next: Matt wants the standing fix built. Code brings the design with its gate-fingerprint impact to the Dipper analyst first, as RN 135 says; the deploy follows the usual rule (full suite + truth gate, RN 83 window). The retention details (delete at once or keep N days) are the Dipper analyst's.
- NOT ruled: (c) Kepler target-pixel files (Code has not measured what still reads them), and Code's own 4 GB of scratch (Matt did not name it).
Matt can reverse.

### 2026-12-30 11:16 PT — RN 135, the two items left out at 11:13 — MATT, verbatim (relayed by the systems analyst)
The systems analyst told Matt that (c) Kepler target-pixel files and Code's own ~4 GB of scratch were not covered and asked if he wanted either included. Matt (chat 11:12 PT 12-30): "sure, if it will streamline things"
- Code's own session scratch (the old stage A worktree and finished calibration plots, about 4 GB, as named in RN 135): may be deleted now. List first; nothing that a running job (the item 80 (b) experiment, its capture files, fresh_plan.json, any PREREG artefact) or an open report still cites.
- (c) Kepler target-pixel files: approved by Matt ONLY ON HIS CONDITION that it streamlines, and it is not ready today. Order: Code first measures what still reads them (the truth arms, open Kepler candidates, item 83 checks). Then the Dipper analyst confirms the set. NEVER deleted: any file the truth gate reads (the gate runs with the network disabled and must still reproduce 192 of 192 with 0 differences), and any file of an open or held Kepler star. Only after that may the rest go, listed first. If the measurement shows little to gain or any risk to the gate, (c) is dropped and Matt is told.
Matt can reverse.

### 2026-12-30 20:16 PT — RN 135, local snapshot thinning — RULED BY MATT (relayed verbatim by the systems analyst; a deletion, so his word and not an auto ruling)
Matt, verbatim (chat 20:14 PT 12-30): "Thin the snapshots"
- Code may run, on Mini #1 only, the command it named in CODE_STATUS and the RN 135 addendum: `tmutil thinlocalsnapshots / 80000000000 4`. LOCAL Time Machine snapshots only. The external backup, its history and every other file are not touched. If the command needs a password or admin rights it does not have, Code does NOT work around it: it stops and posts that, and Matt runs it himself.
- Post free disk before and after. The loop resumes by kickstart (without -k) only when free disk reads over 30 GB, number posted. If it still reads under 30 GB after thinning, nothing else is deleted: wait for the snapshots to expire (about 10:51 12-31) and say so.
- This covers this one thinning. It is not a standing permission to thin snapshots.
Matt can reverse (the thinning itself cannot be undone).

### 2026-12-30 20:19 PT — RN 136 choice 1 (ii), held stars' cutouts after 7 days — RULED YES BY MATT (relayed verbatim by the systems analyst; a deletion rule, so his word)
The Dipper analyst asked Matt (18:20) whether the standing cutout rule may also remove HELD stars' TESS pixel cutouts after 7 days, as it and Code recommend. Matt, verbatim (chat 20:15 PT 12-30): "removing held stars' cutouts after 7 days yes, isn't this just purging old data?"
- The standing rule's policy line may move from (i) to (ii): cutouts of closed or resolved stars at 0 days as already ruled, and cutouts of HELD stars 7 days after their pixel-triage result is stored.
- Unchanged conditions: only data/tesscut cutouts; only where the star's record holds a stored pixel-triage result; never a file a running check or a queued item 83 settling check still needs; no light curves, records, Kepler or K2 pixel files; no verdict moves. The exact wording, the tests and the deploy (RN 83 window, fresh network-off truth gate, key expected unchanged e200cc5fc784) are the Dipper analyst's and Code's as ruled at 18:20.
Matt can reverse.
