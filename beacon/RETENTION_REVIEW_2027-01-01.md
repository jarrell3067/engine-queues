# Retention — first review list for Matt (nothing is deleted)

Built 2027-01-01 18:42 PST by scratchpad/briefRETENTION/review_list.py (no light curve opened, no request, no file changed). The retention step is BUILT and SWITCHED OFF; its delete function is a stub that raises. No deletion before Matt's yes.

## Summary

- **The 2027-01-01 list:** 155 stars, 2,019 files, 0.81 GiB (measured over the 8,814 Kepler stars on disk, RETENTION_REVIEW_2027-01-01.csv sha256 ec0ef7857943). Every one is a CS1 star scored on ['2026-12-02'], 30 or more days ago, with its score stored, holding only long-cadence light curves, named by no protection rule.
- **The 2027-01-31 projection:** 5,910 stars, 81,064 files, 32.59 GiB (RETENTION_REVIEW_PROJECTION_2027-01-31.csv sha256 a491b3216c54): what the same rule lists on 01-31 if nothing is deleted before and no star gains protection. Stars scored after today are not in it.
- **Not listed, as of 2027-01-01:** protected 1,473 stars; CS1 scored but younger than 30 d 5,755; CS1 could-not-run 45; not CS1 1,386; non-Kepler files kept whole 2,620.
- **Thresholds in force** (beacon.decide): aperiodic S 34.6223, periodic P 60.7964. A star that crossed either is protected and cannot be on a list.
- **Plan's own odd rows, 01-01:** {"scored CS1 stars on disk in no CS1 day list": [], "CS1 ledger stars scored but with no Kepler file on disk": 0, "eligible stars with a file that is not a long-cadence light curve": []}

## Local bytes = AWS bytes (HEAD-only pass, analyst 18:01 PST 2027-01-01)

Measured over the 2,019 files of the 2027-01-01 list (155 stars), `scratchpad/briefRETENTION/head_pass_2027-01-01.json` (per file: `head_pass_2027-01-01.jsonl`), 2027-01-01 18:13 to 18:41; how it ended: complete.

