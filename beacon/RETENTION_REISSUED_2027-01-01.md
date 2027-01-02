# Retention — the first list RE-ISSUED after steps 1 to 4 (nothing is deleted yet)

Built 2027-01-01 20:16 PST by scratchpad/briefRETENTION/reissue.py (read-only, no request). Matt, chat 19:40 PT 2027-01-01, relayed in ANALYST_AUTO_RULINGS 19:43: "Yes, queue 1-5 in order". This is the posting the ruling asks for before step 5. **Step 5, the deletion, has NOT been run: the delete function is still the stub that raises.**

## Counts

- **Walked list:** 155 stars, 2,019 files.
- **Re-issued list:** 154 stars, 2,002 files, 0.81 GiB (866,154,240 bytes); day list `results/retention/auto/2027-01-01_reissue/AUTO_LIST.jsonl` sha256 a8aae7ec088c; `RETENTION_REISSUED_2027-01-01.csv` sha256 abcecdcf4f8b.
- **Removed (1):** KIC 10903222 (near miss: S or P at least 0.80 of its threshold in a survey ledger).
- **Added:** 0 (the list differs from the walked list only by removals).
- Every listed star's files are the files the walked list and the HEAD pass named: yes.
- **STOP conditions found:** 0 (none).

## Steps 1 to 3: the three new protection rules (beacon/retention.py, tests first)

Measured over the Kepler stars on disk, by a fresh `beacon.retention.plan` (a star can be named by several rules):

| rule | stars it names on disk | of the walked 155 |
|---|---|---|
| near miss: S or P at least 0.80 of its threshold in a survey ledger | 554 | 1 |
| download errors on the scoring row, not re-scored yet | 45 | 0 |
| book: eclipsing-binary drawer (EB self-close rule in shadow mode) | 26 | 0 |

- The 2027-01-31 projection with the three rules in force: 5,752 stars, 78,704 files, 31.65 GiB (before them, at the day-26 close: 5,910 stars, 81,064 files, 32.59 GiB).
- Step 2: the error-row stars stay protected until a later scored CS1 row without download errors exists for them; how and when they are re-scored is the Beacon analyst's.
- Step 3 names the eclipsing-binary drawer only. The 7 walked-list stars in the rotational-spots and pulsator drawers are still listed.

## Step 4: the 27 short stars

Measured over the 27 walked-list stars holding 1 to 4 files, `scratchpad/briefRETENTION/short_stars_2027-01-01.json` (local AWS manifest, sha256 27f638853bfe; no request): **0 scoring gaps**. For every one of the 27 the AWS manifest lists exactly as many long-cadence files as Beacon holds and as its score used. The same holds for the other 128 walked-list stars (0 gaps). These are stars Kepler observed for one to four quarters only.

| KIC | long-cadence files in the AWS manifest | held | segments the score used | cadences scored | scoring gap |
|---|---|---|---|---|---|
| 2970484 | 2 | 2 | 2 | 2,115 | none |
| 4815288 | 1 | 1 | 1 | 4,491 | none |
| 4953192 | 4 | 4 | 4 | 10,537 | none |
| 5544153 | 1 | 1 | 1 | 4,495 | none |
| 5685559 | 1 | 1 | 1 | 4,313 | none |
| 6105216 | 2 | 2 | 2 | 8,422 | none |
| 6185856 | 2 | 2 | 2 | 8,422 | none |
| 6221936 | 2 | 2 | 2 | 8,927 | none |
| 6460414 | 2 | 2 | 2 | 2,115 | none |
| 6863065 | 1 | 1 | 1 | 4,313 | none |
| 7284644 | 2 | 2 | 2 | 8,927 | none |
| 7670201 | 1 | 1 | 1 | 4,491 | none |
| 7686266 | 1 | 1 | 1 | 4,495 | none |
| 7888196 | 2 | 2 | 2 | 4,890 | none |
| 7973177 | 2 | 2 | 2 | 8,422 | none |
| 8263520 | 1 | 1 | 1 | 4,538 | none |
| 8283993 | 1 | 1 | 1 | 4,491 | none |
| 8329725 | 3 | 3 | 3 | 13,236 | none |
| 8331633 | 3 | 3 | 3 | 13,236 | none |
| 9093179 | 2 | 2 | 2 | 8,903 | none |
| 9452343 | 2 | 2 | 2 | 8,422 | none |
| 9667121 | 2 | 2 | 2 | 8,422 | none |
| 9717424 | 2 | 2 | 2 | 8,387 | none |
| 9826119 | 2 | 2 | 2 | 4,890 | none |
| 9837055 | 2 | 2 | 2 | 8,804 | none |
| 10448599 | 2 | 2 | 2 | 5,833 | none |
| 11653212 | 1 | 1 | 1 | 4,703 | none |

