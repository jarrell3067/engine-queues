# RN 81 audit — the 78c "margin" (Code 08:13 PST 11-24)

Asked by the analyst at 07:50 PST 11-24: audit the 78c rows accepted on 11-23 plus the 26 then pending, list every row whose STRONG class came from the raw-truth pseudo-margin or from any other vote without a true value/threshold ratio, count them, and re-class them on the real evidence.

**Population.** 474 rows: the 446 written by `apply66.jsonl` on 11-23 (that is 439 ACCEPT + 7 SHEET02-A; the "439" in the ruling leaves out the SHEET02-A seven), plus the 28 pending in v40–v44.
- Measured against `results/coverage.csv` at sha 635fd3c32d76d966 (mtime 2026-11-24 07:22:33), commit 91c3a0d7.
- Scripts: `scratchpad/item66/audit81m.py` (votes), `audit81r.py` (rows), `cmp78c.py` (old vs patched classifier). All three are read-only.

## Which 78c quotients are real

The 78c rule makes a row STRONG when a strong supports-activity vote has |value|/|threshold| ≥ 1.2. That quotient is only a margin when `value` is the quantity the test compares to `threshold`.

| vote (strong, supports-activity) | votes | real ratio? |
|---|---|---|
| duration, value vs 1.5 | 87 | yes |
| raw-truth "barely dilutes", value vs 0.6 | 45 | yes |
| rotation, dur_frac vs 0.05 | 36 | yes |
| flare-artifact, median ratio vs 1.0 | 5 | yes |
| **raw-truth PDC-INJECTED, value r_sp vs 0.3** | **24** | **no**. This vote is decided by a COUNT (events absent or inverted in raw SAP > events confirmed, and at least half of them). The count sits behind a gate \|r_sp−1\| > 0.3. So \|r_sp\|/0.3 measures nothing the test compared. |
| **raw-truth, value vs 2.0** | **1** | **no**. 2.0 is the v1 cut that the v3 recalibration retired (the ratio is now bounded near 1). See finding 2 for why `stale_tests` did not flag it. |

Fast-path rows (309: duration × ceiling ≥ 1.44) and off-target rows (pixel median ≥ 2.4 px) are real ratios, so they are not affected.

## Count

- **13 rows (10 stars) had a STRONG class that rested only on a pseudo-margin vote.** Every other workup-door row with a solid vote has at least one real ratio ≥ 1.2.
- Of these, **3 applied rows were accepted BECAUSE of it**. Their standing_note quotes the pseudo-margin as the deciding evidence:
  - KIC 10728719 / kepler_survey_v9
  - KIC 11193107 / kepler_active_v2
  - KIC 7131359 / kepler_survey_v39
- **9 applied rows (5 stars: TIC 298164374, 370955883, 409858786, 421911620, plus TIC 409858786/survey_v5) carry the same pseudo-margin but were accepted under the whole-campaign tess-mdwarf ruling** ("campaign accepted whole"). Their acceptance did not use the quotient, and their notes do not quote it.
- **1 was pending: KIC 3640967.** It was already handled by the 07:50 label ruling (below).
- **None of the 26 clean pending rows, and none of v45's 6, rests on a pseudo-margin**, so all 32 were applied (see the apply record).

## Re-class on the real evidence

