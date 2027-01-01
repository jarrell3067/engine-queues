# CODE_ITEMS — Code's record of brief items by ID (Code-owned; replaces marking DONE inside NEXT_BRIEF.md, Matt 2026-12-11 ~21:55)
Newest first. One line per change: <date time PST> <item ID> <state> — <where the record is>.

2027-01-01 08:29 — TW-VERIFY-7274171-B DONE (analyst 08:01; closes nothing, HELD): by the pre-set reading VERIFIED-AS-NOT-THE-STAR (raw-flux top 20 events −0.237% to +0.184%, none below −1%, 0 star-only, 0 unmeasured). Raw-flux scores S 28.68 (no cross) and P 77.09 (STILL crosses 60.80; fold 86.63 d): not a tripwire on raw flux, a periodic-only crossing left unexplained. Addendum in scratchpad/queue/REPORT_TW_SCRUTINY.md; scratchpad/briefTWSCRUTINY/verify_7274171_b.json.
2027-01-01 08:27 — RETENTION-AUTO BUILT, SWITCHED OFF (analyst 08:01): beacon/retention_auto.py + tests/test_retention_auto.py (21 tests; 30 passed with the dry-run and independence tests; full suite at the day-26 close); delete path still the stub; no ENABLE file; restore test prepared, not run (20 stars); first review list scratchpad/queue/RETENTION_REVIEW_2027-01-01.md (155 stars, 8 flagged); report scratchpad/queue/REPORT_RETENTION_AUTO.md. OPEN for the analyst: a HEAD-only pass over the first list (2,019 requests) to measure local = AWS bytes before Matt's walk — not run, Code recommends it. Nothing deleted.
2026-12-31 23:29 — RETENTION-DRYRUN REPORTED: hashed dry run 23:24 (0 eligible as of 12-31; 5,611 stars / 30.90 GiB become eligible 2027-01-01 to 01-30; nothing deleted) — scratchpad/queue/REPORT_RETENTION_DRYRUN.md 0dc44d9eb6f2, RETENTION_DRYRUN_LIST_2026-12-31.csv, RETENTION_PROJECTION_LIST_2027-01-31.csv; tool uncommitted until the full suite at the day-26 close. AP1-EB-FORWARD, AC1 12-31 (lines 495-526): 1 would close, right (KIC 5041843); 1 blocked by condition 1 (forward/eb_forward_2026-12-31_ac1.json).
2026-12-31 21:48 — RETENTION-DRYRUN (Matt 21:08 12-31) BUILT, NOT YET COMMITTED — beacon/retention.py 31a9ac3f72e1 (delete() is a stub that raises), tests/test_retention.py (fail-first: collection error, then 9 passed with test_no_dipper); fingerprint 6dda20837f95 before and after; list-only pass: 0 stars eligible as of 12-31 (first 155 on 2027-01-01); full hashed dry run after AC1's 23:20 stop; full suite and commit at the day-26 close (OBSERVED 21:48 12-31).
2026-12-31 21:21 — TW-VERIFY-7274171 (Matt 21:07 12-31, conditional) DONE: NOT VERIFIED (C1, C2, C4 fail); look-further C5 CONTRADICTED, N10 CONFIRMED; KIC 7274171 stays HELD, TW-CLOSE-24 not applied; 1 download (Q2 pixel file) — REPORT_TW_SCRUTINY addendum 12-31 21:21; OBSERVED 21:14-21:21 12-31; ANSWERS_PENDING 63d6c566ff05 (3 rows added) + mirror; auto_settle_shadow.json 2ec9eb734718.
2026-12-31 18:16 — AC1-SINGLE-WORKER-GUARD (analyst 18:01 12-31) APPLIED, NOT YET COMMITTED — run_ac1.py c650e75efc8a (growth clause only for a two-worker run), tests/test_ac1_worker2.py d7444305d2d0 (fail-first 1 failed, then 12 passed on the two files that touch the runner); fingerprint 6dda20837f95 before and after; full suite and commit at the day-26 close; AC1 started 18:14:51 (OBSERVED 18:16 12-31).
2026-12-31 17:22 — AP1-EB-FORWARD, CS1 12-31 final: 3 base closes, 2 blocked by condition 1, 1 would close (KIC 8682132, unlabelled), 0 right, 0 wrong (scratchpad/briefAP1/forward/eb_forward_2026-12-31_cs1.json). AC1 12-31 rows: after tonight's run.
2026-12-31 08:18 — AP1-EB-FORWARD OPEN, daily (analyst 08:01 12-31): rule v1 + veto + condition 1, frozen at prereg 795bfed854f9. First run: scratchpad/briefAP1/forward/ (AC1 night of 12-30: 5 would close, 4 right, 1 wrong; CS1 12-31 so far: 2 blocked by condition 1, 0 would close). Report in REPORT_AP1 (queue copy). Next: CS1 day final at the close, AC1 when tonight's run ends.
2026-12-30 18:20 — AP1-EB-TIGHTEN-2 DONE (shadow mode): prereg 795bfed854f9, re-score in scratchpad/briefAP1/eb_close_v2.json, report in REPORT_AP1 (queue copy). Both bars pass; condition 1 carries it; condition 2 costs one Kirk EB (KIC 4054905). OPEN: the forward test on later ledger lines.
2026-12-30 18:12 — Rulings of 18:01: AP1-EB-TIGHTEN-2 OPEN (shadow mode; pre-register, then re-score AC1 and the CS1 crossings; report in REPORT_AP1). BRIEF_CS1 40 GiB amendment note: noted. RETENTION: no build, waiting for Matt.
2026-12-30 17:44 — DONE at the close: TW-CLOSE-21..23 applied (17:24); lock-test helper fix (08:01 ruling 3); DISK FLOOR 50 GiB in run_cs1.py and run_ac1.py (11:14 (b)); fingerprint unmoved. OPEN for the analyst: BRIEF_CS1.md still names 40 GiB; loaders, draw and auto-settle scripts have no floor of their own (check-in enforces).
2026-12-30 11:51 — Rulings of 11:14-11:16: DISK-FLOOR (a) answered (40 GiB in run_cs1.py and run_ac1.py; none in the loaders), (b) OPEN: raise both to 50 GiB at tonight's close, check-in enforces until then. RETENTION-DESIGN DONE (design only): scratchpad/briefRETENTION/REPORT_RETENTION.md, copy in the queue folder. TW-CLOSE-21..23 OPEN: dry run today, apply at tonight's close.
2026-12-30 08:19 — DONE today on the analyst's 08:01 rulings: (2) Gaia cone for KIC 3938173 (names the neighbour: Gaia DR3 2100064189696086656, G 9.61, 7.3 arcsec; REPORT_TW_SCRUTINY addendum); (4) AC1 paused.json moved to paused_2026-12-29.json; (5) AP1-MIRA measured (scratchpad/briefAP1/REPORT_AP1.md, copy in the queue folder). OPEN: (3) lock-test helper fix (tests/test_machine_lock_ml2.py free_raw: unlink before kill) at tonight's close, with the fingerprint check and the full suite.
- 2026-12-30 00:55 — FLAKY TEST (pre-existing, found tonight): tests/test_machine_lock_ml2.py::test_first_come_first_served_among_batch_waiters failed once in a full suite (00:36) and passed alone and in the re-run. Cause: helper free_raw kills the stand-in holder before removing the lock file; a waiter polling in the gap exits with StaleLock (correct by the lock's rule). Proposed fix: unlink the lock before the kill (test helper only; no change to beacon/machine_lock.py). Needs the analyst's OK and a suite; not done.
- 2026-12-30 00:55 — AC1 2026-12-29 batch (17 scored, ac1 ledger lines 450-466) not committed at the 12-29 close: commit with its AP1 forward scores at the next close.
2026-12-28 08:15 — Analyst rulings 08:01 acted on. §AWS-SC-ORDER (b): staged loader routes Kepler long cadence only (stage/data.py 9397f66ff8ff; new test test_short_cadence_stays_on_mast failed first, staged 35 passed). §SIMBAD-503: no change needed (fill already ends on a 503; draw waits). §AP1-VETO-SCOPE (a): literal stays; OPEN ITEM — before any AP1 class gets standing, measure on CS1 literal vs narrow blocks and bring it to Matt. AWS-SWITCH apply set for tonight's close after IDCACHE-B (OBSERVED 08:15 12-28).
2026-12-27 11:42 — AP1-VETO built (beacon/ap1.py, tests/test_ap1_veto.py; 14/14 vetoed); AP1-EB-TIGHTEN (1) measured, (2) prereg b59272c1b34f, (3) re-scored, bar PASS — scratchpad/briefAP1/REPORT_AP1.md.
2026-12-27 11:32 — AWS-SWITCH (Kepler) built, not applied (beacon/aws.py, tests/test_aws.py; staged data.py + sidecars.py + tests in scratchpad/briefAWS/stage/). CS1 day-23 draw REFUSED 11:31; AC1 one worker 11:32 (pid 47649).
2026-12-27 11:22 — IDCACHE-B built, not applied (simbad_cache.py, test_idcache.py, staged draw, seed/advance/fill); prereg d5280694; master order 8db30ae81170; held on §IDCACHE-B-CHECK-3C.
2026-12-26 13:27 — MIRROR-9, IDCACHE-STEP0 (REPORT_IDCACHE_STEP0.md) and AWS-OPEN-DATA (REPORT_AWS.md) done; nothing applied.
2026-12-26 11:33 — CS1 day 22 draw REFUSED 11:33 (SIMBAD); AC1 started ONE worker 11:33:34 (pid 5260), per AC1-WORKER2-RESTART.
2026-12-26 00:26 — TW-CLOSE-5..18 APPLIED at the day-21 close: 14 findings records, ANSWERS.csv +4 rows; book: exactly the 14 move held → explained.
2026-12-25 08:48 AC1-WORKER2-START — STOPPED by its own guard 08:47:48 (MEMORY STOP: swap +362 MB within 2 h); 1 star scored; results/surveys/ac1/paused.json on record; restart needs a ruling.
2026-12-25 08:18 AC1-WORKER2-START — STARTED 08:17:26 (pid 56834, alongside CS1 day 21 pid 43527; all four guards clear); per-check-in report in CODE_STATUS.
2026-12-25 00:02 SIMBAD-IDIA-FALLBACK (1)-(3) — APPLIED 2026-12-24 23:47, suite green before (412 passed, 1 skipped) and after (419 passed, 1 skipped, 00:01:46): beacon/identity_live.py, scratchpad/briefCS1/draw_cs1.py, tests/test_simbad_mirrors.py (new, 7 fail-first), tests/test_simbad_wait.py (pinned to one mirror); staging in scratchpad/briefSIMBADFB/. (4) keep-tabs day 1 in CODE_STATUS 14:48 12-24.
2026-12-24 15:37 TW-SCRUTINY-5 KIC 12012052 — DONE: addendum in scratchpad/queue/REPORT_TW_SCRUTINY.md (1 Q3 TPF + 1 Gaia async job); still HELD.
2026-12-24 15:00 TW-CLOSE-18 — DRY RUN done with TW-CLOSE-15..17 (scratchpad/briefTWCLOSE3/dryrun/DRY_RUN.json 9de2fa9aa645: exactly the 4 move); apply at the next CS1 close with TW-CLOSE-5..14.
2026-12-24 08:51 SIMBAD-IDIA-COST (1)-(3) + SIMBAD-IDIA-DIFFERS (a) IDIA side — DONE: scratchpad/briefSIMBADIDIA/REPORT_SIMBADIDIA.md (mirrored as scratchpad/queue/REPORT_SIMBADIDIA.md b8d173046658); 234 IDIA requests, all 200; harvard side not tried (harvard down). Nothing applied.
2026-12-24 08:51 SIMBAD-FREE-DRAW mirror — DONE: scratchpad/queue/BRIEF_SIMBADFREE.md (14b7ccdab504), PREREGISTRATION_SIMBADFREE.md (2663ad6517c2).
2026-12-24 08:51 TW-SCRUTINY-4 KIC 9481260 — DONE: addendum in scratchpad/queue/REPORT_TW_SCRUTINY.md (1 TPF + 1 Gaia async job); still HELD.
2026-12-24 08:21 TW-CLOSE-15..17 — DRY RUN done (scratchpad/briefTWCLOSE3/dryrun/DRY_RUN.json: exactly the 3 move); apply at the next CS1 close with TW-CLOSE-5..14.
2026-12-20 00:01 CS1-DAY18 — CLOSED: 300 listed, 281 reached, 19 not reached (wall stop 23:59; no retry pass), 264 scored, 17 could-not-run (MAST, not retried), 4 crossings, 0 tripwires; two MAST auto-pauses (05:44, 19:34), both self-resumed (06:50, 22:21); KIC 9907621 (periodic, identity DOES-NOT-FIT) and KIC 11454308 (aperiodic S 126.95, fits instrumental only, identity DOES-NOT-FIT) crossed, not tripwires, listed for the analyst.
2026-12-18 22:25 CS1-DAY17 — CLOSED: 300 listed, 300 scored (10 via the retry pass), 0 could-not-run, 6 crossings, 0 tripwires; two MAST auto-pauses (13:56, 20:06), both self-resumed (15:20, 21:20); KIC 11907522 crossed aperiodic with no door fit (not a tripwire), listed for the analyst.
2026-12-17 20:50 CS1-DAY16 — CLOSED: 300 listed, 300 scored (7 via the retry pass), 0 could-not-run, 7 crossings, 1 tripwire (KIC 10454901, held); two MAST auto-pauses (06:16, 08:40), both self-resumed; one spacing slip self-reported (OBSERVED 10:20).
2026-12-17 13:35 AC1-PACE-MEASURE — DONE: reported in CODE_STATUS 13:35 (compute 78–96% per arm; 2nd worker sharing one MAST slot would help if memory holds); WAITING for Matt's pick.
2026-12-17 13:35 GAIA-2MASS-RUN — DONE: scratchpad/briefGAIA2MASS/REPORT_GAIA2MASS_RUN232.md (230/232 matched; 5 vari classes; KIC 11968505 G 11.43 neighbour at 20.9").
2026-12-17 13:25 TW-10454901-WORKUP — DONE: section in scratchpad/queue/REPORT_TW_NEW.md (extra checks; instrument, PDCSAP-only); HELD for Matt.
2026-12-17 01:50 TRIPWIRE KIC 10454901 (CS1 day 16, #1) — S 36.4 / P 64.2 both just over; dip in PDCSAP only, right after an 11-d Q16 gap; HELD for Matt; workup addendum in REPORT_TW_NEW.md.
2026-12-16 08:24 TW-NEW-WORKUP — DONE: scratchpad/queue/REPORT_TW_NEW.md (d5efaa4d96b3). KIC 10979733 instrument (Q2 only; not certain), KIC 5788332 instrument (Q5 start). Both HELD for Matt. Mirror path awaits the analyst.
2026-12-16 08:20 TW-NEW-WORKUP — running: tw12.py on KIC 10979733 + KIC 5788332 (nice, cached, no MAST); extras + REPORT_TW_NEW.md next.
2026-12-16 07:20 TRIPWIRE KIC 5788332 (CS1 day 15, #2) — both scores cross (S 220.9, P 139.3); instrumental door fits I1–I3 without standing; no catalogue rows; HELD for Matt (OBSERVED).
2026-12-16 05:20 TRIPWIRE KIC 10979733 (CS1 day 15) — both scores cross (S 193.5, P 176.2), no door fits, 3 doors could-not-run, no catalogue rows; HELD for Matt (OBSERVED).
2026-12-16 00:32 CS1-DAY15 — drawn (300, list 877f889eace4) and RUNNING since 00:32:00 (pid 78252).
2026-12-15 23:20 AC1 — batch 2 ENDED at 23:20: 52/80 scored, 0 could-not-run, 12 crossings, 2 AC1 tripwires (labelled EBs). AC1 to date 90 scored, 3 AC1 tripwires; grading data listed in OBSERVED.
2026-12-15 08:50 MASTF-CUTOVER notice (systems analyst 08:47): no AC1 scoring or full suite STARTED 15:30–16:45 PT today; memory pressure checked each check-in in that window, reported if yellow/red.
2026-12-15 00:37 CS1-DAY14 — drawn (300, list f63327721fdc) and RUNNING since 00:36:51 (pid 35399).
2026-12-14 23:22 AC1 — batch 1 ENDED at the 23:20 clock: 38/60 scored, 0 could-not-run, 7 crossings, 1 tripwire (EPIC 204137184, roster YSO dipper; listed, never closed); OBSERVED.
2026-12-14 19:52 AC1 — SCORING STARTED (step 3): batch 1, 60 stars round-robin over the 5 arms, runner run_ac1.py a421a7bf2a50 (pid 27623), stop clock 23:20; output results/surveys/ac1/; OBSERVED.
2026-12-14 18:18 COMMITS — e07b6e33 (AC1-BOARD serve + test), 83c8c746 (TW12-WORKUP + REPORT_TW12), aa5c0e6b (CS1 day 13 + queue files as received); pushed 5f087ee0..aa5c0e6b.
2026-12-14 18:17 AC1-BOARD — APPLIED: serve.py 450c743e7f8e + tests/test_serve_grading.py; suite 401 passed (rerun after an order failure; OBSERVED); board restarted.
2026-12-14 17:49 CS1-DAY13 — CLOSED: 300/300 scored (2 MAST could-not-runs re-scored on retry), 9 crossings, 1 tripwire (KIC 12012052).
2026-12-14 17:15 LOOP — RENEWED: 89ab5776 → d8be5aec (same cron, same prompt).
2026-12-14 08:25 AC1-BOARD — PREPARED (scratchpad/briefAC1BOARD/, diff c931d78369c9; must-fail 2/3, patched 3/3); applied at the day-13 close after the suite.
2026-12-14 08:24 TW12-WORKUP — DONE: 13 stars (12 + KIC 12012052), cached data, no MAST, nice; report scratchpad/queue/REPORT_TW12.md 3c15dd8b6ef5; per-star scratchpad/briefWK/tw12/wk_<kic>.json; scripts tw12.py 34b4b114c785, tw12_extra.py 326eb66109b7. Nothing closed or moved; all HELD for Matt.
2026-12-14 08:15 AC1-BOARD — RULED (a) by the analyst 08:01; serve.py change + test to be prepared beside the run, applied at the day-13 close after the full suite.
2026-12-14 08:15 TW12-WORKUP — STARTED (analyst reminder 08:01; Matt's order 21:35 12-12).
2026-12-13 00:17 CS1-DAY12 — drawn (300, list f06e7595438f) and RUNNING since 00:17:27 (pid 63551).
2026-12-12 23:44 COMMITS — be128e1d (rules), 0c12e664 (run_cs1 fix), a90cb39f (CS1 days 7-11 + queue files as received), 33059ab3 (ID3 tags); pushed a8a7f571..33059ab3.
2026-12-12 23:44 CS1-DAY11 — CLOSED: 300/300 scored, 6 crossings, 0 tripwires.
2026-12-12 21:57 TW-CLOSE-1..4 — DRY RUN done (scratchpad/briefTWCLOSE/dryrun/); apply waits for a book label change (by-name closures read 'standing' today) at the day-12 close after the suite.
2026-12-12 21:55 GAIA-2MASS-TEST — DONE: QUICK (2 jobs × 62 s); 24/25 matched; 0 vari classes; report scratchpad/briefGAIA2MASS/REPORT_GAIA2MASS.md; waiting for Matt's go (§GAIA-2MASS-GO).
2026-12-12 21:16 AC1 — scoring HELD: RULING_NEEDED §AC1-BOOK (AC1 via survey.run would enter the book; 21:05 condition forbids it).
2026-12-12 16:16 CS1-DAY11 — pause 3: probe 3/3 ok 16:16:06; resumed 16:16:28 (pid 47722).
2026-12-12 15:46 CS1-DAY11 — pause 3: probe 2/3 ok 15:45:57; third ≥ 16:15:57.
2026-12-12 15:16 CS1-DAY11 — pause 3: probe ok 15:15:50; streak 1/3; next ≥ 15:45:50.
2026-12-12 14:50 CS1-DAY11 — pause 3: probe FAILED 14:45:42 (ReadTimeout); streak 0/3; next ≥ 15:15:42.
2026-12-12 14:16 CS1-DAY11 — pause 3: probe ok 14:15:34; streak 1/3; next ≥ 14:45:34.
2026-12-12 13:51 CS1-DAY11 — MAST auto-pause #3 13:38:12 → HEADS-UP to Matt (≥ 3 pauses); probe 1 FAILED 13:45:27 (ReadTimeout); streak 0/3.
2026-12-12 10:48 AC1 — step 2 DONE under auto-ruling (a) 10:20: PREREGISTRATION_AC1.md 3c3bd5fd01d5 logged (OBSERVED 3693); offline draw ac1.csv a69d05d26f26 (1,288 rows). Scoring WAITS for the Beacon analyst's MAST notice.
2026-12-12 09:16 CS1-DAY11 — pause 2: probe 3/3 ok 09:15:34; resumed 09:15:46 (pid 38918).
2026-12-12 08:45 CS1-DAY11 — pause 2: probe 2/3 ok 08:45:29; third ≥ 09:15:29.
2026-12-12 08:15 CS1-DAY11 — MAST auto-pause #2 07:56:43; probe 1/3 ok 08:15:22.
2026-12-12 02:16 CS1-DAY11 — probe 3/3 ok 02:15:34; resumed 02:15:53 (pid 30226).
2026-12-12 01:45 CS1-DAY11 — probe 2/3 ok 01:45:30; third ≥ 02:15:30.
2026-12-12 01:15 CS1-DAY11 — MAST auto-pause 00:59:33 (pause 1 of day 11); probe 1/3 ok 01:15:22.
2026-12-12 00:46 GAIA-ID3-RESUBMIT (b) split — STOPPED at part 1: ABORTED at 7,244 s, nothing fetched, logged out; question to Matt RULING_NEEDED §GAIA-ID3-SPLIT-ABORTED.
2026-12-12 00:28 CS1-DAY11 — list frozen (cs1.csv 6cbf48685e67, OBSERVED line 3640); run started 00:27:59 (pid 28071).
2026-12-12 00:26 CS1-DAY10 — CLOSED (286 of 300 reached, 280 scored, 6 could-not-run, 10 crossings, 1 tripwire held; OBSERVED close entry). CS1-DAY11 — draw running since 00:15:45.
2026-12-11 23:47 CS1-DAY10 — probe 3/3 ok 23:46:43; resumed 23:47:01 (pid 27054) until the 23:59 wall.
2026-12-11 23:16 CS1-DAY10 — probe 2/3 ok 23:16:35 (counted); third ≥ 23:46:35.
2026-12-11 22:46 CS1-DAY10 — probe at 22:45:20 ok but 28 min 53 s after probe 1: NOT COUNTED (slip; OBSERVED); streak 1/3; next counted ≥ 23:16:27.
2026-12-11 22:16 GAIA-ID3-RESUBMIT (b) split — RUNNING since 22:15 (pid 25140; part 1 job 73176d14-f5f3-11f1-8544-bc97e148b76b-O); OBSERVED.
2026-12-11 22:16 CS1-DAY10 — second MAST auto-pause 22:08:07; self-resume rule; probe 1/3 ok 22:16:27.
2026-12-11 21:57 NEXT_BRIEF-OWNERSHIP — from now Code reads NEXT_BRIEF.md only; finished items are recorded here.
2026-12-11 16:16 AC1 — step 1 DONE (inventory: scratchpad/briefAC1/INVENTORY_AC1.{json,md}; OBSERVED "AC1 step 1 INVENTORY"); step 2 (prereg) WAITING on RULING_NEEDED §AC1-LABELLED-RUN (the surveys hold no labelled stars).
2026-12-11 14:46 CS1-DAY10-PAUSE — DONE under (b) + CS1-AUTO-RESUME: 3 consecutive passing probes (13:46, 14:16, 14:46), day 10 resumed 14:46:45 (OBSERVED).
2026-12-11 11:53 GAIA-ID3-RESUBMIT (b) split — PREPARED (scratchpad/briefID3/fetch_gaia_split.py 8fa0bbd31b2a, 4 part files logged in OBSERVED); WAITING for the analyst's 30-min notice in BEACON_OUTBOX.
2026-12-11 — AP1 (autonomy plan) — NOT STARTED; follows AC1.
2026-12-10 17:29 ID3-TAG-SOURCE (a) — DONE (presentation tags frozen + star page; 394 passed; OBSERVED).
