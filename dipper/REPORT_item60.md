# REPORT — item 60 (1)+(3): RN 73 writer + `dipper accept` / `note`, the Kepler-year alias door, and the applies

Dipper code session, written 2026-11-18 (times from `date` and file mtimes). Parts (2) and (4) shipped earlier in commit 104085fc.

## Code (swapped 2026-11-17 22:30:28 from scratchpad/item60/shadow; backup in scratchpad/item60/pre_swap/)

| file | change |
|---|---|
| dipper/decisions.py | `accept_auto_close(target, run, by, note, rows, rebuild)` turns a pending-matt auto-close FALSE POSITIVE into standing "final", writing standing_by/date/note/guard and a detection-scoped `accept` ruling. It refuses on: no note; no FALSE POSITIVE verdict; a verdict that isn't pending-matt; a catalogue guard not "no-match" (could-not-read refuses too); or a stale decision banner on the record. `add_note(...)` writes a `note` ruling (holding = prior state) and changes no verdict. Shared refusal: `_refuse_if_stale_decision`. |
| dipper/dossier.py | ACTIONS += "accept", "note"; neither counts as a star-level ruling. |
| dipper/cli.py | `dipper accept <star> --run R --note N [--by B]`, `dipper note <star> --run R --note N [--by B]`; refusals become `SystemExit("refused: …")`. `dipper yeardoor [--out]`. |
| dipper/data.py | Kepler `segment_spans` Q1–Q17, taken from the measured headers (scratchpad/item58/kepler_quarters.json, max deviation < 1e-3 d). |
| dipper/vetting.py | `year_alias_distance`, `kepler_year_alias_test`: fires only on the conjunction of (a) and (b). (a) The period is within 3% (ln) of 372.5 d × {1/4, 1/3, 1/2, 2/3, 1, 3/2, 2, 3}. (b) Every predicted epoch inside the data falls within 2 d of a quarter edge. A window above 3% raises. Could-not-run is `flag None`. Called from no verdict path. |
| dipper/yeardoor.py (new) | Propose-only runner: groups "for-matt" (candidate, set-aside) and "second-opinion" (auto-closed-pending). Writes no records. |

**Tests:**
- New:
  - tests/test_rn73_accept.py (30 checks);
  - tests/test_item58_yeardoor.py (incl. Kepler-452b at ln 0.0326 held out, 4% window refused).
- Named deltas:
  - tests/test_affirm.py: the star-level exclusion list now includes accept/note.
  - tests/test_decision_writes.py: writer count 8 → 10 (the two new writers).
  - tests/test_skymap.py: KIC 4586482 moves EXPECT_TRUTH_V1_LEGACY → EXPECT_DUAL. This is item 56 row 10, Matt's EB close applied 19:07, which gave its regen record a disposition. It was the only star to move.

## Verification

- **Truth gate c8e3e313ef20 PASSED 2026-11-18T00:59:** 0 differences over 192 of 192 (truth 113, signal-free 79), 0 errors (results/gate/c8e3e313ef20/RESULT.json). It took the machine lock at Beacon's yield at 22:38:52 (RN 74).
- **Sequential suite** (scratchpad/suite/2026-11-17item60, 22:31:59–00:29:57): 180 files, 173 passed, 7 failed.
  - Six failed only because the gate was still running. ev_surveyloop, fi_turns, fk_disk_line and rn66_retry hit the survey loop's "no truth-gate result" refusal. ew_phone and fg_board failed at 320 px on the expanded gate-missing notice. Re-run after the PASS: **all six PASS** (scratchpad/item60/out/rerun/, 01:00–01:07).
  - The seventh, test_skymap, passes after the named delta above.
  - **Net: 180/180.**
- **Latent bug, not fixed here:** the blocking "Truth gate not run for the code on disk" notice overflows a 320 px phone. Its unbreakable `.venv/bin/python -m dipper checkpoint --truth` command forces a 370 px page whenever any gate result is missing. I isolated it by rendering the board with the HEAD code and with the swapped code: the only difference is that notice. It needs a wrap/overflow rule on `.alert-d` code spans.
- **Format fix (mine):** test_fg_board also failed "every numbered queue item parses (58)". My DONE marks for items 51/53 (`DONE 51 (…)`) and 55/58 (`55. DONE (…)`) were non-canonical. I rewrote those 4 lines to `DONE (…) N.` with the text otherwise unchanged (backup scratchpad/item60/NEXT_BRIEF.before_donefix.md); parse 60/60. Lesson L0542.
- **Serve:** `launchctl stop` + `start` com.dipper.serve. The first `start` did not bring it back, so I issued `start` a second time; it came up as pid 15276. com.dipper.serve-phone is not loaded in `launchctl list`, so there was nothing to restart.

## Applies (2026-11-18 01:08:43–01:09:57; log scratchpad/item60/apply60.jsonl, after-outcomes apply60_after.json)