- **Files asked:** 2,019 of 2,019; HTTP status {"200": 2019}; charged 0.
- **Same** (AWS length = local size and AWS ETag = the local file's md5, hashed during the pass): 2,019 files.
- **Mismatches** (length or md5 differs): **0**. Could not compare (not a pass): 0. Local file no longer the listed file: 0.
- **Stars with local = AWS on every file:** 155 of 155.
- One request at a time, at least 0.5 s apart, anonymous; read-only: no file was deleted, moved or fetched. What it shows: the copy AWS holds today is byte-for-byte the local copy, so a re-fetch would bring back the same bytes.

## Anything odd

Flags are for the walk-through; none of them is a protection rule. "Within 20% of a threshold" means S or P is at least 0.8 of its threshold (it did not cross). Ordinary things are columns, not flags: how many files a star has, and which doors fit its top event (the instrumental and variability doors fit many quiet stars).

The projection holds the stars scored up to and including 2027-01-01 (CS1 day 26, complete); the first list does not move with new days.

**2027-01-01 list:** 8 of 155 stars carry a flag: book drawer 7; within 20% of a threshold 1.
**2027-01-31 projection:** 276 of 5,910 stars carry a flag: book drawer 133; within 20% of a threshold 114; download errors on the scoring row 44.

Flagged stars on the 2027-01-01 list:

| KIC | S / threshold | P / threshold | book drawer | flag |
|---|---|---|---|---|
| 6221936 | 0.11 | 0.28 | rotational-spots | book drawer: rotational-spots |
| 8817885 | 0.09 | 0.78 | rotational-spots | book drawer: rotational-spots |
| 9093179 | 0.10 | 0.16 | rotational-spots | book drawer: rotational-spots |
| 9826119 | 0.10 | 0.25 | rotational-spots | book drawer: rotational-spots |
| 10121816 | 0.56 | 0.20 | rotational-spots | book drawer: rotational-spots |
| 10136743 | 0.15 | 0.65 | pulsator | book drawer: pulsator |
| 10903222 | 0.17 | 0.94 | survey-nothing-found | within 20% of a threshold |
| 11567254 | 0.23 | 0.23 | rotational-spots | book drawer: rotational-spots |

Projection stars within 20% of a threshold: 114. The 25 nearest:

| KIC | score date | S / threshold | P / threshold | book drawer |
|---|---|---|---|---|
| 2710357 | 2026-12-17 | 0.35 | 1.00 | survey-nothing-found |
| 3247616 | 2026-12-18 | 0.17 | 1.00 | survey-nothing-found |
| 2583001 | 2026-12-12 | 0.18 | 0.99 | survey-nothing-found |
| 4939281 | 2026-12-10 | 0.26 | 0.99 | survey-nothing-found |
| 10613466 | 2026-12-12 | 0.98 | 0.80 | survey-nothing-found |
| 10416123 | 2026-12-08 | 0.19 | 0.98 | pulsator |
| 9760907 | 2026-12-08 | 0.69 | 0.98 | survey-nothing-found |
| 8345505 | 2026-12-11 | 0.98 | 0.21 | survey-nothing-found |
| 9847243 | 2026-12-18 | 0.22 | 0.97 | survey-nothing-found |
| 5096523 | 2026-12-14 | 0.97 | 0.21 | survey-nothing-found |
| 6286707 | 2026-12-13 | 0.43 | 0.97 | survey-nothing-found |
| 3240316 | 2026-12-19 | 0.23 | 0.97 | survey-nothing-found |
| 6949204 | 2026-12-29 | 0.20 | 0.97 | survey-nothing-found |
| 5960484 | 2026-12-16 | 0.28 | 0.96 | survey-nothing-found |
| 4850499 | 2026-12-30 | 0.14 | 0.96 | survey-nothing-found |
| 9836130 | 2026-12-31 | 0.16 | 0.96 | survey-nothing-found |
| 8715052 | 2027-01-01 | 0.54 | 0.96 | survey-nothing-found |
| 10141219 | 2026-12-06 | 0.96 | 0.79 | survey-nothing-found |
| 10933196 | 2026-12-31 | 0.95 | 0.37 | survey-nothing-found |
| 7116962 | 2026-12-15 | 0.95 | 0.27 | survey-nothing-found |
| 10903222 | 2026-12-02 | 0.17 | 0.94 | survey-nothing-found |
| 4940251 | 2026-12-16 | 0.18 | 0.94 | survey-nothing-found |
| 5111820 | 2026-12-07 | 0.79 | 0.93 | survey-nothing-found |
| 4906853 | 2026-12-14 | 0.93 | 0.40 | survey-nothing-found |
| 11953224 | 2026-12-05 | 0.06 | 0.93 | survey-nothing-found |

## The 2027-01-31 projection by the day each star becomes eligible

| eligible on | scored on | stars | files | GiB | flagged |
|---|---|---|---|---|---|
| 2027-01-01 | 2026-12-02 | 155 | 2,019 | 0.81 | 8 |
| 2027-01-02 | 2026-12-03 | 291 | 3,943 | 1.58 | 10 |
| 2027-01-03 | 2026-12-04 | 293 | 4,122 | 1.66 | 8 |
| 2027-01-04 | 2026-12-05 | 279 | 3,796 | 1.52 | 11 |
| 2027-01-05 | 2026-12-06 | 196 | 2,623 | 1.05 | 10 |
| 2027-01-06 | 2026-12-07 | 290 | 4,152 | 1.67 | 12 |
| 2027-01-07 | 2026-12-08 | 103 | 1,475 | 0.59 | 6 |
| 2027-01-08 | 2026-12-09 | 193 | 2,588 | 1.04 | 6 |
| 2027-01-09 | 2026-12-10 | 291 | 4,059 | 1.63 | 8 |
| 2027-01-10 | 2026-12-11 | 270 | 3,569 | 1.44 | 18 |
| 2027-01-11 | 2026-12-12 | 277 | 3,824 | 1.54 | 14 |
| 2027-01-12 | 2026-12-13 | 289 | 3,762 | 1.51 | 21 |
| 2027-01-13 | 2026-12-14 | 289 | 3,890 | 1.57 | 11 |
| 2027-01-14 | 2026-12-15 | 291 | 3,990 | 1.60 | 9 |
| 2027-01-15 | 2026-12-16 | 292 | 3,974 | 1.60 | 14 |
| 2027-01-16 | 2026-12-17 | 286 | 3,973 | 1.61 | 14 |
| 2027-01-17 | 2026-12-18 | 284 | 4,025 | 1.61 | 20 |
| 2027-01-18 | 2026-12-19 | 260 | 3,595 | 1.44 | 19 |
| 2027-01-24 | 2026-12-25 | 167 | 2,161 | 0.87 | 21 |
| 2027-01-28 | 2026-12-29 | 230 | 3,139 | 1.26 | 6 |
| 2027-01-29 | 2026-12-30 | 294 | 4,143 | 1.66 | 5 |
| 2027-01-30 | 2026-12-31 | 291 | 4,025 | 1.62 | 12 |
| 2027-01-31 | 2027-01-01 | 299 | 4,217 | 1.69 | 13 |

## The 2027-01-01 list, one row per star

| KIC | class | scored | age (d) | files | MB | S | P | S / thr | P / thr | book drawer | identity | doors that fit | ledger line | local = AWS | odd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1571298 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 7.97 | 10.25 | 0.23 | 0.17 | survey-nothing-found | DOES-NOT-FIT |  | 10 | yes (18/18) |  |
| 1723919 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 5.63 | 8.69 | 0.16 | 0.14 | survey-nothing-found | DOES-NOT-FIT |  | 146 | yes (14/14) |  |
| 1995195 | CS1 scored, unprotected | 2026-12-02 | 30 | 12 | 5.3 | 3.66 | 15.13 | 0.11 | 0.25 | survey-nothing-found | DOES-NOT-FIT |  | 60 | yes (12/12) |  |
| 2298596 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 16.53 | 13.11 | 0.48 | 0.22 | survey-nothing-found | DOES-NOT-FIT | instrumental | 136 | yes (17/17) |  |
| 2424276 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 12.81 | 17.92 | 0.37 | 0.29 | survey-nothing-found | DOES-NOT-FIT |  | 107 | yes (17/17) |  |
| 2970484 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.3 | 3.54 | 13.47 | 0.10 | 0.22 | survey-nothing-found | DOES-NOT-FIT |  | 152 | yes (2/2) |  |
| 2984406 | CS1 scored, unprotected | 2026-12-02 | 30 | 5 | 1.8 | 3.86 | 15.63 | 0.11 | 0.26 | survey-nothing-found | DOES-NOT-FIT |  | 93 | yes (5/5) |  |
| 3116348 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 6.50 | 21.49 | 0.19 | 0.35 | survey-nothing-found | DOES-NOT-FIT | instrumental | 45 | yes (18/18) |  |
| 3231950 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 4.13 | 21.18 | 0.12 | 0.35 | survey-nothing-found | DOES-NOT-FIT | variability | 106 | yes (18/18) |  |
| 3432659 | CS1 scored, unprotected | 2026-12-02 | 30 | 7 | 2.5 | 4.06 | 16.80 | 0.12 | 0.28 | survey-nothing-found | DOES-NOT-FIT |  | 143 | yes (7/7) |  |
| 3627821 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 8.02 | 9.48 | 0.23 | 0.16 | survey-nothing-found | DOES-NOT-FIT |  | 75 | yes (17/17) |  |
| 3629991 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.57 | 22.27 | 0.19 | 0.37 | survey-nothing-found | DOES-NOT-FIT | instrumental | 102 | yes (17/17) |  |
| 3955106 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 11.30 | 9.02 | 0.33 | 0.15 | survey-nothing-found | DOES-NOT-FIT |  | 64 | yes (17/17) |  |
| 3956132 | CS1 scored, unprotected | 2026-12-02 | 30 | 16 | 6.9 | 5.15 | 6.19 | 0.15 | 0.10 | survey-nothing-found | DOES-NOT-FIT | instrumental | 115 | yes (16/16) |  |
| 4057018 | CS1 scored, unprotected | 2026-12-02 | 30 | 7 | 3.0 | 5.31 | 17.26 | 0.15 | 0.28 | survey-nothing-found | DOES-NOT-FIT |  | 4 | yes (7/7) |  |
| 4261028 | CS1 scored, unprotected | 2026-12-02 | 30 | 5 | 2.0 | 3.96 | 18.23 | 0.11 | 0.30 | survey-nothing-found | DOES-NOT-FIT |  | 3 | yes (5/5) |  |
| 4379414 | CS1 scored, unprotected | 2026-12-02 | 30 | 15 | 5.8 | 5.30 | 16.74 | 0.15 | 0.28 | survey-nothing-found | DOES-NOT-FIT | instrumental | 92 | yes (15/15) |  |
| 4814862 | CS1 scored, unprotected | 2026-12-02 | 30 | 13 | 5.5 | 8.54 | 10.10 | 0.25 | 0.17 | survey-nothing-found | DOES-NOT-FIT | instrumental | 49 | yes (13/13) |  |
| 4815288 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 2.57 | 14.28 | 0.07 | 0.23 | survey-nothing-found | DOES-NOT-FIT | variability | 31 | yes (1/1) |  |
| 4831668 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 9.14 | 6.92 | 0.26 | 0.11 | survey-nothing-found | DOES-NOT-FIT | instrumental | 72 | yes (17/17) |  |
| 4832862 | CS1 scored, unprotected | 2026-12-02 | 30 | 16 | 6.9 | 6.69 | 7.25 | 0.19 | 0.12 | survey-nothing-found | DOES-NOT-FIT | instrumental | 35 | yes (16/16) |  |
| 4953192 | CS1 scored, unprotected | 2026-12-02 | 30 | 4 | 1.1 | 3.71 | 11.50 | 0.11 | 0.19 | survey-nothing-found | DOES-NOT-FIT |  | 40 | yes (4/4) |  |
| 5090503 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 10.57 | 19.66 | 0.31 | 0.32 | survey-nothing-found | DOES-NOT-FIT |  | 1 | yes (18/18) |  |
| 5104568 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 5.7 | 13.21 | 19.44 | 0.38 | 0.32 | survey-nothing-found | DOES-NOT-FIT |  | 54 | yes (14/14) |  |
| 5213512 | CS1 scored, unprotected | 2026-12-02 | 30 | 8 | 3.0 | 3.76 | 14.21 | 0.11 | 0.23 | survey-nothing-found | DOES-NOT-FIT |  | 78 | yes (8/8) |  |
| 5282303 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 5.7 | 7.97 | 7.79 | 0.23 | 0.13 | survey-nothing-found | DOES-NOT-FIT | instrumental | 104 | yes (14/14) |  |
| 5340661 | CS1 scored, unprotected | 2026-12-02 | 30 | 13 | 5.5 | 6.04 | 10.77 | 0.17 | 0.18 | survey-nothing-found | DOES-NOT-FIT | instrumental | 123 | yes (13/13) |  |
| 5363792 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.49 | 8.05 | 0.19 | 0.13 | survey-nothing-found | DOES-NOT-FIT | instrumental | 27 | yes (17/17) |  |
| 5440574 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 11.47 | 7.70 | 0.33 | 0.13 | survey-nothing-found | DOES-NOT-FIT | instrumental | 85 | yes (17/17) |  |
| 5543902 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 5.7 | 7.16 | 11.56 | 0.21 | 0.19 | survey-nothing-found | DOES-NOT-FIT | instrumental | 101 | yes (14/14) |  |
| 5544153 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 4.19 | 5.61 | 0.12 | 0.09 | survey-nothing-found | DOES-NOT-FIT |  | 5 | yes (1/1) |  |
| 5601682 | CS1 scored, unprotected | 2026-12-02 | 30 | 13 | 5.5 | 5.61 | 33.54 | 0.16 | 0.55 | survey-nothing-found | DOES-NOT-FIT |  | 32 | yes (13/13) |  |
| 5645346 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.38 | 9.52 | 0.18 | 0.16 | survey-nothing-found | DOES-NOT-FIT | instrumental | 29 | yes (17/17) |  |
| 5685559 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 3.89 | 6.09 | 0.11 | 0.10 | survey-nothing-found | DOES-NOT-FIT |  | 57 | yes (1/1) |  |
| 5780233 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 8.58 | 7.75 | 0.25 | 0.13 | survey-nothing-found | DOES-NOT-FIT | instrumental | 25 | yes (14/14) |  |
| 5788666 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 7.50 | 37.68 | 0.22 | 0.62 | survey-nothing-found | DOES-NOT-FIT | variability | 37 | yes (17/17) |  |
| 5809633 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.49 | 42.22 | 0.16 | 0.69 | survey-nothing-found | DOES-NOT-FIT | variability | 113 | yes (17/17) |  |
| 5814087 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.27 | 10.43 | 0.18 | 0.17 | survey-nothing-found | DOES-NOT-FIT | instrumental | 114 | yes (17/17) |  |
| 5893963 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 10.04 | 9.80 | 0.29 | 0.16 | survey-nothing-found | DOES-NOT-FIT | instrumental | 116 | yes (17/17) |  |
| 6105216 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 3.27 | 6.93 | 0.09 | 0.11 | survey-nothing-found | DOES-NOT-FIT |  | 127 | yes (2/2) |  |
| 6122185 | CS1 scored, unprotected | 2026-12-02 | 30 | 12 | 5.3 | 13.04 | 8.44 | 0.38 | 0.14 | survey-nothing-found | DOES-NOT-FIT | instrumental | 128 | yes (12/12) |  |
| 6185856 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 3.14 | 5.17 | 0.09 | 0.08 | survey-nothing-found | DOES-NOT-FIT |  | 17 | yes (2/2) |  |
| 6207890 | CS1 scored, unprotected | 2026-12-02 | 30 | 16 | 6.9 | 5.60 | 8.49 | 0.16 | 0.14 | survey-nothing-found | DOES-NOT-FIT | instrumental | 147 | yes (16/16) |  |
| 6221936 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 1.0 | 3.67 | 17.28 | 0.11 | 0.28 | rotational-spots | KNOWN-TAGGED-ONLY |  | 51 | yes (2/2) | book drawer: rotational-spots |
| 6222624 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 8.02 | 34.96 | 0.23 | 0.57 | survey-nothing-found | DOES-NOT-FIT | variability | 89 | yes (17/17) |  |
| 6308686 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.07 | 7.03 | 0.15 | 0.12 | survey-nothing-found | DOES-NOT-FIT | instrumental | 43 | yes (17/17) |  |
| 6310885 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.97 | 11.76 | 0.20 | 0.19 | survey-nothing-found | DOES-NOT-FIT | instrumental | 24 | yes (17/17) |  |
| 6346713 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 5.6 | 14.89 | 27.06 | 0.43 | 0.45 | survey-nothing-found | DOES-NOT-FIT | instrumental | 6 | yes (14/14) |  |
| 6359052 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.46 | 17.72 | 0.19 | 0.29 | survey-nothing-found | DOES-NOT-FIT | variability | 111 | yes (17/17) |  |
| 6386066 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.08 | 7.70 | 0.18 | 0.13 | survey-nothing-found | DOES-NOT-FIT | instrumental | 80 | yes (17/17) |  |
| 6460414 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.3 | 2.38 | 17.05 | 0.07 | 0.28 | survey-nothing-found | DOES-NOT-FIT |  | 139 | yes (2/2) |  |
| 6526648 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 7.62 | 5.92 | 0.22 | 0.10 | survey-nothing-found | DOES-NOT-FIT | instrumental | 134 | yes (14/14) |  |
| 6527858 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 19.62 | 9.80 | 0.57 | 0.16 | survey-nothing-found | DOES-NOT-FIT | instrumental | 109 | yes (17/17) |  |
| 6528820 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 7.19 | 8.71 | 0.21 | 0.14 | survey-nothing-found | DOES-NOT-FIT |  | 34 | yes (17/17) |  |
| 6548168 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 10.53 | 11.36 | 0.30 | 0.19 | survey-nothing-found | DOES-NOT-FIT | instrumental | 36 | yes (17/17) |  |
| 6761672 | CS1 scored, unprotected | 2026-12-02 | 30 | 8 | 3.0 | 4.73 | 24.60 | 0.14 | 0.40 | survey-nothing-found | DOES-NOT-FIT |  | 61 | yes (8/8) |  |
| 6779480 | CS1 scored, unprotected | 2026-12-02 | 30 | 15 | 6.5 | 11.78 | 7.77 | 0.34 | 0.13 | survey-nothing-found | DOES-NOT-FIT | instrumental | 59 | yes (15/15) |  |
| 6782175 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 4.97 | 9.61 | 0.14 | 0.16 | survey-nothing-found | DOES-NOT-FIT |  | 2 | yes (17/17) |  |
| 6863065 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 1.88 | 16.65 | 0.05 | 0.27 | survey-nothing-found | DOES-NOT-FIT |  | 156 | yes (1/1) |  |
| 6948566 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.93 | 6.60 | 0.17 | 0.11 | survey-nothing-found | DOES-NOT-FIT | instrumental | 67 | yes (17/17) |  |
| 6957093 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 5.44 | 16.81 | 0.16 | 0.28 | survey-nothing-found | DOES-NOT-FIT |  | 9 | yes (14/14) |  |
| 7121872 | CS1 scored, unprotected | 2026-12-02 | 30 | 6 | 2.1 | 4.75 | 20.01 | 0.14 | 0.33 | survey-nothing-found | DOES-NOT-FIT |  | 155 | yes (6/6) |  |
| 7132155 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 10.96 | 17.29 | 0.32 | 0.28 | survey-nothing-found | DOES-NOT-FIT | instrumental | 53 | yes (17/17) |  |
| 7183734 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.25 | 8.62 | 0.15 | 0.14 | survey-nothing-found | DOES-NOT-FIT |  | 140 | yes (17/17) |  |
| 7203861 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.31 | 40.32 | 0.15 | 0.66 | survey-nothing-found | DOES-NOT-FIT | variability | 79 | yes (17/17) |  |
| 7271524 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 18.32 | 11.19 | 0.53 | 0.18 | survey-nothing-found | DOES-NOT-FIT | instrumental | 65 | yes (17/17) |  |
| 7284644 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 1.0 | 3.34 | 5.53 | 0.10 | 0.09 | survey-nothing-found | DOES-NOT-FIT |  | 117 | yes (2/2) |  |
| 7287850 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 9.42 | 47.55 | 0.27 | 0.78 | survey-nothing-found | DOES-NOT-FIT | instrumental | 7 | yes (18/18) |  |
| 7303973 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.56 | 18.34 | 0.16 | 0.30 | survey-nothing-found | DOES-NOT-FIT | instrumental | 121 | yes (17/17) |  |
| 7369511 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.23 | 12.95 | 0.18 | 0.21 | survey-nothing-found | DOES-NOT-FIT | instrumental | 11 | yes (17/17) |  |
| 7377099 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 19.47 | 11.84 | 0.56 | 0.19 | survey-nothing-found | DOES-NOT-FIT | instrumental | 23 | yes (17/17) |  |
| 7501658 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 15.78 | 10.65 | 0.46 | 0.18 | survey-nothing-found | DOES-NOT-FIT | instrumental | 97 | yes (17/17) |  |
| 7530847 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 6.10 | 8.53 | 0.18 | 0.14 | survey-nothing-found | DOES-NOT-FIT |  | 70 | yes (18/18) |  |
| 7592000 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 4.95 | 26.99 | 0.14 | 0.44 | survey-nothing-found | DOES-NOT-FIT |  | 142 | yes (18/18) |  |
| 7609508 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 9.65 | 14.11 | 0.28 | 0.23 | survey-nothing-found | DOES-NOT-FIT |  | 22 | yes (18/18) |  |
| 7621212 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 11.45 | 9.15 | 0.33 | 0.15 | survey-nothing-found | DOES-NOT-FIT | instrumental | 138 | yes (17/17) |  |
| 7670201 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 5.30 | 7.17 | 0.15 | 0.12 | survey-nothing-found | DOES-NOT-FIT | instrumental | 131 | yes (1/1) |  |
| 7685829 | CS1 scored, unprotected | 2026-12-02 | 30 | 9 | 3.5 | 4.29 | 17.06 | 0.12 | 0.28 | survey-nothing-found | DOES-NOT-FIT |  | 19 | yes (9/9) |  |
| 7686266 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 3.40 | 8.93 | 0.10 | 0.15 | survey-nothing-found | DOES-NOT-FIT |  | 8 | yes (1/1) |  |
| 7691834 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 8.52 | 13.37 | 0.25 | 0.22 | survey-nothing-found | DOES-NOT-FIT | instrumental | 119 | yes (14/14) |  |
| 7779043 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.24 | 23.54 | 0.15 | 0.39 | survey-nothing-found | DOES-NOT-FIT |  | 103 | yes (17/17) |  |
| 7801748 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 7.61 | 22.78 | 0.22 | 0.37 | survey-nothing-found | DOES-NOT-FIT |  | 124 | yes (17/17) |  |
| 7802094 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.04 | 16.75 | 0.15 | 0.28 | survey-nothing-found | DOES-NOT-FIT | instrumental | 12 | yes (17/17) |  |
| 7888196 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.6 | 3.56 | 9.75 | 0.10 | 0.16 | survey-nothing-found | DOES-NOT-FIT |  | 149 | yes (2/2) |  |
| 7973177 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 8.61 | 20.40 | 0.25 | 0.34 | survey-nothing-found | DOES-NOT-FIT |  | 16 | yes (2/2) |  |
| 7979438 | CS1 scored, unprotected | 2026-12-02 | 30 | 5 | 2.0 | 3.92 | 19.85 | 0.11 | 0.33 | survey-nothing-found | DOES-NOT-FIT |  | 38 | yes (5/5) |  |
| 8006999 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 5.61 | 16.09 | 0.16 | 0.26 | survey-nothing-found | DOES-NOT-FIT | instrumental/variability | 153 | yes (14/14) |  |
| 8124523 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 4.37 | 30.73 | 0.13 | 0.51 | survey-nothing-found | DOES-NOT-FIT | variability | 13 | yes (18/18) |  |
| 8174600 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 10.28 | 18.65 | 0.30 | 0.31 | survey-nothing-found | DOES-NOT-FIT |  | 63 | yes (14/14) |  |
| 8263520 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 3.13 | 6.08 | 0.09 | 0.10 | survey-nothing-found | DOES-NOT-FIT |  | 39 | yes (1/1) |  |
| 8283993 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 3.56 | 10.33 | 0.10 | 0.17 | survey-nothing-found | DOES-NOT-FIT |  | 133 | yes (1/1) |  |
| 8329725 | CS1 scored, unprotected | 2026-12-02 | 30 | 3 | 1.4 | 4.40 | 12.18 | 0.13 | 0.20 | survey-nothing-found | DOES-NOT-FIT |  | 77 | yes (3/3) |  |
| 8331633 | CS1 scored, unprotected | 2026-12-02 | 30 | 3 | 1.4 | 4.82 | 8.27 | 0.14 | 0.14 | survey-nothing-found | DOES-NOT-FIT |  | 81 | yes (3/3) |  |
| 8363095 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.23 | 25.04 | 0.15 | 0.41 | survey-nothing-found | DOES-NOT-FIT | instrumental | 94 | yes (17/17) |  |
| 8443863 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 9.24 | 10.78 | 0.27 | 0.18 | survey-nothing-found | DOES-NOT-FIT | instrumental | 15 | yes (17/17) |  |
| 8445025 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.20 | 9.50 | 0.15 | 0.16 | survey-nothing-found | DOES-NOT-FIT | instrumental | 126 | yes (17/17) |  |
| 8488026 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 10.54 | 12.00 | 0.30 | 0.20 | survey-nothing-found | DOES-NOT-FIT |  | 28 | yes (17/17) |  |
| 8517717 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 8.84 | 15.02 | 0.26 | 0.25 | survey-nothing-found | DOES-NOT-FIT |  | 100 | yes (17/17) |  |
| 8555389 | CS1 scored, unprotected | 2026-12-02 | 30 | 8 | 3.4 | 6.74 | 6.61 | 0.19 | 0.11 | survey-nothing-found | DOES-NOT-FIT |  | 158 | yes (8/8) |  |
| 8623829 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 4.97 | 12.58 | 0.14 | 0.21 | survey-nothing-found | DOES-NOT-FIT |  | 110 | yes (18/18) |  |
| 8740382 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 13.56 | 32.22 | 0.39 | 0.53 | survey-nothing-found | DOES-NOT-FIT |  | 105 | yes (17/17) |  |
| 8817885 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 3.26 | 47.58 | 0.09 | 0.78 | rotational-spots | KNOWN-TAGGED-ONLY | variability | 62 | yes (17/17) | book drawer: rotational-spots |
| 8891878 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 11.53 | 11.76 | 0.33 | 0.19 | survey-nothing-found | DOES-NOT-FIT | instrumental | 66 | yes (17/17) |  |
| 9085734 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 12.31 | 18.09 | 0.36 | 0.30 | survey-nothing-found | DOES-NOT-FIT |  | 71 | yes (17/17) |  |
| 9092483 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 13.38 | 11.43 | 0.39 | 0.19 | survey-nothing-found | DOES-NOT-FIT | instrumental | 157 | yes (17/17) |  |
| 9093179 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 3.46 | 9.54 | 0.10 | 0.16 | rotational-spots | KNOWN-TAGGED-ONLY |  | 159 | yes (2/2) | book drawer: rotational-spots |
| 9141503 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.43 | 6.04 | 0.19 | 0.10 | survey-nothing-found | DOES-NOT-FIT | instrumental | 76 | yes (17/17) |  |
| 9158778 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 3.95 | 29.06 | 0.11 | 0.48 | survey-nothing-found | DOES-NOT-FIT |  | 141 | yes (18/18) |  |
| 9219983 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 6.94 | 10.15 | 0.20 | 0.17 | survey-nothing-found | DOES-NOT-FIT |  | 144 | yes (18/18) |  |
| 9267482 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 8.54 | 7.10 | 0.25 | 0.12 | survey-nothing-found | DOES-NOT-FIT |  | 132 | yes (17/17) |  |
| 9452312 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 8.24 | 6.72 | 0.24 | 0.11 | survey-nothing-found | DOES-NOT-FIT |  | 20 | yes (17/17) |  |
| 9452343 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 4.65 | 5.47 | 0.13 | 0.09 | survey-nothing-found | DOES-NOT-FIT |  | 46 | yes (2/2) |  |
| 9452906 | CS1 scored, unprotected | 2026-12-02 | 30 | 16 | 6.9 | 10.51 | 9.12 | 0.30 | 0.15 | survey-nothing-found | DOES-NOT-FIT | instrumental | 150 | yes (16/16) |  |
| 9471175 | CS1 scored, unprotected | 2026-12-02 | 30 | 6 | 2.5 | 4.62 | 10.20 | 0.13 | 0.17 | survey-nothing-found | DOES-NOT-FIT |  | 122 | yes (6/6) |  |
| 9576128 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.12 | 15.86 | 0.18 | 0.26 | survey-nothing-found | DOES-NOT-FIT | instrumental | 118 | yes (17/17) |  |
| 9589140 | CS1 scored, unprotected | 2026-12-02 | 30 | 6 | 1.8 | 3.67 | 23.70 | 0.11 | 0.39 | survey-nothing-found | DOES-NOT-FIT |  | 68 | yes (6/6) |  |
| 9667121 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 3.54 | 6.11 | 0.10 | 0.10 | survey-nothing-found | DOES-NOT-FIT |  | 55 | yes (2/2) |  |
| 9717424 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 3.20 | 5.10 | 0.09 | 0.08 | survey-nothing-found | DOES-NOT-FIT |  | 99 | yes (2/2) |  |
| 9777536 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 5.09 | 17.81 | 0.15 | 0.29 | survey-nothing-found | DOES-NOT-FIT |  | 84 | yes (18/18) |  |
| 9826119 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.6 | 3.33 | 15.43 | 0.10 | 0.25 | rotational-spots | KNOWN-TAGGED-ONLY |  | 91 | yes (2/2) | book drawer: rotational-spots |
| 9836939 | CS1 scored, unprotected | 2026-12-02 | 30 | 16 | 6.9 | 6.55 | 16.60 | 0.19 | 0.27 | survey-nothing-found | DOES-NOT-FIT | variability | 98 | yes (16/16) |  |
| 9837055 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.9 | 2.85 | 20.41 | 0.08 | 0.34 | survey-nothing-found | DOES-NOT-FIT | variability | 48 | yes (2/2) |  |
| 9899239 | CS1 scored, unprotected | 2026-12-02 | 30 | 5 | 1.8 | 3.80 | 20.07 | 0.11 | 0.33 | survey-nothing-found | DOES-NOT-FIT |  | 14 | yes (5/5) |  |
| 10032601 | CS1 scored, unprotected | 2026-12-02 | 30 | 11 | 4.6 | 5.43 | 6.23 | 0.16 | 0.10 | survey-nothing-found | DOES-NOT-FIT | instrumental | 73 | yes (11/11) |  |
| 10121816 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 19.34 | 12.37 | 0.56 | 0.20 | rotational-spots | KNOWN-TAGGED-ONLY | instrumental | 129 | yes (17/17) | book drawer: rotational-spots |
| 10136743 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 5.20 | 39.23 | 0.15 | 0.65 | pulsator | KNOWN-TAGGED-ONLY | variability | 18 | yes (18/18) | book drawer: pulsator |
| 10291535 | CS1 scored, unprotected | 2026-12-02 | 30 | 15 | 5.8 | 7.35 | 17.71 | 0.21 | 0.29 | survey-nothing-found | DOES-NOT-FIT | instrumental | 154 | yes (15/15) |  |
| 10334421 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 11.23 | 9.27 | 0.32 | 0.15 | survey-nothing-found | DOES-NOT-FIT | instrumental | 82 | yes (17/17) |  |
| 10341423 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 4.37 | 23.44 | 0.13 | 0.39 | survey-nothing-found | DOES-NOT-FIT |  | 26 | yes (18/18) |  |
| 10386182 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.46 | 6.35 | 0.16 | 0.10 | survey-nothing-found | DOES-NOT-FIT |  | 86 | yes (17/17) |  |
| 10448599 | CS1 scored, unprotected | 2026-12-02 | 30 | 2 | 0.6 | 4.85 | 20.20 | 0.14 | 0.33 | survey-nothing-found | DOES-NOT-FIT |  | 148 | yes (2/2) |  |
| 10453617 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 16.20 | 10.42 | 0.47 | 0.17 | survey-nothing-found | DOES-NOT-FIT | instrumental | 87 | yes (17/17) |  |
| 10464278 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 9.31 | 36.25 | 0.27 | 0.60 | survey-nothing-found | DOES-NOT-FIT | instrumental/variability | 33 | yes (17/17) |  |
| 10546544 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 5.7 | 11.40 | 19.12 | 0.33 | 0.31 | survey-nothing-found | DOES-NOT-FIT | instrumental | 120 | yes (14/14) |  |
| 10666824 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.27 | 11.61 | 0.15 | 0.19 | survey-nothing-found | DOES-NOT-FIT |  | 52 | yes (17/17) |  |
| 10671375 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.09 | 7.56 | 0.18 | 0.12 | survey-nothing-found | DOES-NOT-FIT | instrumental | 130 | yes (17/17) |  |
| 10797777 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 11.35 | 28.02 | 0.33 | 0.46 | survey-nothing-found | DOES-NOT-FIT | variability | 95 | yes (17/17) |  |
| 10809571 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 5.7 | 4.80 | 6.86 | 0.14 | 0.11 | survey-nothing-found | DOES-NOT-FIT |  | 50 | yes (14/14) |  |
| 10903222 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.90 | 57.21 | 0.17 | 0.94 | survey-nothing-found | DOES-NOT-FIT | variability | 135 | yes (17/17) | within 20% of a threshold |
| 10922979 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 5.60 | 24.75 | 0.16 | 0.41 | survey-nothing-found | DOES-NOT-FIT | instrumental | 58 | yes (18/18) |  |
| 11234949 | CS1 scored, unprotected | 2026-12-02 | 30 | 15 | 5.7 | 8.22 | 23.89 | 0.24 | 0.39 | survey-nothing-found | DOES-NOT-FIT | variability | 112 | yes (15/15) |  |
| 11464030 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.63 | 10.34 | 0.16 | 0.17 | survey-nothing-found | DOES-NOT-FIT | instrumental | 88 | yes (17/17) |  |
| 11513244 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.27 | 22.06 | 0.15 | 0.36 | survey-nothing-found | DOES-NOT-FIT | instrumental | 145 | yes (17/17) |  |
| 11514808 | CS1 scored, unprotected | 2026-12-02 | 30 | 14 | 6.0 | 10.65 | 6.21 | 0.31 | 0.10 | survey-nothing-found | DOES-NOT-FIT | instrumental | 90 | yes (14/14) |  |
| 11551698 | CS1 scored, unprotected | 2026-12-02 | 30 | 11 | 4.5 | 5.64 | 20.00 | 0.16 | 0.33 | survey-nothing-found | DOES-NOT-FIT | instrumental | 74 | yes (11/11) |  |
| 11567254 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 7.88 | 13.81 | 0.23 | 0.23 | rotational-spots | KNOWN-TAGGED-ONLY |  | 42 | yes (18/18) | book drawer: rotational-spots |
| 11653212 | CS1 scored, unprotected | 2026-12-02 | 30 | 1 | 0.5 | 2.63 | 17.31 | 0.08 | 0.28 | survey-nothing-found | DOES-NOT-FIT | variability | 69 | yes (1/1) |  |
| 11725401 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 9.14 | 30.27 | 0.26 | 0.50 | survey-nothing-found | DOES-NOT-FIT |  | 21 | yes (18/18) |  |
| 11775132 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 5.25 | 6.92 | 0.15 | 0.11 | survey-nothing-found | DOES-NOT-FIT | instrumental | 56 | yes (17/17) |  |
| 12108703 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 4.34 | 7.09 | 0.13 | 0.12 | survey-nothing-found | DOES-NOT-FIT |  | 137 | yes (17/17) |  |
| 12204302 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.31 | 18.89 | 0.18 | 0.31 | survey-nothing-found | DOES-NOT-FIT | instrumental | 108 | yes (17/17) |  |
| 12303554 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 6.71 | 18.12 | 0.19 | 0.30 | survey-nothing-found | DOES-NOT-FIT | variability | 96 | yes (17/17) |  |
| 12470433 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 8.73 | 9.46 | 0.25 | 0.16 | survey-nothing-found | DOES-NOT-FIT |  | 30 | yes (17/17) |  |
| 12554714 | CS1 scored, unprotected | 2026-12-02 | 30 | 18 | 7.2 | 13.88 | 9.19 | 0.40 | 0.15 | survey-nothing-found | DOES-NOT-FIT | instrumental | 41 | yes (18/18) |  |
| 12885439 | CS1 scored, unprotected | 2026-12-02 | 30 | 17 | 7.1 | 4.58 | 7.41 | 0.13 | 0.12 | survey-nothing-found | DOES-NOT-FIT |  | 44 | yes (17/17) |  |

Why each is listed (the same for all 155): CS1 scored it on 2026-12-02 (30 d before 2027-01-01; window 30 d), score stored, only long-cadence files, named by no protection rule.
