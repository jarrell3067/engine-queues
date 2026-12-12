# REPORT — item 64: morning stop on the Mini

**Steps 1–4 DONE (11-23, Matt's "go item 64").** Restart test READY; STOP_SURVEY left in place.

| step | result (times from `date` on the Mini) |
|---|---|
| 1 stop | STOP_SURVEY 09:32; loop pid gone (`launchctl list`: surveyloop `-`); kepler_survey_v39 50/50, 0 error rows. Chrome present on the Mini. |
| 2a deploy | item 63's 4 dipper/ modules (cabinet, integrity, serve, targets) + 4 hermetic tests, and the ADDENDUM's batches/day 2→6 in surveyloop.py (`CAPS_RULED` cites Matt 2026-11-23 09:32), test_ev_surveyloop's cap pin, RUN_STEPS caps line. Pre-swap copies in `scratchpad/item63/pre_swap/` and `scratchpad/item64/pre_swap_*`. |
| 2b suite | `tests/run_suite.sh` from 10:05 (`scratchpad/suite/item64b_2026-11-23T10-05-09`): 190 files, **186 passed, 4 failed**, dipper/ integrity clean, browser files RAN (headless Chrome). The 4, each fixed in the test or its input with the reason written beside the fix, then re-run alone on the Mini (`scratchpad/item64/rerun_*.log`), **all PASS → 190/190, 0 failed**: (i) test_rn69_cap_resume — fixtures were built on a cap of 2; pin 2 for the resume logic it tests. (ii) test_fg_board — ITEM 64's sub-steps were numbered `1.`–`4.`, which the board parses as queue items; relabelled `1)`–`4)`, wording unchanged. (iii) test_item48_one_board — a cold /status now answers 503 "still computing" (item 63's contract, pinned by test_item63_status_bg S5); poll through 503 under the same 300 s ceiling. (iv) test_item50_board_icon — favicon.ico and apple-touch-icon.png re-encode to different BYTES on the arm64 Mini (Pillow's zlib-ng is CPU-dependent; the files were built on the x86_64 MacBook) with **identical decoded pixels in every frame** (`scratchpad/item64/iconpx.py`); the check now compares pixels and reports bytes. brandicon.py untouched. |
| 2c gate | `dipper checkpoint` 10:59: **passed 189af0f19e39** (key unchanged; no fingerprinted module moved), 192/192, 0 differences. |
| 2d restart | `launchctl stop`/`start com.dipper.serve` 10:59:55; new pid 24757. 8788 = 200 at 11:01; 8787 /status 503 "still computing" until the cold body landed at 11:07:54 (~6.5 min), then 200; GET / 200 in 0.04 s. After `touch` of v39's CSV: /status 200 in 2.1 s, then 0.04 s. Board shows "Mac mini #1 — Matt's Mac mini (Mac14,3, arm64) · board built here" and the Memory row. orphan bundles unexplained **0**; integrity 6 (DEPLOY predicted 3 at 23:26 11-22; the board has moved since — 2 of the 6 are the RN 79a identity flags). kepler-active pool: `dipper pools --campaign kepler-active` now reaches McQuillan+2014 via vizier.cfa.harvard.edu and derives **862 (Δ +0)** — nothing to write; the 05:55 COULD-NOT-RUN attempt predates the deploy. |
| 2e commit | edae1a29, pushed from the Mini. |
| 3 RN 78a | 11:09:34 the 3 error rows (2 error-retryable, 1 error-permanent) moved to results/kepler_survey_v36/survey_results_rn78a_errors_2026-11-23T11-09-34.csv (53 = 50 + 3, conserved; restore = append back). v36 recorded command run once (one stream, cache-first loader; read_done skipped 49): **status ok** at 11:14 — BLS P = 713.506 d, depth 0.19%, power 2344, 0 detector dips, outside the 90% contour, known_match none (2026-11-23). It is a FOLD-RECOVERED candidate with no detector events, so the workup battery cannot run; it ESCALATED DIRECTLY with the scorer columns as its dossier — a new human-review prompt (a 713 d period over a ~1470 d baseline is at most 2 epochs; read it as unconfirmed). The errored-star integrity alert retires; no retry was made. |
| 4 | "ITEM 64 READY FOR RESTART TEST" at the top of CODE_STATUS; STOP_SURVEY left in place for Matt. After the restart Code verifies serve + surveyloop back, gate, ports. |

## After Matt's restart (verified by Code; times from the Mini's own date/uptime)

The Mini rebooted at ~11:23 (uptime 2 min at 11:25:26). The GUI login came at ~11:27; LaunchAgents load only then, so both ports refused until it.

| check | result |
|---|---|
| serve | com.dipper.serve back as pid 1293 (launchctl, 11:29) |
| surveyloop | com.dipper.surveyloop started (pid 1297) and stopped itself at 11:27:59 on STOP_SURVEY — correct; STOP_SURVEY left for Matt |
| cap | the loop imports SURVEY_LOOP_BATCHES_PER_DAY = 6 |
| ports | 8788 = 200 and 8787 / = 200 at 11:29. 8787 /status answered 503 "still computing" until its first cold body at 11:48:58 (~21 min; macOS Spotlight mds_stores at ~190% CPU, load 57 → 20 after boot), then 200 in 6.2 s |
| gate | `dipper checkpoint`: key 189af0f19e39, PASSED 2026-11-22T18:31, 0 differences over 192 |
| memory | 52% free, swap 419 MB of 1024 (11:39) |
| git | main = origin/main (40c9f91d) |

## LEAD from Beacon (06:52): BKJD 1120.84 as a known-systematic epoch

Beacon saw two unrelated Kepler stars on different modules dip together at BKJD 1120.84
(Q12), with background and centroids moving together: a pointing/background event. It
joins item 61's two spacecraft events as a known-systematic epoch:

| epoch (BKJD) | source | evidence |
|---|---|---|
| ~231.4–231.5 (Q2) | item 61, REPORT_item61 §3 | four stars on four modules; detector anomaly |
| ~1120.84 (Q12) | Beacon 06:52 11-23 | two stars on different modules; background + centroids move together |
| ~1215.2–1215.8 | item 61, REPORT_item61 §3 | same four stars |

### Dipper's candidates within ±0.5 d of BKJD 1120.84 (read-only)

Measured 07:53 PST 11-23 on the Mini, HEAD 55b555d8, from `results/coverage.csv`
(mtime 05:53 11-23; 6620 Kepler rows, 6619 star JSONs read, 1 missing). Scripts and full
output: `scratchpad/item64/epoch1120.py` → `epoch1120_out.txt`, `epoch1120_base.py` →
`epoch1120_base_out.txt`.

**Dipper sees no excess at this epoch.** 69 star-runs have a detected dip within ±0.5 d
of 1120.84. The same count at every other window centre with data (5513 centres, 0.25 d
step, BKJD 135–1590) has a median of 67, a robust sigma of 7.4 and a 99th percentile of
90. So 1120.84 sits at +0.3σ, the 55th percentile. Whatever moved the background there
is not large enough to make Dipper's detector fire on many stars at once.

By outcome, the 69 star-runs are 27 null, 26 fp-resolved, 14 auto-closed-pending and 2
open candidates. Open candidates (no verdict):

| star | run | event in window | does the candidacy depend on it? |
|---|---|---|---|
| KIC 5962877 | kepler_survey_v34 | dip at 1120.577 | **No.** It is 1 of 1442 dips on a P = 1.2007 d family (722 epochs). The candidacy rests on two residual orphans at BKJD 1580.89 and 1590.49. |
| KIC 8479655 | regen_v1_kepler-active_kepler_active_targets_v3 | dip at 1120.598 | **No.** It is 1 of 20 scattered dips on an active star. None of its three accepted families (P = 392.98, 280.64, 364.21 d) has an epoch within 43 d of it. |

Accepted families whose *predicted* epoch falls in the window (P ≥ 2 d; shorter periods
land there trivially): 80. Of these, 4 belong to open candidates, and none of them uses a
dip at 1120.84:
- KIC 10602391 (bump_kepler_v1, P 174.00 d): bump-mode fold, shelved campaign, not worked.
- KIC 12736731 (kepler_survey_v33, P 522.38 d, 0 epochs): no dip at 1120.9; the
  candidacy rests on residual dips at 1093.69, 1096.49 and 1110.63.
- KIC 3742855 (kepler_survey_v34, P 6.397 and 3.199 d): 209 and 33 epochs; one epoch in
  the window cannot carry it.

**Nothing goes to Matt from this epoch:** no open candidate looks affected, and no
verdict was touched.

### Side finding (not asked; no action taken): Dipper's own busiest windows

The same control finds a real excess elsewhere. The busiest windows are BKJD
**1093.25–1094.0 (111–114 star-runs)**, **1097.25 (107)** and **1560.5–1561.25
(108–113)**, against a median of 67: about +6σ, far above the 99th percentile of 90. Two
of KIC 12736731's three residual dips (1093.69, 1096.49) sit in the first of these. These
are candidate shared-systematic epochs that Dipper's own data surfaces. Checking them the
way item 61 checked 231.4 / 1215.5 (modules, background, centroids) would be a separate
read-only item. Listed here for the analyst; no verdict moves on it.
