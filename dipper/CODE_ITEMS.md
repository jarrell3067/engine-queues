# CODE_ITEMS — finished items, by item ID (Code-owned)

Code stopped editing NEXT_BRIEF.md on 2026-12-11 at 21:56 PST (Matt, systems change, phase 2: NEXT_BRIEF changes owner). Items finished before that are marked DONE inside NEXT_BRIEF.md itself, up to its last Code edit (89bb45d7e, 12-08 09:39). From now on, finished items are recorded here, newest first: item ID, when, the evidence, and the commit.

| Item | Finished (PST) | What / evidence | Commit |
|---|---|---|---|
| ANALYST_RULINGS 21:30 RN 103 checks (3a)(3b)(4) | 2026-12-12 21:22 | Both halves used (C11 baseline 74 d); 1,924 C10/C11 remain, catch-up ~1-3 K2 batches; blend FAIL ~3x and escalations 2-6x on C10/C11 batches (watch item reported). | (this check-in) |
| RN 102 live verification | 2026-12-12 18:14 | survey_v12 (tess-mdwarf) finished 50/50 ok; loop counted all 50 tic_id targets, no false stop. | (this check-in) |
| RN 103 report (first K2 selection after deploy) | 2026-12-12 14:39 | k2_targets_v15: 50/50 C10/C11 (24 C10b-only, 26 C11a+b), 0 C10a-only; 0 ValueErrors. | (this check-in) |
| RN 102 (a) + RN 103 (a) — RN 83 deploy | 2026-12-12 12:21 | Suite 200/200; truth gate PASS 12:21, 0 diff over 192, key 36d8c5365648. scratchpad/suite/2026-12-12_rn102_103/. Code commit 69f241cd5. | (this check-in) |
| RN 102 (a) + RN 103 (a) — code + tests (deploy pending) | 2026-12-12 10:37 | batch_result uses survey._target_name; targets._segments_of → data.segments_of; +2 checks test_ev_surveyloop (76/0), +1 check test_search_sidecar_df; both fail on old code. RN 83 deploy running. | (this check-in) |
| RN 101 (a) | 2026-12-12 10:37 | Ruled leave as is; no change made. | — |
| K2 v14 selection ValueError cause (read-only look promised 12-11 23:27) | 2026-12-12 04:48 | All 169 are split-campaign labels ('K2 Campaign 11a/10b'): targets._segments_of int() parse vs data.segment_of. Read-only, 2 MAST searches. RN 103 posted. | (this check-in) |
| ANALYST_RULINGS 22:05 ITEM 72 point 2 (78c shared-path listing) | 2026-12-11 22:08 | 78c shares both planet-closing paths; 78c paused; RN 100 posted. | (this check-in) |
| RN 99 (b)+(c) | 2026-12-11 21:10 | Systems analyst ruling 19:04 [auto-analyst]: k2-orphan first; TIC query bounded at 600 s; `dipper next` rc 5 → skipped turn. Suite 200/200/0 (scratchpad/suite/2026-12-11_rn99); truth gate PASSED 21:09, 0 differences / 192, key 36d8c5365648. Loop resumed 21:46:13. | c47a92e76, e6f3bdab1 |
| Item 69 (a), (b) dry run, (c), (e) | 2026-12-11 14:14 | Read-only DR4 reports in scratchpad/item69/ (companions, ebcheck_dryrun, planetary_transit_overlap, gaia_credit_verbatim). (d), the DR3→DR4 blend dry run, is NOT done: it waits for a daily-cap window, with its start posted ≥30 min ahead. | 9b90aca71 |
| RN 98 (a) | 2026-12-11 13:31 | Rotation tess-mdwarf + k2-orphan (order later changed by RN 99). Suite 200/200/0 (scratchpad/suite/2026-12-11_rn98); gate PASSED 0 diff/192, key unchanged. | 37c1e12af |
| RN 97 (b) group (ii) | 2026-12-11 13:31 | Refreshed Gaia stage 2 applied to the 37 stars, verdicts unchanged (scratchpad/item68/stage2fill68b apply.jsonl). | 37c1e12af |
| RN 97 (b) group (i) re-look | 2026-12-11 12:23 | Pixel re-look of 16 stars + KIC 8364115: all 17 on-target, nothing written (scratchpad/rn97/). The write awaits Matt. | 81c09e573 |
| Item 72 brief | 2026-12-11 11:53 (DR4 rates 14:14) | scratchpad/queue/BRIEF_item72.md, read-only; asks are with Matt. | feb059c71, d9c29b292, 9b90aca71 |
| Item 68 (b) | 2026-12-10 19:18 | Blend 445 written, stage 2 348 written, 53 held for Matt (RN 97), 0 refused; gate unchanged. | 3bd41d98f |
