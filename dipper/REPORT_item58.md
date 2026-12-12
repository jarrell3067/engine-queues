# REPORT — NEXT_BRIEF item 58, KEPLER-YEAR ALIAS CHECK

Written by the Dipper code session, 18:50 PST 11-17 (`date`), at HEAD 3b95da6b.

**Nothing was applied. No door was built. No `dipper/` module was touched.** Everything is in `scratchpad/item58/`.

## What was measured

| input | detail |
|---|---|
| Population | Kepler rows of `results/coverage.csv` (mtime 17 Nov 17:06:21), by outcome. Period and t0 are taken from each record's first accepted signal (`signals[0]`), otherwise from `bls_full`. |
| Kepler year | 372.5 d |
| Multiples tested | 1/4, 1/3, 1/2, 2/3, 1, 3/2, 2, 3 |
| "Near" | \|ln(P / 372.5·m)\| < 0.03 (about 3%) |
| Range | 60–1200 d |
| Injected-planet null | `inj_period` from `results/kepler30_injections.csv`, `kepler30_ttv_injections.csv` and `kic9893496_injections.csv` |
| Quarter boundaries and seasons | Measured from Kepler-30's cached `llc.fits` headers (QUARTER, SEASON, finite TIME min/max, Q1–Q17), in `kepler_quarters.json`. They are not typed from memory. |

## (a) Is there an excess? Yes.

| population | near a Kepler-year alias | p vs injected | p vs log-uniform |
|---|---|---|---|
| injected planets (null) | 55 / 349 = **15.8%** | — | — |
| log-uniform expectation | **16.0%** | — | — |
| **candidate + set-aside** | **74 / 209 = 35.4%** | 3.1e-12 | 7.0e-12 |
| auto-closed-pending | 129 / 426 = 30.3% | 4.8e-14 | 1.6e-13 |
| null stars (the search's own top peak) | 1227 / 4537 = 27.0% | 2.5e-83 | 5.5e-79 |

- **Candidate + set-aside, by multiple:** 1× 23, 1/2× 21, 2× 16, 3/2× 11, 2/3× 2, 1/3× 1.
- **Part of the excess is the search itself.** On null stars the BLS top peak piles up at 0.98–1.02 × 372.5 d (240 stars in that one 0.02-wide ratio bin, against 103–155 in its neighbours).
- **Candidates and held stars are enriched beyond that too:** 35.4% against the null stars' 27.0%, binomial p = 0.0049. The pending rows sit at 30.3% (p = 0.075 vs null stars).
- Caveat: the 2× window touches the 750 d search ceiling (2 × 372.5 = 745), so the ceiling effect inflates the 2× counts in every population alike.
- `alias58.json` holds the per-star list and the fine ratio histograms.

## (b) Proposed door (dry run only)

**Door:** the period is within 3% of a Kepler-year alias, **and** every predicted epoch that falls inside the data sits within 2 d of a quarter start or end.

- **Why the edge test discriminates.** A real planet at P ≈ 372.5·m transits at a random phase within the quarter. A signal that a Kepler gap or roll produced sits at the gap edge, and because the quarter pattern repeats every Kepler year, its other epochs fall in the same gaps.
- **The fingerprint, as observed:** most door hits have exactly 1 in-coverage epoch out of ~4 predicted. The rest are in the gaps beside it.
- **A season-only test would NOT discriminate.** A real 372.5 d planet also transits in the same Kepler season every year, so "tied to a season" alone would close it.

**Measured** (`door58.json`, `door58_planetnull.json`):

| population | edge | near alias | door fires | expected by chance |
|---|---|---|---|---|
| candidate + set-aside | 2 d | 74 | **15** | 0.5 |
| candidate + set-aside | 3 d | 74 | 16 | 0.9 |
| auto-closed-pending | 2 d | 129 | **36** | 0.8 |
| auto-closed-pending | 3 d | 129 | 40 | 1.5 |

- "Expected by chance" is a Monte Carlo with a uniform transit phase at each star's own period (300 draws per star).

**Planet null** (KOI CONFIRMED + CANDIDATE, `data/catalogues/cumulative_2026-10-15.csv`, 4725 KOIs, 159 of them near an alias):
- The expected number of wrong closes is 0.08 / 0.21 / 0.46 / 1.28 at edge 1 / 2 / 3 / 5 d.
- At the proposed 2 d that is **0.1%**.
- The local KOI file has no epoch column, so the planet null is a Monte Carlo over phase at each KOI's real period, 400 draws each, rather than the KOIs' published epochs.
- Fetching the epochs would be network access the brief does not name.

**Kepler-452b** (K07016.01, P = 384.85 d):
- It is 3.26% from 372.5 d (ln distance 0.0326), outside the 3% window. **The door cannot reach it.**
- It is a near thing: at a 4% window the period half would admit it, and only the edge half would then protect it.
- **Keep the window at ≤ 3%.**

**Door hits among candidate + set-aside (edge 2 d; 15 rows, 14 stars):**

| star | run | period (d) |
|---|---|---|
| KIC 11615736 | regen_v1 duotransit v13 | 372.96 |
| KIC 11135491 | kepler_survey_v17 | 373.17 |
| KIC 5621105 | v21 | 558.36 |
| KIC 5646094 | v22 | 560.56 |
| KIC 8332254 | v22 | 371.27 |
| KIC 12068968 | v31 | 370.57 |
| KIC 5693894 | kepler_active_v11 and its regen copy | 373.38 |
| KIC 10027003 | regen active v4 | 374.19 |
| KIC 5953596 | regen active v5, 2/2 epochs | 374.01 |
| KIC 9771488 | active v12 | 370.57 |
| KIC 6034565 | regen_v2 active v1 | 370.60 |
| KIC 4639022 | regen_v2 active v11 | 373.36 |
| KIC 2158641 | regen_v2 active v7 | 373.35 |
| KIC 8505670 | regen ttv v4 | 553.50 |

- **Every one is an open or held candidate, so closing any of them would be MONOTONIC.** If the door is ever built, its closes go to Matt by name. They are not auto-applied.

## What building it would take

- The door belongs on the detection or vetting path (`vetting` / `workup`), both fingerprinted. Building it needs shadow + truth gate per PROTOCOL 11-10, and a brief that says so in its first line.
- The window (3%) and edge (2 d) are measured here once, on one quarter table. Widen the planet null with the KOIs' real epochs before trusting the 0.1%.
- The door also needs a `CALIBRATIONS` entry.