## The re-issued list, one row per star

| KIC | scored | files | MB | S / thr | P / thr | book drawer | manifest / held / scored | local = AWS | odd |
|---|---|---|---|---|---|---|---|---|---|
| 1571298 | 2026-12-02 | 18 | 7.2 | 0.230 | 0.169 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 1723919 | 2026-12-02 | 14 | 6.0 | 0.162 | 0.143 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 1995195 | 2026-12-02 | 12 | 5.3 | 0.106 | 0.249 | survey-nothing-found | 12 / 12 / 12 | yes (12/12) |  |
| 2298596 | 2026-12-02 | 17 | 7.1 | 0.478 | 0.216 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 2424276 | 2026-12-02 | 17 | 7.1 | 0.370 | 0.295 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 2970484 | 2026-12-02 | 2 | 0.3 | 0.102 | 0.222 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 2984406 | 2026-12-02 | 5 | 1.8 | 0.111 | 0.257 | survey-nothing-found | 5 / 5 / 5 | yes (5/5) |  |
| 3116348 | 2026-12-02 | 18 | 7.2 | 0.188 | 0.353 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 3231950 | 2026-12-02 | 18 | 7.2 | 0.119 | 0.348 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 3432659 | 2026-12-02 | 7 | 2.5 | 0.117 | 0.276 | survey-nothing-found | 7 / 7 / 7 | yes (7/7) |  |
| 3627821 | 2026-12-02 | 17 | 7.1 | 0.232 | 0.156 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 3629991 | 2026-12-02 | 17 | 7.1 | 0.190 | 0.366 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 3955106 | 2026-12-02 | 17 | 7.1 | 0.326 | 0.148 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 3956132 | 2026-12-02 | 16 | 6.9 | 0.149 | 0.102 | survey-nothing-found | 16 / 16 / 16 | yes (16/16) |  |
| 4057018 | 2026-12-02 | 7 | 3.0 | 0.153 | 0.284 | survey-nothing-found | 7 / 7 / 7 | yes (7/7) |  |
| 4261028 | 2026-12-02 | 5 | 2.0 | 0.114 | 0.300 | survey-nothing-found | 5 / 5 / 5 | yes (5/5) |  |
| 4379414 | 2026-12-02 | 15 | 5.8 | 0.153 | 0.275 | survey-nothing-found | 15 / 15 / 15 | yes (15/15) |  |
| 4814862 | 2026-12-02 | 13 | 5.5 | 0.247 | 0.166 | survey-nothing-found | 13 / 13 / 13 | yes (13/13) |  |
| 4815288 | 2026-12-02 | 1 | 0.5 | 0.074 | 0.235 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 4831668 | 2026-12-02 | 17 | 7.1 | 0.264 | 0.114 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 4832862 | 2026-12-02 | 16 | 6.9 | 0.193 | 0.119 | survey-nothing-found | 16 / 16 / 16 | yes (16/16) |  |
| 4953192 | 2026-12-02 | 4 | 1.1 | 0.107 | 0.189 | survey-nothing-found | 4 / 4 / 4 | yes (4/4) |  |
| 5090503 | 2026-12-02 | 18 | 7.2 | 0.305 | 0.323 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 5104568 | 2026-12-02 | 14 | 5.7 | 0.382 | 0.320 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 5213512 | 2026-12-02 | 8 | 3.0 | 0.109 | 0.234 | survey-nothing-found | 8 / 8 / 8 | yes (8/8) |  |
| 5282303 | 2026-12-02 | 14 | 5.7 | 0.230 | 0.128 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 5340661 | 2026-12-02 | 13 | 5.5 | 0.174 | 0.177 | survey-nothing-found | 13 / 13 / 13 | yes (13/13) |  |
| 5363792 | 2026-12-02 | 17 | 7.1 | 0.187 | 0.132 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 5440574 | 2026-12-02 | 17 | 7.1 | 0.331 | 0.127 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 5543902 | 2026-12-02 | 14 | 5.7 | 0.207 | 0.190 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 5544153 | 2026-12-02 | 1 | 0.5 | 0.121 | 0.092 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 5601682 | 2026-12-02 | 13 | 5.5 | 0.162 | 0.552 | survey-nothing-found | 13 / 13 / 13 | yes (13/13) |  |
| 5645346 | 2026-12-02 | 17 | 7.1 | 0.184 | 0.157 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 5685559 | 2026-12-02 | 1 | 0.5 | 0.112 | 0.100 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 5780233 | 2026-12-02 | 14 | 6.0 | 0.248 | 0.127 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 5788666 | 2026-12-02 | 17 | 7.1 | 0.217 | 0.620 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 5809633 | 2026-12-02 | 17 | 7.1 | 0.159 | 0.695 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 5814087 | 2026-12-02 | 17 | 7.1 | 0.181 | 0.172 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 5893963 | 2026-12-02 | 17 | 7.1 | 0.290 | 0.161 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6105216 | 2026-12-02 | 2 | 0.9 | 0.094 | 0.114 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 6122185 | 2026-12-02 | 12 | 5.3 | 0.377 | 0.139 | survey-nothing-found | 12 / 12 / 12 | yes (12/12) |  |
| 6185856 | 2026-12-02 | 2 | 0.9 | 0.091 | 0.085 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 6207890 | 2026-12-02 | 16 | 6.9 | 0.162 | 0.140 | survey-nothing-found | 16 / 16 / 16 | yes (16/16) |  |
| 6221936 | 2026-12-02 | 2 | 1.0 | 0.106 | 0.284 | rotational-spots | 2 / 2 / 2 | yes (2/2) | book drawer: rotational-spots |
| 6222624 | 2026-12-02 | 17 | 7.1 | 0.232 | 0.575 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6308686 | 2026-12-02 | 17 | 7.1 | 0.146 | 0.116 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6310885 | 2026-12-02 | 17 | 7.1 | 0.201 | 0.193 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6346713 | 2026-12-02 | 14 | 5.6 | 0.430 | 0.445 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 6359052 | 2026-12-02 | 17 | 7.1 | 0.187 | 0.291 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6386066 | 2026-12-02 | 17 | 7.1 | 0.176 | 0.127 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6460414 | 2026-12-02 | 2 | 0.3 | 0.069 | 0.280 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 6526648 | 2026-12-02 | 14 | 6.0 | 0.220 | 0.097 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 6527858 | 2026-12-02 | 17 | 7.1 | 0.567 | 0.161 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6528820 | 2026-12-02 | 17 | 7.1 | 0.208 | 0.143 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6548168 | 2026-12-02 | 17 | 7.1 | 0.304 | 0.187 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6761672 | 2026-12-02 | 8 | 3.0 | 0.137 | 0.405 | survey-nothing-found | 8 / 8 / 8 | yes (8/8) |  |
| 6779480 | 2026-12-02 | 15 | 6.5 | 0.340 | 0.128 | survey-nothing-found | 15 / 15 / 15 | yes (15/15) |  |
| 6782175 | 2026-12-02 | 17 | 7.1 | 0.144 | 0.158 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6863065 | 2026-12-02 | 1 | 0.5 | 0.054 | 0.274 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 6948566 | 2026-12-02 | 17 | 7.1 | 0.171 | 0.109 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 6957093 | 2026-12-02 | 14 | 6.0 | 0.157 | 0.277 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 7121872 | 2026-12-02 | 6 | 2.1 | 0.137 | 0.329 | survey-nothing-found | 6 / 6 / 6 | yes (6/6) |  |
| 7132155 | 2026-12-02 | 17 | 7.1 | 0.317 | 0.284 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7183734 | 2026-12-02 | 17 | 7.1 | 0.152 | 0.142 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7203861 | 2026-12-02 | 17 | 7.1 | 0.153 | 0.663 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7271524 | 2026-12-02 | 17 | 7.1 | 0.529 | 0.184 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7284644 | 2026-12-02 | 2 | 1.0 | 0.097 | 0.091 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 7287850 | 2026-12-02 | 18 | 7.2 | 0.272 | 0.782 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 7303973 | 2026-12-02 | 17 | 7.1 | 0.161 | 0.302 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7369511 | 2026-12-02 | 17 | 7.1 | 0.180 | 0.213 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7377099 | 2026-12-02 | 17 | 7.1 | 0.562 | 0.195 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7501658 | 2026-12-02 | 17 | 7.1 | 0.456 | 0.175 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7530847 | 2026-12-02 | 18 | 7.2 | 0.176 | 0.140 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 7592000 | 2026-12-02 | 18 | 7.2 | 0.143 | 0.444 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 7609508 | 2026-12-02 | 18 | 7.2 | 0.279 | 0.232 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 7621212 | 2026-12-02 | 17 | 7.1 | 0.331 | 0.151 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7670201 | 2026-12-02 | 1 | 0.5 | 0.153 | 0.118 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 7685829 | 2026-12-02 | 9 | 3.5 | 0.124 | 0.281 | survey-nothing-found | 9 / 9 / 9 | yes (9/9) |  |
| 7686266 | 2026-12-02 | 1 | 0.5 | 0.098 | 0.147 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 7691834 | 2026-12-02 | 14 | 6.0 | 0.246 | 0.220 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 7779043 | 2026-12-02 | 17 | 7.1 | 0.151 | 0.387 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7801748 | 2026-12-02 | 17 | 7.1 | 0.220 | 0.375 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7802094 | 2026-12-02 | 17 | 7.1 | 0.145 | 0.276 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 7888196 | 2026-12-02 | 2 | 0.6 | 0.103 | 0.160 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 7973177 | 2026-12-02 | 2 | 0.9 | 0.249 | 0.336 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 7979438 | 2026-12-02 | 5 | 2.0 | 0.113 | 0.327 | survey-nothing-found | 5 / 5 / 5 | yes (5/5) |  |
| 8006999 | 2026-12-02 | 14 | 6.0 | 0.162 | 0.265 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 8124523 | 2026-12-02 | 18 | 7.2 | 0.126 | 0.506 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 8174600 | 2026-12-02 | 14 | 6.0 | 0.297 | 0.307 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 8263520 | 2026-12-02 | 1 | 0.5 | 0.090 | 0.100 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 8283993 | 2026-12-02 | 1 | 0.5 | 0.103 | 0.170 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 8329725 | 2026-12-02 | 3 | 1.4 | 0.127 | 0.200 | survey-nothing-found | 3 / 3 / 3 | yes (3/3) |  |
| 8331633 | 2026-12-02 | 3 | 1.4 | 0.139 | 0.136 | survey-nothing-found | 3 / 3 / 3 | yes (3/3) |  |
| 8363095 | 2026-12-02 | 17 | 7.1 | 0.151 | 0.412 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 8443863 | 2026-12-02 | 17 | 7.1 | 0.267 | 0.177 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 8445025 | 2026-12-02 | 17 | 7.1 | 0.150 | 0.156 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 8488026 | 2026-12-02 | 17 | 7.1 | 0.305 | 0.197 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 8517717 | 2026-12-02 | 17 | 7.1 | 0.255 | 0.247 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 8555389 | 2026-12-02 | 8 | 3.4 | 0.195 | 0.109 | survey-nothing-found | 8 / 8 / 8 | yes (8/8) |  |
| 8623829 | 2026-12-02 | 18 | 7.2 | 0.143 | 0.207 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 8740382 | 2026-12-02 | 17 | 7.1 | 0.392 | 0.530 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 8817885 | 2026-12-02 | 17 | 7.1 | 0.094 | 0.783 | rotational-spots | 17 / 17 / 17 | yes (17/17) | book drawer: rotational-spots |
| 8891878 | 2026-12-02 | 17 | 7.1 | 0.333 | 0.193 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 9085734 | 2026-12-02 | 17 | 7.1 | 0.356 | 0.298 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 9092483 | 2026-12-02 | 17 | 7.1 | 0.386 | 0.188 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 9093179 | 2026-12-02 | 2 | 0.9 | 0.100 | 0.157 | rotational-spots | 2 / 2 / 2 | yes (2/2) | book drawer: rotational-spots |
| 9141503 | 2026-12-02 | 17 | 7.1 | 0.186 | 0.099 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 9158778 | 2026-12-02 | 18 | 7.2 | 0.114 | 0.478 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 9219983 | 2026-12-02 | 18 | 7.2 | 0.201 | 0.167 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 9267482 | 2026-12-02 | 17 | 7.1 | 0.247 | 0.117 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 9452312 | 2026-12-02 | 17 | 7.1 | 0.238 | 0.111 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 9452343 | 2026-12-02 | 2 | 0.9 | 0.134 | 0.090 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 9452906 | 2026-12-02 | 16 | 6.9 | 0.303 | 0.150 | survey-nothing-found | 16 / 16 / 16 | yes (16/16) |  |
| 9471175 | 2026-12-02 | 6 | 2.5 | 0.133 | 0.168 | survey-nothing-found | 6 / 6 / 6 | yes (6/6) |  |
| 9576128 | 2026-12-02 | 17 | 7.1 | 0.177 | 0.261 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 9589140 | 2026-12-02 | 6 | 1.8 | 0.106 | 0.390 | survey-nothing-found | 6 / 6 / 6 | yes (6/6) |  |
| 9667121 | 2026-12-02 | 2 | 0.9 | 0.102 | 0.101 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 9717424 | 2026-12-02 | 2 | 0.9 | 0.092 | 0.084 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 9777536 | 2026-12-02 | 18 | 7.2 | 0.147 | 0.293 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 9826119 | 2026-12-02 | 2 | 0.6 | 0.096 | 0.254 | rotational-spots | 2 / 2 / 2 | yes (2/2) | book drawer: rotational-spots |
| 9836939 | 2026-12-02 | 16 | 6.9 | 0.189 | 0.273 | survey-nothing-found | 16 / 16 / 16 | yes (16/16) |  |
| 9837055 | 2026-12-02 | 2 | 0.9 | 0.082 | 0.336 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 9899239 | 2026-12-02 | 5 | 1.8 | 0.110 | 0.330 | survey-nothing-found | 5 / 5 / 5 | yes (5/5) |  |
| 10032601 | 2026-12-02 | 11 | 4.6 | 0.157 | 0.102 | survey-nothing-found | 11 / 11 / 11 | yes (11/11) |  |
| 10121816 | 2026-12-02 | 17 | 7.1 | 0.559 | 0.204 | rotational-spots | 17 / 17 / 17 | yes (17/17) | book drawer: rotational-spots |
| 10136743 | 2026-12-02 | 18 | 7.2 | 0.150 | 0.645 | pulsator | 18 / 18 / 18 | yes (18/18) | book drawer: pulsator |
| 10291535 | 2026-12-02 | 15 | 5.8 | 0.212 | 0.291 | survey-nothing-found | 15 / 15 / 15 | yes (15/15) |  |
| 10334421 | 2026-12-02 | 17 | 7.1 | 0.324 | 0.153 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 10341423 | 2026-12-02 | 18 | 7.2 | 0.126 | 0.385 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 10386182 | 2026-12-02 | 17 | 7.1 | 0.158 | 0.104 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 10448599 | 2026-12-02 | 2 | 0.6 | 0.140 | 0.332 | survey-nothing-found | 2 / 2 / 2 | yes (2/2) |  |
| 10453617 | 2026-12-02 | 17 | 7.1 | 0.468 | 0.171 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 10464278 | 2026-12-02 | 17 | 7.1 | 0.269 | 0.596 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 10546544 | 2026-12-02 | 14 | 5.7 | 0.329 | 0.315 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 10666824 | 2026-12-02 | 17 | 7.1 | 0.152 | 0.191 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 10671375 | 2026-12-02 | 17 | 7.1 | 0.176 | 0.124 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 10797777 | 2026-12-02 | 17 | 7.1 | 0.328 | 0.461 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 10809571 | 2026-12-02 | 14 | 5.7 | 0.139 | 0.113 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 10922979 | 2026-12-02 | 18 | 7.2 | 0.162 | 0.407 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 11234949 | 2026-12-02 | 15 | 5.7 | 0.237 | 0.393 | survey-nothing-found | 15 / 15 / 15 | yes (15/15) |  |
| 11464030 | 2026-12-02 | 17 | 7.1 | 0.163 | 0.170 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 11513244 | 2026-12-02 | 17 | 7.1 | 0.152 | 0.363 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 11514808 | 2026-12-02 | 14 | 6.0 | 0.308 | 0.102 | survey-nothing-found | 14 / 14 / 14 | yes (14/14) |  |
| 11551698 | 2026-12-02 | 11 | 4.5 | 0.163 | 0.329 | survey-nothing-found | 11 / 11 / 11 | yes (11/11) |  |
| 11567254 | 2026-12-02 | 18 | 7.2 | 0.228 | 0.227 | rotational-spots | 18 / 18 / 18 | yes (18/18) | book drawer: rotational-spots |
| 11653212 | 2026-12-02 | 1 | 0.5 | 0.076 | 0.285 | survey-nothing-found | 1 / 1 / 1 | yes (1/1) |  |
| 11725401 | 2026-12-02 | 18 | 7.2 | 0.264 | 0.498 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 11775132 | 2026-12-02 | 17 | 7.1 | 0.152 | 0.114 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 12108703 | 2026-12-02 | 17 | 7.1 | 0.125 | 0.117 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 12204302 | 2026-12-02 | 17 | 7.1 | 0.182 | 0.311 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 12303554 | 2026-12-02 | 17 | 7.1 | 0.194 | 0.298 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 12470433 | 2026-12-02 | 17 | 7.1 | 0.252 | 0.156 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
| 12554714 | 2026-12-02 | 18 | 7.2 | 0.401 | 0.151 | survey-nothing-found | 18 / 18 / 18 | yes (18/18) |  |
| 12885439 | 2026-12-02 | 17 | 7.1 | 0.132 | 0.122 | survey-nothing-found | 17 / 17 / 17 | yes (17/17) |  |
