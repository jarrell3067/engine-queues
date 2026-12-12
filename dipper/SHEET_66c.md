# SHEET_66c — the (c) re-run: rows that STILL read activity on today's battery

Item 66 (c), Matt 12:39 PST 11-23 (RN 78c) + 12:40 (SHEET_02 L rows). Each row is a pending auto-close that was NOT accepted (MARGINAL under the 78c rule, or a SHEET_02 L row). The CURRENT workup battery was re-run on CACHED data only (`scratchpad/item66/rerun66c.py`: the battery's one MAST call replaced by the cache-direct loader verified bit-identical in briefCZ; sockets blocked; `compute_battery` writes nothing). Nothing on any record has moved.

**103 rows still auto-dispose** (long-period P > 100 d first). On the fresh votes, **95** of them now have a STRONG vote clearing its cut by ≥ 1.2x (column *fresh ≥1.2x*) — the stored block those rows were judged on predated a recalibration or sat under the margin.

Mark each row **A** (accept the auto-close), **D** (leave pending) or **L** (look).

| # | star | run | campaign | P (d) | SHEET_02 | fresh deciding vote(s) | fresh ≥1.2x | stored workup | MARK |
|---|---|---|---|---|---|---|---|---|---|
| 1 | KIC 3241761 | `kepler_survey_v38` | kepler-duotransit | 732.085 |  | duration 2.81 vs 1.5 (1.87x); rotation 0.079 vs 0.05 (1.58x) | yes | - |  |
| 2 | KIC 9272360 | `kepler_survey_v22` | kepler-duotransit | 714.672 |  | duration 7.04 vs 1.5 (4.69x); rotation 0.202 vs 0.05 (4.04x) | yes | - |  |
| 3 | KIC 9142010 | `kepler_survey_v11` | kepler-duotransit | 714.162 |  | raw-truth 0.9 vs 0.6 (1.50x); rotation 0.288 vs 0.05 (5.76x) | yes | - |  |
| 4 | KIC 2297468 | `kepler_survey_v12` | kepler-duotransit | 708.719 |  | duration 6.15 vs 1.5 (4.10x) | yes | auto-dispose |  |
| 5 | KIC 9397443 | `kepler_survey_v10` | kepler-duotransit | 693.592 |  | duration 14.9 vs 1.5 (9.93x) | yes | auto-dispose |  |
| 6 | KIC 7381122 | `kepler_survey_v33` | kepler-duotransit | 689.149 |  | rotation 0.056 vs 0.05 (1.12x) | no | - |  |
| 7 | KIC 5354827 | `kepler_survey_v3` | kepler-duotransit | 681.597 |  | duration 1.62 vs 1.5 (1.08x) | no | auto-dispose |  |
| 8 | KIC 8903403 | `kepler_survey_v25` | kepler-duotransit | 678.719 |  | rotation 0.145 vs 0.05 (2.90x) | yes | - |  |
| 9 | KIC 8331675 | `kepler_survey` | kepler-duotransit | 677.163 | L | raw-truth 0.93 vs 0.6 (1.55x) | yes | auto-dispose |  |
| 10 | KIC 5269222 | `kepler_survey_v12` | kepler-duotransit | 669.505 |  | duration 2.59 vs 1.5 (1.73x) | yes | auto-dispose |  |
| 11 | KIC 11139370 | `kepler_survey_v36` | kepler-duotransit | 647.012 |  | duration 4.11 vs 1.5 (2.74x); rotation 0.161 vs 0.05 (3.22x) | yes | - |  |
| 12 | KIC 8895303 | `kepler_survey_v33` | kepler-duotransit | 634.852 |  | duration 5.58 vs 1.5 (3.72x); rotation 0.241 vs 0.05 (4.82x) | yes | - |  |
| 13 | KIC 6278992 | `kepler_survey_v4` | kepler-duotransit | 623.206 | L | raw-truth 0.94 vs 0.6 (1.57x); duration 2.35 vs 1.5 (1.57x); rotation 0.268 vs 0.05 (5.36x) | yes | - |  |
| 14 | KIC 8561262 | `kepler_survey_v35` | kepler-duotransit | 607.762 |  | rotation 0.053 vs 0.05 (1.06x) | no | - |  |
| 15 | KIC 9486984 | `kepler_survey_v20` | kepler-duotransit | 569.090 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 2.9 vs 1.5 (1.93x); rotation 0.219 vs 0.05 (4.38x) | yes | - |  |
| 16 | KIC 9959608 | `regen_v1_kepler-duotransit_kepler_targets_saturated_v1` | kepler-duotransit | 558.338 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 3.72 vs 1.5 (2.48x); rotation 0.196 vs 0.05 (3.92x) | yes | - |  |
| 17 | KIC 9959608 | `regen_v2_kepler-duotransit_kepler_targets_saturated_v1` | kepler-duotransit | 558.338 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 3.72 vs 1.5 (2.48x); rotation 0.196 vs 0.05 (3.92x) | yes | - |  |
| 18 | KIC 11296561 | `kepler_survey_v8` | kepler-duotransit | 542.533 |  | duration 2.3 vs 1.5 (1.53x) | yes | auto-dispose |  |
| 19 | KIC 7293937 | `kepler_survey_v7` | kepler-duotransit | 462.387 |  | duration 2.41 vs 1.5 (1.61x); rotation 0.236 vs 0.05 (4.72x) | yes | - |  |
| 20 | KIC 7748234 | `kepler_survey_v5` | kepler-duotransit | 462.292 |  | duration 1.63 vs 1.5 (1.09x) | no | - |  |
| 21 | KIC 3445266 | `kepler_survey_v8` | kepler-duotransit | 443.357 | L | duration 5.47 vs 1.5 (3.65x) | yes | - |  |
| 22 | KIC 9872188 | `kepler_survey_v9` | kepler-duotransit | 442.995 |  | duration 1.66 vs 1.5 (1.11x); rotation 0.151 vs 0.05 (3.02x) | yes | - |  |
| 23 | KIC 8332463 | `kepler_survey_v22` | kepler-duotransit | 431.048 |  | raw-truth 0.76 vs 0.6 (1.27x); duration 3.32 vs 1.5 (2.21x); rotation 0.437 vs 0.05 (8.74x) | yes | - |  |
| 24 | KIC 5077535 | `kepler_active_v9` | kepler-active | 399.687 |  | duration 5.13 vs 1.5 (3.42x); rotation 0.157 vs 0.05 (3.14x) | yes | - |  |
| 25 | KIC 7421325 | `kepler_active_v3` | kepler-active | 399.002 |  | duration 3.06 vs 1.5 (2.04x) | yes | - |  |
| 26 | KIC 5981636 | `kepler_active_v7` | kepler-active | 398.318 |  | raw-truth 0.95 vs 0.6 (1.58x); duration 2.07 vs 1.5 (1.38x); rotation 0.102 vs 0.05 (2.04x) | yes | - |  |
| 27 | KIC 7123092 | `kepler_active_v7` | kepler-active | 398.310 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 4.2 vs 1.5 (2.80x); rotation 0.232 vs 0.05 (4.64x) | yes | - |  |
| 28 | KIC 3963996 | `kepler_active_v4` | kepler-active | 397.582 |  | raw-truth 0.9 vs 0.6 (1.50x); duration 3.24 vs 1.5 (2.16x); rotation 0.195 vs 0.05 (3.90x) | yes | - |  |
| 29 | KIC 10485184 | `kepler_active_v2` | kepler-active | 397.417 |  | raw-truth 0.89 vs 0.6 (1.48x); duration 3.15 vs 1.5 (2.10x); rotation 0.132 vs 0.05 (2.64x) | yes | - |  |
| 30 | KIC 6786275 | `kepler_active_v3` | kepler-active | 396.749 |  | raw-truth 0.91 vs 0.6 (1.52x); duration 2.26 vs 1.5 (1.51x); rotation 0.137 vs 0.05 (2.74x) | yes | - |  |
| 31 | KIC 11395310 | `kepler_active_v2` | kepler-active | 396.142 | L | raw-truth 0.92 vs 0.6 (1.53x); duration 3.07 vs 1.5 (2.05x); rotation 0.139 vs 0.05 (2.78x) | yes | - |  |
| 32 | KIC 8110645 | `kepler_active_v1` | kepler-active | 392.662 | L | raw-truth 0.87 vs 0.6 (1.45x); duration 4.02 vs 1.5 (2.68x); rotation 0.438 vs 0.05 (8.76x) | yes | - |  |
| 33 | KIC 3974043 | `kepler_active_v11` | kepler-active | 387.477 |  | raw-truth 0.89 vs 0.6 (1.48x); duration 3.47 vs 1.5 (2.31x); rotation 0.336 vs 0.05 (6.72x) | yes | - |  |
| 34 | KIC 5115642 | `kepler_active_v3` | kepler-active | 386.365 |  | duration 1.8 vs 1.5 (1.20x) | yes | - |  |
| 35 | KIC 6629456 | `kepler_active_v6` | kepler-active | 383.557 |  | duration 6.47 vs 1.5 (4.31x); rotation 0.172 vs 0.05 (3.44x) | yes | - |  |
| 36 | KIC 6611650 | `kepler_active_v11` | kepler-active | 383.160 |  | raw-truth 0.89 vs 0.6 (1.48x); duration 2.34 vs 1.5 (1.56x); rotation 0.104 vs 0.05 (2.08x) | yes | - |  |
| 37 | KIC 11391371 | `kepler_active_v5` | kepler-active | 379.161 |  | duration 4.91 vs 1.5 (3.27x); rotation 0.152 vs 0.05 (3.04x) | yes | - |  |
| 38 | KIC 8041566 | `kepler_active_v2` | kepler-active | 375.773 |  | duration 6.83 vs 1.5 (4.55x) | yes | auto-dispose |  |
| 39 | KIC 3328203 | `kepler_active_v3` | kepler-active | 375.256 |  | duration 2.63 vs 1.5 (1.75x) | yes | - |  |
| 40 | KIC 11714188 | `kepler_active_v6` | kepler-active | 374.567 |  | raw-truth 0.86 vs 0.6 (1.43x); duration 3.57 vs 1.5 (2.38x); rotation 0.184 vs 0.05 (3.68x) | yes | - |  |
| 41 | KIC 6464194 | `kepler_active_v10` | kepler-active | 374.421 |  | duration 3.67 vs 1.5 (2.45x); rotation 0.157 vs 0.05 (3.14x) | yes | - |  |
| 42 | KIC 12366495 | `kepler_active_v2` | kepler-active | 373.461 |  | raw-truth 0.94 vs 0.6 (1.57x); duration 1.69 vs 1.5 (1.13x) | yes | auto-dispose |  |
| 43 | KIC 5388018 | `kepler_active_v5` | kepler-active | 373.423 |  | duration 6.0 vs 1.5 (4.00x) | yes | auto-dispose |  |
| 44 | KIC 8676181 | `kepler_active_v5` | kepler-active | 373.385 |  | duration 20.68 vs 1.5 (13.79x) | yes | auto-dispose |  |
| 45 | KIC 11919894 | `kepler_active_v9` | kepler-active | 372.981 | L | duration 1.81 vs 1.5 (1.21x) | yes | - |  |
| 46 | KIC 12109935 | `kepler_active_v9` | kepler-active | 371.523 |  | duration 5.88 vs 1.5 (3.92x); rotation 0.136 vs 0.05 (2.72x) | yes | - |  |
| 47 | KIC 6708110 | `kepler_active_v10` | kepler-active | 371.374 |  | duration 7.26 vs 1.5 (4.84x); rotation 0.356 vs 0.05 (7.12x) | yes | - |  |
| 48 | KIC 7956132 | `kepler_active_v11` | kepler-active | 371.183 |  | raw-truth 0.91 vs 0.6 (1.52x); duration 3.43 vs 1.5 (2.29x); rotation 0.144 vs 0.05 (2.88x) | yes | - |  |
| 49 | KIC 11662518 | `kepler_active_v4` | kepler-active | 371.163 |  | duration 2.71 vs 1.5 (1.81x) | yes | - |  |
| 50 | KIC 4352328 | `kepler_active_v3` | kepler-active | 370.577 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 1.6 vs 1.5 (1.07x) | yes | - |  |
| 51 | KIC 12058817 | `kepler_active_v5` | kepler-active | 370.501 |  | duration 7.7 vs 1.5 (5.13x) | yes | auto-dispose |  |
| 52 | KIC 9405346 | `kepler_active_v1` | kepler-active | 368.823 | L | duration 3.63 vs 1.5 (2.42x) | yes | - |  |
| 53 | KIC 10924400 | `kepler_active_v3` | kepler-active | 368.466 |  | duration 1.66 vs 1.5 (1.11x) | no | auto-dispose |  |
| 54 | KIC 6876921 | `kepler_active_v3` | kepler-active | 367.584 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 6.74 vs 1.5 (4.49x); rotation 0.196 vs 0.05 (3.92x) | yes | - |  |
| 55 | KIC 5181964 | `kepler_active_v9` | kepler-active | 364.763 | L | duration 8.56 vs 1.5 (5.71x); rotation 0.123 vs 0.05 (2.46x) | yes | - |  |
| 56 | KIC 5115008 | `kepler_active_v2` | kepler-active | 363.221 |  | duration 5.84 vs 1.5 (3.89x); rotation 0.362 vs 0.05 (7.24x) | yes | - |  |
| 57 | KIC 7604050 | `kepler_active_v6` | kepler-active | 362.205 |  | duration 3.02 vs 1.5 (2.01x) | yes | - |  |
| 58 | KIC 9773176 | `kepler_active_v8` | kepler-active | 362.131 |  | raw-truth 0.9 vs 0.6 (1.50x); duration 2.64 vs 1.5 (1.76x); rotation 0.164 vs 0.05 (3.28x) | yes | - |  |
| 59 | KIC 8827519 | `kepler_active_v4` | kepler-active | 361.614 |  | raw-truth 0.73 vs 0.6 (1.22x); duration 3.93 vs 1.5 (2.62x); rotation 0.267 vs 0.05 (5.34x) | yes | - |  |
| 60 | KIC 10065429 | `kepler_active_v6` | kepler-active | 360.933 | L | raw-truth 0.87 vs 0.6 (1.45x); duration 2.36 vs 1.5 (1.57x); rotation 0.163 vs 0.05 (3.26x) | yes | auto-dispose |  |
| 61 | KIC 9764877 | `kepler_active_v4` | kepler-active | 360.050 |  | raw-truth 0.89 vs 0.6 (1.48x); duration 1.59 vs 1.5 (1.06x); rotation 0.137 vs 0.05 (2.74x) | yes | - |  |
| 62 | KIC 2309030 | `kepler_active_v4` | kepler-active | 359.720 |  | raw-truth 0.9 vs 0.6 (1.50x); duration 3.49 vs 1.5 (2.33x); rotation 0.222 vs 0.05 (4.44x) | yes | - |  |
| 63 | KIC 9786953 | `kepler_active_v8` | kepler-active | 357.197 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 3.09 vs 1.5 (2.06x); rotation 0.166 vs 0.05 (3.32x) | yes | - |  |
| 64 | KIC 10581256 | `kepler_active_v8` | kepler-active | 355.579 |  | duration 3.73 vs 1.5 (2.49x) | yes | auto-dispose |  |
| 65 | KIC 6349999 | `kepler_active_v7` | kepler-active | 354.926 |  | raw-truth 0.77 vs 0.6 (1.28x); duration 3.78 vs 1.5 (2.52x); rotation 0.348 vs 0.05 (6.96x) | yes | - |  |
| 66 | KIC 7674440 | `kepler_active_v11` | kepler-active | 354.389 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 2.85 vs 1.5 (1.90x); rotation 0.162 vs 0.05 (3.24x) | yes | - |  |
| 67 | KIC 12061895 | `kepler_active_v7` | kepler-active | 354.330 |  | duration 1.72 vs 1.5 (1.15x) | no | auto-dispose |  |
| 68 | KIC 7385442 | `kepler_active_v1` | kepler-active | 345.196 | L | raw-truth 0.91 vs 0.6 (1.52x); duration 6.22 vs 1.5 (4.15x) | yes | - |  |
| 69 | KIC 6528475 | `kepler_active_v9` | kepler-active | 341.324 |  | raw-truth 0.79 vs 0.6 (1.32x); duration 3.16 vs 1.5 (2.11x); rotation 0.251 vs 0.05 (5.02x) | yes | - |  |
| 70 | KIC 5105797 | `kepler_active_v2` | kepler-active | 340.111 |  | raw-truth 0.87 vs 0.6 (1.45x); duration 3.12 vs 1.5 (2.08x) | yes | - |  |
| 71 | KIC 6224216 | `kepler_active_v2` | kepler-active | 339.106 | L | duration 3.7 vs 1.5 (2.47x) | yes | - |  |
| 72 | KIC 8582224 | `kepler_active_v7` | kepler-active | 339.051 |  | raw-truth 0.92 vs 0.6 (1.53x); duration 3.52 vs 1.5 (2.35x); rotation 0.129 vs 0.05 (2.58x) | yes | - |  |
| 73 | KIC 11568152 | `kepler_active_v10` | kepler-active | 338.947 | L | duration 3.59 vs 1.5 (2.39x) | yes | - |  |
| 74 | KIC 11568152 | `regen_v1_kepler-active_kepler_active_targets_v10` | kepler-active | 338.947 | L | duration 3.59 vs 1.5 (2.39x) | yes | auto-dispose |  |
| 75 | KIC 12120933 | `kepler_active_v9` | kepler-active | 338.529 | L | duration 3.63 vs 1.5 (2.42x) | yes | - |  |
| 76 | KIC 12120933 | `regen_v1_kepler-active_kepler_active_targets_v9` | kepler-active | 338.529 | L | duration 5.15 vs 1.5 (3.43x) | yes | auto-dispose |  |
| 77 | KIC 7434544 | `kepler_active_v2` | kepler-active | 336.725 |  | raw-truth 0.86 vs 0.6 (1.43x); duration 4.35 vs 1.5 (2.90x); rotation 0.184 vs 0.05 (3.68x) | yes | - |  |
| 78 | KIC 10736868 | `kepler_active_v11` | kepler-active | 336.534 |  | raw-truth 0.9 vs 0.6 (1.50x); duration 1.84 vs 1.5 (1.23x); rotation 0.245 vs 0.05 (4.90x) | yes | - |  |
| 79 | KIC 10544691 | `kepler_active_v2` | kepler-active | 335.939 |  | raw-truth 0.82 vs 0.6 (1.37x); duration 3.43 vs 1.5 (2.29x); rotation 0.334 vs 0.05 (6.68x) | yes | - |  |
| 80 | KIC 2015025 | `kepler_active_v7` | kepler-active | 335.613 |  | duration 4.05 vs 1.5 (2.70x); rotation 0.131 vs 0.05 (2.62x) | yes | - |  |
| 81 | KIC 8740578 | `kepler_active_v6` | kepler-active | 334.622 |  | duration 1.73 vs 1.5 (1.15x) | no | - |  |
| 82 | KIC 10473452 | `kepler_active_v8` | kepler-active | 316.139 |  | raw-truth 0.9 vs 0.6 (1.50x); duration 3.24 vs 1.5 (2.16x); rotation 0.138 vs 0.05 (2.76x) | yes | - |  |
| 83 | KIC 5856143 | `kepler_active_v3` | kepler-active | 313.059 | L | raw-truth 0.9 vs 0.6 (1.50x); duration 6.53 vs 1.5 (4.35x) | yes | - |  |
| 84 | KIC 5856143 | `regen_v1_kepler-active_kepler_active_targets_v3` | kepler-active | 313.059 | L | raw-truth 0.9 vs 0.6 (1.50x); duration 5.29 vs 1.5 (3.53x) | yes | auto-dispose |  |
| 85 | KIC 2283541 | `kepler_active_v2` | kepler-active | 310.942 |  | duration 3.84 vs 1.5 (2.56x); rotation 0.183 vs 0.05 (3.66x) | yes | - |  |
| 86 | KIC 11197665 | `kepler_active_v11` | kepler-active | 308.462 |  | duration 2.62 vs 1.5 (1.75x); rotation 0.094 vs 0.05 (1.88x) | yes | - |  |
| 87 | KIC 4829624 | `kepler_active_v2` | kepler-active | 308.069 |  | duration 5.09 vs 1.5 (3.39x) | yes | - |  |
| 88 | KIC 7880628 | `kepler_active_v11` | kepler-active | 308.003 |  | raw-truth 0.85 vs 0.6 (1.42x); duration 7.99 vs 1.5 (5.33x); rotation 0.466 vs 0.05 (9.32x) | yes | - |  |
| 89 | KIC 4917145 | `kepler_active_v6` | kepler-active | 307.127 |  | raw-truth 0.9 vs 0.6 (1.50x); duration 2.99 vs 1.5 (1.99x); rotation 0.238 vs 0.05 (4.76x) | yes | - |  |
| 90 | KIC 11140181 | `kepler_active_v6` | kepler-active | 307.112 |  | raw-truth 0.66 vs 0.6 (1.10x); duration 6.37 vs 1.5 (4.25x) | yes | auto-dispose |  |
| 91 | KIC 8817303 | `kepler_active_v9` | kepler-active | 305.308 |  | raw-truth 0.89 vs 0.6 (1.48x); duration 5.57 vs 1.5 (3.71x); rotation 0.207 vs 0.05 (4.14x) | yes | - |  |
| 92 | KIC 7691089 | `kepler_active_v2` | kepler-active | 303.267 | L | duration 5.25 vs 1.5 (3.50x); rotation 0.167 vs 0.05 (3.34x) | yes | - |  |
| 93 | KIC 8738442 | `kepler_active_v5` | kepler-active | 301.447 |  | duration 5.02 vs 1.5 (3.35x); rotation 0.117 vs 0.05 (2.34x) | yes | - |  |
| 94 | KIC 5442808 | `kepler_active_v8` | kepler-active | 298.145 |  | raw-truth 0.89 vs 0.6 (1.48x); duration 3.22 vs 1.5 (2.15x); rotation 0.135 vs 0.05 (2.70x) | yes | - |  |
| 95 | KIC 5165799 | `kepler_active_v2` | kepler-active | 297.003 |  | raw-truth 0.75 vs 0.6 (1.25x); duration 3.34 vs 1.5 (2.23x); rotation 0.214 vs 0.05 (4.28x) | yes | - |  |
| 96 | KIC 5557151 | `kepler_active_v6` | kepler-active | 287.921 |  | raw-truth 0.85 vs 0.6 (1.42x); duration 4.38 vs 1.5 (2.92x); rotation 0.204 vs 0.05 (4.08x) | yes | - |  |
| 97 | KIC 5773784 | `kepler_active_v5` | kepler-active | 284.149 | L | duration 5.05 vs 1.5 (3.37x) | yes | - |  |
| 98 | KIC 7449924 | `kepler_active_v5` | kepler-active | 275.791 | L | raw-truth 0.84 vs 0.6 (1.40x); duration 6.4 vs 1.5 (4.27x); rotation 0.332 vs 0.05 (6.64x) | yes | - |  |
| 99 | KIC 6352940 | `kepler_active_v6` | kepler-active | 254.672 |  | raw-truth 0.94 vs 0.6 (1.57x); duration 3.26 vs 1.5 (2.17x) | yes | - |  |
| 100 | KIC 4912088 | `kepler_active_v8` | kepler-active | 218.561 |  | duration 4.57 vs 1.5 (3.05x) | yes | auto-dispose |  |
| 101 | KIC 9772971 | `kepler_active_v3` | kepler-active | 217.050 |  | raw-truth 0.89 vs 0.6 (1.48x); duration 2.85 vs 1.5 (1.90x); rotation 0.152 vs 0.05 (3.04x) | yes | - |  |
| 102 | KIC 2442551 | `kepler_active_v7` | kepler-active | 1.632 | L | duration 7.25 vs 1.5 (4.83x) | yes | - |  |
| 103 | KIC 2442551 | `regen_v1_kepler-active_kepler_active_targets_v7` | kepler-active | 1.632 | L | duration 1.58 vs 1.5 (1.05x) | no | auto-dispose |  |

### Standing-rule additions (RN 81 (ii); 11:26 PST 11-24)

These are later batches' MARGINAL rows, re-run the same way (`rerun66c.py --dry scratchpad/item66/dry66_kepler_survey_v45.json --dry scratchpad/item66/dry66_kepler_survey_v46.json`, cached data only, 17 quarter files each). They are appended rather than merged, so rows 1–103 keep their numbers. Both still auto-dispose.

| # | star | run | campaign | P (d) | SHEET_02 | fresh deciding vote(s) | fresh ≥1.2x | stored workup | MARK |
|---|---|---|---|---|---|---|---|---|---|
| 104 | KIC 7630200 | `kepler_survey_v45` | kepler-duotransit | 705.692 |  | raw-truth 0.92 vs 0.6 (1.53x); duration 3.75 vs 1.5 (2.50x); rotation 0.158 vs 0.05 (3.16x) | yes | - |  |
| 105 | KIC 9025922 | `kepler_survey_v46` | kepler-duotransit | 11.320 |  | duration 9.27 vs 1.5 (6.18x) | yes | - |  |

- **Row 104:** held back because its stored verdict gave no duration ratio ("duration not stated").
- **Row 105:** held back because its stored verdict is pixel-level OFF-TARGET at 2.01 px, which is under the 2.4 px the rule needs. The fresh battery calls it activity instead (duration 6.18x).
  - So an A here accepts the auto-close but not a mechanism. The off-target and activity readings disagree, and that is worth an L.

### Standing-rule additions, kepler_survey_v47 (13:53 PST 11-24)

| # | star | run | campaign | P (d) | SHEET_02 | fresh deciding vote(s) | fresh ≥1.2x | stored workup | MARK |
|---|---|---|---|---|---|---|---|---|---|
| 106 | KIC 8124682 | `kepler_survey_v47` | kepler-duotransit | 587.139 |  | duration 6.77 vs 1.5 (4.51x); rotation 0.099 vs 0.05 (1.98x) | yes | - |  |
| 107 | KIC 7032843 | `kepler_survey_v47` | kepler-duotransit | 599.297 |  | (not re-run) stored: fast path duration 2.20x ceiling | — | - |  |

- **Row 106:** MARGINAL because its stored verdict gave no duration ratio ("duration not stated"). Re-run on cached data (17 quarter files), it still auto-disposes.
- **Row 107:** it would have been ACCEPTED, but it is SKIPPED because it is on the integrity list `stale_archive_stages`. Under RN 81 (ii) any row on an integrity list is skipped and comes here.
  - Its archive check has a stage that could not run.
  - An A here accepts the auto-close with that stage still unrun.

### Standing-rule additions, kepler_survey_v48 (16:19 PST 11-24)

| # | star | run | campaign | P (d) | SHEET_02 | fresh deciding vote(s) | fresh ≥1.2x | stored workup | MARK |
|---|---|---|---|---|---|---|---|---|---|
| 108 | KIC 9389049 | `kepler_survey_v48` | kepler-duotransit | 467.390 |  | (not re-run) stored: fast path duration 4.5x ceiling (44.16 h vs 9.87 h) | — | - |  |

### RN 81 (d) re-class (Matt 22:48 PST 11-24: "deploy it" — report which ACCEPTED rows were STRONG on a block the fix now marks stale)

The stale-tests floor fix marks 9 already-ACCEPTED STRONG rows' workup blocks as stale. Each was re-run on cached data only (no network, ~4 s per star). **7 still class STRONG on fresh votes** and need nothing: KIC 4459448 v6, KIC 11862833 v9, KIC 7200980 v9, KIC 5961703 v5, KIC 6437993 kepler_active_v3, KIC 11973915 v7, KIC 9764192 kepler_active_v4. **The 2 below are MARGINAL on fresh votes.** Nothing is reversed: each stays fp-resolved as accepted until you mark it.

| # | star | run | campaign | P (d) | SHEET_02 | fresh deciding vote(s) | fresh ≥1.2x | stored workup | MARK |
|---|---|---|---|---|---|---|---|---|---|
| 109 | KIC 6963815 | `kepler_survey_v7` | kepler-duotransit | 599.480 |  | raw-truth 0.9 vs 0.6 (1.50x); duration 8.64 vs 1.5 (5.76x); rotation 0.229 vs 0.05 (4.58x) | yes, but escalates | auto-dispose (on-target activity) |  |
| 110 | KIC 6221818 | `kepler_survey_v7` | kepler-duotransit | 315.688 |  | duration 6.11 vs 1.5 (4.07x) | yes, but escalates | auto-dispose (on-target activity) |  |

- **Rows 109 and 110:** on fresh votes each battery would still call it activity, but it escalates instead of auto-disposing, because of one rule.
  - The rule: one unclosed structure was excluded as a truncated trend (KIC 6963815 at BKJD 936.659, KIC 6221818 at BKJD 1001.536), and no disposition may be auto-relabelled from a vote that exclusion could have strengthened.
  - So the accept stands on a vote the current battery would not auto-close on. An A keeps the accept; an R reopens the row as a candidate.
- KIC 6221818's stored rotation vote (0.071 vs 0.05, 1.42x) is now inconclusive (look-elsewhere), which leaves duration as its only strong vote.