| row | real evidence | 78c as written | note |
|---|---|---|---|
| KIC 7131359 / v39 | PDC-INJECTED **3/3** events, gate \|r_sp−1\|/0.3 = 5.97 | MARGINAL (no ratio vote) | Strong *instrumental* evidence. It is labelled "on-target activity". |
| KIC 10728719 / v9 | PDC-INJECTED **1/1** (single event), gate 7.77; duration 6.61x but **stale** (duration recalibrated since) | MARGINAL | Single event; no current ratio vote. |
| KIC 11193107 / kepler_active_v2 | raw-truth v1 reading 4.82 against the retired 2.0 cut; duration 3.43x but **stale** | MARGINAL | No current, valid strong vote at all. |
| TIC 298164374 (2 regen rows) | PDC-INJECTED 2/3, gate 1.87 | MARGINAL | Accepted under the campaign-whole rule. Labelled activity. |
| TIC 370955883 (2 regen rows) | PDC-INJECTED **2/4**: the minimum that passes (n_inj ≥ n_tot//2 and n_inj > n_conf), gate 41.2 | MARGINAL | Campaign-whole. Labelled activity. |
| TIC 409858786 (2 regen rows) | PDC-INJECTED 3/4, gate 5.53 | MARGINAL | Campaign-whole. Labelled activity. |
| TIC 409858786 / survey_v5 | PDC-INJECTED 1/1, gate 6.73; duration 4.15x **stale** | MARGINAL | Campaign-whole. Labelled activity. |
| TIC 421911620 (2 regen rows) | PDC-INJECTED **2/2**, gate 11.07 | MARGINAL | Campaign-whole. Labelled activity. |

**No record was changed by this audit.** The 3 STRONG-dependent rows and the 9 campaign-whole rows are graded (standing final), so any move needs Matt's name. Proposals are in RULING_NEEDED, RN 81 addendum 5.

## Findings

1. **Every one of these 12 graded rows is labelled "on-target activity (workup battery)" while its deciding vote measured PDC injection.** That is the same mislabel the 07:50 ruling corrected on KIC 3640967.
2. **`workup.stale_tests` misses an unscoped recalibration when a later one is mission-scoped.** raw-truth is at v5 with `applies_to_missions: ('K2',)`. `_applies` checks only the CURRENT entry's scope, so a Kepler or TESS block stamped v1 (or with no stamp) is never flagged, even though the v3 re-cut (2.0 → 0.6, all missions) happened after it. KIC 11193107 is the measured instance. This is a fingerprinted-module fix (`dipper/workup.py`: suite + truth gate, deploy between batches). It is not drafted yet.
3. **The 78c classifier is corrected for the standing rule (RN 81 (ii))** in `scratchpad/item66/dry66_run.py`. The pre-audit copy is kept as `.pre_rn81audit`.
   - PDC-INJECTED now reads "count vote, no ratio" and cannot make a row STRONG.
   - A raw-truth threshold other than the current activity cut counts as stale.
   - Old vs patched over all 474 rows: **12 change STRONG → MARGINAL**, exactly the 12 above, and nothing else moves.

## Done at 08:02–08:09 inside the Code-placed STOP_SURVEY window

This was a ruled write; the loop stopped at 08:02:14 from the stop file and was kickstarted at 08:09:16 without -k.

- **32 accepts written, 0 refused** (`scratchpad/item66/apply81.jsonl`): v40 5, v41 9, v42 5, v43 2, v44 5 (the 26), plus v45 6 under the standing rule.
  - v45's seventh auto-close, KIC 7630200, is MARGINAL ("duration not stated") and goes to the sheet.
  - Skipped: KIC 8364115 (RN 81 (iii); also on identity_contradictions + stale_archive_stages) and KIC 3640967 (relabelled instead).
  - Coverage after: 9852 rows; fp-resolved 1333; auto-closed-pending 162.
- **KIC 3640967** went through `dipper supersede`, then `dipper resolve --disposition instrumental`.
  - It is now FALSE POSITIVE — instrumental systematics artifact (manual review), fp-resolved.
  - The prior verdict is kept in verdict_history.
  - Its bundle is in archive/false_positives/kic3640967 (public_record_match False, no KOI name in the note).

## Standing 78c, kepler_survey_v46 — done inside the Code-placed STOP_SURVEY window (written 11:21 PST 11-24)

- v46 finished 10:52:12 (50/50 ok). Stop file 10:52:30. The loop reported stopped at 11:17:18, after `dipper next` had picked the v47 targets.
- **5 accepts written, 0 refused** (`scratchpad/item66/apply81.jsonl`):
  - KIC 6945803, 11086906, 12646518, 5952853, 12885505.
  - All five are on the fast path: duration 1.50x–4.10x the ceiling (needs ≥1.44x).
  - All five are now fp-resolved.
- **MARGINAL, to the sheet:** KIC 9025922, off-target median 2.01 px, vector mean 2.03 px. The cut is 2.0 and accepting needs ≥2.4. It stays auto-closed-pending.
- The integrity lists hold 39 targets. None of the v46 auto-closes was skipped for being on one.
- Coverage after: 9902 rows; fp-resolved 1339; auto-closed-pending 162.
- Kickstarted (no -k) at 11:20:25. kepler_survey_v47 running at 11:20:27.
- Sheet rows from the standing rule: KIC 7630200 (v45) and KIC 9025922 (v46) re-run on cached data 11:25 PST 11-24; both still auto-dispose; appended to SHEET_66c as rows 104-105.

## Standing 78c, kepler_survey_v47 — done inside the Code-placed STOP_SURVEY window (written 13:53 PST 11-24)

- v47 finished 13:36:27 (50/50 ok). Stop file 13:36. The loop reported stopped at 13:51:21, after `dipper next` had picked the v48 targets.
- **4 accepts written, 0 refused:**
  - KIC 7676737, 2718924 and 7517705 on the fast path: duration 4.40x, 3.90x and 3.50x the ceiling.
  - KIC 12317979 on raw-truth: 0.98 vs 0.6, i.e. 1.63x.
  - All four are now fp-resolved.
- **Skipped (integrity list `stale_archive_stages`):** KIC 7032843, which would have been accepted (fast path 2.20x). Sheet row 107.
- **MARGINAL:** KIC 8124682 ("duration not stated"). The cached battery re-run still auto-disposes it: duration 4.51x, rotation 1.98x. Sheet row 106.
- Coverage after: 9952 rows; fp-resolved 1344; auto-closed-pending 164.
- Kickstarted (no -k) at 13:52:52. kepler_survey_v48 running at 13:52:54.

## Standing 78c, kepler_survey_v48 — done inside the Code-placed STOP_SURVEY window (written 16:19 PST 11-24)

- v48 finished at 16:16:45, 50/50 ok. The stop file went in at 15:52 and the loop reported stopped at 16:16:45.
- Dry run: 5 ACCEPT rows, no MARGINAL rows. Coverage sha 6fb8c90ccd932e3b, mtime 16:13:09.
- **4 accepts written at 16:17:28, 0 refused:**
  - KIC 4456616, 5700025, 9942951 and 11463577, all on the fast path.
  - Their durations were 4.30x, 2.50x, 2.60x and 2.80x the ceiling.
  - All four are now fp-resolved.
- **Skipped (integrity list `stale_archive_stages`):** KIC 9389049. It would have been accepted (fast path 4.5x). Sheet row 108.
- **MARGINAL:** none.
- Coverage after: 10002 rows; fp-resolved 1348; auto-closed-pending 165.
- Kickstarted (no -k) at 16:18:38. The loop restarted at 16:18:40 as pid 47944. v49 is the 6th and last batch today, followed by the daily-cap wait and deploy63.sh.

## Standing 78c, kepler_survey_v49 — done inside the Code-placed STOP_SURVEY window (written 19:05 PST 11-24)

- v49 finished at 19:03:07: 49/50 ok, 1 error-retryable (KIC 8232306, MAST RemoteServiceError). The stop file went in at 17:52 and the loop reported stopped at 19:03:07.
- Coverage held all 50 v49 rows: 43 null, 4 auto-closed-pending, 2 candidate, 1 error. Sha a789f7acfc758464, mtime 18:54:29. The last star was null.
- **4 accepts written at 19:05, 0 refused:**
  - KIC 8736607 and 10121268 on the fast path: duration 3.40x and 2.70x.
  - KIC 7733925 on duration: 2.88 vs 1.5, i.e. 1.92x.
  - KIC 3735720 on raw-truth: 0.93 vs 0.6, i.e. 1.55x.
  - All four are now fp-resolved.
- **Skipped:** none. **MARGINAL:** none. No new sheet rows.
- Coverage after: 10052 rows; fp-resolved 1352; auto-closed-pending 165.
- **Not kickstarted.** The MAST error row triggers the item 52 amendment 1 hold, so STOP_SURVEY stays in place. After 1 h, two probes about 5 min apart must each answer within 60 s. Then the line "MAST BACK — resuming" goes to the top of CODE_STATUS, STOP_SURVEY is removed and the loop is kickstarted without -k. The daily cap is 6/6, so the loop then waits on the cap.
