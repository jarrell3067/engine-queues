# REPORT — NEXT_BRIEF item 56, SHEET_01 APPLY

Written by the Dipper code session, 19:11 PST 11-17 (`date`).

**Status: the 7 CLOSE marks are applied. Rows 6, 18, 19 and 20 are NOT applied**: the engine has no writer for them (RULING_NEEDED 73). The item stays open until RN 73 is answered.

## How it was applied

- **Writer:** `decisions.resolve` — the engine's `dipper resolve` path. It writes the verdict, appends a dossier ruling to `stars/<slug>.json`, and runs `packaging.package`.
- **Provenance:** `by` = "Matt SHEET_01 mark 2026-11-17". Each note carries the sheet row, Matt's mark, and the catalogue evidence as printed on the sheet.
- **Old blocks kept:** every star had no verdict before, so nothing was overwritten. A decision block that held set-aside stays in `decision.history`.
- **Scripts:** `scratchpad/item56/apply56.py` (row 2) and `apply56b.py` (rows 1, 3, 4, 5, 7, 10). Log: `scratchpad/item56/apply56.jsonl`.
- **Deferred rebuild:** `apply56b.py` deferred `decisions._rebuild` (the ledger rebuild, ~20 min per call while v32 runs) to ONE `ledger.build_coverage()` at the end, 19:07:28–19:10:01. The verdict, ruling and package writes are unchanged.
- Each script re-checked "no verdict yet" immediately before every write. That STOP never fired.

## Before → after (coverage outcome, read from `results/coverage.csv` after the rebuild)

| row | star | run written | mark | before | after |
|---|---|---|---|---|---|
| 1 | KIC 6965293 | koi_fp_v6 | close as eclipsing binary | set-aside (decision set-aside) | **fp-resolved**, on-target eclipsing binary |
| 2 | KIC 8559863 | kepler_survey_v20 | close as eclipsing binary (accepted BY NAME, open candidate) | candidate | **fp-resolved**, on-target eclipsing binary |
| 3 | KIC 2581191 | regen_v1_koi-fp-rescue_koi_fp_targets_v1 | close as blend | set-aside (koi_fp_v1 null) | **fp-resolved**, blended eclipsing binary (koi_fp_v1 still null) |
| 4 | KIC 7025526 | regen_v1_kepler-duotransit_kepler_targets_v5 | close as blend | set-aside (kepler_survey_v5 null) | **fp-resolved** (kepler_survey_v5 still null) |
| 5 | KIC 7700871 | regen_v1_kepler-duotransit_kepler_targets_v6 | close as blend | set-aside (kepler_survey_v6 null) | **fp-resolved** (kepler_survey_v6 still null) |
| 7 | KIC 10471167 | kepler_survey_v29 | close as blend | candidate | **fp-resolved**, blended eclipsing binary |
| 10 | KIC 4586482 | regen_v1_koi-fp-rescue_koi_fp_targets_v3 | close as eclipsing binary | set-aside on both koi_fp_v3 and the regen copy | regen copy **fp-resolved**; koi_fp_v3 → **superseded-by-regen** |

- **Bundles:** all 7 built OK into `archive/false_positives/<slug>/`, routed there because none matches a public record. Difference imaging was skipped; no blend config.
- **KIC 4586482's koi_fp_v3 row:** it was not written. The ledger derives `superseded-by-regen` because the same star's regen copy now carries a verdict. It is the derived consequence of row 10, not a separate change.

## Nothing else moved (the stop check)

Checked against the populations measured at 17:06:21 (coverage.csv for item 55):
- **The 127 set-aside rows:** exactly the 6 rows above moved (KIC 2581191, 4586482 ×2, 6965293, 7025526, 7700871). The other 121 are still set-aside.
- **The 777 auto-closed-pending rows:** 0 moved.
- **Visible outcome tallies, 17:06 → 19:10:**

  | outcome | 17:06 | 19:10 | change |
  |---|---|---|---|
  | candidate | 151 | 149 | −2 (rows 2, 7) |
  | set-aside | 127 | 121 | −6 |
  | fp-resolved | 619 | 626 | +7 |
  | superseded-by-regen | 17 | 18 | +1 (KIC 4586482 koi_fp_v3) |
  | null | 7450 | 7454 | +4 |
  | auto-closed-pending | 777 | 778 | +1 |

- The +5 null/pending rows are exactly v32's 5 new rows since 17:06: 31 star JSONs then, 36 now; 9183 → 9188 total rows. **No change off the list.**

## Not applied — waiting on RN 73

| row | star | mark | why not |
|---|---|---|---|
| 6 | KIC 10425070 (koi_fp_v5) | keep, add flag "likely instrumental — ~yearly period" | no flag writer on a kept star |
| 18, 19 | KIC 5955621 (kepler_survey_v27), KIC 7024222 (v24) | accept the automation close (activity) | no writer for "Matt accepts an automation close"; `resolve` refuses a star whose robot verdict exists |
| 20 | KIC 7024511 (v24) | accept the automation close (off-target) | same |

The other KEEP rows (8, 9, 11–17, 21–25) need no write.

## Commit

The 7 star records, 7 dossier files and 7 bundles are committed with this report. Derived views (star_homes_cache, skyatlas, integrity counts) are left to the loop's batch-end commit. No `dipper/` change; suite not run; gate none.