Live dry run first (scratchpad/item60/dryrun60_live.json, 01:08:15): 4/4 sheet rows and 218/218 V1b would write, matching the shadow dry run.

| part | population | written | refused | before → after |
|---|---|---|---|---|
| A — item 56 rows 18/19/20 | KIC 5955621 / kepler_survey_v27, KIC 7024222 / kepler_survey_v24, KIC 7024511 / kepler_survey_v24 | 3 | 0 | auto-closed-pending → fp-resolved (each) |
| B — item 56 row 6 | KIC 10425070 / koi_fp_v5, note "likely instrumental — ~yearly period" | 1 | 0 | candidate → candidate |
| C — item 59 V1b | 218 rows / 96 stars, "Matt bulk OK 2026-11-17 18:10, V1b (item 59)" | 210 | **8** | 210: auto-closed-pending → fp-resolved; 8 unchanged |
| D — item 58 door second opinion | 36 auto-closed-pending hits | 36 | 0 | auto-closed-pending → auto-closed-pending |

**Tally (coverage.csv, 9199 rows before and after):**
- auto-closed-pending 778 → 565 (−213)
- fp-resolved 626 → 839 (+213)
- null 7462, candidate 192, set-aside 121, superseded-by-regen 18, known-recovered 1, error 1: unchanged.

**The 8 refusals and the 14 banners → RULING_NEEDED 75.** Each refused row is a star whose other run's accept landed earlier in the same batch. That detection-scoped ruling is served on the sibling record as "a decision written about a different detection", and accept refuses there. Fourteen run records now show that banner where they did not before (8 refused + KIC 11296561 / kepler_survey_v8 + 5 null regen copies); no outcome moved. Lesson L0541: a per-row dry run cannot see the batch's own writes.

## Item 58 door, live (scratchpad/item60/yeardoor_live.json, 01:08:34, identical to the shadow run)

- **for-matt:** 15 of 213 rows; 75 sit near an alias, 0 could not run.
- **second-opinion:** 36 of 480; 129 near an alias, 1 could not run. Notes written (part D).
- Second-opinion ∩ V1b accepts = 0.

**For Matt by name: the 15 for-matt hits (propose only; nothing written):**

| star | run | outcome | P (d) | why |
|---|---|---|---|---|
| KIC 11615736 | regen_v1_kepler-duotransit_kepler_targets_v13 | set-aside | 372.960 | 1/1 epoch at a quarter edge; 0.12% from 1 yr |
| KIC 11135491 | kepler_survey_v17 | set-aside | 373.166 | 1/1; 0.18% from 1 yr |
| KIC 5621105 | kepler_survey_v21 | candidate | 558.361 | 1/1; 0.07% from 1.5 yr |
| KIC 5646094 | kepler_survey_v22 | candidate | 560.563 | 1/1; 0.32% from 1.5 yr |
| KIC 8332254 | kepler_survey_v22 | candidate | 371.271 | 1/1; 0.33% from 1 yr |
| KIC 12068968 | kepler_survey_v31 | candidate | 370.567 | 1/1; 0.52% from 1 yr |
| KIC 5693894 | kepler_active_v11 | set-aside | 373.383 | 1/1; 0.24% from 1 yr |
| KIC 10027003 | regen_v1_kepler-active_kepler_active_targets_v4 | candidate | 374.185 | 1/1; 0.45% from 1 yr |
| KIC 5953596 | regen_v1_kepler-active_kepler_active_targets_v5 | candidate | 374.014 | 2/2; 0.41% from 1 yr |
| KIC 5693894 | regen_v1_kepler-active_kepler_active_targets_v11 | set-aside | 373.383 | 1/1; 0.24% from 1 yr |
| KIC 9771488 | kepler_active_v12 | candidate | 370.573 | 1/1; 0.52% from 1 yr |
| KIC 6034565 | regen_v2_kepler-active_kepler_active_targets_v1 | candidate | 370.596 | 1/1; 0.51% from 1 yr |
| KIC 4639022 | regen_v2_kepler-active_kepler_active_targets_v11 | candidate | 373.364 | 1/1; 0.23% from 1 yr |
| KIC 2158641 | regen_v2_kepler-active_kepler_active_targets_v7 | candidate | 373.346 | 1/1; 0.23% from 1 yr |
| KIC 8505670 | regen_v1_kepler-ttv_kepler_ttv_targets_v4 | candidate | 553.501 | 1/1; 0.94% from 1.5 yr |

## Status of the brief items

- **Item 56:** complete. Rows 1/2/10 and 3/4/5/7 were done earlier (be10b660); rows 18–20 accepted and row 6 noted here.
- **Item 59:** 210 of 218 V1b accepted. The remaining 8 wait on RN 75. Left open.
- **Item 60:** (1)–(4) done. The 8 V1b refusals are carried by RN 75.
- **Item 57:** still open.
- **Survey loop:** resumed after this commit.
