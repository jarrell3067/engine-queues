# REPORT — item 66: apply RN 78c (Matt 12:39) + SHEET_02 (Matt 12:40)

Built on the Mini, 11-23. Population: every `auto-closed-pending` row in `results/coverage.csv` (sha256 f1d62c367297d320…, mtime 2026-11-23 12:49:56): **605 rows** (item 65 counted 604 at 05:53; kepler_survey_v40 has added one since).

## The rule as applied (dry-run `scratchpad/item66/dry66.py` → `dry66.json`)

- **(a) koi-fp-rescue, tess-mdwarf, k2-orphan — accepted whole.** k2-orphan notes carry "mechanism: activity or K2 roll systematics — unverified; FP either way".
- **(b) kepler-active / kepler-duotransit / kepler-ttv** — each row classed:
  - **PERIODIC** — > 50 dips on a BLS period < 10 d → accept, note "EB/blend not excluded".
  - **STRONG** — the deciding STRONG vote clears its cut by ≥ 1.2x AND that test is not recalibrated since it ran. Workup door: |value/threshold| ≥ 1.2 on a STRONG supports-activity vote, `workup.stale_tests` empty for it (stricter than SHEET_78c's AGREE*: a recalibrated test never counts, at any margin). Fast-path door: duration ≥ 1.44x the ceiling (its 1.2x cut × 1.2). Off-target door: median and vector-mean offset ≥ 2.4 px (2.0 × 1.2).
  - **MARGINAL** — everything else, including any door with no readable cut → not accepted; (c).
- **SHEET_02 (11-17) carve-outs, applied before the rule:** 47 D rows stay pending; 23 L rows go to (c) even where they read STRONG; the 7 A rows take the 78c test (§d).
- **Guards re-checked per row, read-only, before apply** — the writer's own: FP verdict standing `pending-matt`, catalogue guard `no-match`, no stale decision banner — plus item 59's monotonic test recomputed now (open on another run, a restore/reopen in decision history, a latest ruling holding open/set-aside, grading mark R). **No row outside SHEET_02 is monotonic today**, and every row passes the writer's guards.

## Counts per campaign (dry-run)

| campaign | rows | ACCEPT | of which PERIODIC | SHEET_02 A | (c) re-run | D held |
|---|---|---|---|---|---|---|
| koi-fp-rescue | 12 | 11 | 0 | 0 | 0 | 1 |
| tess-mdwarf | 57 | 48 | 3 | 3 | 0 | 6 |
| k2-orphan | 47 | 36 | 0 | 0 | 0 | 11 |
| kepler-active | 256 | 146 | 11 | 4 | 84 | 22 |
| kepler-duotransit | 218 | 184 | 15 | 0 | 28 | 6 |
| kepler-ttv | 15 | 14 | 0 | 0 | 0 | 1 |
| **total** | 605 | 439 | 29 | 7 | 112 | 47 |

Class split for (b), before the SHEET_02 carve-outs: kepler-active STRONG 171; kepler-active PERIODIC 13; kepler-active MARGINAL 72; kepler-duotransit STRONG 175; kepler-duotransit PERIODIC 15; kepler-duotransit MARGINAL 28; kepler-ttv STRONG 14; kepler-ttv MARGINAL 1.

## d. SHEET_02 — the 7 A rows, refreshed against current state

Each row's verdict (classification, door, date) is the same as on the 11-17 sheet (every verdict date ≤ 11-02) and each is still `auto-closed-pending` — **no row changed, so none is flagged.** The 78c test for a tess-mdwarf row is the whole-campaign accept; the strict (b) read is shown beside it for transparency.

| # | star | run | campaign | 78c test | strict (b) read | outcome |
|---|---|---|---|---|---|---|
| 1 | KIC 5181964 | `regen_v1_kepler-active_kepler_active_targets_v9` | kepler-active | PASS (STRONG) | STRONG: duration 10.06 vs 1.5 (6.71x); rotation 0.123 vs 0.05 (2.46x) | written |
| 2 | KIC 5773784 | `regen_v1_kepler-active_kepler_active_targets_v5` | kepler-active | PASS (STRONG) | STRONG: duration 5.89 vs 1.5 (3.93x) | written |
| 3 | KIC 6224216 | `regen_v1_kepler-active_kepler_active_targets_v2` | kepler-active | PASS (STRONG) | STRONG: duration 4.63 vs 1.5 (3.09x) | written |
| 4 | KIC 9704269 | `kepler_active_v4` | kepler-active | PASS (STRONG) | STRONG: fast path: duration 4.20x ceiling (cut 1.2x; needs >= 1.44x) | written |
| 5 | TIC 206327797 | `regen_v1_tess-mdwarf_targets_v8` | tess-mdwarf | PASS (campaign accept) | STRONG: duration 26.27 vs 1.5 (17.51x) | written |
| 6 | TIC 206327797 | `survey_v8` | tess-mdwarf | PASS (campaign accept) | MARGINAL: duration 104.03 vs 1.5 (69.35x, recalibrated since) | written |
| 7 | TIC 246975019 | `survey_v4` | tess-mdwarf | PASS (campaign accept) | MARGINAL: off-target: median 2.02 px, vector mean 2.12 px (cut 2.0; needs >= 2.4) | written |

Notes: #6 (TIC 206327797 / survey_v8) — its duration vote is 69x the cut but that test has been recalibrated since it ran; #7 (TIC 246975019 / survey_v4) — an off-target call at median 2.02 px / vector mean 2.12 px against a 2.0 px cut. Both pass only through the tess-mdwarf whole-campaign ruling; an off-target star is an FP either way (a neighbour's signal).

## c. The (c) re-run set — 112 rows (89 MARGINAL + 23 SHEET_02 L)

Not accepted. Next: re-run the current workup battery on CACHED data only (no MAST; a star needing a download is listed and skipped). Still-activity → a SHEET for Matt; flips to supports-real/inconclusive → human review. P > 100 d first.

| star | run | campaign | P (d) | why MARGINAL / L |
|---|---|---|---|---|
| KIC 3241761 | `kepler_survey_v38` | kepler-duotransit | 732.085 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 10979733 | `kepler_survey_v7` | kepler-duotransit | 722.275 | off-target: median 1.89 px, vector mean 1.87 px (cut 2.0; needs >= 2.4) |
| KIC 9272360 | `kepler_survey_v22` | kepler-duotransit | 714.672 | fast path: duration 1.40x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 9142010 | `kepler_survey_v11` | kepler-duotransit | 714.162 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 2297468 | `kepler_survey_v12` | kepler-duotransit | 708.719 | duration 6.15 vs 1.5 (4.10x, recalibrated since) |
| KIC 9397443 | `kepler_survey_v10` | kepler-duotransit | 693.592 | duration 14.9 vs 1.5 (9.93x, recalibrated since) |
| KIC 7381122 | `kepler_survey_v33` | kepler-duotransit | 689.149 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5354827 | `kepler_survey_v3` | kepler-duotransit | 681.597 | duration 1.62 vs 1.5 (1.08x, recalibrated since) |
| KIC 8903403 | `kepler_survey_v25` | kepler-duotransit | 678.719 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 8331675 | `kepler_survey` | kepler-duotransit | 677.163 | SHEET_02 L; reads STRONG |
| KIC 11509051 | `kepler_survey_v38` | kepler-duotransit | 674.887 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5269222 | `kepler_survey_v12` | kepler-duotransit | 669.505 | raw-truth 0.62 vs 0.6 (1.03x); duration 2.59 vs 1.5 (1.73x, recalibrated since) |
| KIC 11139370 | `kepler_survey_v36` | kepler-duotransit | 647.012 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 8895303 | `kepler_survey_v33` | kepler-duotransit | 634.852 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 6278992 | `kepler_survey_v4` | kepler-duotransit | 623.206 | SHEET_02 L; reads MARGINAL |
| KIC 8561262 | `kepler_survey_v35` | kepler-duotransit | 607.762 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 9486984 | `kepler_survey_v20` | kepler-duotransit | 569.090 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 9959608 | `regen_v1_kepler-duotransit_kepler_targets_saturated_v1` | kepler-duotransit | 558.338 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 9959608 | `regen_v2_kepler-duotransit_kepler_targets_saturated_v1` | kepler-duotransit | 558.338 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11296561 | `kepler_survey_v8` | kepler-duotransit | 542.533 | duration 2.3 vs 1.5 (1.53x, recalibrated since) |
| KIC 7293937 | `kepler_survey_v7` | kepler-duotransit | 462.387 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 7748234 | `kepler_survey_v5` | kepler-duotransit | 462.292 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 3445266 | `kepler_survey_v8` | kepler-duotransit | 443.357 | SHEET_02 L; reads MARGINAL |
| KIC 9872188 | `kepler_survey_v9` | kepler-duotransit | 442.995 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 8332463 | `kepler_survey_v22` | kepler-duotransit | 431.048 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 2831091 | `kepler_survey_v6` | kepler-duotransit | 401.971 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5077535 | `kepler_active_v9` | kepler-active | 399.687 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 7421325 | `kepler_active_v3` | kepler-active | 399.002 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5981636 | `kepler_active_v7` | kepler-active | 398.318 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 7123092 | `kepler_active_v7` | kepler-active | 398.310 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 3963996 | `kepler_active_v4` | kepler-active | 397.582 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 10485184 | `kepler_active_v2` | kepler-active | 397.417 | fast path: duration 1.20x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 6786275 | `kepler_active_v3` | kepler-active | 396.749 | fast path: duration 1.40x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 11395310 | `kepler_active_v2` | kepler-active | 396.142 | SHEET_02 L; reads MARGINAL |
| KIC 8110645 | `kepler_active_v1` | kepler-active | 392.662 | SHEET_02 L; reads STRONG |
| KIC 10266153 | `kepler_active_v1` | kepler-active | 392.402 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 3974043 | `kepler_active_v11` | kepler-active | 387.477 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5115642 | `kepler_active_v3` | kepler-active | 386.365 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 6629456 | `kepler_active_v6` | kepler-active | 383.557 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 6611650 | `kepler_active_v11` | kepler-active | 383.160 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11391371 | `kepler_active_v5` | kepler-active | 379.161 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 8041566 | `kepler_active_v2` | kepler-active | 375.773 | raw-truth 2.16 vs 2.0 (1.08x); duration 6.83 vs 1.5 (4.55x, recalibrated since) |
| KIC 3328203 | `kepler_active_v3` | kepler-active | 375.256 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11714188 | `kepler_active_v6` | kepler-active | 374.567 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 6464194 | `kepler_active_v10` | kepler-active | 374.421 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 10549874 | `kepler_active_v6` | kepler-active | 373.766 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 12366495 | `kepler_active_v2` | kepler-active | 373.461 | duration 1.69 vs 1.5 (1.13x, recalibrated since) |
| KIC 5388018 | `kepler_active_v5` | kepler-active | 373.423 | duration 6.0 vs 1.5 (4.00x, recalibrated since) |
| KIC 8676181 | `kepler_active_v5` | kepler-active | 373.385 | duration 20.68 vs 1.5 (13.79x, recalibrated since) |
| KIC 3429626 | `kepler_survey_v5` | kepler-duotransit | 373.358 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11919894 | `kepler_active_v9` | kepler-active | 372.981 | SHEET_02 L; reads STRONG |
| KIC 12109935 | `kepler_active_v9` | kepler-active | 371.523 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 6708110 | `kepler_active_v10` | kepler-active | 371.374 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 7956132 | `kepler_active_v11` | kepler-active | 371.183 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11662518 | `kepler_active_v4` | kepler-active | 371.163 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 4352328 | `kepler_active_v3` | kepler-active | 370.577 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 12058817 | `kepler_active_v5` | kepler-active | 370.501 | duration 7.7 vs 1.5 (5.13x, recalibrated since) |
| KIC 9405346 | `kepler_active_v1` | kepler-active | 368.823 | SHEET_02 L; reads STRONG |
| KIC 10924400 | `kepler_active_v3` | kepler-active | 368.466 | duration 1.66 vs 1.5 (1.11x) |
| KIC 6876921 | `kepler_active_v3` | kepler-active | 367.584 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5181964 | `kepler_active_v9` | kepler-active | 364.763 | SHEET_02 L; reads STRONG |
| KIC 5115008 | `kepler_active_v2` | kepler-active | 363.221 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 7604050 | `kepler_active_v6` | kepler-active | 362.205 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 9773176 | `kepler_active_v8` | kepler-active | 362.131 | fast path: duration 1.30x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 8827519 | `kepler_active_v4` | kepler-active | 361.614 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 10065429 | `kepler_active_v6` | kepler-active | 360.933 | SHEET_02 L; reads STRONG |
| KIC 9764877 | `kepler_active_v4` | kepler-active | 360.050 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 2309030 | `kepler_active_v4` | kepler-active | 359.720 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 9786953 | `kepler_active_v8` | kepler-active | 357.197 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 10581256 | `kepler_active_v8` | kepler-active | 355.579 | duration 3.73 vs 1.5 (2.49x, recalibrated since) |
| KIC 6349999 | `kepler_active_v7` | kepler-active | 354.926 | fast path: duration 1.40x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 7674440 | `kepler_active_v11` | kepler-active | 354.389 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 12061895 | `kepler_active_v7` | kepler-active | 354.330 | duration 1.72 vs 1.5 (1.15x) |
| KIC 7385442 | `kepler_active_v1` | kepler-active | 345.196 | SHEET_02 L; reads STRONG |
| KIC 6528475 | `kepler_active_v9` | kepler-active | 341.324 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5105797 | `kepler_active_v2` | kepler-active | 340.111 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 6224216 | `kepler_active_v2` | kepler-active | 339.106 | SHEET_02 L; reads STRONG |
| KIC 8582224 | `kepler_active_v7` | kepler-active | 339.051 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11568152 | `kepler_active_v10` | kepler-active | 338.947 | SHEET_02 L; reads STRONG |
| KIC 11568152 | `regen_v1_kepler-active_kepler_active_targets_v10` | kepler-active | 338.947 | SHEET_02 L; reads STRONG |
| KIC 12120933 | `kepler_active_v9` | kepler-active | 338.529 | SHEET_02 L; reads STRONG |
| KIC 12120933 | `regen_v1_kepler-active_kepler_active_targets_v9` | kepler-active | 338.529 | SHEET_02 L; reads STRONG |
| KIC 7434544 | `kepler_active_v2` | kepler-active | 336.725 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 10736868 | `kepler_active_v11` | kepler-active | 336.534 | fast path: duration 1.30x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 10544691 | `kepler_active_v2` | kepler-active | 335.939 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 2015025 | `kepler_active_v7` | kepler-active | 335.613 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 8740578 | `kepler_active_v6` | kepler-active | 334.622 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 10473452 | `kepler_active_v8` | kepler-active | 316.139 | fast path: duration 1.40x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 9150496 | `kepler_active_v7` | kepler-active | 313.314 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5856143 | `kepler_active_v3` | kepler-active | 313.059 | SHEET_02 L; reads STRONG |
| KIC 5856143 | `regen_v1_kepler-active_kepler_active_targets_v3` | kepler-active | 313.059 | SHEET_02 L; reads STRONG |
| KIC 2283541 | `kepler_active_v2` | kepler-active | 310.942 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11197665 | `kepler_active_v11` | kepler-active | 308.462 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 4829624 | `kepler_active_v2` | kepler-active | 308.069 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 7880628 | `kepler_active_v11` | kepler-active | 308.003 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 4917145 | `kepler_active_v6` | kepler-active | 307.127 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 11140181 | `kepler_active_v6` | kepler-active | 307.112 | raw-truth 0.66 vs 0.6 (1.10x); duration 6.37 vs 1.5 (4.25x, recalibrated since) |
| KIC 8817303 | `kepler_active_v9` | kepler-active | 305.308 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 7691089 | `kepler_active_v2` | kepler-active | 303.267 | SHEET_02 L; reads STRONG |
| KIC 8738442 | `kepler_active_v5` | kepler-active | 301.447 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5442808 | `kepler_active_v8` | kepler-active | 298.145 | fast path: duration 1.30x ceiling (cut 1.2x; needs >= 1.44x) |
| KIC 5165799 | `kepler_active_v2` | kepler-active | 297.003 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5557151 | `kepler_active_v6` | kepler-active | 287.921 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 5773784 | `kepler_active_v5` | kepler-active | 284.149 | SHEET_02 L; reads STRONG |
| KIC 7449924 | `kepler_active_v5` | kepler-active | 275.791 | SHEET_02 L; reads STRONG |
| KIC 6352940 | `kepler_active_v6` | kepler-active | 254.672 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 4912088 | `kepler_active_v8` | kepler-active | 218.561 | duration 4.57 vs 1.5 (3.05x, recalibrated since) |
| KIC 9772971 | `kepler_active_v3` | kepler-active | 217.050 | fast path: duration not stated (cut 1.2x; needs >= 1.44x) |
| KIC 2442551 | `kepler_active_v7` | kepler-active | 1.632 | SHEET_02 L; reads PERIODIC |
| KIC 2442551 | `regen_v1_kepler-active_kepler_active_targets_v7` | kepler-active | 1.632 | SHEET_02 L; reads PERIODIC |
| KIC 7664485 | `kepler_active_v6` | kepler-active | 1.484 | SHEET_02 L; reads STRONG |
| KIC 7700445 | `kepler_survey_v12` | kepler-duotransit | 1.041 | duration 51.41 vs 1.5 (34.27x, recalibrated since) |

## Apply

Log: `scratchpad/item66/apply66.jsonl`. accept written 446

Ledger after (`build_coverage`, 2026-11-23T13:01:10): auto-closed-pending 159, candidate 218, error 1, fp-resolved 1297, known-recovered 1, null 7768, set-aside 121, superseded-by-regen 18

## c. Result of the cache-only re-run (`rerun66c.jsonl`)

112 rows re-run: auto-dispose 103, escalate 7, truncated-trend 2.

- **Still activity → `scratchpad/queue/SHEET_66c.md` for Matt: 103 rows** (101 long-period first; 95 now clear ≥ 1.2x on fresh votes).
- **Escalate to human review (no auto-close): 9 rows** — the battery no longer auto-disposes them. Nothing was written; they stay `auto-closed-pending` until a human rules.
- Needs a download (skipped, listed): 0.

| star | run | P (d) | SHEET_02 | now | why |
|---|---|---|---|---|---|
| KIC 10979733 | `kepler_survey_v7` | 722.275 |  | truncated-trend | unmeasurable as an event; runs off the data edge — every merged structure fails closure (flux never recovers to baseline on both sides inside the data) |
| KIC 11509051 | `kepler_survey_v38` | 674.887 |  | escalate | a test withheld its own result for human confirmation (secondary) [reported, not counted: flare-artifact (measurement-inadequate); recurrence (measurement-inadequate)] |
| KIC 2831091 | `kepler_survey_v6` | 401.971 |  | truncated-trend | unmeasurable as an event; runs off the data edge — every merged structure fails closure (flux never recovers to baseline on both sides inside the data) |
| KIC 10266153 | `kepler_active_v1` | 392.402 |  | escalate | strong discriminating evidence [reported, not counted: raw-truth (measurement-inadequate); secondary (non-discriminating); recurrence (measurement-inadequate)] — DOWNGRADED to escalate: 1 unclosed structure(s) (801.017)  |
| KIC 10549874 | `kepler_active_v6` | 373.766 |  | escalate | conflicting evidence [reported, not counted: raw-truth (measurement-inadequate); flare-artifact (measurement-inadequate); rotation (look-elsewhere); secondary (non-discriminating); recurrence (measurement-inadequate)] |
| KIC 3429626 | `kepler_survey_v5` | 373.358 |  | escalate | strong discriminating evidence [reported, not counted: secondary (non-discriminating); recurrence (measurement-inadequate)] — DOWNGRADED to escalate: 1 unclosed structure(s) (1268.725) were excluded from the battery as t |
| KIC 9150496 | `kepler_active_v7` | 313.314 |  | escalate | strong discriminating evidence [reported, not counted: secondary (non-discriminating); recurrence (measurement-inadequate)] — DOWNGRADED to escalate: 1 unclosed structure(s) (258.059) were excluded from the battery as tr |
| KIC 7664485 | `kepler_active_v6` | 1.484 | L | escalate | a test withheld its own result for human confirmation (flare-artifact) [reported, not counted: recurrence (non-discriminating)] |
| KIC 7700445 | `kepler_survey_v12` | 1.041 |  | escalate | a test withheld its own result for human confirmation (raw-truth) [reported, not counted: flare-artifact (measurement-inadequate); secondary (wrong-sign)] |

## Loop stop at 13:45 (follow-up, 13:53–14:05)
The survey loop stopped itself at 13:45:02, after kepler_survey_v40 finished (50/50 ok, 0 error rows). Its outside-write guard found 446 star records outside the batch dir that changed during the batch (11:49:10–13:45:02). Measured by `scratchpad/item66/ow66.py` → `ow66_out.txt`: the set is exactly 445 item-66 accepts (the 446th accept, KIC 3743001, is a v40 record inside the batch dir) plus `results/kepler_survey_v24/kic7024511.json` (the RN 79 blend resolve). No write is unexplained. This is the guard working in its documented safe direction: RUN_STEPS says a human resolve or supersede made during a batch trips it. The apply should have waited for the loop to be waiting, or said in advance that the loop would stop; lesson L0548. **Resuming the loop is Matt's call** (RUN_STEPS); nothing else needs fixing first. The 18 stale archive-stage re-runs stay queued: `arch_rerun.py` runs only while the loop is *waiting* (the daily-cap wait), not stopped.
