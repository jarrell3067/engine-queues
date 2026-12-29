# RULING_NEEDED — open items (Code, 2026-10-29 11:01 PDT)

## 1. FREEZE THE SIGNAL-FREE ARM (v2)? (brief J2; the analyst notes: the freeze is Matt's)

Table: **data/signalfree/candidates_v2.csv**, 161 rows. Measured over that file at 94d0ae10 + J2's uncommitted work.
- The 119 v1 rows outside J2's scope are **byte-identical** to candidates_v1.csv, which is not edited.
- **152 matched, 9 no-quiet-match** (v1: 126 / 35). Could-not-check: 0.

| arm / class | rows | matched | no-quiet-match |
|---|---|---|---|
| roster / yso-dipper | 20 | 20 | 0 |
| roster / cataclysmic-variable | 35 | 29 | **6** |
| roster / nearby-blended-eb | 21 | 21 | 0 |
| roster / eclipsing-binary | 20 | 20 | 0 |
| roster / rotational-spots | 20 | 20 | 0 |
| roster / pulsator | 10 | 10 | 0 |
| roster / flare | 16 | 13 | **3** |
| roster / disintegrating-body-dust | 5 | 5 | 0 |
| roster / aperiodic-dust | 5 | 5 | 0 |
| open / open-natural | 9 | 9 | 0 |

| mission | rows | matched | no-quiet-match |
|---|---|---|---|
| Kepler | 98 | 92 | 6 |
| K2 | 28 | 28 | 0 |
| TESS | 35 | 32 | 3 |

**Every no-quiet-match row, with its last reason** (12 candidates in all for each, except KIC 5523157):

| row | class | last reason |
|---|---|---|
| KIC 8415928 | CV | KIC 9595022: coverage, 1 quarter < member 12 − 1 |
| KIC 2436450 | CV | KIC 10747081: coverage, 3 quarters < member 12 − 1 |
| KIC 5523157 | CV | no KEPMAG in any file (Matt 10:40); not substituted |
| TIC 463038319 | CV | TIC 462321179: VSX Gaia DR3 5258258783260884096 type E; SIMBAD EB* |
| TIC 304202168 | CV | TIC 304126805: no sector in common (member [93], candidate [39, 66]) |
| TIC 311758230 | CV | TIC 460545906: VSX Gaia DR3 6055374717342191616 type VAR |
| KIC 9726699 (GJ 1243) | flare | KIC 6032920: KOI K07757.01 (FALSE POSITIVE); McQuillan; VSX |
| KIC 8840638 | flare | KIC 7730747: KOI K00684.01 (CANDIDATE); SIMBAD Er* |
| KIC 11802860 | flare | KIC 4376644: KOI K00397.01 (FP); Kirk EB; VSX |

**TESS author family** (matched rows, member family → partner family): SPOC → SPOC 12; SPOC → FFI 4; FFI → FFI 16.
- **The 4 author mismatches, kept from v1 and marked "author-mismatch (kept from v1)":** TIC 34397579, TIC 462607643 (T CrB), and KIC 8462852's TESS row in both arms.
- **Why (Code's flaw):** J2's sector choice took the 19 most-needed sectors, which used the 20-query parent budget (1 Kepler SC + 19 TESS). It did not guarantee every row a sector, so these 4 rows got no 2-min list at all.
- **For Matt:** **4 more sector queries** (S32 for TIC 34397579, S24 for T CrB, S14 for Boyajian; or as Matt names) would give them a SPOC 2-min parent.

**Also for Matt:**
- **Possible row caps in the TESS parent lists.** Several sector lists returned round counts (16,000 / 20,000 / 21,000 observations; 13,000 targets for S67, 87, 88, 89, 94, 95), so the service may cap rows. The budget was spent, so no paging was done. A capped list can only hide candidates, never add a wrong one, and every partner was still coverage-checked by search. The Kepler SC list (5,337 targets) is not round.
- **TESS partners keep J's 2° sky-patch rule:** the member's own TIC cone pool on disk ∩ the sector's 2-min list. Tmag comes from the TIC rows in those cones; no batched TIC lookup was made (the 20-query budget was spent on the parents).

## 2. K0 steps 3–4 (Modal) — HELD for Matt (per NEXT_BRIEF)

Also from K0: (a) Code read the brief's 'whatever the kaggle CLI calls' as allowing www.kaggleusercontent.com (the kernel-output host); Matt may overrule. (b) Kaggle's GPU quota, session limit and internet rule could not be read (JavaScript pages); a browser read is needed.


Matt: run `cd /Users/mattjarrell-ss/Developer/Beacon && .venv/bin/modal token new` (it opens your browser), confirm there is no payment method on the Modal workspace (or a spend limit at the free credit), then say 'modal token done'.

## 3. Prep v0 defaults (brief N; appended 2026-10-30 01:08 PDT — does not block the loop)

"Prep v0 defaults (W = 15 d, default bitmask, reference-segment mask, unsafe-segment exclusion): accept, or change before any statistic depends on them?" (scratchpad/briefN/REPORT_briefN.md)
- **Measured:**
  - W = 15 d removes secular dimming entirely (family 4, retained ≈ 0 at any W);
  - it keeps dips ≤ 2 d (≥ 0.989 median) but eats part of 5-d dips on some hosts (p10 0.27–0.57);
  - W = 30 d keeps 5-d dips (≥ 0.986).
- **Code's reading to rule on:** the four whole-segment reference rows (5, 11, 19, 24) mask only the cadences carrying their named bit(s), not the whole segment.

## 4. Brief O: aperiodic score operating quantile (appended 2026-10-30 01:56 PDT — does not block the loop)

"the aperiodic score's operating quantile per cell (analyst recommends p99, the more conservative, given the human-load law) — and whether to score the roster next" (scratchpad/briefO/REPORT_briefO.md)
- **Only Kepler 30-min has quantiles to rule on** (92 stars; S p90 14.86, p95 18.67, p99 34.23; all read stable across seeds 0–4, but the CIs are wide: p99 18.56–35.76). Measured over SIGNALFREE_v1 Kepler 30-min at no commit yet, results/score_aperiodic/aebfad3618ed/null.json.
- **UNDER-POWERED cells, so no quantile:** K2 30-min (28), TESS 200-s (19), TESS 2-min (12), TESS 10-min (1). Options: more signal-free stars, a pooling rule (an auxiliary TESS pool, not pre-registered, is in the report; one artefact sets its tail), or leave K2/TESS unscored by S for now.
- **The null's tail is instrumental-looking:** TESS segment-edge drops flagged with QUALITY bits 12/30/31, outside the default bitmask 17087; a run of K2 C2 cadences flagged with bit 14 only, outside 1130799. Options: a brief to name them as ordinary reasons, or a prep v1 mask change (joins §3).
- **Code's box-fill rule** (a box counts only with ≥ 50% of its nominal cadences, judged at its own segment's cadence) is not in the pre-registration: accept or overrule.

## 5. Brief P: counterfactuals for §3 and §4 (appended 2026-10-30 03:46 PDT — information only, no new question)

scratchpad/briefP/REPORT_briefP.md; results/counterfactual/69b75463a123/SUMMARY.json. Measured over SIGNALFREE_v1 and O's 10 Kepler hosts at no commit yet:
- **The `hard` mask removes two of the three tail boxes** (TIC 33568651 604.4 → 3.7; EPIC 203728688's 444.9 box → 48.4 at a different box). `hardest` also drops EPIC 203728688 from the K2 top 3.
- **TIC 294939774 (TESS bits 30/31, unnamed in lightkurve 2.6.0) survives every combination.**
- **Cost in Kepler data not used:** 2.52% (default), 8.32% (hard), 12.71% (hardest).
- **Kepler p99:** 34.23 / 34.58 / 30.05 at W15. Shallow-dip recovery at each combination's own p99 does not drop; 1% dips rise to 0.98–1.00 at hardest-W15.
- **W = 30 d leaves almost every TESS sector undetrended** (prep v0's shorter-than-W rule), stops Kepler p90 reading stable, and raises the Kepler tail (KIC 4918355 to 62–64).

## 6. Brief R: next roster classes to score (appended 2026-10-30 12:57 PDT — does not block the loop)

R scored the 10 dust rows (9 objects) as calibration (scratchpad/briefR/REPORT_briefR.md). Measured over those rows at no commit yet, results/roster_scores/0ff4bcc54e30/SUMMARY.json, against THRESHOLD_aperiodic_v1 (34.58): KIC 8462852 Kepler S 1056.41 above; KIC 12557548 6.76 and KIC 8639908 4.23 below; the 7 K2/TESS rows have S only (cells under-powered). All four stated expectations held.

**Next roster classes to score?** The analyst recommends the remaining Kepler 30-min rows of every class, as calibration: EB, CV, YSO, rotation, pulsator, flare, nearby/blended. The point is to measure how often ordinary causes clear the threshold; that rate is the human load per star. Matt's call.

## 7. Brief S: FREEZE SIGNALFREE_EXT_v1? (appended 2026-10-30 14:21 PDT — Matt's ruling; nothing frozen by Code)

scratchpad/briefS/REPORT_briefS.md. The candidate file is data/signalfree/ext_candidates_v1.csv (sha256 68d2da1589fc…, 330 draws, one line each); its `kept` rows are the proposed SIGNALFREE_EXT_v1. Measured over brief S's 330 draws at no commit yet, scratchpad/briefS/coverage.json:

| cell | SIGNALFREE_v1 n | kept (proposed EXT) | n after | ≥ 30? |
|---|---|---|---|---|
| K2 30-min | 28 | 12 | 40 | yes |
| TESS 2-min | 12 | 28 | 40 | yes |
| TESS 200-s | 19 | 21 | 40 | yes |
| TESS 10-min | 1 | 6 | 7 | **no — infeasible from the cached pools; not padded** |

**FREEZE SIGNALFREE_EXT_v1** (the 67 kept rows, K2 30-min + TESS 2-min + TESS 200-s + TESS 10-min) as is? A freeze lets the next brief download them and measure the extended null for the three cells that reach n = 40.

**TESS 10-min (Matt's call):** 41 of the 10-min candidates searched to rows whose finest product is 200-s (Matt's Q1 rule), so they belong to the 200-s cell. Options:
- (a) leave TESS 10-min unscored by S;
- (b) a new cone pool aimed at stars with 600-s-only coverage (≤ 10 TIC cones, a new brief);
- (c) a rule that scores a row on one chosen cadence instead of its finest. That changes Q1, so it is Matt's.

## 8. Brief T: the new cells' p99 rest on their top two stars (appended 2026-10-31 09:38 PDT — information + one question; does not block the loop)

scratchpad/briefT/REPORT_briefT.md. THRESHOLD_aperiodic_v2 is frozen as the brief said. Every new cell's p99 read stable across seeds. Measured over SIGNALFREE_v1 + SIGNALFREE_EXT_v1 (n = 40 per cell) at no commit yet, results/score_aperiodic/3857b7cf4b38/null.json:
- K2 30-min **110.49**
- TESS 2-min **25.91**
- TESS 200-s **59.08**

At n = 40, numpy's p99 sits 61% of the way from the second-highest S to the highest, so each value is set by its cell's top two stars:
- **TESS 200-s:** both top stars (TIC 141028481, S 70.55; TIC 294939774, S 41.15) are boxes at the **end of a QLP sector** whose cadences all carry **QUALITY bits 30 and 31**, unnamed and unmasked under your 12:38 rule.
- **K2 30-min:** the top 3 are all in **campaign 2**, two at the same time (BKJD 2064.19 / 2064.23).
- **TESS 2-min:** the top and the 3rd share the **start of sector 11** (BTJD 1599.88 / 1599.89, bit 14 left in by the hard mask).

**Question (yours):** ask for a brief that names these segment-edge and common-mode drops as ordinary reasons (or confirms bits 30/31), then re-measure as v3? Or keep v2 as it stands? A confirmed 30/31 mask would change the TESS 200-s value.

## 9. Brief U: crossing fractions per class — which natural-explanation DOOR to build first? (appended 2026-10-31 09:44 PDT — Matt's call; does not block the loop)

scratchpad/briefU/REPORT_briefU.md. Calibration on known natural objects, not findings. Measured over ROSTER_v1's Kepler 30-min roster-arm rows at no commit yet, results/roster_scores/06bfee00d625/SUMMARY.json, against THRESHOLD_aperiodic_v1 (34.58):

| class | n | above | fraction (Wilson 95%) |
|---|---|---|---|
| eclipsing-binary | 20 | 9 | 0.45 (0.26–0.66) |
| cataclysmic-variable | 10 | 3 | 0.30 (0.11–0.60) |
| nearby-blended-eb | 21 | 1 | 0.05 (0.01–0.23) |
| rotational-spots / pulsator / flare | 20 / 10 / 11 | 0 / 0 / 0 | 0 |
| dust (aperiodic + disintegrating) | 3 | 1 (KIC 8462852) | — |
| **all roster arm** | **95** | **14** | **0.147 (0.090–0.232)** |

Without the 3 dust rows, 13 of 92 cross (0.141).

- E1 (EBs ≥ 0.5) **did not hold**: 0.45. The other expectations held.
- **All 9 EB crossings have a 0.25-d max box** with 10–336 z ≥ 5 events, which is the repeated eclipse shape. The blended EB (KIC 4378554) has a 2-d box and 41 events.
- **The 3 CV crossings are prep artefacts, not dips.**
  - Their max-box depths are 445, 118 and 37: the prepared flux went far below zero.
  - Each box is in a quarter whose MAD is 29–98% of its median, which the unsafe-segment rule kept.

Doors, as Code reads it:
- The **periodicity/EB door** would answer 10 of the 13 ordinary crossings (EB 9 + blended EB 1). That is the analyst's recommendation.
- A **prep fix for outbursting segments** (or a CV door) would answer the other 3.

Which comes first is yours.

## 10. Brief V STOPPED by its own 6-h rule: the pre-registered fold grid does not fit the Mac (appended 2026-10-31 09:56 PDT — Matt's call; V is HELD, the loop continues with W)

scratchpad/briefV/REPORT_briefV.md. beacon/score_periodic.py is written and tested (5 tests fail-first on a broken copy, then pass; suite 70 passed). No null and no recovery were run.

Measured over 3 timed Kepler 30-min SIGNALFREE_v1 stars (4000-frequency subsets of each star's own grid, single process, i7-9750H) at no commit yet, scratchpad/briefV/timing.json:
- **Pre-registered grid:** 3,880,296 trial periods per star on a 1459.5-d baseline (df = 0.25 × 0.005 / baseline, periods 0.3–100 d). Cost is 18.6 ns per point per period, about 4,400 s for a full-length star.
- **Projected:** null (92 stars) **110 h**, recovery (1850 runs = 37 grid points × 10 hosts × 5 seeds) **2,195 h**, **total 2,305 h**. Even an ideal 6-core split is about 384 h.
- **What fits 6 h** on this implementation: about **10,000** trial periods per star for null + recovery (387× coarser), or about **212,000** for the null alone (18× coarser).

Options:
- **(a)** Keep the pre-registered grid and move the compute to the Kaggle GPU (K0 showed hello-GPU; a GPU port of the binned fold is a new brief).
- **(b)** A coarser pre-registration. For example, frequency spacing from each duration's own q instead of q_min. Or a narrower period range: P_min = 0.5 d cuts the grid to 0.6×. Or drift 1.0.
- **(c)** Recovery on a reduced design, for example 3 hosts × 2 seeds.
- **(d)** A compiled implementation (numba is not installed; that needs a lock change).
- **(e)** astropy's BoxLeastSquares (installed, compiled) is a different statistic (log-likelihood / SNR, not the pre-registered MAD z), so the statistic would have to be re-registered.

Which, or a mix, is yours.

## 11. Brief X steps 4–6 HELD: blimpy 2.1.4 pins pyparsing==2.4.7, and Beacon's lock has 3.3.3 (appended 2026-10-31 10:06 PDT — Matt's call)

scratchpad/briefX/REPORT_briefX.md.
- **Done:** steps 1–3 (API verified live; one GBT cadence fetched with md5 match and sidecars).
- **The install:** `pip install blimpy==2.1.4 turbo_seti==2.3.2 -c requirements.lock` (the current PyPI versions) failed in resolution: "blimpy 2.1.4 depends on pyparsing==2.4.7" vs the lock's pyparsing==3.3.3 (scratchpad/briefX/pip_install_try1.log). Nothing was installed; pip freeze is unchanged at 109 packages.
- **Why Code stopped there:** requirements.lock is in the describe gate's fingerprint, so any change to the light-curve environment is not Code's to make.

Options:
- **(a) A separate radio venv** (`.venv-radio`, the same CPython 3.11.18 from .tools/, its own lock). The light-curve engine's lock and gate stay untouched. Code's recommendation, following the separation principle.
- **(b) Downgrade pyparsing to 2.4.7 in .venv** (matplotlib 3.9.4 accepts it). The lock changes, so the gate fingerprint changes and the gate must re-run (about 15 min).
- **(c) Install blimpy with --no-deps,** ignoring its pin (pip check would then report it).

Steps 5–6 (the blimpy header, turboSETI timing) wait on this. The cadence is on disk.

## 12. Brief V2 STOPPED at step 1d: all three coarsenings together still project to 34.7 h, over the 22 h budget (appended 2026-10-31 12:26 PDT — Matt's call; V2 HELD; Y waits on V2; the loop moves to X2)

scratchpad/briefV2/REPORT_briefV2.md. No pre-registration v2 was written, and nothing was scored.

**Throughput as measured, on this Mac, this afternoon** (scratchpad/briefV2/measure.json):
- 1 / 3 / 6 workers: 1.00 / 2.05 / 2.36×.
- Effective cost at 6 workers: 12.07 ns per point per period.
- The one-star re-time was within 6% of V's 18.6 ns.
- **Dipper's survey was running at the time** (7 `dipper survey` processes at about 83% CPU each, load average 56; seen with ps, not touched). Beacon's pool shared the cores with it.

**Projected fold compute** (92 null stars + 222 recovery runs; scratchpad/briefV2/size_grid.json):

| grid | trial periods/star (median) | null | recovery | total |
|---|---|---|---|---|
| V | 3,880,295 | 71.0 h | 160.9 h | 232.0 h |
| (i) duration-dependent | 3,880,295 (q_min sets the grid; fold cost unchanged) | 71.0 h | 160.9 h | 232.0 h |
| + (ii) drift 1.0 | 970,073 | 17.8 h | 40.2 h | 58.0 h |
| **+ (iii) P_min 0.5 d** | **580,876** | **10.6 h** | **24.1 h** | **34.7 h** |

Per the brief, Code did not drop P_max or the q set, and did not start.

Options, with their projections at the measured throughput:
- **(a) Null alone now:** 10.6 h, tonight. The recovery waits for a ruling.
- **(b) Recovery at 3 hosts × 1 seed:** total 22.7 h. This is over 22 h but under the 26-h stop.
- **(c) A further coarsening outside the brief's list:** drift 2.0 gives 17.4 h, or P_min 1.0 d gives 17.3 h.
- **(d) Re-measure when Dipper's survey is not running.** The free cores were not measured.
- **(e) The Kaggle GPU** (a port brief).

## 13. Brief X2 done: radio search on the Mac vs Kaggle; and the first radio door's spec (appended 2026-10-31 12:45 PDT — Matt's call; does not block the loop)

scratchpad/briefX2/REPORT_briefX2.md. Measured over the 4 files of DIAG_TRAPPIST1 MJD 57807, node blc04 (ABAB; each file 67,108,864 channels × 3 integrations of 18.25 s, 0.8 GB) at no commit yet, scratchpad/briefX2/turbo/*.time:
- **turboSETI** (`--max_drift 4 --snr 10`, CPU) took **124–152 s per file**, **541 s for the 4**, with peak RSS 1.03–1.26 GB.
- **Grouping:** find_event_pipeline 4.8 s, plots 34 s.
- **Dipper's survey was sharing the CPU** throughout.

Projection for the same file shape, not measured beyond these 4 files:
- 8 nodes × 4 scans: about 72 min.
- 8 nodes × 6 scans: about 108 min.

Standard 5-minute scans hold more integrations per file than these 3 (DIAG, 55-s) scans; the cost scaling with integrations is not measured.

**Hits and events (turboSETI candidates before any interference rejection — NOT findings):**
- Raw hits per file: 54 / 61 / 77 / 57.
- filter_threshold 3: **2 events, 4 rows** (each event seen in both ONs and in neither OFF), at about 1492.973 MHz and about 1442.632 MHz.

Two questions for you:
1. Do the radio search on the Mac at about 9 min per node-cadence, or move to Kaggle?
2. The first radio door's spec: the blc1 checklist (ChatGPT P4 is pending).

## 14. Brief V2 null done: the periodic score's operating quantile, Kepler 30-min (appended 2026-11-01 00:00 PDT — Matt's call; the EB door (brief Y) is being measured at all three)

scratchpad/briefV2/REPORT_briefV2.md. Measured over the 92 Kepler 30-min SIGNALFREE_v1 stars at no commit yet, results/score_periodic/2e95b8a09d63/null.json (sha256 a44301801841…), on PREREGISTRATION_v2's grid:

| quantile | P | seed-0 CI | reads |
|---|---|---|---|
| p50 | 15.82 | 14.03–18.56 | yes |
| p90 | 31.08 | 27.51–50.46 | yes |
| p95 | 50.51 | 30.75–57.97 | yes |
| p99 | 62.22 | 50.56–100.11 | yes |

The analyst recommends **p99**. The tail is five quiet stars, all folded on the widest box (q = 0.1) at 0.51–10.5 d with depths of 0.008–0.38%: periodic low-level variability, which the fold score sees. The recovery's design is still open (§12).

## 15. Brief Y done: the periodic quantile (V2) and the EB door's standing (appended 2026-11-01 06:46 PST — Matt's call)

scratchpad/briefY/REPORT_briefY.md. Calibration, not findings; the door closed nothing. Measured over ROSTER_v1's 95 graded Kepler 30-min rows + 92 SIGNALFREE_v1 Kepler stars at no commit yet, results/doors/f68add510186/SUMMARY.json:

| | p90 | p95 | p99 |
|---|---|---|---|
| EB fit-rate (n 20) | 0.80 | 0.75 | 0.75 |
| quiet false-fit (n 92) | 5 (0.054) | 3 (0.033) | 1 (0.011) |
| rotational spots (n 20) | 6 | 4 | 1 |
| CV / pulsator / flare (n 10 / 10 / 11) | 2 / 1 / 2 | 1 / 1 / 0 | 0 / 0 / 0 |
| dust (n 3) | 1 | 1 | 1 |
| nearby/blended EB (n 21, allowed) | 7 | 5 | 5 |

- **None of the brief's three expectations held** (EB ≥ 0.9 at p95; dust 0 of 3; quiet ≤ 0.02).
- **By the standing rule** (auto-close only if EB = 1.00 AND quiet = 0 at the ruled q), **the door earns no auto-close at any q**. Its closes are pending-Matt.
- **Questions:**
  1. Which periodic quantile do you rule? The analyst recommends p99; at p99 the quiet false fits are 1 of 92 and the EB rate is 0.75.
  2. The door stays without standing. Do you want a refinement brief?
- **Code's reading of what a refinement would cover** (from the misses and false fits):
  - a deep flat-eclipse clause (KIC 9762519, a 9.9% total eclipse);
  - a half-period alias guard before "secondary" (this is how the quiet stars, flares and pulsators fit);
  - an odd/even test robust to spot evolution.

## 16. Analyst proposal — key door standing to FALSE CLOSES, not to sensitivity (appended 2026-11-01 14:31 PST — Matt's call, for automation)

The Y standing rule (auto-close only if EB fit-rate = 1.00 AND quiet = 0) mixes two different costs. A MISSED EB (sensitivity < 1) only means a human looks at an EB — a load cost, recoverable. A FALSE CLOSE (a quiet star, a spotted star, or KIC 1255 called "EB") throws away a nominee nobody will ever see — the one unrecoverable error in Beacon. Proposal for v2 and later doors:
- AUTO-CLOSE standing if, at the ruled q, the door produces 0 false fits over ALL non-EB roster rows (dust included) + the full quiet set (nearby/blended EBs excluded — the blend door's job). Sensitivity is reported (it says how much load the door removes) but is not a gate.
- PER-CLAUSE standing: a clause with 0 false fits may auto-close on its own even if the whole door cannot; the others' fits stay pending-Matt. Y2 reports per-clause accuracy for exactly this.
- Standing is re-measured every time the roster, the quiet set, prep, or the threshold changes (the gate fingerprint already moves then).
- A tripwire: any auto-closed row whose aperiodic score ALSO clears THRESHOLD_aperiodic (a periodic AND aperiodic object) is never auto-closed — it goes to Matt.
Say yes / no / change, and Y2's RULING §17 will be judged by it.
RULED 2026-11-01 14:27 PST (Matt): §16 YES as written, including per-clause standing. Y2's §17 is judged by it. Code: nothing changes in brief Y2 — it still grants no standing; it measures per clause so Matt can grant it.

## 17. Brief Y2: EB door v2's standing at p99 (appended 2026-11-01 14:45 PST — Matt's call)

scratchpad/briefY2/REPORT_briefY2.md. Measured over the 95 graded roster rows + 92 quiet at no commit yet, results/doors/46643064ed5d/SUMMARY.json. At p99 (THRESHOLD_periodic_v1 = 62.2157):

| | v1 | v2 |
|---|---|---|
| EB fits (of 20) | 15 | **12** |
| false fits outside the EB and blended-EB classes | 3 | **7** |

- **v2's false fits:** pulsators 4 and flares 2, all via the deep-flat clause; quiet 1, via secondary.
- **What the rule says:** the whole-door test (0 false fits over all non-EB roster rows + 92 quiet) is **not met**.
- **Per-clause** (the analyst's §16 proposal):

  | clause | EB fits | false fits |
  |---|---|---|
  | **odd-even'** | 5 | **0** (the only clean clause) |
  | secondary | 7 | 1 (quiet KIC 3240550) |
  | deep-flat | 8 | 6 |
  | deep+V | 0 | 0 (never fires) |

- **Two questions:**
  1. Per-clause standing for odd-even' alone, or pending-Matt for everything?
  2. The gate does not fingerprint any threshold file (aperiodic or periodic). Should thresholds enter the fingerprint? That would be a gate.py change for a later brief.

## 18. Brief AA HELD before any network call: its TPF budget (≤ 60) is smaller than its grading population (74) (appended 2026-11-01 14:56 PST — Matt's call)

BRIEF_AA grades the blend door on:

| rows | n |
|---|---|
| nearby-blended-eb | 21 |
| eclipsing-binary | 20 |
| aperiodic + disintegrating dust | 3 |
| Kepler quiet stars (seed 0) | 30 |
| **total** | **74** |

- Clauses G2 (centroid) and G3 (difference image) need at least one Kepler target-pixel file per star, and a star without one is COULD-NOT-RUN.
- The brief caps MAST at **≤ 60 TPF downloads**, so at most 60 of the 74 can be graded on G2/G3.
- Code made no Gaia query and no MAST download.

Options:
- **(a) Raise the cap to 74:** one long-cadence TPF per star, the quarter holding the fold's deepest in-box epoch. Code recommends (a).
- **(b) Keep 60:** grade the 44 roster rows + 16 of the 30 quiet stars (seed 0, first 16). This shrinks the quiet false-fit test.
- **(c) Keep 60:** the 30 quiet stars take G1 (Gaia) only, and are COULD-NOT-RUN on G2/G3.

The loop continues with AB (independent, offline).

## 19. Brief AB HELD before pre-registration: clause R3 as written rejects every smooth wave (appended 2026-11-01 14:58 PST — the analyst's or Matt's fix; no roster row was touched)

R3 reads: "SMOOTHNESS — the fold's ingress/egress are not sharper than the sinusoid's (V fraction of the fitted trough ≥ 0.6 — eclipses are sharp, waves are not)".

Code checked the measure on synthetic data only (scratchpad/briefAB/r3_synthetic_check.py → .log):
- Y's trapezoid fit, on the fold within one duration of the trough, gives **V fraction 0.00 (flat fraction 1.00) for every smooth wave tried**: sinusoids with 1% and 0.3% amplitude at 3.7 d and 1.3 d, and a sawtooth at 0.6 d.
- **Why:** the fold box spans about 10% of the period, and a wave's trough is flat at that scale.
- **So:** as written, R3 fails every rotating and pulsating star, and VARIABLE-FITS could never fire. The parenthetical measure is also inverted for box eclipses (a flat-bottomed eclipse also has V ≈ 0).

R3 is not marked FILL, so Code did not redefine it. Options:
- **(a) Drop R3.** R1 (a significant periodogram peak at the fold's period, its half or its double) AND R2 (a 2-harmonic sinusoid removes ≥ 80% of the box depth) already separate waves from eclipses: a sinusoid cannot remove a box eclipse's depth.
- **(b) Measure R3 against the model:** the fold's trapezoid V fraction is not smaller than that of the fitted sinusoid folded the same way.
- **(c) Measure R3 on a window wide enough to see the shape:** for example, the trapezoid fitted over ±0.5 period with free total width.

The loop continues with AC.

## 20. Brief AD HELD before pre-registration: three definitions it grades on are not in the data (appended 2026-11-01 15:03 PST — the analyst's fix; nothing graded)

1. **I2 "overlaps one of REFERENCE_SEGMENTS_v1's 9 intervals".** data/instrumental/REFERENCE_SEGMENTS_v1.csv has 7 "interval" rows and 2 "point-event" rows, but most are **defined by QUALITY bits across many files**, not by one time window:
   - Kepler reaction-wheel crossings: bit 5, 6,762 flagged cadences over 88 members;
   - K2 momentum dumps: bit 6;
   - TESS momentum dumps: bits 6|8;
   - TESS scattered light: bits 13|15|16, "affected times vary by target/CCD".

   Only a few rows carry explicit times: Kepler Q2 safe-mode MJD 55014.03–55016.19; TESS S4 glints; TESS S3 ACS; TESS S15 point event.
   - **Proposed:** I2 = the dip window contains a raw cadence carrying the row's listed bit(s) for its mission, OR overlaps the row's stated time interval where one is given.
   - Note that I1 (unmasked bits) and I2 then both read flags. Kepler bits 2, 6, 7, 13 and TESS 3, 5, 6, 8, 13, 15, 16 are partly inside the hard mask, so those cadences are already NaN in the scored flux.
2. **The grading population ("every roster cadence inside the 9 intervals that scored z > 5 — the population from brief H").** Brief H described the members; it did not score events. Building this population means flagging z > 5 events by the same I2 test, so **those rows would fit by construction**. Should the population be a z > 5 event list built independently, e.g. the aperiodic score's events across the 159 roster records with their windows, and graded on I1/I3/I4 too?
3. **I4 "the 20 nearest quiet stars (same mission, same quarter)".** Nearest on the sky? In magnitude? By CCD module/channel (the common-mode unit for Kepler)? SIGNALFREE_v1/EXT csvs carry the quiet star's magnitude, not its channel; sky positions need the catalogue snapshot.

The other parts of AD are clear: I1, I3, the Boyajian/W checks, the F30 quiet tails. Code will run AD as soon as 1–3 are fixed in the brief. The loop continues with AE.

## 21. Brief AF steps 2–3 HELD: the dry-run and the 50-star survey are multi-worker runs the 14:25 interim rule forbids while Dipper's regen_v2 runs, and their projected costs exceed their own limits (appended 2026-11-01 15:18 PST — Matt's call)

- **Built and tested:** steps 1 and 4 (beacon/survey.py, beacon/machine_lock.py, `status`). scratchpad/briefAF/REPORT_briefAF.md.
- **Ruling 2026-11-01 14:25:** "Until that spec exists, Beacon runs no multi-worker job while Dipper's regen_v2 is running."
  - The spec (scratchpad/briefFA/MACHINE_LOCK_SPEC.md) still does not exist, and regen_v2 is still running.
- **The costs.** The survey re-runs the periodic fold score, about 2,000–2,900 s per Kepler star per worker on this shared CPU (V2's and Y's measured seconds per star; results/score_periodic/2e95b8a09d63/null.json, scratchpad/briefY/progress.jsonl):

| step | at 1 worker | at 2 workers | the step's limit |
|---|---|---|---|
| step 2, dry-run on the 92 quiet stars | about 50–70 h | about 25–35 h | none stated |
| step 3, 50 new Kepler stars | — | about 14–20 h | STOP at 6 h |

  At 2 workers, step 3 would stop after about 15–20 stars.
- **Checked offline instead:** the runner's loading reproduces brief O's input exactly on 2 quiet stars. Raw arrays are identical and the aperiodic S equals Q's null; 0 network (scratchpad/briefAF/loader_equivalence_check.log).

Options:
- **(a)** Run step 2 after regen_v2 ends (about 2026-11-02 afternoon) at 2 workers, under the lock.
- **(b)** Make the dry-run's reproduction test the aperiodic score plus the doors only, with the stored fold P (cheap), and re-fold a sample of 3 stars.
- **(c)** Shrink step 3 to what fits 6 h at 2 workers (about 15 stars), or raise its STOP.

## 22. Brief AG HELD before any network call: the open arm's members are already ROSTER_v1 records (appended 2026-11-01 15:19 PST — the analyst's or Matt's fix)

- **The members are already records.** AG's members are ROSTER_v1's arm-"open" rows (9 rows). Brief H described every one, and today's gate checks them as population **ROSTER_v1** (results/gate/cfe747d22698: 159 ROSTER_v1 records).
- **Step 2 collides with that.** A baseline record is one file per (mission, star) (stars/<mission>/<target>.baseline.json), so a new population "OPEN_v1" would **collide with the existing ROSTER_v1 records**.
- **The order is also inverted.** Step 1 says OPEN_v1 is only freeze-REQUESTED, and a gate population must be a frozen csv.

Questions:
- **(a)** Should the open arm stay inside ROSTER_v1, with AG's gate step dropped and the stability law built as a separate test on the open rows' dossier verdicts?
- **(b)** Or should OPEN_v1 be frozen first and the records re-keyed (a gate change)?

Smaller points:
- **Periodic fold for the open rows:** the 3 Kepler open rows have no fold yet, about 35 min per star single process. The K2/TESS open rows have no periodic threshold (THRESHOLD_periodic_v1 is Kepler 30-min only), so their periodic-side doors are COULD-NOT-RUN.
- **Downloads:** no MAST download is needed for the members (their files are on disk), so AG's "≤ 40 downloads" would go unused.

## 23. Decider vocabulary: map AE's rungs onto the registry's standing axis (appended 2026-11-01 16:28 PST — analyst's proposal, Matt's call)
Registry standing axis: engine → concurrence → natural-exhausted → ruled → filed-held → filed → withdrawn. Proposed mapping (no new words): AE "nominated"/"under-review" = **engine** (scored, doors recorded, nothing decided); AE "natural-fits:<door>" is NOT a standing rung but a DISPOSITION (the registry's empty dispositions list gets its first rows, in TFOPWG's shape: FP-natural:<door> for a door with standing, FA-instrument for the instrumental door; a fit WITHOUT standing is recorded in the dossier but sets no disposition); **concurrence** = a second door or Matt agrees with a fit; **natural-exhausted** as AE; **ruled** = Matt's word; filed-held/filed/withdrawn as the registry. Say yes / change, and item 33 (AE2) runs.

## 17 (analyst's recommendation, appended 16:28 PST): grant odd-even' AUTO-CLOSE standing under §16 (0 false fits over 75 non-EB roster rows + 92 quiet; 5 EB fits; tripwire applies) as STANDING_v1; secondary, deep-flat and the whole door stay "none". Thresholds enter the fingerprint: item 32. A v3 of the deep-flat clause (out-of-minimum flatness or odd/even consistency added) is a later brief if you want the 9.9%-total-eclipse case covered.

## 24. The CV prep problem (§9, confirmed by AC): what it is and what the analyst needs (appended 2026-11-01 16:33 PST)
WHAT: prep v1 divides each quarter by its median. For a cataclysmic variable, a quarter can be mostly outburst — the "normal" level IS the outburst — so dividing by that median turns the star's ordinary quiet state into a huge fake dip (box depths 37–445 in units where a real dip is 0.01). Three CVs cross the aperiodic threshold this way (KIC 7659570, 8415928, 5523157); no door can close them because the dip is manufactured by prep, not present in the star. The quarters that do this all have MAD/median between 29% and 98% (U). A quiet star's quarters sit far below that.
NEEDED (yes/no): a MEASURED counterfactual brief, no threshold change yet — prep v1.1 candidate rule "a segment whose MAD/median exceeds the quiet set's own p99.9 of that ratio is marked COULD-NOT-RUN for the dip scores (not normalised, not scored)"; replay the roster + 92 quiet; report the symmetric difference BY NAME (which rows' scores change), whether the 3 CVs stop crossing, and whether any dust row or Boyajian dip is touched (it must not be). If it costs nothing we care about, it becomes part of prep v2 together with the bits (your 10-31 "do both at once"), nulls re-measured, thresholds as new files. Say "measure it" and it is item 35.

## 25. Brief ST1 done: odd-even' has standing, but the tripwire holds back every EB it fits (appended 2026-11-01 17:24 PST — Matt's call; does not block the loop)

- **The dry-run.** STANDING_v1 is written as ruled (odd-even' auto-close; everything else "none"; fingerprint-bound). Measured over Y2's 187 rows at 4487948a + uncommitted, results/decide/c73cbc47610f/SUMMARY.json:
  - rows that would auto-close: **0**;
  - odd-even' fits held back by the tripwire: **5**.
- **Why.** All 5 of odd-even''s fits (KIC 4848423, 7866921, 8246781, 7830637, 11442793) also cross the aperiodic threshold, with S 53–266 vs 34.58. A real EB's eclipses are deep single dips too, so the periodic AND aperiodic scores both cross, and the tripwire forbids any automatic close. Nothing was applied to findings/.
- **What it means.** As written, the tripwire makes odd-even''s standing unusable on the kind of star it was granted for.
- **Options (Code's reading, nothing done):**
  - (a) Keep it as is: the standing exists, the tripwire wins, every EB stays for a human.
  - (b) Let a periodic door's clause close a star whose aperiodic crossing is explained by the same fold: every aperiodic z > 5 event lies in the fold's in-eclipse phase. This is a new, pre-registered tripwire exception.
  - (c) Apply the tripwire only when the aperiodic max box lies OUT of the fold's eclipse phases.
- (b) and (c) would each be their own brief with a measurement first.

## 26. Brief ID1 done: per-catalogue standing for the identity door, and the EB concurrence pair (appended 2026-11-01 18:01 PST — Matt's call; does not block the loop; the brief named this "§25", which ST1 had already taken)

**The measurement.** Measured over the 187 Y2 rows at 4487948a + uncommitted, results/doors/6d9fe466bc34/SUMMARY.json:
- identity KNOWN-FITS 35, TAGGED-ONLY 58, DOES-NOT-FIT 94;
- concurrence with the matching physical door: EB 12 of 20, NEB 5 of 21;
- the 3 CV crossings KNOWN-FITS;
- KIC 8462852 KNOWN-TAGGED-ONLY (VSX "ROT/DIP"; the door does not close it);
- the 9 EB crossings 9 of 9.

**Per-catalogue agreement** with the roster class: Kirk+2016 23/23, KOI 33/36, VSX 96/120, SIMBAD 85/98, McQuillan 20/25.

**Three questions:**
1. Per-catalogue standing: e.g. Kirk+2016 EB membership as the only identity clause trusted alone?
2. May identity KNOWN-FITS (EB) + the EB door's odd-even' fit auto-close an EB? Today the tripwire (§25) would still hold every one of them.
3. Keep SIMBAD "SB*" in the EB codes (Code's extension)? It is the only thing tagging 2 of the 92 quiet stars.

## 27. Three small things for Matt (appended 2026-11-01 18:33 PST — none blocks the loop)
1. **Q1b verdict (analyst, inside §24's own condition): the outburst-segment rule does NOT enter prep v2** — it blinds 34 records (all 16 CVs, 12 of 15 K2 YSO dippers, 5 pulsators, 4 EBs, V928 Tau). The 3 CV crossings stay; the identity door already names them KNOWN-FITS (ID1), which is the honest route. Code's variant (scatter of the cadences OUTSIDE the segment's brightest 10%, so only an asymmetric outburst trips it) can be measured the same way if you want it: say "measure the variant".
2. **Registry edit:** add "DIP" to the yso-dipper nature's VSX codes (ANALYST ERROR #19: VSX does carry DIP; #8 was wrong). Say yes.
3. **ID1's real conflicts** (catalogues vs roster class): KIC 11442793 (roster EB) carries a KOI planet disposition; KIC 4935914 and KIC 6756202 (EB) and KIC 6207053 (NEB) carry rotation tags; KIC 5559631 (pulsator) a rotation tag. None changes a roster row without your word; the identity door simply records both tags.

## 28. Brief TW1 done: the tripwire exception — (b), (c) or neither (appended 2026-11-01 19:06 PST — Matt's call; nothing changes until you rule)

Measured over the 14 tripwire rows at 4487948a + uncommitted, results/tripwire/fde2d3f12fd1/SUMMARY.json:

- **(b) "every aperiodic z>5 event inside the fold's eclipse phases":**
  - passes **0** rows;
  - EBs closable: **0** of 20;
  - false-close risk: none.
  
  Every EB has out-of-eclipse events (fraction inside 0.10–0.96).
- **(c) "the aperiodic max box inside the eclipse phases":**
  - passes all 9 EB tripwire rows that ran;
  - EBs closable: **5** (KIC 4848423, 7830637, 7866921, 8246781, 11442793);
  - non-EB rows passing as run: none.
  
  **But** KIC 8462852 (Boyajian, aperiodic-dust) and KIC 4378554 (NEB) WOULD pass (c). They are stopped only because their folds have n_eff < 3 (1.92, 1.39) and the EB door marks them COULD-NOT-RUN.
- **Options:**
  - (a) neither (the tripwire stays);
  - (b) as measured (closes nothing);
  - (c) only with "fold n_eff ≥ 3" written into the exception itself.
  
  Code's reading: (c)+n_eff, or neither. The analyst may prefer another measurement first.

## 29. SIGNALFREE_v1 is quiet by catalogue, not by light curve (appended 2026-11-01 20:36 PST — Matt's call; does not block)
AB2 (F53) names 15 of the 92 Kepler quiet stars with a real low-level periodic signal (LS FAP < 1e-6, named periods in results/doors/b19cf71892ac/SUMMARY.json), and V2's null tail (KIC 3240550) is one of them. Options: (a) keep the set as is — the nulls already contain these stars, so every threshold is honestly conservative (the analyst's recommendation for now: changing the freeze moves the gate and re-prices every null); (b) freeze a SIGNALFREE_v2 that excludes stars with an LS peak above FAP 1e-6, re-measure the nulls, new threshold files (a day of compute). Say (a) or (b).

## 30. Boyajian's D1200 dip carries reaction-wheel bit-5 cadences on > 30% of its in-dip half (AD2, F54) — observed, not ruled
Published dip (Boyajian+2016) and an instrument flag overlap. The instrumental door v1 fits it. Nothing closes it (no standing; identity says TAGGED-ONLY). Recorded so the dossier can say "one of ten published dips coincides with reaction-wheel zero crossings" — no action needed unless you want the dossier line.

## 31. Brief REG1 STOPPED at its STOP condition: DIP → YSO would make Boyajian's star KNOWN-FITS (appended 2026-11-01 21:01 PST — Matt's call; nothing else is blocked)

- **Done:** the registry edit, as ruled. findings_registry.json's YSO codes are now "YSO, INA, INB, UXOR, DIP" (sha 16ed6d15… → d0456017…).
- **Not done:** the identity door is NOT wired to it. Measured with DIP → YSO in memory only (scratchpad/briefREG1/measure_dip.json), **KIC 8462852 goes KNOWN-TAGGED-ONLY → KNOWN-FITS**. Its VSX type is "ROT/DIP", and the door's YSO expected signal is "any aperiodic crossing on a YSO-tagged star". Nothing else on the 187 moves.
- **The question:** should the YSO expected signal require a young-star code (VSX YSO / INA / INB / UXOR / the T Tauri family; SIMBAD Y*O / TT* / Or*), so that DIP alone TAGS a star but never FITS it? Say yes, and REG1 resumes:
  - the door reads the registry's codes with that rule;
  - re-grade from the snapshot;
  - Boyajian checked TAGGED-ONLY.

## 32. Brief TW2: the exception would close Kepler-90 as an eclipsing binary — apply held (appended 2026-11-01 21:05 PST — Matt's call)

- **The dry-run.** TW2 is built and tested. Dry-run over the 187 rows (results/decide/9e8074cea95d/SUMMARY.json): **5** rows would close, all roster EBs, 0 non-EB. Four are clean (KIC 4848423, 7866921, 8246781, 7830637).
- **The fifth: KIC 11442793 = Kepler-90.**
  - Identity row: KOI cumulative K00351.01–.07, all CONFIRMED planets; VSX type "EP" (exoplanet transit).
  - It also appears in Kirk+2016 (P 842.4 d), which is what passes condition (4).
  - n_eff is 3.02, just over the guard.
  - A machine disposition "FP-natural:eclipsing-binary" on a 7-planet system would be a false close.
- **Nothing was written** to data/standing/ or findings/.
- **Options:**
  - (a) Add a fifth condition: no KOI CONFIRMED / CANDIDATE planet tag and no VSX "EP" type. Then STANDING_v2 is installed and the 4 clean EBs close. **Code recommends (a).**
  - (b) Apply as ruled, Kepler-90 included.
  - (c) Re-class KIC 11442793 in a ROSTER_v2: it is in the roster's EB class, but the record says it is a planet host. With (c), it leaves the EB calibration set.
- (a) and (c) can both be done.
ANSWERED 2026-11-01 21:57 PST (§31, analyst inside Matt's 16:36 ruling): YES — YSO expected signal needs a young-star code; DIP tags, never fits. REG1 resumes.
§32: waiting for Matt — analyst recommends (a) now, (c) as a ROSTER_v2 brief after. ANALYST ERROR #22 logged.

## 33. Brief RV2: FREEZE ROSTER_v2? and three per-row calls (appended 2026-11-01 22:07 PST — Matt's call; the freeze is yours)

ROSTER_v2 is drafted (data/roster/ROSTER_v2.{csv,json}): v1 + KIC 11442793 (Kepler-90) → planet-host, the one change. A new registry row, planet-host, has been added. The cross-check of every v1 row (scratchpad/briefRV2/REPORT_briefRV2.md) recommends keep for all but:
- **(i) KIC 11802860 (AW Dra), flare class:** VSX RRAB, SIMBAD RR*. Code recommends re-class to pulsator.
- **(ii) TIC 15693497 (RZ Psc), aperiodic-dust:** VSX UXOR, SIMBAD Ae*. Re-class to the YSO class, or keep. Your call; Code leans keep (the dust IS its explanation in the papers that put it there).
- **(iii) TIC 182582608 (ASASSN-21qj), aperiodic-dust:** VSX calls it NL/VY (a CV type). Code recommends keep and recording the catalogue conflict.

Say "freeze v2", with any of (i)–(iii) folded in. After the freeze: the gate switches its population list, and Y / Y2 / ST1 / TW2 / ID1 are re-measured (listed in ROSTER_v2.json).
§33 ANSWERED 2026-11-01 23:04 PST by the analyst under Matt's 21:58 standing rule: FREEZE ROSTER_v2 with (i) KIC 11802860 → pulsator; (ii) RZ Psc keep (UXOR recorded); (iii) ASASSN-21qj keep (NL/VY recorded). Matt may reverse before item 47 runs. Consequence: STANDING_v1/v2 void until re-granted (§34, written by RV2F).

## 34. RE-GRANT: the odd-even' clause's standing under ROSTER_v2 (appended 2026-11-01 23:11 PST — Matt's call; STANDING_v1/v2 are VOID until you answer)

Measured over Y2's 187 rows re-labelled under ROSTER_v2 at 4487948a + uncommitted, results/relabel/35e0a1bb54ca/SUMMARY.json. EB door v2's odd-even' clause at p99 (THRESHOLD_periodic_v1):

| | fits | of |
|---|---:|---:|
| eclipsing-binary | 4 (KIC 4848423, 7866921, 8246781, 7830637) | 19 |
| nearby-blended-eb (allowed) | 0 | 21 |
| other non-EB roster rows (false fits) | **1 (KIC 11442793 = Kepler-90, planet-host)** | 55 |
| quiet (false fits) | 0 | 92 |

- **False fits:** **1 of 76** non-EB roster rows (it was 0 of 75 under v1), and **0 of 92** quiet.
- **Under v2, as if re-granted,** the five-condition exception closes exactly the 4 EBs and 0 non-EB. Kepler-90 is held by condition (5).
- **The analyst's note** (Code agrees): Kepler-90's odd-even' fit is a PLANET-HOST false fit. A multi-planet system whose transits differ in depth fails odd/even. So the planet-tag condition belongs at the CLAUSE level (the EB door's odd-even' clause never fits a KOI CONFIRMED / CANDIDATE or VSX EP star), not only in the tripwire exception.
- **Options:**
  - (a) Re-grant STANDING_v3 = v2's rule + the clause-level planet exclusion: the measured false fits become 0 / 75 + Kepler-90 excluded.
  - (b) Re-grant v2's rule as is: the exception already holds Kepler-90.
  - (c) No re-grant yet.
- Until you answer, no disposition is set anywhere. The 4 closed EBs' dossiers now record "standing void … re-grant requested".
§34 ANSWERED 2026-11-02 01:16 PST by the analyst under Matt's 21:58 rule: (a) — STANDING_v3 (item 50). Matt may reverse.

## 35. The blend door needs what Beacon does not have (appended 2026-11-02 01:17 PST — Matt's call; nothing blocks)
AA → AA2 → AA3 all failed their expectations for one physical reason (Code, F62): a deep eclipse ON the target still moves a flux-weighted centroid toward any neighbour in the aperture, so centroid statistics alone cannot separate on-target from off-target; KOI vetting compares against a PRF-modelled expectation. To build it properly: (1) Kepler PRF files from MAST (new downloads, ~ hundreds of MB — your network ruling), (2) a grading population of real NEB/BEB cases bigger than 6 detected rows (TFOP SG1 lists; a host ruling). Until then the blend door is COULD-NOT-RUN in every dossier (never passed), and G3 (difference image) is reported as a diagnostic. Say "build it" with both hosts, or "park it".

## 37. RE-GRANT after prep v2: STANDING_v3 is VOID (appended 2026-11-02 09:48 PST — Matt's call, or the analyst's under the 21:58 rule; nothing else blocks)
Brief Q2 changed beacon/prep.py (v2) and added THRESHOLD_aperiodic_v3 (a decision input), so both bindings in STANDING_v3's grant moved: beacon/prep.py cbb392fd6bad != 21081dc35f89 at grant; gate fingerprint (without standing files) 34c3f029b723 != f9c4ae887aab at grant (results/decide/q2_void_dry/SUMMARY.json). Gate 57a34ae17e6e PASSED 372/0/0/0 (results/gate/57a34ae17e6e/RESULT.json).
- **What the standing rests on did NOT change.** The odd-even' clause is the EB door on the periodic fold of PREP V1 flux (Y2's rows, results/doors/46643064ed5d), graded against THRESHOLD_periodic_v1 (a prep v1 null). The live survey and brightening door are now pinned to PREP_V1 explicitly. Re-measured numbers are therefore the §34 ones unchanged: EB 4/19, NEB 0/21, other non-EB 0/55 after the exclusion (Kepler-90 excluded), quiet 0/92 (results/relabel/35e0a1bb54ca/SUMMARY.json). On the aperiodic side (tripwire's other score), the Kepler roster crossing is unchanged by name, 0/98 moved (results/counterfactual/6eb81b4bd738/roster_rows.jsonl).
- **Dry-run under the void standing:** the 4 calibration dossiers (KIC 4848423, 7830637, 7866921, 8246781) would carry no disposition, the v3 one recorded as void (results/decide/q2_void_dry/). findings/ was NOT rewritten (Q2 does not name it); the board still shows "dispositions set: 4 (standing v3)" from the stored dossiers.
- **Options:**
  - (a) **Re-grant now as STANDING_v4** = v3's text, measured_on unchanged (prep v1 artifacts, which the pinned survey still uses), grant fingerprint + code shas re-bound to the Q2 tree; re-apply to the 4 dossiers. Code's recommendation: nothing the clause was measured on moved.
  - (b) **Rewrite the 4 dossiers void now (RV2F's apply_void.py) and wait** for PER2 (item 51, held on the lock) to re-measure the clause under prep v2 before any re-grant.
  - (c) Leave everything as it is until Matt looks (the board then shows dispositions the decider would not set today).
- Separately (no action asked now): switching the live survey to prep v2 waits for THRESHOLD_periodic_v2 (PER2); it would then read aperiodic v3 + periodic v2 together.
§37 ANSWERED 2026-11-02 11:01 PST by the analyst under Matt's 21:58 rule: (a) → STANDING_v4 (item 52), with the prep-v1 caveat written into the file and §38 reserved for PER2's re-measure. Matt may reverse.

## 36. Brief R1: the RFI door's per-clause accuracy; are OFF-scan hits the right known-RFI set; the allocation-table host (appended 2026-11-02 11:38 PST — Matt's call; nothing blocks; the door has NO standing)
Measured on brief X2's one cadence (DIAG_TRAPPIST1, blc04, MJD 57807, ABAB) at 4487948a + uncommitted, results/doors/6e360fd028f6/SUMMARY.json (door v1.1):
| set | n | RFI-FITS | Q1 OFF presence | Q2 zero drift | Q4 harmonics |
|---|---:|---:|---:|---:|---:|
| OFF-scan hits (known RFI) | 118 | 118 | 118 | 0 | 0 |
| filter-3 events (calibration) | 2 | 2 | 2 (S/N 30.8, 16.9) | 0 | 0 |
| filter-2 rows | 26 | 24 | 24 | 0 | 0 |
Q3 (recurrence) and Q5 (allocation) are COULD-NOT-RUN everywhere. Sensitivity (results/doors/3774621d4319/SUMMARY.json): 136/136 recovered injected tones read DOES-NOT-FIT; Q1 on them max S/N 2.98; Q1 on 112 nearby off-path positions max 4.33 (scratchpad/briefR1/q1_offset_diag.json, not pre-registered).
- **(i) Per-clause accuracy:** Q1 does the work; Q2 never fires (turboSETI drops exact-zero drift itself, min_drift); Q4 never fires on this band. Grant Q1 standing as "RFI-FITS on OFF presence", or wait for a second cadence?
- **(ii) Known-RFI set:** OFF-scan hits are RFI by the field's cadence logic, so Q1 passing them (118/118) checks the code more than the clause. A real test of Q1 needs signals known to be RFI that are NOT in an OFF hit list (e.g. a catalogued transmitter band) — which needs (iii).
- **(iii) Allocation table:** Q5 needs an FCC/ITU allocation table (and Q3 a second cadence from the BL archive). Name the host(s), or park both.
§36 ANSWERED 2026-11-02 13:04 PST by the analyst under Matt's 21:58 rule: (i) no standing from one cadence → item 53 R2 (five more cadences, same hosts as X, ≤ 16 GB); (ii) agreed; (iii) → §39.

## 39. Allocation table host for the radio door's Q5 (appended 2026-11-02 13:05 PST — Matt's call; nothing blocks)
Q5 ("catalogued RFI at the same frequency", Sheikh+2021 check 3) needs a frequency-allocation / transmitter table. Candidates: the FCC Online Table of Frequency Allocations (fcc.gov, a PDF/CSV), NTIA's table (ntia.gov), or the GBT's own RFI scans (greenbankobservatory.org publishes RFI survey data). All are NEW hosts. Say which host(s) Code may fetch from, or "park Q5".

## 40. Brief R2 STOPPED at PICK: no five cadences fit "≤ 3.5 GB each, five targets, ≤ 16 GB" (appended 2026-11-02 13:07 PST — Matt's call, or the analyst's under the 21:58 rule; nothing downloaded)
Measured over the archive's GBT filterbank cadence groups at 4487948a + uncommitted, scratchpad/briefR2/api/09_q-gbt-fil-all.body (query-files, target "", GBT, filterbank, limit 5000, cadence=True): **84 groups**. High-res (.0000) files ≤ 0.875 GB (what a 4-scan cadence ≤ 3.5 GB needs) exist for **DIAG_TRAPPIST1 only** (one target, one night, MJD 57807, four bands: the cadence on disk + 3 more). Every other group's representative file is ≥ 1.6 GB; the common shape (scratchpad/briefR2/api/10_cad-HIP35194.body) is **6 scans (ABACAD: HIP35821 ON, three different OFF targets) × 8 nodes × 4.29 GB high-res** = **25.8 GB per one-node cadence** (five ≈ 129 GB; free disk 87 GB, STOP floor 60 GB). The 7 DIAG targets with OFF partners have no filterbank files; DIAG_KIC8462852 is spliced HDF5 at 15.6 GB per high-res file (api/08). API requests used: 10 of 60; no file-host request.
- (a) **Sub-band byte ranges (Code's recommendation):** from each one-node 4.29 GB file fetch the same 8 of its 64 coarse channels in every integration (16 integrations x 33.5 MB = 0.54 GB per file; 3.2 GB per 6-scan cadence; five cadences on five targets, two+ dates, nodes != blc04 = 16.1 GB). Costs: one test request to the file host (does it honour HTTP Range?); the archive md5 cannot verify a partial file (Code would record the ranges + sha256 and check header consistency instead); a rewritten header (fch1, nchans) — a DERIVED product, provenance in the sidecar. Real 5-min, 16-integration scans: the drift step falls to ~0.0096 Hz/s, closer to the surveys'.
- (b) **Raise the disk budget** for whole files: one more 25.8 GB cadence fits above the 60 GB floor; five do not fit at all.
- (c) **DIAG_TRAPPIST1's other three bands** (9.7 GB, whole files, md5-verified): more nodes and bands, but the same target and night — Q3 recurrence across targets still could not run.
- (d) Park R2.
§40 ANSWERED 2026-11-02 15:12 PST by the analyst under Matt's 21:58 rule: (a) sub-band byte ranges with the integrity rule in OBSERVED.md. Matt may reverse.

## 41. Brief R2 (§40 a) STOPPED before any download: the five picked cadences are on a DIFFERENT file host (appended 2026-11-02 15:44 PST — Matt's call: a host ruling; nothing downloaded)
Measured over the archive's records at 4487948a + uncommitted, scratchpad/briefR2/api/09_q-gbt-fil-all.body and api/10, 15–18: the BL archive serves files from five hosts — **blpd13.ssl.berkeley.edu 57 of 84 cadence groups**, blpd0 11, blpd12 8, blpd9 4, blpd1 4. Brief X logged **blpd0 only**; BRIEF_R2 says "same host only; STOP if a download URL goes elsewhere". The five picks (ON targets HIP35821 · HIP60759 · HD_115153 · GJ_757 · HD_109376; MJD 57934/57940/57941; nodes blc03/05/02/06/01; 6 scans each) are all on **blpd13**. fetch_subband.py refused before connecting (no file-host request; API 18 of 60 — 4 of them wasted on Code's quoting slip, logged).
- (a) **Approve blpd13.ssl.berkeley.edu** (same archive, same institution, the URLs the archive's own API returns) for R2's sub-band ranges — Code's recommendation; everything else of §40 (a) as un-held.
- (b) **blpd0 only:** its 11 groups are DIAG_TRAPPIST1 x4 (one target, one night), DIAG_PSR_J0332+5434 (4.29 GB per node), LHS1140 x3 and HIP2586 (spliced 9–69 GB: sub-band ranges would work the same way), OUMUAMUA / OUMUAMUA_OFF (separate groups). A five-target pick may be possible from these after ~4 more API requests; dates 57774 / 58100 / 58110 + 57807.
- (c) Park R2.
§41 ANSWERED 2026-11-02 19:22 PST by the analyst under Matt's 21:58 rule: (a) — blpd13.ssl.berkeley.edu and any blpd*.ssl.berkeley.edu host returned by the archive's own API are approved (Matt's brief-X ruling already named "the file host(s) the archive's download URLs point at"); STOP still binds for anything outside *.ssl.berkeley.edu. Matt may reverse.

## 42. Brief SV2 changed beacon/decide.py (the label keyed on the arm), so STANDING_v4 is VOID (appended 2026-11-02 21:25 PST — the analyst's under Matt's 21:58 rule, as §37 was; nothing else blocks)
STANDING_v4 binds decide.py's sha at grant: decide.py 219678ccf9fe != cdd3e9855a05 at grant. SV2's decide change is labels only (CALIBRATION / OPEN-ARM / NOMINEE by arm; an unknown arm refused) plus a survey dossier naming its own score artifact; no verdict, clause or disposition logic moved. Measured in memory over Y2's 187 rows under ROSTER_v2 at 4487948a + uncommitted, with the grant set aside: the decider closes exactly KIC 4848423, 7830637, 7866921, 8246781 with dispositions **equal to ST4's dry-run** (results/decide/87aee50548e4/SUMMARY.json), Kepler-90 clause-excluded, 0 non-EB. findings/ NOT rewritten (SV2 does not name it); the board still shows "dispositions set: 4 (standing v4)".
- (a) **STANDING_v5 = v4 re-bound to the SV2 tree**, measured_on unchanged (Code's recommendation; the ST4 runner, re-pointed, does it with a dry-run and the gate re-run).
- (b) Rewrite the 4 dossiers void and wait.
§42 ANSWERED 2026-11-02 21:34 PST by the analyst under Matt's 21:58 rule: (a) → STANDING_v5 (item 56). Matt may reverse.

## 43. Brief R2 done: the RFI door's Q1 across six cadences; Q3's first recurrences (appended 2026-11-02 23:32 PST — Matt's call; no standing until you rule)
Measured at 4487948a + uncommitted, results/doors/13862dfb240c/SUMMARY.json: OFF-scan hits Q1 RFI-FITS **124/124** over the six cadences (X2's 118 + 6 sub-band S-band); filter-3 events: **2 in all**, both X2's, both RFI-FITS via Q1 (no other cadence covers L-band, so Q3 could not run on them); the five sub-bands (coarse 24–31) are quiet at S/N 10 — 0 hits in C and X, one 2500.000 MHz tone in S (every scan, both nights, ON and OFF: Q1 RFI-FITS 6/6, **Q3 recurs 6/6** across the two S-band targets). Sensitivity 320/320 recovered and 320/320 pass (S/N 15/25 × ±0.5/±2 Hz/s, any-event-row rule).
- (a) Q1 standing "RFI-FITS on OFF presence" now (Code: it has never misread known RFI, 124/124; but it has never been shown a population of non-RFI events — only 320 injections, which it passed).
- (b) Wait for a cadence set that carries candidate events (e.g. an L-band pair, where X2's two events could be tested for Q3 recurrence) — a next R brief's pick.
- (c) Q3 standing: not yet (one tone, one band).
§43 ANSWERED 2026-11-02 23:42 PST by the analyst under Matt's 21:58 rule: (b)+(c) — no radio standing yet; item 58 R3 will give the door real candidate events (an L-band pair). Matt may reverse.

## 38. STANDING after prep v2: THRESHOLD_periodic_v2 is frozen, so STANDING_v5 is VOID (appended 2026-11-03 07:01 PST — Matt's call, or the analyst's under the 21:58 rule)
PER2 (item 51) re-folded the 92-star null under prep v2: THRESHOLD_periodic_v2 = **60.796** (reads; v1 62.216), data/thresholds/THRESHOLD_periodic_v2.json (sha 9dd66069…), from results/score_periodic/05cc81f4eb26/null.json. A new threshold file is a decision input, so STANDING_v5's grant fingerprint moved (b2fe47a1bd88 != 34c3f029b723 at grant): **void**. Nothing reads v2 yet — decide() and the survey still name THRESHOLD_periodic_v1 and the survey is pinned to PREP_V1 — so the 4 EB closes would be identical; the void is mechanical. findings/ not rewritten; the gate re-run (stale: 28aec42d27e4) is armed before V3.
- (a) **STANDING_v6 = v5 re-bound now** (measurement unchanged: prep v1 folds, THRESHOLD_periodic_v1), as ST5 — a ~10-minute item after the gate re-run.
- (b) **Re-measure under prep v2 first:** the EB door on the 95 ROSTER Kepler 30-min rows RE-FOLDED under prep v2 (the quiet half = PER2's folds) at THRESHOLD_periodic_v2 — ~9 h at 4 workers under the lock (Code proposes it as 51b after 29 V3 and 58 R3); then STANDING re-granted under prep v2 and decide()/the survey switched to v2 together (aperiodic v3 + periodic v2).
- Code's recommendation: (a) now (keeps the 4 calibration closes honest on the board), then (b) as 51b.
§38 ANSWERED 2026-11-03 07:57 PST by the analyst under Matt's 21:58 rule: (a) now (item 60 ST6, re-bind only) AND (b) as item 59 PER2b (the prep-v2 re-measure, after V3 and R3; its numbers go to §44, which is where the real re-grant and the prep-v2 switch will be decided). Matt may reverse.

## 45. Brief R3: Q3 as pre-registered tests "the same signal", not "the same transmitter" (appended 2026-11-03 17:18 PST — Matt's call; no standing anywhere)
Measured at 4487948a + uncommitted, results/doors/9f6b55841860/SUMMARY.json: Q3 ran on X2's two filter-3 events against the L-band pair (LHS1140 MJD 57774, KEPLER-160 MJD 59014): **0/2 recur** by the rule (the two signals' own drift ranges over their own cadences must overlap: X2's event 3 spans 122 Hz; the new hits 238–983 Hz; the nearest falls 747 Hz short). Yet a carrier at **1492.972–1492.977 MHz** is in EVERY scan, ON and OFF, of both new targets (S/N 38–116, drift −0.31 to +0.49 Hz/s) — 1.0–3.9 kHz from X2's DIAG_TRAPPIST1_3 (1492.973181 MHz, MJD 57807): the same transmitter family on three nights over three years, missed by a drift window. An X2 OFF hit at 1441.946666 MHz did recur by the rule (LHS1140 1441.946641, 25 Hz). Controls 0 hits. OFF hits Q1 130/130 over eight cadences.
- (a) Add a second recurrence clause Q3' with a FIXED frequency tolerance (the field's archival test, Price 2020 "found in N other targets"; a tolerance to rule, e.g. ±5 kHz) beside the drift-window Q3 — pre-registered as a new door version, re-graded on the eight cadences.
- (b) Widen Q3's own window to max(drift window, a fixed tolerance).
- (c) Leave Q3 as is (it answers "the same signal"; X2's event 3 stays RFI-FITS via Q1 anyway).
§45 ANSWERED 2026-11-03 18:21 PST by the analyst under Matt's 21:58 rule: (a) — a second clause Q3' at ±5 kHz, pre-registered as door v1.2, with a distance table so the tolerance can be re-ruled on data (item 61 R4). Q3 unchanged. Matt may reverse.

## 44. Brief PER2b: switch decide() and the survey to prep v2 together? (appended 2026-11-04 00:26 PST — Matt's call; no standing granted in item 59)

Measured over 187 rows (the 95 ROSTER Kepler 30-min rows re-folded under prep v2, plus PER2's 92 quiet folds) at 4487948a + uncommitted, results/doors/8f76e7ee511f/SUMMARY.json. EB door v2 at THRESHOLD_periodic_v2 = 60.796:
- odd-even' at p99: EB **4/19** (KIC 4848423, 7866921, 8246781, 7830637, the four STANDING closes). Non-EB roster rows: 1/76 before the exclusion (Kepler-90) and **0/75** after. Quiet: **0/92**.
- Monotonicity against Y2 (prep v1, THRESHOLD_periodic_v1; results/doors/46643064ed5d/rows.jsonl): **0 rows changed their p99 verdict and 0 changed their clauses.** The by-name list is empty.
- E1, E2 and E3 all held. Report: scratchpad/briefPER2b/REPORT_briefPER2b.md.

The proposed SWITCH, as one change:
- decide() and beacon/survey.py drop the PREP_V1 pin and read prep v2 + THRESHOLD_aperiodic_v3 + THRESHOLD_periodic_v2 together.
- The brightening door's PREP_V1 pin goes with them, unless ruled to stay.
- That edit voids STANDING_v6 by the fingerprint rule. The standing is then re-granted as STANDING_v7 on THIS prep-v2 measurement (an ST item: dry-run 187 → install → re-apply the 4 dossiers → gate re-run), not re-bound.

- (a) Switch now, as one item (code edit + tests + ST7 + gate), before the next survey run.
- (b) Switch, but keep the brightening door on PREP_V1 until its own prep-v2 grade.
- (c) Stay on prep v1 for now. The prep-v2 numbers stay on record and nothing moves.

Code's view: (a) is supported by the measurement, since nothing moved by name. (b) applies only if the brightening door's prep-v1 grade is wanted as its sole standing basis.

## 46. Brief R4: the Q3' tolerance, from the distance table (appended 2026-11-04 00:28 PST — Matt's call; no standing anywhere)

Measured over the eight cadences on disk at 4487948a + uncommitted, results/doors/8c79668c6e2b/SUMMARY.json:
- **0 verdict flips** between the old rule and v1.3 on 160 rows (130 OFF hits, 2 filter-3 events, 28 filter-2 rows).
- X2's event 3 is found in **2 other targets** at ±5 kHz (KEPLER-160 at 0.675 kHz, LHS1140 at 3.294 kHz). At ±1 kHz it is found in 1. Event 24 is found in 0 (nearest 685 kHz).
- Covered OFF-hit distances have **no values between 3.86 and 74.0 kHz.** OFF hits caught: 12 at ±1 kHz, 16 at ±5, 16 at ±25.
- R2's 320 injected tones are falsely caught 0 times at every tolerance. That carries no information, because every tone's nearest other-target hit is > 100 kHz away or not covered.
- Report: scratchpad/briefR4/REPORT_briefR4.md.

- (a) Keep ±5 kHz. It sits inside the measured gap, it catches event 3's two recurrences, and it is the analyst's pre-registered number.
- (b) Widen to ±25 kHz. Identical on this data, and more margin for kHz-wandering carriers.
- (c) Narrow to ±1 kHz. Loses 4 OFF hits and event 3's LHS1140 recurrence.
- (d) Hold the tolerance open until more cadences fill the 1–100 kHz range. Eight cadences give 35 covered OFF hits, and the tone check has no power.

Code's view: (a) or (b) give the same answer here. The data cannot choose between 5 and 74 kHz; only more covered cadences can.

## 47. Brief V4: a drifting-period score as a second statistic, or family 3 as a stated limit? (appended 2026-11-04 00:32 PST — Matt's call; nothing adopted)

Measured over family 3's 24 injected series + the 3 hosts' un-injected flux at 4487948a + uncommitted, results/score_periodic/v4_722dc89fed84/SUMMARY.json:
- A linear-chirp fold over ±10% of P × dP/P ∈ {0, ±0.25, ±0.5, ±1, ±2, ±4}% recovers **24/24** at their true (P', dP). V3's plain fold recovered 0/24, with 4 crossings at a wrong period.
- Chirp z 56.9–424.7; 22/24 exceed the plain fold's 60.796.
- **Null:** the chirp maximum minus the dP = 0 maximum is 4.1–12.3 z in-window. 4 of 6 null maxima sit at the grid edge (±4%). A full-grid chirp threshold is NOT measured; that needs a 92-star chirp null.
- **Cost (projected):** ≈ 4,095 s per star, one worker, ≈ 3.4× the plain fold's 1,215 s. A 92-star null is ≈ 105 worker-hours (≈ 26 h at 4 workers).
- Report: scratchpad/briefV4/REPORT_briefV4.md.

- (a) Pre-register a drifting-period score as a SECOND statistic, with its own 92-star signal-free null, its own threshold and its own doors. First vectorise chirp.py inside beacon/ with the dP = 0 ≡ score_periodic test, then run the null (≈ 1 day at 4 workers under the lock).
- (b) Record family 3 (period drift ≥ 0.5% per cycle) as a STATED LIMIT of the periodic arm, in the arm's description and on every survey ledger. Revisit only if a reason arrives.
- (c) (b) now, and (a) later as a targeted pass: the chirp only on stars that are already nominated or on a short list, never survey-wide.

Code's view: the measurement supports (a) being feasible. The open number is the full-grid chirp threshold, and only (a)'s null can give it. (c) keeps the survey cost unchanged in the meantime.
§44 ANSWERED 2026-11-04 00:37 PST by the analyst under Matt's 21:58 rule: (a) — switch decide(), the survey AND the brightening door together, then GRANT STANDING_v7 on the prep-v2 measurement (item 63 SW1). The by-name monotonicity list is empty (0 of 187), so there is no monotonicity event to escalate. Matt may reverse.
§46 ANSWERED 2026-11-04 00:37 PST: (a) — Q3' stays at ±5 kHz, recorded in the door file as PROVISIONAL because the measured distance gap (3.86–74 kHz) cannot distinguish 5 from 74; R4's distance table is the record; it is re-ruled when covered cadences populate 1–100 kHz.
§47 ANSWERED 2026-11-04 00:37 PST: (c) — family 3 is recorded NOW as a stated limit of the periodic arm (item 64 LIM1), and the chirp fold stays a targeted pass for already-nominated stars, never survey-wide, until it has its own null and threshold.

## 48. Do you want to spend a day measuring the chirp fold's own null? (appended 2026-11-04 00:37 PST — Matt's call; nothing waits on it)
V4 says the drifting-period fold works (family 3: 24/24 vs the plain fold's 0/24) and costs ≈ 3.4× the plain fold. To make it able to NOMINATE anything it needs what every Beacon statistic needs: a 92-star signal-free null, its own threshold file, and its own doors — ≈ 26 h at 4 workers under the lock, plus a vectorised chirp module and its dP = 0 ≡ score_periodic test. Say "measure the chirp null" and it is queued as a one-day item; say nothing and family 3 stays a stated limit with the chirp available only as a targeted look at stars already nominated. The honest argument for spending the day: a technosignature has no reason to keep a Keplerian period, so this blind spot sits exactly where Beacon's subject matter lives.

## 49. Brief SW1 STOPPED before step 4: 2 of the 187 move under the switch, both in the brightening door (appended 2026-11-04 01:00 PST — Matt names his acceptance, per the brief; no standing has been installed)

Measured over Y2's 187 rows + the 50 first50 survey rows at 4487948a + uncommitted, scratchpad/briefSW1/dry_SUMMARY.json. BEFORE = the installed tree with STANDING_v6 valid (dry_before.jsonl, sha ec56238e…); AFTER = the switched tree with the STANDING_v7 candidate (scratchpad/briefSW1/STANDING_v7_candidate.json, not installed). A move is a change in rung, dispositions (standing version label aside), any door's (verdict, clauses), clauses_excluded or tripwire.
- **EB doors (v1 and v2): 0 moves on the 187.** F78 holds through decide(). The 4 EB closes are identical except "standing v6" → "standing v7". Kepler-90's clause is still excluded, and no non-EB closes.
- **The 50 survey rows: 0 moves, 0 crossing changes.** KIC 7953701 (S 48.01) still crosses 34.622. Their scores are the ledger's (prep v1, as run).
- **2 moves on the 187, both from the brightening door re-graded under prep v2** (step 2, results/doors/cf27909e2e60 against AC's results/doors/ed69ce2cf5a5):
  - **KIC 7659570 (V344 Lyr, CV):** DOES-NOT-FIT either way; clauses B2+B4 → B4.
  - **KIC 5523157 (CV):** DOES-NOT-FIT (B4) → **BRIGHTENING-FITS (B1+B2+B4)**. With its identity row KNOWN-FITS as a CV, the rung moves **engine → concurrence**. The brightening door has NO standing, so no disposition is set.
- **Brightening grade, prep v2:** 14 crossings (3 CV, still crossing: B1 held); fits CV 1/3 (AC: 0/3); dust 0, quiet 0 (B2 held); 2 rows moved (B3 held: ≤ 2).
- **The tree now:** steps 1–3 are in place (decide, survey and the brightening door read prep v2 + aperiodic v3 + periodic v2; tests 198 passed, 1 skipped, the skip being ST4's real-tree check, which skips because STANDING_v6 is void). STANDING_v6 is **void by the fingerprint rule** (decide.py changed), so a fresh decide() sets no disposition. findings/ is untouched: its 4 dossiers still read "standing v6". The gate has not been re-run.

- (a) Accept both moves. They are a door with no standing answering a CV better under prep v2 (KIC 5523157 now fits by its own clauses; concurrence is the identity + matching-door rule, not a close). Code installs STANDING_v7 on the then-current tree (after LIM1), re-applies the 4 dossiers, re-runs the gate and puts "standing v7 (prep v2)" on the board.
- (b) Keep decide() reading AC's prep-v1 brightening grade while everything else switches. The 187 then move 0 and v7 can be granted, but decide's brightening input stays prep v1 while the survey's live door runs prep v2.
- (c) Revert steps 1–3. STANDING_v6 becomes valid again; prep v2 waits.

Code's view: (a). Neither move touches a door with standing, and the by-name list is exactly the two rows above.
§49 RULED 2026-11-06 08:43 PST (MATT, by name): (a) accept both moves — KIC 7659570 (clauses B2+B4 → B4) and KIC 5523157 (DOES-NOT-FIT → BRIGHTENING-FITS, rung engine → concurrence). This is the named acceptance the standing law requires for a cutover. SW1 resumes at step 4.
§48 RULED 2026-11-06 08:43 PST (MATT): "measure the chirp null" → item 65 CH1.
§39 RULED 2026-11-06 10:37 PST (MATT): greenbankobservatory.org and fcc.gov approved → item 68 Q5A.
§35 PART-RULED 2026-11-06 10:37 PST (MATT): "spend the disk" — Kepler PRF files approved → item 69 AA4.

## 51. The blend door's other half: a real NEB/BEB list (appended 2026-11-06 10:38 PST — Matt's, and only Matt's)
The PRF (§35, approved) fixes the centroid test's EXPECTATION. It does not fix the POPULATION: AA3 could grade only ~6 detected nearby-blended-EB rows, and no door earns standing on six rows however clean its clauses are. The fix is a list of candidates the field resolved as nearby/blended EBs — TFOP SG1's observation tables on ExoFOP, which Matt's approved ExoFOP account can reach. Two ways, his choice: (a) Matt downloads the SG1 table and drops it in data/catalogues/incoming/, as he did for the roster's journal tables — no host approval needed, and the file is snapshotted with provenance like every other catalogue; (b) Matt approves exofop.ipac.caltech.edu and Code fetches the public portion itself. Until one of them happens the blend door stays population-limited and asks for no standing.
§51 RULED 2026-11-06 10:40 PST (MATT): exofop.ipac.caltech.edu approved → item 70 NEB1, public-only and anonymous (the analyst's rules in OBSERVED.md 10:40). His question about agent access is answered there from this session's sources, not from memory.
DESIGN NOTE B RULED 2026-11-06 10:45 PST (MATT): §C1 every star a page, filed in drawers by class + a FINDINGS drawer; §C2 one site; §C3 built as if read by others; §C4 keyed on star; §C5 before the next survey. Items 71–73.

## 52. The RFI door's Q5: the evidence is not on the two approved hosts — where should it come from, and is an uncovered epoch COULD-NOT-RUN? (appended 2026-11-06 11:12 PST by Code, item 68 Q5A — Matt's)
What item 68 found, measured at b1f3a834 + uncommitted (requests: scratchpad/briefQ5A/requests.log, 11 requests, 2.35 MB, 0 refused hosts; grade: results/doors/c45b0c4c4db4/SUMMARY.json):
- **Green Bank.**
  - greenbankobservatory.org says its GBT RFI scans are "publicly available through NRAO's Dynamic Radio Interference Finding Tool (DRIFT)", which lives at **drift.nrao.edu**. That is not an approved host, so it was not fetched.
  - The approved host carries only JPEG images: year-vs-frequency waterfalls from 2019–2024 with no intensity scale and no stated detection criterion. It also names an "RFI Query (log-in required)".
  - So there is no machine-readable survey and no criterion to quote. Reading features off pixels would invent the cut the brief forbids, so it was not done.
- **FCC.** Both www.fcc.gov and transition.fcc.gov answered **HTTP 403 Access Denied** from their edge. Code did not change its User-Agent to get past it, because that would be evading a bot block. The table was not obtained.
- **Coverage, even with DRIFT.** GBO's stated span is 2019–2024. Of the 12 cadence files on disk (the eight cadences; R3's two targets carry 3 sub-bands each), only Kepler-160's three (MJD 59014, 2020-06-18) fall inside it. Every 2017 cadence (TRAPPIST-1 with X2's two events; LHS1140; the 5 S/C/X-band cadences) predates every scan shown. Whether DRIFT reaches back to 2017 is not known from the approved host.
- **Grade.** Door v1.4 (Q5 as the pre-registered OR-term, halves recorded apart) reproduces v1.3 exactly: 0 flips on 160 rows. Q5 ran on 0 rows and 0 of R2's 320 tones. The 2500.000 MHz expectation could not be tested.

Matt's choices (the analyst may recommend):
- (A) Survey source: (a) approve drift.nrao.edu (NRAO's own GBT RFI tool) for a bounded fetch under the same rules; (b) Matt exports what he wants from DRIFT into data/catalogues/incoming/; (c) leave Q5(i) unbuilt and recorded as could-not-run.
- (B) Allocation table: (a) Matt drops the FCC table (fcctable.pdf) into data/catalogues/incoming/ and Code snapshots it with provenance; (b) leave Q5(ii) unbuilt.
- (C) Coverage rule, the brief's own question: is a frequency/epoch with no covering scan COULD-NOT-RUN for (i), never a pass? The analyst's view in the brief is yes. v1.4 is written that way, and the test pins it.
- (D) Feature criterion: whatever the chosen survey states as its own detection criterion, quoted. If it states none, does Q5(i) stay could-not-run rather than take a cut Code invents? Code's recommendation is yes.

## 53. NEB_v1: freeze the blend door's population? And it is TESS-only, while AA4's PRF is Kepler's (appended 2026-11-06 11:19 PST by Code, item 70 NEB1 — Matt's)
**What NEB1 found.** The SG1/TFOPWG resolutions ARE public. ExoFOP's TOI table carries `TFOPWG Disposition` and the resolution in words ("retired as TFOP FP/NEB"). It was fetched anonymously: 4 requests, 7.53 MB, no login, no cookie, no credential.

**The draft.** NEB_v1, pre-registered (PREREGISTRATION_NEB1 sha a38ca40b…). Measured over ExoFOP's public TOI table (8,151 rows) at b1f3a834 + uncommitted, scratchpad/briefNEB1/SUMMARY.json:
- **382 positive stars**: TFOPWG FP + NEB/BEB in the field's words. NEB 376, BEB 4, NEB+BEB 2. Detection source: QLP 281, SPOC 98, other 3.
- **382 negatives**: CP/KP on-target planets drawn 1:1 per TESS-mag bin, seed 20261106, no shortfall.
- Recorded, not classed: 47 APC-with-NEB/BEB (the field's own "ambiguous") and 4 hedged FP mentions.
- Wilson 95% half-width at n = 382: 0.050 at p = 0.5, 0.030 at p = 0.9, 0.022 at p = 0.05. At AA3's n = 6 it was 0.31.

**THE CATCH, stated loudly.** NEB_v1 is TESS (21″ pixels); ExoFOP-TESS has no Kepler/K2 NEB resolutions. AA4 (item 69) builds the blend door's centroid expectation from Kepler PRF files (4″ pixels). So **a Kepler-PRF clause cannot be graded on NEB_v1 as it stands**. Grading the door on TESS rows needs TESS's own PRF/PSF model and a TESS centroid test. That would be a new clause, not AA4's.

Matt's choices:
- (a) Freeze NEB_v1 as drafted, and queue a TESS centroid clause (TESS PRF from MAST) to be graded on it. AA4 then grades the Kepler clause on what it can and stays population-limited.
- (b) Do not freeze; find a Kepler NEB population instead. Kepler's DR25 centroid-offset flag `koi_fpflag_co` is in Beacon's own cumulative snapshot, but it is the pipeline's flag, not a field resolution like SG1's.
- (c) Freeze NEB_v1 and also draft a Kepler population from (b), so both missions are graded, each by its own instrument model.

Light-curve loadability is a proxy (TESS sectors non-empty). It is verified only when pixels are fetched, after a freeze.

## 54. AA4's PRF files live on archive.stsci.edu, not the loader's mast.stsci.edu: approve that host? (appended 2026-11-06 11:19 PST by Code, item 69 AA4 HELD at step 1 — Matt's, or the analyst's under the 21:58 rule; Code's recommendation is below)
- **Where the files are.** The Kepler PRF calibration files sit at `archive.stsci.edu/missions/kepler/fpc/prf/` (kplrMM.O_2011265_prf.fits, one per module/output). This is the URL lightkurve 2.6.0's own `KeplerPRF` downloads from (read from the installed package, no network). archive.stsci.edu is STScI's MAST archive server. But it is NOT the loader's host: Beacon's every MAST call and the tests' allowed set are mast.stsci.edu only.
- **The conflict.** AA4's rule says "MAST only (the existing loader and hosts)". Every new hostname so far has had a named approval (§39, §41, §51). So Code did not contact it, not even with a HEAD request to learn the file sizes.
- **What step 1 found offline.** Measured over AA's 74 rows at b1f3a834 + uncommitted, from the TPF headers named by results/doors/fe5870674e31/rows.jsonl: 72 TPFs on disk sit on **54 distinct channels**. KIC 8462852 is on channel 56 (Q16). 2 rows have no TPF. The per-file size is not known; 54 files may or may not fit the ≤ 500 MB budget.
- **Code's recommendation:**
  - (a) Approve archive.stsci.edu for this brief only, path /missions/kepler/fpc/prf/, ≤ 54 files, ≤ 500 MB, sequential, BEACON_MAX_MAST_DOWNLOADS=1, each with a sidecar + PROVENANCE.
  - If the 54 channels exceed 500 MB, fetch channels in descending row count until the budget is reached. The rows left uncovered are COULD-NOT-RUN for G2''', never a pass.
  - The alternative, (b), is that Matt drops the 2011265 PRF tarball or the needed channel files into data/catalogues/incoming/.
- **Context (§53):** NEB_v1 is TESS-only. Even with the PRF, AA4 grades G2''' on AA3's ~6 detected Kepler NEB rows and stays population-limited. AA4's own text already says so.
§54 ANSWERED 2026-11-06 12:53 PST by the analyst under Matt's 21:58 rule: (a) archive.stsci.edu approved for AA4, bounded. §53 ANSWERED: (c) — NEB_v1 frozen (item 74), KEPNEB_v1 drafted apart. §52 ANSWERED: (A)(a) drift.nrao.edu approved; (B)(a) Matt downloads fcctable.pdf into data/catalogues/incoming/ (their edge blocks automated clients; Beacon does not evade that); (C) yes; (D) yes. Matt may reverse any of these.

## 56. Q5 still runs on nothing: a DRIFT coverage window, and DRIFT's allocation layer as (ii)? (appended 2026-11-06 13:30 PST by Code, item 76 Q5B — the analyst's under the 21:58 rule, or Matt's; Code's recommendation below; nothing blocks)
- **What Q5B found** (report scratchpad/briefQ5B/REPORT_briefQ5B.md):
  - DRIFT holds GBT RFI scans 2008–2026 on L, S, C and X, each dated to a day. L-band has no scans in 2016–2018.
  - Under the ruled "no invented cut", a scan covers only its own date. That leaves **0 of the 12 BL cadences covered**. The nearest scans are 2–11 days away; X2's TRAPPIST-1 events are in 2017, in L's gap.
  - DRIFT also serves an **allocation layer** (federal / non-federal / shared, US-table terms) whose source and edition it does not state. X2's two events sit in its 1.435–1.525 GHz "MOBILE (aeronautical telemetry)" band.
- **(i) Coverage.** The choices:
  - (a) rule a window of ± N days, with N named by the ruler;
  - (b) choose BL cadences that fall on DRIFT scan dates;
  - (c) leave (i) unbuilt for these eight cadences.

  Code recommends (c) for L-band, which has no scans near 2017. For S, C and X a window is a judgment about how fast the GBT RFI environment changes, so it is not Code's to make.
- **(ii) Source.** The choices:
  - (a) accept DRIFT's layer as the table, with "source/edition not stated" carried in every row;
  - (b) keep waiting for Matt's fcctable.pdf in data/catalogues/incoming/, as ruled in §52 (B)(a).

  Code recommends (b): the ruling names the FCC table, and an unstated edition cannot be quoted as one.
§56 ANSWERED 2026-11-06 15:03 PST by the analyst under Matt's 21:58 rule: (i) L-band unbuilt for these cadences (no 2016–18 scans); S/C/X window ±30 days, a ruled number with its reasoning in OBSERVED.md, re-rulable; (ii) wait for Matt's fcctable.pdf; DRIFT's allocation layer recorded as information only. Item 77.

## 58. Blend door v4: which reading of "a fit that hits a bound" is the verdict, and re-fetch AA's 11 timed-out Gaia cones? (appended 2026-11-06 15:31 PST by Code, item 78 AA6 — the analyst's under the 21:58 rule, or Matt's; Code's recommendation below; nothing blocks)

**What AA6 found** (report scratchpad/briefAA6/REPORT_briefAA6.md; measured over AA's 74 rows, 24 detected, at b1f3a834 + uncommitted, results/doors/06c8f93b5df8/SUMMARY.json):
- **The tie fixed the swap.** Boyajian's target now holds 228,783 e/s; AA4 gave it 0.
- **The pre-registered STRICT reading stops G2'''' on 12 of 24 detected rows**, because their scene fits sit at a bound:
  - 11 at a Gaia flux bound, almost all on faint neighbours. Boyajian's 8 neighbours hold 25–927 e/s each against the target's 228,783.
  - 1 at the offset bound.
- **5 more rows have no Gaia G for the target.** AA's cones timed out on 11-01.
- So the strict clause is defined on only 6 of 24 rows.
- **The offset-only reading** runs on 17 rows. It fires on 3 of 6 NEB rows and 0 of 11 others. Boyajian's star reads χ'''' 2.62 (no fire), KIC 9307423 1.76, KIC 9762519 1.08.

**(i) Which reading is the verdict:**
- (a) keep the strict reading (any bound → COULD-NOT-RUN);
- (b) make the offset-only reading the verdict. The fluxes stay tied either way; a flux at its window's edge is still a sane flux.
- (c) strict only for a neighbour holding ≥ X of the aperture light, with X named by the ruler.

Code recommends **(b)**. The tie is what makes the scene sane, and it holds in both readings. The offset bound is what catches a swap: KIC 4935914 stopped there. Under (a), half the rows cannot run on neighbours that hold under 1% of the light. (c) needs a number that is not Code's to pick.

**(ii) Re-fetch the 11 timed-out Gaia cones?** Same query, same host (gea.esac.esa.int), ≤ 11 requests, as a new snapshot with its own PROVENANCE entry; AA's snapshot is kept.

Code recommends **yes**. Without them, KIC 7866921 (one of the brief's E3 rows) and 4 other rows cannot be tested at all.

## 55. Freeze KEPNEB_v1? And a TESS TPF size probe before AA5 spends the TPF bill? (appended 2026-11-06 15:45 PST by Code, item 74 NEB2 — the analyst's under the 21:58 rule, or Matt's; Code's recommendation below; nothing blocks)

**(i) KEPNEB_v1, drafted and NOT frozen.**
- File: scratchpad/briefNEB2/KEPNEB_v1_draft.csv / .json (sha 0d272755…).
- Positives: 1858 kepids with a KOI flagged koi_fpflag_co = 1, the Kepler pipeline's centroid-offset flag.
- Negatives: 1858 CONFIRMED KOIs with all four FP flags at 0, drawn from 1945 by default_rng(20261106).
- The draw is 1:1 overall, not per Kp bin, because Beacon's cumulative snapshot carries no Kepler magnitude. That is stated in the json.
- The json's first line: "PIPELINE FLAG (Kepler DR25 koi_fpflag_co), not a field resolution — graded as ASSISTED, apart from NEB_v1".
- Source note: the snapshot is the NASA Exoplanet Archive's `cumulative` table, not `q1_q17_dr25_koi`.
- Wilson 95% half-width at n = 1858: 0.023 at p = 0.5.

The choices:
- (a) freeze as drafted (data/neb/KEPNEB_v1.{csv,json}, 0444);
- (b) first fetch Kp and redraw 1:1 per Kp bin. That needs network, from the archive host Beacon's snapshot came from;
- (c) do not freeze.

Code recommends **(a)**. The 1:1-overall draw is stated, and a per-bin redraw can be KEPNEB_v2.

**(ii) The TPF bill (step 4).** Count × size; the counts are from the sidecars on disk.

| population | what | count | size each | bill |
|---|---|---:|---|---|
| NEB_v1 | SPOC 2-min sectors (one TPF per SPOC light-curve sector, ASSUMED) | 4,741 | NOT measured | unknown |
| NEB_v1 | FFI-only sectors (TESScut cutouts) | 345 | NOT measured | unknown |
| KEPNEB_v1 | one long-cadence TPF per star (the event quarter) | 3,716 | 2.59 MB (measured, AA's 72 TPFs: 186.6 MB) | ≈ 9.6 GB |
| KEPNEB_v1 | every quarter, at most 18 per star | ≤ 66,888 | 2.59 MB | ≤ 169 GB |

- No TESS TPF has ever been downloaded by Beacon, and this brief allowed light curves only.
- The choice: (a) allow a probe of ≤ 5 SPOC TPFs plus ≤ 5 TESScut cutouts (MAST only, BEACON_MAX_MAST_DOWNLOADS=1) to measure size per sector before AA5's brief sets a budget; or (b) let AA5's brief set its own budget blind.

Code recommends **(a)**.
§58 ANSWERED 2026-11-06 17:11 PST by the analyst under Matt's 21:58 rule: (i) (b) offset-only reading is the verdict, flux-at-bound flagged (item 81 AA7); (ii) yes, re-fetch the 11 Gaia cones (item 80 NEB3). §55 ANSWERED: (i) (b) fetch Kp and redraw per bin, then freeze (item 80); (ii) (a) the TPF probe (item 80). Item 79 STR: yes, re-bind as v8. Matt may reverse any of these.

## §60 — item 80 NEB3: TESScut's redirect host, and AA's 10 Gaia cones that ESA refused (written by Code 2026-11-06 18:00 PST)

**(i) TESScut needs a host that has not been approved.** MAST's cutout endpoint (`https://mast.stsci.edu/tesscut/api/v0.1/astrocut?...`) answers **303** to `stpubdata.s3.amazonaws.com`. That is MAST's own public bucket `stpubdata`, reached by S3's global hostname.
- The 2026-10-28 20:25 ruling approved MAST's 307 to `stpubdata.s3.us-east-1.amazonaws.com`, the same bucket's regional hostname, which the SPOC TPF downloads used.
- NEB3's host guard refused the new name, so **all 5 TESScut cutouts failed** (TIC 5024743 s8, 9102327 s2, 9837861 s73, 16102323 s75, 20892672 s2), with **0 bytes fetched** from it (scratchpad/briefNEB3/requests.jsonl, 5 "refused" lines). lightkurve then reports this as "too near the edge of the FFI". It is not that.
- The SPOC half of the probe completed: 5 of 5 files measured (scratchpad/briefNEB3/tpf_probe.json). The median is 48,458,880 B per sector, with a range of 45.8–80.4 MB. Times 4,741 SPOC sectors in NEB_v1, that is a **bill of ≈ 229.7 GB**, with a range of 217–381 GB.
- The choices:
  - (a) approve `stpubdata.s3.amazonaws.com` **only as MAST's 303 target for TESScut cutouts**, then re-run the 5-cutout half of the probe (≤ 5 files);
  - (b) do not approve: AA5 measures FFI-only stars without cutouts (it would lose 72 of 382 positives, the FFI-only ones);
  - (c) Matt rules.
- **Code recommends (a).** It is the same MAST bucket, reached only by MAST's own redirect, and bounded to TESScut.

**(ii) AA's Gaia cones: 1 of 11 fetched.** gea.esac.esa.int timed out once and then returned **HTTP 503** to 20 of 22 requests between 17:52 and 17:54 PST. Only KIC 5903301 came back, with 5 rows, in data/catalogues/gaia_neighbours_2026-11-06.csv. By the pre-registration, the other 10 "stay missing", and KIC 7866921 is among them.
- The choices:
  - (a) one more pass for the 10 later, once ESA's TAP answers (≤ 20 requests, same query, same rules), into a second snapshot `gaia_neighbours_2026-11-06b.csv`;
  - (b) leave them missing.
- **Code recommends (a).** A 503 is the server saying it is unavailable; it says nothing about the stars.

NEB3's other parts are not held: (1) KEPNEB_v1 is frozen and the gate is re-running; (2) closed as pre-registered; (3) the SPOC half is done.

## §61 — item 75 AA5: the neighbour catalogue for TESS, and the pixel source (written by Code 2026-11-06 18:12 PST)

**AA5 is HELD after its no-network groundwork.** The PRF files are fetched (8 tarballs, 166,473,638 B, 816 images, data/prf/PROVENANCE.json `tess_prf`), `TessPRF` is built (beacon/door_blend.py), tests pass 12/12 (48/48 blend), and fail-first is logged (scratchpad/briefAA5/must_fail.log). Grading needs two things the brief does not settle:

**(i) The neighbour catalogue.** G2'''' ties every neighbour's flux to a catalogue magnitude (±0.5 mag). On 21″ pixels that needs a cone of about 2–3 px (≈ 60″) around each of the 240 described NEB_v1 stars. AA5's HOSTS line names archive.stsci.edu (the PRF path) and MAST for TPFs only, so it does not name a catalogue.
- (a) **The TIC v8.2 at MAST:** `astroquery.mast.Catalogs.query_region(..., catalog="TIC")`, one request per star (≤ 240), host mast.stsci.edu, the same host the loader uses. Its Tmag is in the TESS band, so the tie needs no colour term.
- (b) **Gaia DR3 at gea.esac.esa.int** (AA's host): G is not the TESS band. It answered 503 to 20 of 22 requests at 17:52–17:54 (§60 ii).
- (c) Matt rules.
- **Code recommends (a)**, with the tie in Tmag and the same ±0.5 mag window. The swap is stated in AA5's pre-registration.

**(ii) The pixel source.** The brief: "N TPFs × measured size ≤ 6 GB; if … larger than that allows, use TESScut cutouts." NEB3's probe gives a median of 48,458,880 B per SPOC sector. For 240 stars × 1 sector that is ≈ 11.6 GB, over 6 GB, so by the brief's own rule: **TESScut 11×11 for every star.** TESScut waits on §60 (i).
- If §60 (i) is (b), the fallback is SPOC TPFs for the first ⌊6 GB / 48.5 MB⌋ = 123 described stars by ascending TIC. The rest would be COULD-NOT-RUN "no pixels", never a pass.

Code proceeds to the next independent item. AA5 resumes from the hold when §60 (i) and §61 (i) are answered.
§60 ANSWERED 2026-11-06 19:20 PST by the analyst under Matt's 21:58 rule: (i) (a) — stpubdata.s3.amazonaws.com approved ONLY as MAST's 303 target for TESScut (the bucket Matt approved 10-28 under its regional name); (ii) (a) — retry when ESA's TAP answers. §61 ANSWERED: (i) (a) TIC at MAST, tie in Tmag; (ii) TESScut per the brief's rule. 83 STR2: yes. Matt may reverse.

## §59 — item 75 AA5: blend door standing on TESS, from the measured false-close rate on on-target planets (written by Code 2026-11-06 21:55 PST, after the AA5 grade)

**The measurement.** Measured over the 240 described NEB_v1 records at b1f3a834 + uncommitted, results/doors/10345e22a00f/SUMMARY.json. The door v4b, with the TESS PRF and the TIC Tmag tie:

| role | ran | BLEND-FITS | rate (Wilson 95%) | expectation |
|---|---:|---:|---|---|
| NEB (positives) | 118 | 105 | 0.89 (0.82–0.93) | E1 ≥ 0.60: met |
| on-target planets, CP/KP (negatives) | 104 | 61 | **0.59 (0.49–0.68)** | E2 ≤ 0.05: NOT met |

**Where the false closes come from:**
- **G1′ AND NOT on-target** fires on 44 of 104 planets. On 21″ pixels a neighbour that could host the depth is nearly always there, and "on-target" is rarely provable for a shallow transit.
- **G2''''** fires on 25 of 98 planets, 7 of them on unflagged scenes: TIC 71841620, 82308728, 141186075, 281731203, 306263608, 408310006, 436873727.
- **G3** fires on 19 of 104 planets.
- Without G1′, the door still closes 38 of 104 planets, 0.37.

The report is scratchpad/briefAA5/REPORT_briefAA5.md.

**The choices:**
- **(a)** No standing for the blend door on TESS. The door stays a measurement only, and a TESS rebuild is briefed separately: G1′ dropped or rebuilt so that the difference image must point AT the named neighbour, plus a multi-sector or 2-min pixel budget.
- **(b)** Standing for G3 alone on TESS, at its measured 0.18 false-close rate on planets.
- **(c)** Matt rules.

**Code recommends (a).** No clause or combination comes near the brief's 0.05.
§59 ANSWERED 2026-11-06 22:26 PST by the (new) analyst under Matt's 21:58 rule: (a) — no standing for the blend door on TESS; measured false-close rate on on-target planets 61/104 = 0.59 (recounted from rows.jsonl, F101), nowhere near 0.05. Nothing installed. Whether to brief a TESS rebuild of G1′ or leave the door Kepler-only is left for Matt. Matt may reverse.

## §50 — item 65 CH1: the chirp score's operating quantile, and whether a drifting-period arm gets its own doors (written by Code 2026-11-08 14:19 PST)

**The measurement.** Measured over the 92 Kepler 30-min SIGNALFREE_v1 stars under prep v2 at b1f3a834 + uncommitted, results/score_chirp/d8c36da64d69/null.json. All quantiles read.

| quantile | chirp Z | plain fold (THRESHOLD_periodic_v2's null) | lift |
|---|---:|---:|---:|
| p90 | 35.27 | 31.00 | +4.27 |
| p95 | 53.46 | 48.89 | +4.57 |
| p99 | **66.20** | 60.80 | **+5.41** |

- THRESHOLD_chirp_v1 is frozen at p99 = 66.204 under §48's "measure the chirp null", as a measurement. Nothing reads it yet.
- **Cost:** 4.0× the plain fold per star. The median star took 5,046 s against 1,255 s; the 92-star null took 31.8 h at 4 workers.
- **The tail:** 4 of the top 5 are the plain fold's own tail at dP = 0. The one chirp-made entry is KIC 10120740 at +2 % drift, lifted 47.88 → 62.86.
- Report: scratchpad/briefCH1/REPORT_briefCH1.md.

**(i) The operating quantile.**
- **(a)** p99 = 66.204, as frozen.
- **(b)** p95 = 53.457. That roughly doubles the expected signal-free nominations, about 5 per 92 stars against about 1.
- **(c)** No operating quantile until 87 CH2 measures recovery at p99 against the plain fold.

**(ii) Doors for a drifting-period arm.** The EB door's clauses (odd-even, secondary at phase 0.5, the period match to the EB catalogue) assume a constant period, and so do the periodicity/variability doors.
- **(a)** A drifting-period nomination gets its own doors, briefed and graded separately before it can stand.
- **(b)** It reuses the constant-period doors evaluated at the best-fit drift's local period, with a stated caveat on every dossier, and with no standing for any door on that arm until graded.
- **(c)** Matt rules.

**Code recommends (i)(c) and (ii)(b).**
- (i)(c): Matt's 13:55 ruling already says "nothing adopted until it's measured", and CH2 is briefed to re-ask this section with recovery numbers.
- (ii)(b): no standing is the safe floor, and the caveat keeps a reader from taking a constant-period door's verdict as meaning anything on a drifting signal.

Code proceeds; nothing depends on this until CH2 reports.

## §63 — item 86 AA8: blend door v5 standing on TESS, from the measured false-close rate (written by Code 2026-11-08 15:24 PST)

**The measurement.** Measured over the 240 described NEB_v1 rows at 710749f1 + uncommitted, results/doors/d4a9e8c5173d/SUMMARY.json. v5 = G3 ∨ G2′′′′ ∨ G1″, where G1″ requires the difference-image centroid to sit off the target and on a named TIC neighbour that could host the depth. v4b's verdicts are reproduced 240/240 first.

| | NEB positives | on-target planets (CP/KP) |
|---|---|---|
| v4b | 105/118 = 0.89 | 61/104 = 0.59 |
| **v5** | **78/112 = 0.70 (0.61–0.77)** | **41/95 = 0.43 (0.34–0.53)** |
| G1″ alone (fires) | 45/112 = 0.40 | 6/95 = 0.063 (0.029–0.131) |
| G2′′′′ | 19/112 | 25/95 = 0.26 |
| G3 | 54/112 | 19/95 = 0.20 |

- **Expectations:** E1 met (≥ 0.60); **E2 NOT met** (bar ≤ 0.05); **E3 NOT met** (G1″ fires on 6 planets, bar ≤ 5).
- **The cost:** v5 loses 28 of v4b's 105 NEB closes, all G1′-only. In 15 of them the difference centroid sits on the target; TESS's 21″ pixels do not resolve these NEBs.
- Report: scratchpad/briefAA8/REPORT_briefAA8.md.

**The choices:**
- **(a)** No standing for the blend door on TESS, v5 included. v5 stays a measurement. The planet false closes now come from G2′′′′ (25) and G3 (19), so any next TESS step targets those two, briefed separately.
- **(b)** Standing for G1″ alone on TESS, at its measured 6/95 = 0.063. That is above the 0.05 bar, and its interval reaches 0.13.
- **(c)** Matt rules.

**Code recommends (a).** No clause or combination meets 0.05. G1″ is the closest at 0.063, but its interval does not exclude 0.05.

Code proceeds; nothing depends on this.

## §64 — item 77 Q5C: RFI door v1.6, what Q5(ii) (the FCC allocation table) may do (written by Code 2026-11-08 15:52 PST)

All numbers are measured over R3's 160 rows and R2's 320 injected tones at 710749f1 + uncommitted, results/doors/e493f56289fe/SUMMARY.json.

**What reproduced and held:**
- v1.6 reproduces v1.5 on 160/160 rows.
- Q5(i), DRIFT occupancy with the ruled ±30 d S/C/X window, ran on the 6 S rows and fits all 6. It catches 8/320 tones, all S.
- The 2500.000 MHz carrier fits (ii) on 6/6 rows (E3 held).

**What did not hold:**
- **Q5(ii) catches 320/320 tones** (E4 "0 tones caught" NOT met; Code predicted this in the pre-registration).
- Across 1–14 GHz every band but the passive / radio-astronomy cells is allocated to some transmitting service. So (ii) fits 149/160 rows and every tone. It tests the band, not the signal.
- Report: scratchpad/briefQ5C/REPORT_briefQ5C.md.

**The choices:**
- **(a)** v1.6 with Q5(ii) recorded as information only, like DRIFT's allocation layer. Only (i) can close. In force: v1.6 (i) only.
- **(b)** v1.5 stays in force; v1.6 stays a measurement.
- **(c)** A narrower (ii), ruled before it is re-graded. For example, (ii) fits only together with a measured occupancy at the frequency, which is (i) again. Or only for named service classes known at GBT. It must catch 0 of 320 tones before it can close anything.
- **(d)** Matt rules.

**Code recommends (a).** (i) is an observation of the site and caught 8 tones only where DRIFT saw occupancy at those frequencies. (ii) cannot tell a tone from RFI. Those 8 tones are a cost of (i) worth stating: an injected tone at an occupied frequency is closed by design.

Code proceeds; nothing depends on this.
§64 ANSWERED 2026-11-08 17:20 PST by the analyst under Matt's 21:58 rule: (a) — Q5(ii) information only; (i) alone can fit. Checked: with (ii) withheld v1.6 = v1.5 on 160/160, so the two L-band flips do not occur under the door in force (0 verdict moves). §63 ANSWERED: (a) — no standing for blend v5 on TESS (0.43 vs 0.05). Analyst recommends PARKING the TESS blend door (Kepler path clean; surveys are Kepler) — Matt's call. Matt may reverse.

## §65 — the first survey under the prep the engine runs: re-score first50 under prep v2? (written by the analyst 2026-11-08 21:16 PST; MATT'S — a monotonicity event, never the analyst's)
Measured over 3 first50 stars in fresh processes at 710749f1 + uncommitted, scratchpad/briefSV3/e1_check_v2_rerun.json: under prep v2 KIC 7953701's aperiodic S is 16.384 (prep v1: 48.006), below THRESHOLD_aperiodic_v3 34.622 — the first survey's only crossing does not cross under the engine's current prep. SW1's "moves_first50 = 0" (F81) re-ran the decider on the prep-v1 ledger scores and never re-scored (ANALYST ERROR #29). Nothing in the tree has moved; the first50 dossiers are the prep-v1 record.
- (a) A brief FIRST50-V2: re-score all 50 under prep v2 in fresh processes (no lock contention with SV3 — run after it), dry-run decide() on the new scores, list every row whose crossing, door verdict or rung would move BY NAME; nothing applied until Matt accepts the moves by name.
- (b) Leave first50 as the prep-v1 record, labelled so in the book ("scored under prep v1; the engine now runs prep v2 — not re-scored"), and do nothing else.
- (c) Matt rules.
Analyst recommends (a): the book should show what the engine would say today, and the only way to know is to measure; applying it stays Matt's by name.
§65 ANSWERED 2026-11-09 13:05 PST by Matt: "do these now: R-scoring the first 50 stars (§65)" → (a), item 89 F50V2 (dry-run, by name; applying stays Matt's). TESS blend door PARKED by Matt (same message) → item 90 TBP (text only).

## §67 — item 91 RN1: the radio false-alarm null cannot support THRESHOLD_radio_v1 yet (written by Code 2026-11-09 13:45 PST)
HELD 91 step 3 (the threshold write); item 92 RS1 ("against THRESHOLD_radio_v1") cannot run as briefed until this is answered. §66 is left for item 89 F50V2.
Measured over the 138 false ON/OFF labellings of the 8 stored cadences at 710749f1 + uncommitted, results/radio/rn1/null.json:
- **Where events occur:** filter-3 events appear in 3/138 labellings, ALL from DIAG_TRAPPIST1, the only 4-scan whole-node cadence (M = 10.86 / 21.11 / 14.28).
- **The 6-scan sub-band cadences:** 0 events in all 133 false labellings, and 0 in their true labellings.
- **Cells by receiver (inferred from fch1):** L 3 cadences / 43 labellings, p99 18.24; S 2 / 38, p99 0; C 1 / 19, p99 0; X 2 / 38, p99 0; pooled 8 / 138, p99 13.01.
- **The known events:** TRAPPIST's 2 true events (X2's; M_true 15.11) are exceeded by its own complement labelling (21.11). They are 1/5 within TRAPPIST.
- **The power rule:** brief O's rule is n < 30 → no threshold. The 19 labellings of one cadence reuse the same hits, so Code counted CADENCES (pre-registered dissent, PREREGISTRATION_RN1 sha 8143a340…). Every cell is then UNDER-POWERED.
- **Field check:** none of Enriquez+2017, Price+2020 or Sheikh+2021 estimates a false-alarm rate for this filter (step 1).
Options:
- (a) **No THRESHOLD_radio_v1 yet.**
  - The radio arm keeps turboSETI's conventional cut (S/N 10, ON-OFF filter 3) labelled "not a Beacon-measured null".
  - RS1 is re-scoped as a measurement: its 10 L-band cadences are searched and each adds its 19 labellings to the null. Nothing is nominated on the radio side.
  - The null is re-measured when a receiver cell holds ≥ 30 cadences. After RS1, L would hold 12 six-scan cadences + TRAPPIST, so it still needs ~17 more.
- (b) **Count labellings as units** (the analyst's candidate as written) and write THRESHOLD_radio_v1 per cell: L 18.24; S/X 0 ("any filter-3 event"); C under-powered.
  - Code advises against it: L's value is one cadence's relabellings, and S/X's 0 is turboSETI's own floor restated, not a measured cut.
- (c) **Split the cell by cadence type** (receiver × scan count × bandwidth), because the null depends on scan count and bandwidth more than on receiver here.
  - Every such cell is smaller still, so (a) applies until RS1-type searches fill them.
- (d) Matt rules.
Code recommends (a): it is what the measurement supports, and it keeps RS1 useful (it grows the null).
Timing, if any threshold is written: wait until 85 SV3 releases the lock. A data/thresholds write moves the gate fingerprint, which voids STANDING_v10, which SV3 read once at start. Report: scratchpad/briefRN1/REPORT_briefRN1.md.

## §68 — item 93 PR1 PART A: pruning data/prf/tess would break 12 committed tests; and the removal itself awaits Matt's confirmation (written by Code 2026-11-09 13:47 PST)
HELD 93. Nothing has been removed. Done so far (read-only):
- 0 *.lock under data/tesscut, data/prf/tess and results/radio/r2 (re-counted).
- Gate-input check passed: no listed path is in beacon/gate.py, data/thresholds/*.json or data/standing/*.json.
- The manifest is written: scratchpad/briefPR1/pruned_manifest_A.jsonl (sha 206c374a18cc…). 1069 files, 2,233,792,098 B, every file with its sha256 and a re-fetch route (0 unrouted):
  - data/tesscut: 237 cutouts, 1,882,877,760 B. Each has the exact TESScut GET that AA5 / NEB3 logged.
  - data/prf/tess: 832 files, 350,914,338 B. Each has its archive.stsci.edu tgz URL + member path.
The conflict:
- tests/test_door_blend_aa5.py (6 tests) and tests/test_door_blend_v5.py (6 tests) build `TessPRF` from the real files under data/prf/tess (beacon/door_blend.py TESS_PRF_DIR).
- After pruning, those 12 tests would ERROR, not skip. The brief says "tests … are not re-run for this", so the break would go unseen until the next full run.
- No test reads data/tesscut.
Options:
- (a) Prune data/tesscut only (1.88 GB, no reader but the parked door's grading scripts). Keep data/prf/tess (0.35 GB) so the TESS blend tests keep running on the parked code.
- (b) Prune both. Mark the 12 tests `skipif` "pruned 2026-11-09 by PR1, re-fetchable — manifest …" (a test-file edit, fail-first on the skip). The parked TESS path is then untested until re-fetched.
- (c) Matt rules.
Code recommends (a): 84% of the bytes, and nothing in the tree goes untested.
Separately, the removal is permanent (no Trash). Code will remove files only after Matt confirms in chat which option, with the byte count above. The brief's "sure" (13:18) reached Code through the queue, and Code's rule for a permanent deletion is a confirmation from Matt directly.
PART B (results/radio/r2 *.h5, 12 files):
- Still waits: its condition is "after 91 RN1 is DONE", and RN1 is HELD on §67.
- RN1 did not read any .h5: it read only the stored .dat files (scratchpad/briefRN1/inputs.json lists all 70).
§67 ANSWERED 2026-11-09 13:52 PST by the analyst under Matt's 21:58 rule: (a) — no THRESHOLD_radio_v1; turboSETI's conventional cut stays, labelled not-measured; RS1 re-scoped as a measurement that grows the null and nominates nothing; re-measure at ≥ 30 cadences per cell. §68 ANSWERED: (a) — prune data/tesscut only (1.88 GB), keep data/prf/tess; removal only after Matt's direct confirmation (asked in chat). Matt may reverse.
§68 SUPERSEDED 2026-11-09 17:26 PST by Matt: keep the files; PR1 cancelled, nothing removed.

## §70 — item 95 N1: the EB could-not-run reason and the blend text both live in beacon/decide.py (standing-bound) — when and how to change it (written by Code 2026-11-09 18:01 PST)
HELD 95 parts (1)-code and (2). Done read-only: the diagnosis and the KIC 7292582 fact sheet (scratchpad/briefN1/REPORT_briefN1.md).
- **Diagnosis:** measured over the 41 SV3 ledger lines at 17:59 PST at 710749f1 + uncommitted, scratchpad/briefN1/eb_cnr_audit.json: 3 EB COULD-NOT-RUN (KIC 7816309, KIC 6231996, KIC 7292582). All 3 reproduce the ledger exactly, and all 3 fail on `n_eff < 3`.
- **Why the reason is not in the dossier:**
  - survey.py:240 stores `[verdict, clauses]` only.
  - decide.py builds the dossier from those fields, and writes a `why` only for doors with no artifact (decide.py:342).
  - The stale blend text is decide.py:113 (`"AA (held, RULING_NEEDED §18)"`) → the dossier's "door not built: AA (held, …)". survey.py:192 has a second stale line, "door not built (RULING_NEEDED §35)".
- **Why decide.py matters now:** it is in STANDING_v10's code_sha256_at_grant. Changing it voids v10, and SV3, running now, was pre-registered on v10 and read it at start.
Options:
- (a) After 85 SV3 releases the lock (≈ 01:10 PST 11-11), as one small brief:
  - (i) survey.py records each EB COULD-NOT-RUN's reason on the ledger line (third element, like identity/blend), computed from door_eb's own diagnostics. door_eb.py is unchanged.
  - (ii) decide.py carries a door's ledger reason into the dossier's `why`, and DOORS["blend"] reads "not run in the survey: the blend door needs pixel files (TPFs) the survey does not fetch; see KG1".
  - (iii) fail-first tests: a survey dossier with an EB COULD-NOT-RUN and no reason fails.
  - (iv) re-bind STANDING_v11, measurement unchanged (STR pattern; the text does not touch any clause).
  - (v) rewrite all 300 SV3 dossiers and the earlier survey dossiers, for those text lines only: dry-run first, by name, no verdict or rung change.
- (b) Only (i) plus the survey.py blend line, after SV3. decide.py is left alone, so dossiers keep the stale blend text and carry no EB reason. The reason is visible on ledger lines and in the book only.
- (c) Matt rules.
Code recommends (a): every COULD-NOT-RUN then carries its why where a person reads it (the dossier), and the standing is re-bound in the open.
§70 ANSWERED 2026-11-09 19:59 PST by the analyst under Matt's 21:58 rule: (a) after SV3 — reasons on the ledger and in the dossier, blend text corrected, STANDING_v11 re-bind, text-only dossier rewrite by name. Matt may reverse.

## §72 — item 97 IC1 step 3 (the long-period planet negative set): no epoch or duration on disk for the fold (written by Code 2026-11-11 12:28 PST)

HELD 97 step 3 only. Steps 1–2 do not depend on it and go ahead in order: the clause, tests, and grading on the 187 calibration rows plus the SV3/first50 counterfactual.

**What the brief asks.** CONFIRMED KOIs from data/catalogues/cumulative_2026-10-28.csv with koi_period 300–450 d, up to 30 by ascending kepid, folded and tested with I5. I5 must fit 0.

**What is on disk**, measured over data/catalogues/cumulative_2026-10-28.csv at 2521c93b + uncommitted:
- 12 CONFIRMED KOIs fall in that range, not 30, so the set is 12.
- By kepid they are: 3645438 K04385.02, 5437945 K03791.01, 6766634 K01375.01, 7303287 K01353.03, 8311864 K07016.01, 8636434 K03946.01, 8891684 K05581.01, 9280239 K03975.01, 9715631 K05706.01, 10937029 K00433.02, 11027624 K01439.01, 11442793 K00351.01 (= Kepler-90, already a roster row).
- The snapshot holds kepid, kepoi_name, koi_disposition, koi_period and the four fpflags only. It has **no koi_time0bk and no koi_duration**.
- pscomppars on disk holds hostnames and positions only.
- So I5 has a period but no epoch or duration for the fold, and the brief allows network only through MAST.

**Options:**
- (a) **One TAP query** to exoplanetarchive.ipac.caltech.edu, the host the cumulative snapshot already came from (PROVENANCE.json `cumulative`).
  - Query: `select kepid,kepoi_name,koi_period,koi_time0bk,koi_duration from cumulative where koi_disposition='CONFIRMED' and koi_period between 300 and 450`.
  - Cached as data/catalogues/cumulative_ephem_<date>.csv with provenance.
  - Fold = (koi_period, koi_time0bk, koi_duration / 24 d). The ephemeris is the catalogue's, not Beacon's.
  - This widens step 3's hosts by one already-used host, for one request.
- (b) **No new host.** The epoch and duration come from Beacon's own light curve at the catalogued period: a pre-registered fixed-period box scan (epoch grid 0.002 in phase, duration grid 0.1–1.5 d, max box depth/σ).
  - If the best box has z < 7, the star is COULD-NOT-RUN "planet not recovered at its catalogued period".
  - Risk: a wrong epoch measures I5 on noise, not on the planet.
- (c) Skip step 3 for now. The report then says the long-period guard was tested only on synthetic data.

Code recommends (a). It takes the numbers from a catalogue (lesson 4) in one request to a host Beacon already uses, and it leaves no question about whether the fold is the planet's.
§72 ANSWERED 2026-11-11 12:56 PST by the analyst under Matt's 21:58 rule: (a) — one TAP query to exoplanetarchive (approved, already used), cached with provenance; negative set n = 12 (all CONFIRMED KOIs with P 300–450 d), reported with its Wilson interval. Matt may reverse.

## §66 — item 89 F50V2: first50 under prep v2 — accept the moves by name, or keep first50 as the labelled prep-v1 record? (written by Code 2026-11-11 20:10 PST; MATT'S — a monotonicity event)

Report: scratchpad/briefF50V2/REPORT_briefF50V2.md. Every number is measured over first50's 50 stars at 2521c93b + uncommitted, scratchpad/briefF50V2/compare.json.

**What the prep-v2 dry run shows.** It has 50 scored and 0 could-not-run, with the two passes identical. All 50 stars were checked against the prep-v1 record by name.

**Crossing.** KIC 7953701 no longer crosses aperiodic: S goes from 48.006 to 16.384. This is a prep effect, because the v1 S still crosses today's 34.622. Under prep v2, 0 of the 50 cross either threshold.

**Door moves.** There are 14 door moves on 10 stars.
- 6 of them change the verdict:
  - KIC 7953701 brightening: DOES-NOT-FIT → COULD-NOT-RUN;
  - KIC 7258161 instrumental: COULD-NOT-RUN → DOES-NOT-FIT;
  - KIC 10937039 instrumental: INSTRUMENT-FITS [I1] → COULD-NOT-RUN;
  - KIC 7377231 instrumental: DOES-NOT-FIT → INSTRUMENT-FITS [I2];
  - KIC 8870343 eb-door-v1: COULD-NOT-RUN → DOES-NOT-FIT;
  - KIC 8870343 eb-door-v2: COULD-NOT-RUN → DOES-NOT-FIT.
- The other 8 change clauses only: KIC 7953701, 7914882, 2160839 (×2), 8885237, 11043057, 11650691, 10188416.

**Unchanged.** Identity, rung, dispositions and tripwire have 0 moves. S and P differ on all 50, as expected.

**Options:**
- (a) **Accept by name.** A separate apply item makes results/surveys/first50_v2dry the first50 record. It rewrites the 50 survey dossiers and the book entries, and KIC 7953701 leaves the crossing list. It is pre-registered, dry-run first, and any move beyond these 14 + 1 is a STOP.
- (b) **Keep first50 as the labelled prep-v1 record.** The v2 dry stays beside it as information. Every place that cites first50's crossings says "prep v1".

**Code's recommendation: (a).** The engine runs prep v2, and keeping a crossing that prep v2 removes would put a record in the book that the engine in force cannot reproduce.

## §71 — item 97 IC1: instrumental clause I5 graded; wire it into the survey's instrumental verdict (and SV4), and apply its one would-be move by name? (written by Code 2026-11-11 20:35 PST; MATT'S — a monotonicity question)

Report: scratchpad/briefIC1/REPORT_briefIC1.md. All numbers are measured at 2521c93b + uncommitted, in scratchpad/briefIC1/grade_i5.json and grade_i5_koi.json.

**Results.** Every pre-registered expectation held:
- **E1, calibration:** 0 false fits over 187 rows (Wilson 0–0.020). In I5's domain (periodic crossers) 0/40 (0–0.088).
- **E2:** KIC 7292582 FITS: Q6, Q10 and Q14 all carry on CHANNEL 25, Q2 on 25 is flat, and channels 17 and 57 are flat.
- **E3:** KIC 9481260 DOES-NOT-FIT.
- **E5, confirmed KOIs with P 300–450 d:** 0 fits over 12 (Wilson 0–0.242). 6 DOES-NOT-FIT and 6 COULD-NOT-RUN; the 5 ~1-year planets see one channel only.

**The only would-be move:** KIC 7292582 (SV3), instrumental DOES-NOT-FIT [I3] → INSTRUMENT-FITS [I3, I5]. The other 7 SV3/first50 crossings are unchanged.

**Limits.**
- One real positive.
- The planet set I5 can decide is n = 6.
- I5 does not address single-event artefacts (REFERENCE_SEGMENTS_v1's lead rows).

**Options:**
- (a) **Wire it in.** survey.extra_doors would call `verdict_i5` in place of `verdict`. This means a survey.py change with fail-first tests, a gate run, and a standing check (survey.py is not in STANDING_v11's bound list; decide.py is untouched). KIC 7292582's SV3 dossier would be re-applied by name, dry-run first; any other move is a STOP. SV4 would then run with I5.
- (b) **Information only.** The I5 table is written into dossiers as a concurrence line, and the instrumental verdict stays v0's. SV4 runs with v0, and KIC 7292582 is unchanged.
- (c) **Keep I5 measured only** until a larger set it can decide exists. Nothing is wired, and SV4 runs as briefed.

**Code recommends (a).** I5 met every bar it was given. Its single move is the star it was built from, predicted in writing before grading. Its failure mode on real ~1-year planets is COULD-NOT-RUN, not a fit. The small n is in the report and should travel with the clause.

## §73 — item 92 RS1: one L-band high-res cadence does not fit on this disk, and the raw-file removal needs Matt's direct confirmation (written by Code 2026-11-11 20:36 PST)

92 RS1 is HELD before step 1. No request has been made and nothing has been downloaded.

**What is on disk and in the archive.** Measured over the archive's KEPLER-160 L-band cadence record (scratchpad/briefR3/api/02_cad-KEPLER-160.body, 18 files, 6 scans × 3 products) at 2521c93b + uncommitted:

| product | per scan | per 6-scan cadence |
|---|---|---|
| high-res .0000, the "high-resolution product" the brief names | 34,359,738,666 B ≈ 34.4 GB | ≈ 206 GB |
| mid-res .0001 | ≈ 3.51 GB | ≈ 21.1 GB |
| time-res .0002 | ≈ 0.59 GB | ≈ 3.5 GB |

- The spliced file is all 8 nodes, so one node's share of .0000 is about 4.3 GB per scan, or about 26 GB per cadence.
- `df` reports 45 GB free at 20:33 and 46 GB at 20:36 (on a 465 GB disk) against the brief's 25 GB floor. That leaves about 20 GB of headroom.
- **So one cadence of the brief's product cannot be held on this disk, whole or as one node.** "At most 2 cadences on disk" cannot hold either.

**Raw-file removal.** The brief's RAW-FILE POLICY removes the files it downloads after each cadence. A permanent deletion needs Matt's direct confirmation in chat; it was treated the same way in §68. Without it, RS1 stops at whatever fits on the disk.

**Options:**
- (a) **High-res SUB-BAND ranges, R2/R3's proven path.**
  - Per scan, N coarse channels of the high-res .0000 file are fetched by HTTP Range, and integrity follows R2's rule.
  - Example: N = 64 coarse channels ≈ 188 MHz of the L band ≈ 1/8 of the file ≈ 4.3 GB per scan ≈ 26 GB per cadence. Too big without removal, so N would be set so that 2 cadences stay under 20 GB: about N ≤ 24 (≈ 70 MHz).
  - This is the same resolution as RN1's null, so the per-cadence maxima are comparable.
  - Removal after each cadence still needs Matt's confirmation. Without it, about 2 cadences fit.
- (b) **Mid-res .0001.** About 21 GB per cadence. It still needs removal, and its resolution differs from the null's (high-res), so it would need its own null.
- (c) **Hold RS1** until disk is freed by Matt's choice, for example the 14 GB in data/radio/subband or the 5.3 GB in data/radio/DIAG_TRAPPIST1, both regenerable, or until a cloud or Kaggle path is ruled for radio.

**Code's recommendation: (a)** with N fixed in a pre-registration, plus Matt's direct "yes, remove RS1's own downloaded raw files after each cadence, manifest only". Without that confirmation, (a) runs only the first 2 cadences and stops.

## §74 — item 94 KG1: no KOI epoch or duration on disk for the 600 dip windows, and exoplanetarchive is not among KG1's hosts (written by Code 2026-11-11 20:39 PST)

94 KG1 is HELD before step 1. No request has been made and nothing has been drawn or downloaded.

**What the brief asks.** Per star, the dip window is "the KOI's own ephemeris from the cumulative snapshot (koi_period, koi_time0bk, koi_duration — recorded with source)". The TPF is the first long-cadence quarter with at least 3 in-transit epochs, which needs the epoch.

**What is on disk.** Measured over data/catalogues/*.csv and data/neb/ at 2521c93b + uncommitted:
- data/catalogues/cumulative_2026-10-28.csv and KEPNEB_v1.csv carry koi_period only. Neither has koi_time0bk or koi_duration (the same gap as §72).
- The only file with them is data/catalogues/cumulative_ephem_2026-11-11.csv: the 12 CONFIRMED KOIs with P 300–450 d from IC1's §72 (a) query, which is not KG1's population.
- KG1's HOSTS are MAST (+ its S3 targets) and gea.esac.esa.int. exoplanetarchive.ipac.caltech.edu is not among them.

**Options:**
- (a) **One TAP query** to exoplanetarchive (already approved and used for the cumulative snapshot, NEB3's Kp and IC1).
  - Query: `select kepid,kepoi_name,koi_period,koi_time0bk,koi_duration from cumulative`, all rows in one request, one retry on failure.
  - Cached as data/catalogues/cumulative_ephem_all_<date>.csv with a PROVENANCE entry.
  - The draw's KOIs are joined by kepoi_name, and a koi_period that differs from KEPNEB_v1's beyond 1e-6 relative is listed.
  - This adds one host to KG1, for one request.
- (b) **No new host.** The epoch and duration come from Beacon's own fold of each star at the catalogued period. That means a light-curve download per star on top of the TPF, about 600 × 7 MB ≈ 4 GB, and a fold that may not be the KOI.
- (c) Hold KG1.

**Code's recommendation: (a).** Numbers come from a catalogue (lesson 4), in one request to a host Beacon already uses. This is the §72 (a) pattern at population scale.
§74 ANSWERED 2026-11-11 21:35 PST by the analyst under Matt's 21:58 rule: (a) — one all-rows TAP query to exoplanetarchive, cached with provenance. §73 ANSWERED as to method: (a) sub-band, N fixed in the pre-registration for 2 cadences < 20 GB; the per-cadence raw removal waits for Matt's direct confirmation (asked in chat 21:36). §66 and §71: MATT'S — asked in chat 21:36 with the analyst's recommendations (both (a)).

## §75 — item 94 KG1 step 2: 30 of the 84 Kepler channels have no PRF file on disk, so G2'''' cannot run on stars that fall there (written by Code 2026-11-11 21:38 PST)

KG1 is not held by this question. Step 1 (the draw) is DONE. Step 2 waits for the machine lock, which CH2 holds for up to 24 h, so there is time to answer before any grading.

**What is on disk.** Measured over data/prf/ at 2521c93b + uncommitted (data/prf/PROVENANCE.json):
- 54 Kepler PRF files (364.7 MB), fetched by AA4 under §54 from archive.stsci.edu. That is AA's 72 TPFs on 54 channels; §54's budget was ≤ 54 files and ≤ 500 MB.
- The 30 channels without one, as (module, output):
  - module 3, all four outputs: the module that failed in Q4, so only Q0–Q4 data exist there;
  - (4,2), (4,4), (6,4), (7,2), (8,4), (9,1), (9,2), (9,4), (11,1), (11,4), (12,1), (12,3), (12,4), (13,1), (14,1), (14,3), (15,3), (16,2), (17,1), (17,2), (17,4), (18,3), (20,3), (23,2), (23,4), (24,4).

**What it does to the grade.** A star whose TPF falls on one of these channels gets G2'''' COULD-NOT-RUN "no PRF file". Unless G3 or G1′ fires, its v4b verdict is then COULD-NOT-RUN, and could-not-run is never a pass. Roughly 26/80 live channels, about a third of the 600, would lose the clause.

KG1's HOSTS list "the Kepler PRF files on disk" and do not include archive.stsci.edu.

**Options:**
- (a) **Fetch the 30 missing PRF files** from archive.stsci.edu, §54's approved path for PRF files only. At AA4's measured ~6.75 MB each that is ≈ 203 MB, one request per file, with sha and provenance into data/prf/PROVENANCE.json. Then every channel has a PRF.
- (b) **No fetch.** Those stars are COULD-NOT-RUN on G2'''' and are reported per class, so the graded population shrinks.
- (c) Same as (b), but draw replacements from the same bin on PRF-covered channels. This changes the pre-registered draw, so Code does not recommend it.

**Code's recommendation: (a).** It is an approved host and an approved file type, about 0.2 GB, and it keeps the 600 whole.
§75 ANSWERED 2026-11-11 23:42 PST by the analyst under Matt's 21:58 rule: (a) — fetch the 30 missing Kepler PRF files from archive.stsci.edu's approved PRF path (≈ 0.2 GB), sha + provenance. Matt may reverse.

## §76 — item 94 KG1 step 2: the 2-star smoke projects ≈ 2,394 MAST requests for the 600, over the brief's ≤ 1,500 (written by Code 2026-11-12 00:23 PST)

KG1 is not running: step 2 waits for the machine lock, which CH2 holds (projected until about 20:40 PST 11-12). This question has to be answered before the grade starts. PREREGISTRATION_KG1 (496d83a4…, logged in OBSERVED 00:21) says: "If the projection passes 1,500 MAST requests, KG1 goes to RULING_NEEDED before the grade", and the cap is not raised by Code.

**What was measured.** Over the 2-row smoke (KIC 8292840 K00260.01, KIC 4269252 K06398.01) at 2521c93b + uncommitted, scratchpad/briefKG1/requests.jsonl lines 32–43:
- 10 requests to mast.stsci.edu;
- the steady state is 4 per star: Mashup `invoke` (observation query), `invoke` (product list), HEAD on the file (astroquery's size check), and the GET;
- plus 2 one-time `columnsconfig` POSTs per process.

The projection for the 598 not yet graded is 598 × 4 + 2 ≈ 2,394. Both smoke stars are now sidecared, so they cost 0 in the full run. Gaia: 1 cone per star, as budgeted (≤ 600). Bytes: 1.6 and 1.5 MB per TPF, consistent with the ≈ 1.6 GB budget.

**The fail-first checks all held:**
- (i) a wrong pre-registration sha exits with 0 requests;
- (ii) a second smoke run over the same directory grades 0 new stars and makes 0 requests;
- (iii) 0 child processes;
- (iv) the projection, which is this section.

**Options:**
- (a) **Raise KG1's MAST request cap to 2,500.** Same hosts, same bytes (≈ 1.6 GB, with the 2.0 GB stop unchanged), same per-star path as AA. The only change is the constant MAST_CAP in grade_kg1.py, listed by diff in the report.
- (b) **Batch the search.** One Observations.query_criteria over all 598 target_names, plus product lists in chunks. That needs about 2 requests per star (HEAD + GET) plus about 10, so about 1,210 under the cap. But it departs from AA's per-star lightkurve search path, needs new runner code and a fresh smoke, and the search sidecars would differ in kind.
- (c) **Keep 1,500 and stop where it stops**, about the first 374 rows. The draw is ordered by Kp bin, so this would cut the faint bins (15–17) entirely and break the pre-registered population. Code does not recommend it.

**Code's recommendation: (a).** It changes nothing but the count, and the per-star path stays the one AA's 74 rows were graded on.

**Information only — the smoke rows are never counted and nothing was changed.**
- The confirmed planet KIC 8292840 (K00260.01, Kp 10.5) came out BLEND-FITS on G3 alone. Its aperture depth over Q1 was 9.7e-05 (≈ 97 ppm), and χ'''' was 0.86.
- G3 is "the brightest pixel of the difference image lies > 1 px from the target", with no significance test. On a ~100 ppm dip, the difference image may be noise-dominated.
- If that holds across the draw, E1 (≤ 0.05) will fail on G3, not on G2''''. The full run will measure it per clause (E3). The door is graded as v4b exactly, as pre-registered.
§76 ANSWERED 2026-11-13 15:00 PST by the analyst under Matt's 21:58 rule: (a) — KG1's MAST cap 1,500 → 2,500; nothing else changes. Matt may reverse.

## §50 RE-ASKED with CH2's measurement (item 87 CH2 done; written by Code 2026-11-13 15:01 PST) — MATT'S

Report: scratchpad/briefCH2/REPORT_briefCH2.md. Measured over CH2's 40 series at 2521c93b + uncommitted; numbers in scratchpad/briefCH2/report_tables_ch2.json (from results/score_chirp/ch2_e18aaaf962b1/runs.jsonl).

**The measurement.**
- **Chirp recovery at p99 = 66.204** (Z above the cut AND the arg-max at the true (P′, dP)):
  - 22/24 of the V4 series (Wilson 95 % 0.742–0.977; E1 ≥ 20 HELD);
  - 16/16 of the reach-grid series that ran: 0.5 % depth at P 5 d, all three drifts × 5 new hosts, plus one 0.5 %, 20 d, d 0.5 % series.
  - The arg-max sat at the truth on 40/40. The 2 misses are cut misses on the noisiest host, KIC 5167697, at 0.5 % depth and 2 % drift (Z 57.88 and 56.36).
- **NOT MEASURED:** 0.2 % depth (30 series), and 0.5 % at 20 d with 1–2 % drift on new hosts (14 series). The 24 h STOP dropped all 44, listed by name; 7.09 h of the wall went to five ML2 yields to Dipper.
- **The plain fold** over the same 40: 0 at the true period, and 10 crossings of 60.80 at a WRONG period.
  - Each of those hosts has its own null P of 12–33 (PER2), so the crossings are induced by the injected drifting signal.
- **Cost:** chirp 54.77 vs plain 12.92 worker-h, **4.24×** per series.

**(i) Survey use of the chirp fold.**
- (a) Every survey star, about 4.2× the fold's compute.
- (b) A targeted second pass on stars already crossing a threshold, and on NOMINEES. This is blind to what the plain fold misses: here, 40/40 at the true period.
- (c) A pre-registered random fraction of each survey, e.g. 10 %. This gives a measured rate at a bounded cost.
- **Code recommends (c).**

**(ii) Doors for drifting-period nominees.**
- §50 (b) as before: reuse the constant-period doors at the best-fit drift's local period, with a caveat and no standing on that arm until graded.
- New: CH2 shows the plain fold nominates drifting signals at a wrong constant period 10/40 of the time. So the same caveat should go on a plain-fold nominee whose chirp Z at a non-zero drift exceeds its plain P.
- **Code recommends (b) + that caveat.**

**(iii) The 44 dropped series.** About 74 worker-h, about 19 h at 4 workers uncontended, as a follow-up. Code suggests it; it is not queued.

**Nothing was adopted.** THRESHOLD_chirp_v1 was untouched; no survey, door or standing change.
§66 RULED 2026-11-13 15:48 PST by Matt: (a) "accept 66" — moves accepted by name (item 100). §71 RULED: (a) "wire in 71" (item 101). §73 RULED: "yes delete radio raws" — RS1's own downloaded raw files, manifest only (item 102). §50 RULED: "chirp on nominees only, the second look" (item 103).

## §77 — item 102 RS1-RESUME: turboSETI's .h5 conversions of RS1's downloads are not "files RS1 downloaded" (written by Code 2026-11-13 17:05 PST)

RS1 has not started (KG1 holds the lock). 0 file downloads; 1 API request (the L-band list, scratchpad/briefRS1/api/01_q-gbt-L.json).

**The measurement.** turboSETI converts every .fil it is given into an .h5 in its output dir before searching.
- On X2's cadence (data/radio/DIAG_TRAPPIST1/57807_blc04_0015-0018, measured over 2 scans at 2521c93b + uncommitted), the .h5 is ≈ 75 % of the .fil (606,812,856 B / 805,306,762 B).
- So a cadence's peak on disk is .fil + .h5 together. find_events reads the 6 .h5 headers, and the door's Q1 reads the OFF .fil windows, so both must be present until the cadence is graded.
- At N = 20 coarse channels (Code's pre-registration value, ≈ 58.6 MHz, 1438–1497 MHz around X2's two event frequencies), the peak is ≈ 8.05 GB .fil + ≈ 6.0 GB .h5 ≈ 14.1 GB, against ≈ 18 GB of headroom above the 25 GB floor.
- N = 24 would be ≈ 16.9 GB, too tight.

**The rule as written.** Item 102 (Matt 15:48 'yes delete radio raws') authorises removing ONLY "the raw files RS1 itself downloaded … never anything else". The .h5 files are RS1's own turboSETI conversions of those downloads, not downloads. BRIEF_RS1's policy said "the raw filterbank/h5 files THIS BRIEF DOWNLOADED".
- Precedent: R2's and R3's runners (r2_run.py / r3_run.py search()) unlinked their turboSETI .h5 files after find_events without a ruling.
- Code does not extend a deletion authorisation by precedent.

**Options:**
- (a) **Remove RS1's own turboSETI .h5 files under the same policy.** Each would be listed in scratchpad/briefRS1/downloaded_manifest.jsonl with path, sha, and its regeneration recipe (re-fetch the ranges + turboSETI argv) BEFORE removal, one by one, never rm -r, never a *.lock. This happens after the cadence's .dat, events, door rows and labellings are written and their shas recorded.
- (b) **Keep the .h5 files.** ≈ 6 GB of .h5 accumulates per cadence. The second cadence's peak (≈ 6 + 14.1 GB) passes the ≈ 18 GB headroom, so only about ONE cadence completes before the floor STOPS RS1. The remaining cadences would wait for a ruling.
- (c) **Hold RS1.**

**Code recommends (a).** It is what the original brief's words cover ("filterbank/h5"), and every removed file can be regenerated from the archive.

**Meanwhile** Code builds RS1's pre-registration and runner. When KG1 releases the lock it runs 103 CH-2ND's backfill first (independent of this), then RS1 under whatever is ruled.

## §78 — item 102 RS1-RESUME: the archive's listing holds no 10 new L-band ABACAD cadences, so RS1 is HELD before its draw (written by Code 2026-11-13 17:08 PST)

RS1 is HELD before the draw. 1 API request has been made (the list); 0 cadence requests, 0 file bytes. The pre-registration draft (scratchpad/briefRS1/PREREGISTRATION_RS1.md) is NOT logged and nothing was drawn.

**What the list holds.** The request was `query-files?target=&telescopes=GBT&file-types=filterbank&freq-start=1100&freq-end=1900&limit=5000&cadence=True`, stored as scratchpad/briefRS1/api/01_q-gbt-L.json (c5da317ed8ee…). Measured over its rows at 2521c93b + uncommitted: **15 rows**.

| rows | what they are |
|---|---|
| 3 | targets already on disk: LHS1140, KEPLER-160, DIAG_TRAPPIST1 (×2 rows) |
| 1 | no cadence: 3C286, `cadence_url` NULL |
| 9 | BLP07 HIP targets at MJD 57934 / 57940, centre 1745.2 MHz: HIP35194, HIP43091, HIP47080, HIP49127, HIP49986, HIP53985, HIP54677, HIP60050, HIP62336 |
| 1 | DIAG_PSR_J0332+5434: MJD 58110, centre 1782.7 MHz, raw_and_filterbank, cadence not checked |

**The 9 BLP07 rows are S-band sessions.** R2 already stored the get-cadence response for one of them: HIP35194 → cadence 531713, scratchpad/briefR2/api/10_cad-HIP35194.body (6e7577fdf3b0…), no new request.
- It is HIP35821's ABACAD cadence (R2's S-band cadence).
- Its high-res files are 8 nodes, blc00…blc07, centred 3057.7 → 1745.2 MHz.
- The rows matched 1.1–1.9 GHz only because their LOWEST node, blc07 (≈ 1651–1839 MHz), lies inside it. They are S-band-receiver data and do not cover the pre-registered band (1438–1497 MHz around X2's events).
- So the public API's listing (this query) offers at most ONE new L-band cadence group (DIAG_PSR_J0332+5434, unverified). The brief's 10 do not exist there.

**Options:**
- (a) **Run RS1 on the 9 S-band BLP07 cadences.** Eligibility (6-scan ABACAD) would be checked first. The band would be N coarse channels of their high-res files, fixed in a re-written pre-registration, for example the same nodes R2 searched (blc03) so Q3 has calibration overlap.
  - This grows RN1's S cell (2 cadences now) toward the n ≥ 30 rule instead of L.
  - The .h5 question (§77) applies unchanged.
- (b) **Look further for L-band.** For example, per-target or per-date queries, or a later page of the API if one exists. Each is a logged request in RS1's budget; which queries to try is the analyst's.
- (c) **Hold RS1.** L-band stays at 3 cadences + TRAPPIST.

**Code recommends (a)** if the aim is growing the null (§67 (a)'s purpose for RS1). It is a measurement on S-band at a band chosen in the pre-registration. The .h5 removal still needs §77.

**Meanwhile** RS1 is HELD. When KG1 releases the lock, Code runs 103 CH-2ND's backfill.

## §79 — item 99 SV4 step 1: the brief's VSX cap (≤ 1,000) leaves no room for a single veto, so the draw will REFUSE before 1,000 survivors (written by Code 2026-11-13 17:53 PST)

**What happens.** draw_sv4.py makes one VSX cone per candidate EXAMINED, vetoed ones included. The draw needs 1,000 survivors, so with even one non-stellar veto or one SIMBAD-unreachable it must examine ≥ 1,001 and make ≥ 1,001 VSX cones. Its cap check (`n["vsx"] >= 1000` → REFUSED, as pre-registered: "Over any cap, the draw REFUSES; no partial list is used") then stops it short of 1,000.

**Measured.** Over the draw's identity snapshot so far at 2521c93b + uncommitted, data/catalogues/identity_2026-11-13.csv:
- examined: 479;
- non-stellar vetoes: 4 (KIC 8872240 G, KIC 10794158 AG?, KIC 9892984 G, KIC 6632061 G);
- SIMBAD-unreachable: 0.

At that rate (≈ 0.8 %), ≈ 1,008 examined are needed. Requests so far (scratchpad/briefSV4/draw_requests.jsonl): 477 VSX, 476 SIMBAD-id, 83 SIMBAD-cone. The other two caps are not at risk: ≈ 1,010 of 1,300 SIMBAD-id and ≈ 175 of 400 cones.

**This is the cap as written, not a code error.** SV3's 300-cap draw had 0 vetoes, so it never met this.

**Nothing is wasted.** Every lookup goes into the snapshot, and a re-run reads it before asking. So a re-run with a higher cap makes requests only for the candidates beyond the cap: ≈ 10 VSX + ≈ 10 SIMBAD.

**Options:**
- (a) **Raise the VSX cap to 1,100 for this draw.** Re-run draw_sv4.py with only MAX_VSX changed. A logged addendum to PREREGISTRATION_SV4_DRAW.md would record the new sha and this §, written before the re-run. Same seed and order, so the list is the one the original cap would have given with room.
- (b) **Use the survivors the cap allows (≈ 992)** as SV4's list. This breaks "no partial list is used" as pre-registered.
- (c) **Hold SV4.**

**Code recommends (a).**

**Meanwhile** the draw keeps running to the cap: every reply it gets is cached, so the remaining requests are the ones any option would need. Then it refuses, and SV4 HOLDs at step 1 until this is ruled. Nothing else waits on it.

**Update 18:10 PST.** The draw REFUSED as predicted: `REFUSED: draw budget reached before 1,000 survivors {'vsx': 1000, 'simbad-id': 1000, 'simbad-cone': 170, 'retries': 0}; picked 995` (scratchpad/briefSV4/draw.log). Measured over the draw's 1,000 examined candidates at 2521c93b + uncommitted, data/catalogues/identity_2026-11-13.csv: 5 non-stellar vetoes, 0 unreachable, 995 picked. No sv4.csv was written. Under (a), the re-run needs ≈ 5 more VSX + ≈ 5 more SIMBAD-id requests (+ cones as needed).

§79 DECIDED 2026-11-13 19:04 PST by the analyst under Matt's 21:58 standing rule (reversible by Matt): (a) — VSX cap 1,100 for SV4's draw only; addendum to PREREGISTRATION_SV4_DRAW.md (new sha + this §) logged in OBSERVED BEFORE the re-run; same seed, same order; only MAX_VSX changes (diff only); every other cap and the "no partial list" rule unchanged. Item 104.
§78 DECIDED 2026-11-13 19:04 PST by the analyst under the 21:58 rule (reversible): (b) then (a) — first a BOUNDED L-band look: at most 12 logged API requests (per-target queries on the L-band targets BL is known to have released in its GBT data, plus a check of DIAG_PSR_J0332+5434's cadence and whether the query pages), each stored with provenance; a cadence counts only if it is a 6-scan ABACAD with high-res files covering 1438–1497 MHz. If ≥ 10 such cadences are found, RS1 runs on L-band as briefed. If fewer, RS1 runs on the L-band ones found PLUS the BLP07 S-band cadences to reach 10 (each verified 6-scan ABACAD; band = blc03 as R2, fixed in a re-written pre-registration logged before the draw). Stated plainly in the report: L and S cells are counted separately (RN1 §67). Item 105.
§77 NOT decided by the analyst: removing turboSETI .h5 files is a permanent deletion beyond Matt's literal words ("yes delete radio raws") — asked to Matt in chat 19:04 PST. Until he answers, RS1 keeps its .h5 files (option (b)): the 25 GB floor STOPS it after about one cadence, which is safe.

## §69 — item 94 KG1: blend door v4b standing on Kepler, clause by clause, from the measured false-close rate on confirmed planets (written by Code 2026-11-13 20:32 PST) — MATT'S

**The report.** scratchpad/briefKG1/REPORT_briefKG1.md. All numbers below are measured over results/doors/126b81de3248/rows.jsonl (dd9779d3f609) at 2521c93b + uncommitted. E5 (v0–v4b reproduced 74/74) held before grading.

| | fit / ran | rate | Wilson 95 % |
|---|---:|---:|---|
| confirmed on-target planets (E1, the standing bar ≤ 0.05) | 109 / 259 | 0.42 | 0.36–0.48 — NOT met |
| DR25 centroid-flag positives (E2 ≥ 0.60, ASSISTED) | 195 / 257 | 0.76 | 0.70–0.81 — met |

**Per clause on planets:**

| clause | fired | rate | Wilson 95 % |
|---|---:|---:|---|
| G3 | 55 | 0.21 | 0.17–0.27 |
| G2'''' | 19 | 0.07 | 0.05–0.11 |
| G1′ ∧ ¬on-target | 53 | 0.20 | 0.16–0.26 |

No clause meets 0.05.

**Mechanism (information).**
- G3 fires on graded windows where the dip is not measured. 21 planet fits have aperture depth ≤ 0, all closed by G3.
- Only 10 of the 109 planet fits have aperture-depth S/N ≥ 3.
- Restricted post hoc to S/N ≥ 3, planets still fit at 10/40 = 0.25.
- G2'''' also false-closes a deep, well-measured planet: K00001.01, χ'''' 4.19.

**For comparison:** TESS v4b 61/104 = 0.59 (F101) and v5 41/95 = 0.43 (F105).

**Options:**
- (a) **NO standing for any v4b clause on Kepler.** The door stays information-only ("missing" in decide.DOORS, as now). The other 3,024 KEPNEB_v1 stars are NOT graded under v4b.
- (b) (a), plus queue a rebuild brief: a dip-significance gate on G3 and G1′ (the graded window must detect the dip), pre-registered and re-graded on THESE 600. This is a door code change.
- (c) Grant standing to G2'''' alone. Code does NOT recommend this: 0.07 is above the bar and its Wilson interval does not exclude ≈ 0.11.

**Code recommends (a).** (b) is the analyst's call to queue.

§69 DECIDED 2026-11-13 21:06 PST by the analyst under Matt's 21:58 standing rule (reversible): (a) — NO standing for any blend door v4b clause on Kepler; door stays information-only as now; the other 3,024 KEPNEB_v1 stars are not graded under v4b. No verdict moves (nothing granted, nothing revoked). (b) the rebuild brief (dip-significance gate on G3 and G1′, re-grade these 600) is offered to Matt in chat, NOT queued.

RULED 2026-11-14 11:40 PST by Matt, verbatim: "what are the reccomendations? defer to those" — given against the analyst's three open questions (§77; §69 (b); the book listing first50 twice). Applied as the analyst's recommendations:
§77 → (a): RS1 may remove ITS OWN turboSETI .h5 conversions (incl. the one graded cadence DIAG_PSR_J0332+5434_58110), each listed in downloaded_manifest.jsonl (path, sha, regeneration recipe) BEFORE removal, only after the cadence's .dat/events/door rows/labellings are written; one by one, never rm -r, never a *.lock. This is Matt's direct confirmation of the deletion. Item 106.
§69 (b) → YES, queued as brief KG2 (dip-significance gate on G3 and G1′, S/N ≥ 3 fixed before grading; KG1's 600 re-graded as development + a FRESH 300+300 holdout that alone decides E1). Item 108.
BOOK (F120 open item) → hide dry runs: the book lists only record ledgers; dry-run survey dirs (first50_v2dry) stay on disk untouched and unlisted. Item 107.

RULED 2026-11-14 12:27 PST by Matt — hybrid Mac mini points (verbatim in OBSERVED): (1) outside-tree writes only as the day-1 fallback, to /Users/mattjarrell-ss/Developer/mini-mirror/beacon/, read-only text snapshots stamped with copy time, no engine reads it; (2) snapshots OK for routine checks with copy time; stop/resume/verdict-move confirmed on LIVE Mini files; (3) pre-registration re-check on the Mini before every run — Code builds it before the first Mini run (item 109); (4) Matt makes the first SSH connection; keys never enter any Claude workspace or Code's files.

## §80 — item 108 KG2: step A shows the gated door refuses ~4/5 rows and still fits 0.45 of the planets it grades; run the holdout B anyway? (written by Code 2026-11-14 16:16 PST)

**What A measured** (development, offline, KG1's 600; measured over KG1's 600 at 2521c93b + uncommitted, results/doors/9e3541407309/SUMMARY_A.json; F136):
- E0 held: v4b reproduces KG1 exactly (0 diffs over 599 compared rows, 1 carried); the gate's S/N equals 1/depth_rel_err on all 426 rows where both exist.
- v4c on planets: 25 of 55 graded rows fit (0.45, Wilson 95 % [0.33, 0.58]); 245/300 COULD-NOT-RUN (0.82): 186 S/N < 3, 56 aperture depth ≤ 0.
- v4c on positives: 54/59 fit (0.92); 241/300 COULD-NOT-RUN (0.80).
- S/N ≥ 5 (information): planets 23/43 fit (0.53).
- **Why:** the graded window (one quarter of TPF) detects the dip at S/N ≥ 3 for only 41/298 planets and 40/299 positives (median S/N 0.60 / 0.56). 19 of the 25 planet fits are G2'''' (ungated, unchanged by this brief); 15 of those 19 are themselves below S/N 3.
- The holdout is drawn and logged (draw.csv 0c21827a2862, OBSERVED 16:16), 0 bytes fetched. B is NOT started.

**The question.** The brief and PREREGISTRATION_KG2 say B (fresh 300 + 300) is the standing number, run after A. A says E1 (≤ 0.05) cannot plausibly hold on B (A's Wilson lower bound is 0.33) and E3 would headline CNR > 0.5. Running B costs ≈ 2,400 MAST requests (KG1 measured 2,396 for 600), ≈ 2 GB of TPFs and ≈ 2.5–3 h of lock (queued behind Dipper and SV4's turns).

**Options.**
- (a) Run B as pre-registered: the pre-registered number on the holdout; no standing either way (the brief grants none). Cost above.
- (b) Stop KG2 at A: report A + E0 as the result, E1–E4 "not run (stopped after A by ruling)"; no standing; the holdout stays drawn and untouched for a later door whose graded window can detect the dip (e.g. all quarters, not one) — a separate brief. 0 further requests.

**Code recommends (b).** The limit A found is the one-quarter window, which v4c does not change; B would spend ≈ 2,400 requests on a shared public archive to confirm it, and the holdout is worth more unspent for a door that addresses the window. If (a) is chosen, B starts as a lock waiter on the ruling, per the pre-registration, unchanged.

§80 DECIDED 2026-11-14 17:29 PST by the analyst under Matt's 21:58 standing rule (reversible by Matt): (b) — stop KG2 at A; report A + E0 as the result; E1–E4 "not run — stopped after A by §80 (b)", stated in the report as a deviation from PREREGISTRATION_KG2; no standing; the holdout (draw.csv 0c21827a2862) stays drawn, untouched, reserved for a later door with a multi-quarter window (separate brief, offered to Matt). 0 further MAST requests.

## §81 — item 113 MAST-STREAK: SV4 has no external pause, so "pause until a MAST probe succeeds" cannot be enforced under 113's own limits (written by Code 2026-11-15 11:40 PST) — information + one question

**Measured** over results/surveys/sv4/ledger.jsonl at 2521c93b + uncommitted, 11:39 PST:
- 195 lines.
- The last 14 are consecutive could-not-run, all "RemoteServiceError: Request failed". All 14 came after SV4 reacquired the lock at 10:20:24, following KIC 10033646 (scored).

**What 113 asks vs what exists.**
- run_sv4.py / survey.run have no external pause. They do not read scratchpad/queue/STOP or any pause file.
- MachineLock's SIGTERM handler releases, unregisters and exits. That is a kill, which 113 forbids, as it forbids editing run_sv4.py.
- So the only "drain + release" SV4 can do is its own ML2 yield. That yield is due at ≈ 12:20 (2 h held, with a live Dipper waiter, pid 64408, since 11:21:26).
- That is at or before the streak's 2-h mark (≈ 12:20–12:30), and well before 30 lines (≈ 5.6 min per line → ≈ 13:10). So the PAUSE half of 113 happens by itself, on time.
- The RESUME half cannot be held back. After Dipper's turn and RS1's turn (RS1 queued 11:21:31, behind Dipper; it uses the Breakthrough Listen archive, not MAST), SV4 re-acquires when rule 5 gives it the lock, whether or not a probe has succeeded.

**What Code will do (inside 113's limits).**
1. Once SV4 has yielded, probe MAST with ONE logged lightweight search every 30 min:
   - one lightkurve search for a single KIC through beacon.mast, i.e. the same portal service that fails;
   - logged to scratchpad/briefSV4/mast_probe.jsonl.
2. Count the streak in CODE_STATUS each watch.
3. If SV4 gets the lock back while probes still fail, its stars will keep landing as could-not-run. Each is ≈ 11 min of worker time, and all are covered by the TRANSIENT retry pass at the end. Code will NOT kill it.

**Question (analyst / Matt): if MAST is still failing when SV4's next turn comes, is that acceptable (a)?**
- (a) Accept as above.
- (b) Allow a small, tested edit: survey.run or run_sv4.py checks a pause file at the safe point. This needs SV4's restart and is not standing-bound, but SV4's runner sha is in its pre-registration, so it needs an addendum.
- (c) Something else.

**Code recommends (a)** for a short outage. The retry pass exists for this.

§81 DECIDED 2026-11-15 13:40 PST by the analyst under Matt's 21:58 standing rule (reversible by Matt): (c) — no code edit, no runner change. If, when SV4 next re-acquires the lock, the most recent MAST probe has FAILED, Code stops SV4 with SIGTERM — the clean path already used and verified on 11-10 (85-PAUSE: handler released the lock, nothing deleted, no half-written record, in-flight stars redone on resume) — and logs it; then keeps probing every 30 min and relaunches run_sv4.py with the identical command (same runner sha, same pre-registration, prereg.require re-hash) when a probe succeeds. This supersedes item 113's "never a kill" for this one clean SIGTERM path only. If the probe has SUCCEEDED by then, SV4 simply runs. Item 114. Note for the record: a relaunch restarts the process's own 21-day counter (as the 11-14 crash did); the analyst keeps counting from 11-14 00:02.

## §82 — RS1 HIP54677 DOES-NOT-FIT row: Q5 could not run (written by Code 2026-11-15 17:10 PST, clock; item 120) — a MEASUREMENT NOTE, not a nominee; nothing is blocked

Measured over results/radio/rs1/HIP54677_57934/door_rows.jsonl (row 4) at 2521c93b + uncommitted:
- **Row:** one G5 filter-2 row, 2482.146053 MHz, drift 0.489804 Hz/s, SNR 37.28.
- **Door v1.6:**
  - Q1 OFF SNR 0.336, no fit;
  - Q2 no fit;
  - Q3 0 of 3 covering cadences;
  - Q3′ none within 5 kHz (nearest 17,853.9 kHz);
  - Q4 0 relations;
  - **Q5 COULD-NOT-RUN**: TRFI_070417_S1 occupancy was not fetched at this frequency, and there is no allocation table.
- **Verdict:** DOES-NOT-FIT. It is not a filter-3 event, so it is not a nominee under §67 (a). RS1 is complete, and its report is appended.

Options (Code takes no action unless one is ruled):
- **(a)** Leave it as a listed measurement note. **Code's default.**
- **(b)** Run Q5 on this one row by fetching TRFI_070417_S1 occupancy at 2482.146 MHz. That is one new archive request, which needs a ruling, and the row is then re-graded at door v1.6 (information only).

## §83 — item 121 (RS1-Q5-HIP54677): the scan's occupancy is NOT in the Breakthrough Listen archive; it is on NRAO DRIFT (written by Code 2026-11-15 17:42 PST, clock) — item 121 HELD, 0 requests made

**The mismatch.** Item 121 says to fetch "the TRFI_070417_S1 occupancy needed for Q5(i) … from the Breakthrough Listen archive". The data is not there.
- TRFI_070417_S1 is an **NRAO DRIFT GBT RFI scan**, not a BL product:
  - receiver Rcvr2_3, scan_datetime 2017-07-04, scan_id 01BM7HN7BZTHQZKSR7QPGNFZMC;
  - source: data/catalogues/drift_gbt_scans_2026-11-06.json line 8878.
- Door v1.6 Q5(i) reads DRIFT occupancy, served by drift.nrao.edu/api/readings (beacon/radio/door.py, the v1.5/v1.6 comments).
- Q5C (item 77) fetched this scan's occupancy only over **2.499–2.519 GHz**: data/catalogues/drift_gbt_occupancy_2026-11-08.json, and scratchpad/briefQ5C/requests.log line 1. 2482.146 MHz lies outside that range, hence "not fetched at this frequency".
- The ±30-day S-band window covers RS1's epoch: MJD 57934 is 2017-07-03, one day before the scan.

**What would answer Q5(i).** ONE request, the same form as Q5C's, to the exact host drift.nrao.edu (approved by the analyst 2026-11-06 12:55, §52 (A)(a), for Q5B/Q5C):
`https://drift.nrao.edu/api/readings/?plot_type=occupancy&scan_id=01BM7HN7BZTHQZKSR7QPGNFZMC&min_frequency=2.472&max_frequency=2.492&scale=linear`
- Q5C's 20 MHz windows came back at about 12.5 kB.
- Logged in its own requests file, with a generic User-Agent.
- Re-run q5_v1_6 on the one row, append to REPORT_briefRS1.md, information only.

Options:
- **(a)** Make that one drift.nrao.edu request (≤ 3, logged) and finish item 121. **Code's recommendation:** the item's intent is exactly this scan's occupancy; only the archive was misnamed.
- **(b)** Stop. Item 121 closes as "the file does not exist in the BL archive" (the item's own instruction), and Q5 stays COULD-NOT-RUN.

§83 DECIDED 2026-11-15 17:44 PST by the analyst under Matt's 21:58 standing rule (reversible by Matt): (a) — ONE request to drift.nrao.edu (already approved for bounded fetches under §52 (A)(a), 11-06; used by Q5C) for TRFI_070417_S1 over 2.472–2.492 GHz only, then re-run door v1.6 Q5 on the single HIP54677 row (2482.146053 MHz) and append to REPORT_briefRS1.md. Information only; not a nominee (§67 (a)); no verdict file changes. If the request is refused or the range has no data, say so and stop — no substitutes. The error in item 121 (naming the Breakthrough Listen archive) was the analyst's (ANALYST ERROR #38).

§83 CORRECTION (Code, 2026-11-15 17:46 PST): "MJD 57934 is 2017-07-03, one day before the scan" is wrong — MJD 57934.846 is 2017-06-30, 3.154 d before TRFI_070417_S1 (2017-07-04); inside the ±30 d window either way. Item 121 DONE 17:46 (Q5(i) ran and fits; see REPORT_briefRS1.md).

## DECIDED (item 124, analyst under Matt's 11-01 standing rule, 2026-11-22; Matt can reverse it): closed by a person as INSTRUMENTAL (OBSERVED F216: contamination from a bright neighbour, PDCSAP negative in Q2); recorded in scratchpad/briefSV4/REPORT_briefSV4.md. — SV4 line 534, KIC 5262664: a crossing that no door explains (Code, 2026-11-21 17:49 PST; PREREGISTRATION_SV4_RUN.md l.109)
This is a nominee shape, never a detection. Measured over results/surveys/sv4/ledger.jsonl line 534 at 2521c93b + uncommitted; dossier results/surveys/sv4/dossiers/KIC_5262664.
- It crosses both the aperiodic and periodic thresholds. S 805.4. Top event at t 201.706, width 0.25 d, z 805. P_fold 93.588 d, duration 1.05 d, depth 0.0741, 13 transits in the fold. Chirp second look: Z 1005.1 against a threshold of 66.204, crosses True. This is information only, not a door.
- DOES-NOT-FIT: brightening [B1, B2]; variability; instrumental. The instrumental door's I4 comparison was insufficient: n 1, same CHANNEL, fewer than 3.
- instrumental_i5 DOES-NOT-FIT. Channels 17/25/57/65, n_covered 12, n_carrying 2, both on channel 17, clause c false.
- COULD-NOT-RUN, and could-not-run is not a pass:
  - eb-door-v1 and eb-door-v2: n_eff 1.99 < 3 (fewer than 3 effective epochs carry the dip);
  - identity: no catalogue row, and a lookup needs a network ruling;
  - blend: the survey does not fetch TPFs.
- Code's reading, offered for Matt's ruling: a 7.4%-deep dip carried by only about 2 epochs, both on CHANNEL 17. This is the KIC 7292582 lesson: the EB and identity doors could not test it. It has NOT survived every door, because 4 doors could not run. It is entered here because line 109 asks the entry to name the doors that could not run, and that choice is Matt's.
- Not yet done: per-epoch depths and the quarter/CHANNEL of each epoch, per l.106. They go in REPORT_briefSV4.md.

## IC2 (item 125): the planet known-answer half cannot run on cached data (Code, 2026-11-22 22:57 PST)
- Brief scratchpad/briefIC2/BRIEF_IC2.md is pre-registered: sha 2b48a5faf37e…, in OBSERVED. Measurement: scratchpad/briefIC2/ic2_measure.json.
- Finding: KG1 fetched only pixel files for its 300 confirmed planets (data/mastDownload/Kepler/kplr<kepid>_lc_*/…lpd-targ.fits.gz, one quarter each). It did not fetch light-curve (llc) files. Measured over data/mastDownload/Kepler at 2521c93b + uncommitted:
  - 1,178 stars have llc files on disk;
  - 0 of them are confirmed-planet hosts in data/catalogues/cumulative_ephem_all_2026-11-11.csv.
  So the false-close rate, which is the number that matters, is 300/300 COULD-NOT-RUN. It is not a pass.
- The SV4 half did run. It is the development set, so it is a consistency check only. Measured over ic2_measure.json (14 crossings): the union of clauses closes 3/14 (Wilson 95% 0.08–0.48):
  - line 70 by (d);
  - line 324 by (a) and (d);
  - line 534 by (d).
  Clauses (b) and (e) fire on several stars but close none of the crossings. (c) closes none, including line 554 (F219, its motivating case).
- Options:
  1. RECOMMENDED: after SV4 ends, fetch the 300 planets' long-cadence light curves through the same single MAST slot. That is about 300 × ~17 quarter files, a few GB, under the 30-min MAST notice. Then run the pre-registered measurement unchanged. This matches item 125's "after SV4 ends" and keeps SV4's fetches unshared.
  2. Fetch now, interleaved with SV4 through the one slot. This is slower for SV4.
  3. Use pixel-file photometry from the cached TPFs. Not recommended: one quarter per planet, and no PDCSAP, so clauses (a), (c), (d) and (e) cannot be evaluated.

## 126 D back-off basis: total swap or Beacon's share? (Code, 2026-11-23 00:58 PST)
- edge_126.sh backs off one worker when TOTAL swap is above 6,144 MB at a batch edge, or when pressure is red.
- Swap was already 3.39 GB at 22:41 11-22, with no Beacon process running. It was 5.73 GB at 00:58 with 4 workers, so Beacon's share is ≈ 2.3 GB. On the total-swap reading, the next edge or so will back off to 3 workers, even though pressure is green (67% free).
- Recommendation: keep "pressure red → back off" as is, and judge swap on Beacon's share: back off when swap minus the 3.39 GB baseline is above 3 GB (that is, total above ≈ 6.4 GB).
- Until someone rules, the script stays on TOTAL swap (the stricter reading), and a back-off is logged when it happens.

IC2 DECIDED 2026-11-23 02:51 PST by the analyst under Matt's 11-01 standing rule (reversible by Matt): option 1 — after SV4 ends, fetch the 300 KG1 planets' long-cadence light curves through the single MAST slot (analyst posts the 30-min §3 notice first), then run the pre-registered IC2 measurement unchanged. Until then IC2 stays at "SV4 half only (3/14, development set)"; no clause gets standing.
126 D DECIDED 2026-11-23 02:51 PST by the analyst: KEEP Matt's rule as he wrote it (22:39: "back off one step if swap climbs past ~6 GB or pressure goes red") — total swap, not Beacon's share. Matt's own wording is a ruling the analyst does not loosen; the analyst tells Matt Code's case (Beacon's share ≈ 2.3 GB; pressure green) so he can change it. A back-off to 3 workers under this rule is expected and fine.

## SV4 line 714, KIC 6689065: a crossing that no door explains (Code, 2026-11-23 05:37 PST; PREREGISTRATION_SV4_RUN.md l.106/l.109)
This is a nominee shape, never a detection. Measured over results/surveys/sv4/ledger.jsonl line 714 at 2521c93b + uncommitted; dossier results/surveys/sv4/dossiers/KIC_6689065.
- Only the aperiodic score crosses. S 53.30; top event at t 1120.840 BKJD, width 4.0 d, depth 0.0031, z 53.3; n_events 8; 17 segments. The periodic score does not cross: P 21.9, fold 94.80 d, 15 transits. Chirp second look: Z 28.9, does NOT cross. This is information only, not a door.
- DOES-NOT-FIT: brightening; variability; instrumental. The I4 comparison ran on 4 same-CHANNEL stars, 0 of them with z > 5, so it was sufficient. I5 did not run, because the fold does not cross.
- COULD-NOT-RUN, and could-not-run is not a pass:
  - eb-door-v1 and eb-door-v2: n_eff 1.49 < 3;
  - identity: no catalogue row, and a lookup needs a network ruling;
  - blend: no TPFs in the survey.
- Per-epoch check (l.106; one epoch), measured by Code from the cached llc files, not by the engine:
  - the event is in Q12, CHANNEL 61, 21.4 d from the nearest quarter edge, with 139 cadences in the 4-d box;
  - depth against the ±4–12 d surroundings: PDCSAP 0.0044, SAP 0.0112. The dip is about 2.5× deeper in SAP than in PDCSAP.
- Code's reading, offered for a person's ruling: a single 4-day dip in one quarter. The EB doors could not test it, and nothing that ran explains it. It has NOT survived every door, because 4 could not run. The SAP > PDCSAP depth points at a systematic that PDC partly removed, rather than an astrophysical dip. Q12 is also the quarter of KIC 3837815's bad-scatter closure (F221), though on a different channel.
- Recommendation: the analyst looks at the dossier and the Q12 light curve (SAP vs PDCSAP around t 1120.8) and closes it by hand as for 534/554/584, or holds it. Nothing changes in the ledger, doors or standing.

## SV4 lines 721 and 727: two more crossings no door explains, and a coincidence across many stars at BKJD ≈ 1120.84 (Code, 2026-11-23 06:09 PST)
These are nominee shapes, never detections. Measured over results/surveys/sv4/ledger.jsonl at 2521c93b + uncommitted (728 lines, 692 scored). Per-epoch numbers are measured by Code from the cached llc files.
- Line 721, KIC 6792435, aperiodic only:
  - S 35.58; top event at t 1145.505, width 2.0 d, depth 0.0052; n_events 3.
  - Epoch: Q12, CHANNEL 57, 36.5 d from the quarter edge. Depth PDCSAP 0.0075, SAP 0.0097.
  - Chirp Z 51.9, does not cross.
  - Brightening, variability and instrumental DOES-NOT-FIT. Instrumental's I4 comparison was INSUFFICIENT: 0 same-channel stars.
  - Could not run: eb v1/v2 (n_eff 1.95), identity, blend.
- Line 727, KIC 11086624, aperiodic only:
  - S 46.84; top event at t 1120.841, width 4.0 d, depth 0.0021; n_events 2; 2 segments.
  - Epoch: Q12, CHANNEL 17, 21.4 d from the quarter edge. Depth PDCSAP 0.0024, SAP 0.0091 (≈ 3.8× deeper in SAP).
  - Chirp Z 50.9, does not cross.
  - Brightening, variability and instrumental DOES-NOT-FIT. I4 was INSUFFICIENT: 1 same-channel star.
  - Could not run: eb v1/v2 (n_eff 1.00), identity, blend.
- THE COINCIDENCE: line 727's top event (t 1120.841, Q12, CH 17) matches line 714's (t 1120.840, Q12, CH 61) to 0.001 d, on DIFFERENT channels.
  - Over all 692 scored SV4 lines, 5 have their top event within ±1 d of 1120.84: lines 114 (S 4.1), 276 (S 5.4), 442 (S 26.2), 714 and 727 (channels of 114, 276 and 442 not yet checked).
  - The chance expectation is ≈ 0.9 (692 × 2 d / ≈ 1,470 d of Kepler coverage), so this is a cross-target recurrence across several channels.
  - In both 714 and 727 the dip is 2.5–3.8× deeper in SAP than in PDCSAP.
  - Line 721 (t 1145.50) is also in Q12, but only 1 other scored star has a top event within ±1 d of it.
  - The engine's instrumental door compares same-CHANNEL stars only (I4), so it cannot see a coincidence across channels. That is why no door fits.
- Code's reading, for a person's ruling: 714 and 727 look like one event that hit many stars at once, at about BKJD 1120.84 in Q12. That is instrumental-shaped, not astrophysical. Code has not checked the cause against any spacecraft-event record and names none.
- Recommendations:
  1. The analyst closes 714 and 727 by hand as instrumental (cross-target coincidence), as was done for 534/554/584.
  2. 721 is held or closed after the analyst looks at it.
  3. Add a candidate clause (f) to IC2: "the top event's time matches ≥ 2 other surveyed stars on other channels within ±0.5 d". It would be pre-registered and measured like (a)–(e) before any standing.
- Nothing changes in the ledger, the doors or the standing.
- UPDATE 06:41 PST 11-23 (Code): the back-off fired at 06:04:35, 4 → 3 workers. Total swap is still 6.59 GB at 06:41: it did not fall after a worker was removed, because macOS keeps swap allocated. On the TOTAL-swap rule, the logger will step down again at each batch edge (next one ≈ 6 stars away) until it reaches 1 worker, whatever Beacon itself is using. Pressure has been green throughout (68–74% free). Recommendation, unchanged: judge swap on Beacon's share (total − 3.39 GB > 3 GB), plus pressure red. A ruling before the next edge keeps SV4 at 3 workers.

126 D CLARIFIED 2026-11-23 06:52 PST by the analyst (reversible by Matt): Matt's words are "back off one step if swap CLIMBS past ~6 GB or pressure goes red". macOS does not hand swap back, so after a back-off total swap stays above the line without climbing. From now: back off one more worker ONLY if (a) memory pressure is red, or (b) total swap has CLIMBED ≥ 0.5 GB above its value at the last back-off (06:04:35: 6,323.5 MB → next trigger ≥ 6,836 MB). Never below 2 workers without the analyst. Never raise workers again today on swap alone (it will not fall); raising back to 4 needs a fresh baseline (e.g. after a reboot) and the analyst's note.
- ITEM 128 (3) RECORD (Code, 2026-11-23 07:13 PST): for crossings 714 KIC 6689065, 721 KIC 6792435 and 727 KIC 11086624, the analyst's raw checks (OBSERVED F238) recommend CLOSING ALL THREE AS INSTRUMENTAL/SYSTEMATIC. 714 and 727 dip at the same time (1120.84) on different modules (18, 7), with SAP_BKG −1.5% and the same centroid move; on 727 SAP rises while PDCSAP falls, so the pipeline's correction makes the dip. 721 shows a 2-d centroid shift (MOM_CENTR2 −0.0064 px) with SAP_BKG +0.74%: light moving inside the aperture. No door, threshold, standing or ledger line changes. The person's close is recorded in REPORT_briefSV4.md when it is made.
- ITEM 128 (1) NOTE (Code, 07:13): the second back-off (07:03:00, 3 → 2 workers, at swap 6,561.75 MB) ran under the OLD rule. Code had not yet applied the 06:52 clarification, and under it the back-off would not have fired (trigger ≥ 6,836 MB). Per the clarification ("never raise workers again today on swap alone"), Code leaves 2 workers. The analyst may write a note to return to 3 if wanted.

## SV4 line 785, KIC 6224815: a periodic crossing whose only fitting door explains a DIFFERENT event (Code, 2026-11-23 12:59 PST (corrected from a guessed 13:05); PREREGISTRATION_SV4_RUN.md l.106/l.109)
This is a nominee shape, never a detection; nothing is filed or announced (FILING_HOLD). By the letter of l.109 it does NOT need a ruling, because the instrumental door fits (v0 OR I5). Code is raising it anyway: the fit is on another event, which is a claim-vs-context question for a person. Measured over results/surveys/sv4/ledger.jsonl line 785 at 2521c93b + uncommitted; dossier results/surveys/sv4/dossiers/KIC_6224815.
- Only the PERIODIC score crosses. P (Z) 69.85 against THRESHOLD_periodic_v2 60.80. Fold: 2.10546 d, duration 0.2105 d, depth 213 ppm, 648 transits, epoch 121.791 BKJD. The aperiodic score does not cross: S 6.67, top event t 802.26 BKJD, width 2.0 d. 18 segments, 66,864 cadences. Chirp second look: Z 69.85, dP 0, crosses THRESHOLD_chirp_v1 66.204; information only, not a door.
- Doors that fit: instrumental, through v0 clause I3 ONLY. That I3 fires on the aperiodic top event (t 802.26, z 6.67). Its I4 comparison was insufficient: 1 same-CHANNEL star. I3 says nothing about the 2.105-d fold. I5, the instrumental door's own periodic domain, ran and gave DOES-NOT-FIT: the fold is carried on all 4 channels (9, 13, 69, 73), in 465 of 639 covered transits, with clauses a true, b/c/d false.
- DOES-NOT-FIT: eb-door-v1, eb-door-v2, variability.
- COULD-NOT-RUN, and could-not-run is not a pass: brightening (results/doors/cf27909e2e60), and blend (no TPFs in the survey; see KG1). Identity: one SIMBAD row, TYC 3144-59-1, type "*". Not in Beacon's KOI snapshot (cumulative_ephem_all_2026-11-11.csv), not in Kirk 2016 EBs, and Murphy 2019 δ Sct flag 0. Beacon has no TCE snapshot; getting one needs a network ruling.
- Per-quarter fold, measured by Code from the 18 cached llc files with the engine's ephemeris, not by the engine (cached data only, nice 15, no MAST request). Artifacts: scratchpad/briefSV4/x785_fold.py and x785_fold.txt (sha256 1938322351a9…).
  - All 18 quarters: median PDCSAP depth 234 ppm, SAP 223, odd 241, even 234. Phase 0.5: 66 ppm, scattered between −351 and +243 across quarters.
  - Per channel, median PDCSAP: ch 9 231, ch 13 216, ch 69 165, ch 73 275 ppm.
  - Per quarter, PDCSAP runs from −20 (Q1) and 61–96 (Q0, Q2, Q3) to 229–368 (Q4–Q16), with per-quarter errors of about 8–29 ppm. The depth changes by more than its errors, including within one channel: ch 69 has Q5 368 against Q13 236 and Q17 93.
- Code's reading, offered for a person's ruling: a periodic, box-like dip of about 230 ppm every 2.105 d. It is present on all four channels and in almost every quarter. Odd and even depths match, and there is no clear secondary. So this is not a single-channel artefact, and not the kind of signal v0's I3 hit describes. The ordinary reasons left are:
  - (a) a transiting companion not in Beacon's KOI snapshot. The planet exclusion only covers catalogued KOIs.
  - (b) a background eclipsing binary diluted into the aperture. Quarter-to-quarter depth changes are what changing aperture contamination does, and the blend door could not run.
  - (c) something else the doors that ran did not test.
  It has NOT survived every door: 2 doors could not run, and instrumental fits by the letter.
- Recommendation:
  - The analyst looks at the dossier and x785_fold.txt, and either holds it as an open nominee or closes it by hand, as for 534/554/584.
  - If it is held, the next ordinary-reason checks are the blend door on its TPFs (the KG1 path) and an identity/TCE lookup. Both need MAST or network requests, so Code would brief them for after SV4, through the one MAST slot, and only on the analyst's word.
  - Nothing changes in the ledger, the doors or standing, and SV4 keeps running.

## DECIDED (Matt 2026-11-23 16:04 PST, F244: option (c) then (b) — CV clause unchanged, CV1 NOT applied, KIC 5523157 stays KNOWN-FITS, item 131 CV1b GO). — Item 130 CV1 — the outburst-shape test's results, and one identity verdict that would move (Code, 2026-11-23 13:46 PST)
Report: scratchpad/briefCV1/REPORT_briefCV1.md. Brief sha256 ba52ed18bf67… (OBSERVED 1562), measured on cached data
only. Nothing has changed: no door_identity.py edit, no STANDING file, no ledger or dossier.
- Separation, measured over ROSTER_v2 etc. at 2521c93b + uncommitted, scratchpad/briefCV1/cv1_summary.json:
  - dwarf-nova CVs FIT 7/11 (Wilson 0.35–0.85);
  - false matches: flares 0/15, YSO dippers 1/20 (EPIC 204187094, an accretion burst of the same shape), SV4
    instrumental closures 0/8, signal-free 0/152, reference windows 2/17,680 (both K2 whole-campaign windows, the same
    two astrophysical events);
  - 23 of the 35 roster CVs are COULD-NOT-RUN by the subclass rule (18 symbiotics, 2 nova-likes, 1 other, 2 UNKNOWN),
    plus QZ Vir with no measurable segment.
- Finding: the pre-registered cut t_r/t_d < 0.5 (item 130's number) rejects 291 of 332 measurable dwarf-nova
  outbursts. Most sit at 0.5–1.5 (cv1_separation.png), as the brief's §4 caveat predicted. The flares were separated by
  the amplitude floor after 30-min binning (1 flare event passed it), not by duration.
- WHAT WOULD CHANGE under "old clause AND event-segment shape FITS":
  - **KIC 5523157 (V585 Lyr): identity KNOWN-FITS → KNOWN-TAGGED-ONLY.** This is a MONOTONICITY event and needs Matt by
    name. Its concurrence was already false (brightening DOES-NOT-FIT), so no closure, disposition or standing word moves.
  - KIC 8415928 (V447 Lyr): the verdict word stays KNOWN-FITS (its vsx EB fit remains), but its two CV fit reasons drop
    (event-segment PDCSAP baseline ≤ 0 → COULD-NOT-RUN).
  - KIC 7659570: unchanged.
  - No SV3, SV4 or first50 star ever had a CV fit (0 of 1,193 lines).
- Options:
  - (a) adopt CV1 in the identity door, and accept KIC 5523157's move by name;
  - (b) a new pre-registered CV1b with a re-derived rise/decay measure, graded on a held-out split, since CV1's data
    are now seen;
  - (c) keep the old clause until CV1b.
- Code recommends (c) then (b): no false match on the instrument or quiet sky, but the asymmetry cut fails most real
  dwarf-nova outbursts.

## SV4 at the 2-worker floor with swap past the back-off trigger: stay at 2, or step to 1? (Code, 2026-11-24 00:17 PST; item 132 rule)
- What happened: batch edge 14 (842 scored) at 2026-11-23 23:56:25, swap 10,481.75 MB, pressure green. edge_132.sh logged
  "back-off condition met … but workers 2 = floor 2: NOT backing off; needs the analyst"
  (scratchpad/briefSV4/edge_126.log). SV4 keeps running at 2 workers; nothing was changed.
- Now (00:17): swap 9.22 GB used of 10.24, pressure level 1 (green), 71 % RAM free, disk 144 G free (146 G at 23:46).
  A Dipper Sky xcodebuild + two CoreSimulator app processes are running (since ≈ 23:15, again after 20:14–21:00),
  above the 5 GB swap level Sky agreed to defer builds at (F247; no Dipper reply since 13:17 11-23, F248). Not touched.
- Beacon's own share: 2 workers ≈ 0.4–0.7 GB resident (ps). The swap is mostly old pages + the build, not live pressure
  from SV4.
- Options: (a) stay at 2 (floor) while pressure is green; step to 1 only on yellow/red pressure or disk < 100 G;
  (b) step to 1 now on the swap rule — halves SV4's rate (≈ 6/h → ≈ 3/h; 122 lines left ≈ 20 h → ≈ 40 h) and frees
  ≈ 0.3 GB; (c) the analyst asks Sky again to hold builds above 5 GB swap.
- Code recommends (a) + (c): the swap number is driven by the build and stale pages while pressure stays green; a
  step to 1 costs ~20 h and buys little memory. Code keeps 2 until the analyst says otherwise.

FLOOR DECIDED 2026-11-24 03:00 PST by the analyst (reversible by Matt): (a) + (c). Stay at 2 workers while memory pressure is green; step to 1 only on yellow/red pressure or disk < 100 G. Beacon's own share is ≈ 0.4–0.7 GB resident; the swap is the Sky build + stale pages. The analyst re-asks Dipper's analyst (BEACON_OUTBOX) to hold Sky builds above 5 GB swap, and has told Matt.

## IC2 numbers are in: standing for clauses (a)–(e)? (Code, 2026-11-24 23:14 PST) — Matt's decision
- Report: scratchpad/briefIC2/REPORT_briefIC2.md.
- False close: measured over the 300 KG1 confirmed planets at 2521c93b + uncommitted, scratchpad/briefIC2/ic2_measure.json:
  - 0/300 for every clause and for the union (Wilson upper bound 1.26 %);
  - held-out half B 0/165 (upper bound 2.28 %);
  - could-not-run 0.
- SV4 (development set; 24 crossings; same artifact): union closes 3/24 — line 70 by (d), line 324 by (a) and (d), line 534 by (d). (b), (c) and (e) close none of the 24, including their motivating lines 554 and 584.
- Caveat: (a), (c) and (e) never fired on a planet. Their 0/300 shows they are quiet on planet hosts, not that they spare a transit when they fire. Only (b) (fired 32) and (d) (fired 1) were actually exercised.
- Options:
  1. RECOMMENDED: give standing to (d) contamination and (a) Q0 commissioning only, as new clauses of beacon/door_instrumental.py.
     - The build is its own brief: re-graded on ROSTER_v2 (0/N moved) and on the signal-free arm before any verdict uses it.
     - (b), (c) and (e) get no standing. Any threshold change for them is a new pre-registration, tuned on half A only.
  2. (d) only, because (a) has no firing on the planets.
  3. None yet: wait for more crossings.
- Until Matt rules: no clause has standing, and nothing is applied to any door.

## CV1b held-out result: adopt CV1b's shape for the identity door's CV clause? (Code, 2026-11-24 23:41 PST) — Matt's decision
- Held-out hits, measured over the 10 frozen held-out dwarf novae at 2521c93b + uncommitted, scratchpad/briefCV1b/heldout_grade.json: CV1b 9/10 (Wilson 0.596–0.982) against CV1 3/10 (0.108–0.603). These are TESS stars Code had not seen.
- False-match side, seen populations (unchanged from PART 1, reproduced 460/460): flares 0/15, YSO dippers 1/20 under both, P4a 0/8, signal-free 0/152.
- If adopted, one known star moves: KIC 5523157 V585 Lyr, KNOWN-FITS → KNOWN-TAGGED-ONLY. That is a monotonicity event for you, Matt, by name.
  - Your 16:04 11-23 ruling keeps it unchanged and the CV clause as it is. That ruling stands until you rule again.
- Options:
  1. RECOMMENDED: the analyst brings REPORT_briefCV1b.md §6–§8 to Matt. If Matt adopts CV1b, the door change is its own brief:
     - re-graded on ROSTER_v2, where the V585 Lyr move is ruled explicitly first;
     - re-graded on the signal-free arm.
  2. Adopt CV1b but keep V585 Lyr's current label by a named exception, recorded as such.
  3. Keep the current CV clause; CV1b stays a measurement only.
- Until Matt rules, nothing is applied to beacon/door_identity.py or any STANDING file.

## Item 135 dry run: the would-change list for IC3 + CV2, for Matt by name (Code, 2026-11-27 09:05 PST) — Matt's decision
- NOTHING WAS APPLIED. The full table is in scratchpad/brief135/REPORT_dryrun_IC3_CV2.md (dryrun_moves.json sha 
  e151e4d06a67).
- Checks that held:
  - IC2 reproduction (SV4: IC2a line 324; IC2d lines 70, 324, 534).
  - The identity re-derivation, 187/187.
  - BEFORE-state decide() reproduced every survey and open-arm dossier: 1,358/1,358.
- Under "both" (IC3 + CV2 + a re-bound STANDING_v12), 13 stars change state. The 4 EB closes only get their text renamed
  from v11 to v12.
  - IC3: SV4 KIC 10801148 (line 70), 5726652 (324), 5262664 (534; DOES-NOT-FIT → INSTRUMENT-FITS; tripwire-held),
    4540974 (100), 11975173 (238; DOES-NOT-FIT → INSTRUMENT-FITS), 5622418 (352), 5219735 (458), 5723859 (512),
    8623334 (683), 2570244 (768), plus the signal-free star KIC 4820004.
    - 9 of these gain "FA-instrument (instrumental/IC2d[+IC2a], standing v12)": every one except lines 70 and 534, which
      the tripwire holds.
    - 8 of the 11 move only via IC3's "no crossing → the door's own top-z event" rule, which IC2 did not measure.
  - CV2: KIC 5523157 V585 Lyr: KNOWN-FITS → KNOWN-TAGGED-ONLY, rung concurrence → engine. KIC 8415928 keeps KNOWN-FITS,
    with only its EB fit left.
- Without a re-bind, the 4 EB closes (KIC 4848423, 7866921, 8246781, 7830637) go void. The code and STANDING_v12 must
  land together.
- Options:
  1. RECOMMENDED (Code): IC3 narrowed to crossing signals only. That is what IC2 measured: rows 1–3 change, and only
     KIC 5726652 gains a disposition. CV2 as written, with the V585 Lyr move ruled by name. One STANDING_v12, installed
     with the code.
  2. IC3 as written (all 11 rows, including the signal-free star) + CV2.
  3. Neither: both stay measurements only.
- Until Matt rules, nothing is applied.

## §MIG5 — Mac mini #2 gate (step 17b) failed on the TESS 30-day sidecar expiry, not the chip (Code, 2026-11-30 16:22 PST)
Facts: OBSERVED MIG5. 546/612 records identical to x86 (0 differences, incl. 289 TESS); 66/612 TESS could-not-run, each with a sidecar > 30 d old at the run's start; 0 float differences; 0 requests reached MAST. The pass rule (612 / 0 / 0 / network []) is NOT met and is not loosened. Nothing after 17b runs until Matt rules.
Options: (a) refresh the 66 gate stars' TESS sidecars by real MAST searches (Beacon's cap; contents may change → no longer a like-for-like test of the frozen state); (b) a one-off gate runner that evaluates TESS sidecar age at the baseline state (no fingerprinted file edited), then 612 / 0 / 0 / [] required as written; (c) accept 546/546 as the chip proof and treat the 66 separately.
Code recommends (b) for the chip proof (it tests exactly the 11-11 state on arm64 with the pass rule unchanged), and, separately, a ruling on the expiry itself: as built, every gate re-run more than 30 days after a TESS sidecar was written fails on any machine.
RULED (Matt, 2026-11-30, chat, verbatim; analyst recommendation accepted):
"1. Chip proof → (b). Build a one-off gate runner in scratchpad (NO fingerprinted file edited) that evaluates TESS sidecar age as of the baseline date (2026-11-11, the date of the x86 PASS), so no sidecar counts as expired. Conditions: - It changes ONLY the "now" used by the sidecar-expiry check. Before running, list every clock/date read on the gate's code path and show that the pin touches only that one; anything else date-dependent → STOP and report. - Sidecars are read-only (no file written or touched); network stays blocked inside the process exactly as in the gate. - Pass rule unchanged and exact: 612 compared / 0 differences / 0 errors / network attempts [] on the Mini (arm64). Anything else = FAIL, report, nothing after 17b runs. - Leave today's honest "failed" record for d8bd20fe2984 in place; write the (b) run as its own clearly-named record (e.g. MIG5b), not over it. - Report the same table as before (Mini vs MacBook 11-11), plus time and memory.
2. Expiry → keep the 30-day refresh for real surveys; make the GATE hermetic in time. After the migration proof passes, brief a permanent fix: the gate passes a pinned as-of date (the baseline's date, recorded in the gate's key/arms) to the sidecar-expiry check, so a gate re-run never depends on today's date. That edits a fingerprinted path → new gate key → it must PASS with 0 differences on BOTH machines (MacBook x86 and Mini arm64) before it becomes the gate in force. This mirrors Dipper's item 62 lesson (pin the catalogue): nothing the gate reads may change on its own.
3. Not (a): refreshing the 66 sidecars with real MAST searches changes the inputs, so it isn't a like-for-like test, and it spends MAST load."
Status: (b) in progress (Code); steps after 17b blocked until (b) passes; item 2 briefed after the migration proof.
§MIG5 (b) DONE (Code, 2026-11-30 17:27 PST): MIG5b PASSED — 612 / 0 / 0 / network [] on the Mini, records byte-identical to x86 (OBSERVED MIG5b). Steps after 17b unblocked by the ruling's own condition. Item 2 (gate hermetic in time) to be briefed after the migration proof.

## §MIG18 — step 18 known answers FAILED under the runner's rule (Code, 2026-11-30 18:26 PST). Matt rules; nothing committed.
Facts (measured over the 9 reference stars at 8b3408bd, the Mini's scratchpad/briefMIG18/known_answers.json): every score
identical within 1e-9 (0 numeric differences), 0 network attempts, 0 of 4,415 watched files changed, rung = ledger 9/9,
SV4 5/5 PASS. The 4 FAILs (E1 ×3, F50 ×1) are fields where the reference line is older than today's code:
`instrumental_i5` (added by IC1, absent from SV3/first50 lines), `doors.blend` why-text (changed; in git from 0db446ed),
and the F50V2 dry-run labels `dry_run` / `prep_unpatched`. See OBSERVED.md MIG18.
Options (Code recommends (a)):
 (a) Accept step 18 on this record: count criteria (1) and (4) for all 9, and (2)/(3) only for references recorded under
     today's code (SV4 5/5), the E1/F50 field differences named as reference-age drift. No re-run.
 (b) Re-run with a pre-stated drift list for criterion (2)/(3) (exactly: instrumental_i5 when absent from the reference;
     doors.blend.why; dry_run; prep_unpatched), every other field still exact. A new record MIG18b.
 (c) Re-run with references re-scored on x86 under today's code (the MacBook copy is retired-pending, not frozen) and compare
     everything exactly. Costs an x86 run of the 9 stars first.
RULED (Matt, 2026-11-30, chat, verbatim; analyst recommendation):
"RULING §MIG18 (Matt, analyst recommendation): (c), narrowed — no post-hoc allowances.
- Not (a) or (b): both would excuse differences after seeing them; a pass rule is set before the run.
- SV4's 5 stars: PASS stands (references already under today's code, exact on every field and decision).
- Re-score ONLY the 4 that differed — KIC 5683538, KIC 7971558, KIC 11312702 (E1) and KIC 7953701 (F50) — on the MacBook (x86), at the same commit 8b3408bd, the same runner and settings as the Mini's step 18, network blocked, ledgers and sidecars read-only (checksum before/after as on the Mini).
- Pass rule, fixed now: for each of the 4, the Mini's step-18 record and the new x86 record are IDENTICAL on every field (scores to 1e-9, all text fields exact), and decide() on each gives identical output and rung. 0 network attempts, 0 watched files changed on both machines. Anything else = STOP and report; no further step runs.
- Record the x86 run as MIG18c (its own record; the honest MIG18 FAIL stays as is). Log in OBSERVED.md and RULING_NEEDED §MIG18.
- Separately note for later (not now): the E1/F50 reference lines are older than today's code. After the migration, refresh the known-answer references under the code in force, so future checks compare like with like.
- Your CODE_STATUS slip: restoring from git with nothing lost is the right fix. Rule kept: read a history file before writing to it.
- Sync to the Mini after this ruling is logged: show me the command first, as you offered."
Status: (c) narrowed → MIG18c, not started (Code, 2026-11-30).

## §MIG18c — RULED (Matt, 2026-11-30, chat, verbatim; analyst recommendation; logged by Code 18:44 PST):
"RULING §MIG18c (Matt, analyst recommendation): YES to your proposal, stated exception version.
- Sync MacBook → Mini: yes, run it for real (the 3 files shown in the dry run only).
- Runner copy: changes ONLY what it saves (also write each star's full re-scored line and full decision output). Before running, show the diff against the step-18 runner (sha 75cec77cd6b7) and confirm nothing on the scoring/decide path changed. Record the copy's sha.
- Run the 4 stars (KIC 5683538, 7971558, 11312702, 7953701) on the Mini first, then on the MacBook — same runner copy, network blocked, ledgers/sidecars checksummed before/after on both.
- Pass rule, fixed now: every field identical, scores to 1e-9, decide() output and rung identical, 0 network attempts, 0 watched files changed — with ONE pre-stated exception: the commit string inside decide()'s "measured at <commit>" texts may read exactly 8b3408bd on the Mini and exactly 0db446ed on the MacBook (justified by the matching code hash a2c9d750… over beacon/, config/, requirements.lock, and no code change between those commits). Any other difference, or that string with any other value = STOP and report.
- Record as MIG18c on both machines; the MIG18 FAIL stays as is. Log in OBSERVED.md and RULING_NEEDED §MIG18c."
Status: in progress (Code).
RULED (Matt, 2026-11-30, chat, verbatim; logged 18:49 PST):
"MIG18c (Matt, analyst recommendation):
1. APPROVED: seconds, pid, fetch_s and compute_s are recorded from both machines but NOT judged — exactly these four names, as in step 18's pre-stated rule. Any other field that differs = FAIL. Write the four names into compare_mig18c.py's header, record its new sha before any run.
2. GO: sync the two new files to the Mini (the dry run showed only compare_mig18c.py and run_known_answers_c.py), confirm their sha256 match on both machines, then run the 4 stars on the Mini, then on the MacBook, then the verdict script. PASS → step 18 DONE, log it, and report before step 19. FAIL → STOP and report."
Shas before any run (Code, 18:49 PST): run_known_answers_c.py f03b62ecfe06; compare_mig18c.py 2c10d1087493 (header names the four; was b91350a737af).

## §MIG18c follow-up — MIG18c FAILED on the commit in door "measured over … at <commit>" texts (Code, 2026-11-30 19:28 PST). Matt rules; nothing committed.
Facts (MIG18C.json, sha 706b6e6b6f4c; OBSERVED MIG18c): over the 4 stars, scores are bit-identical, every other line field
matches, rungs match, 0 network attempts and 0 files changed on both machines. 34 decide() differences, all in doors.*.measured
texts, each differing only in the commit: exactly 8b3408bd (Mini) vs exactly 0db446ed (MacBook). The ruled exception named
"measured at <commit>" texts; the door texts read "measured over brief <X>'s graded rows at <commit> …", so the script, written to
the ruling's words, counted them.
Options (Code recommends (a); Code has not re-run or re-judged anything):
 (a) Rule that the §MIG18c exception covers the commit in every decide() "measured" text, the doors' included, with the same exact
     values (8b3408bd Mini / 0db446ed MacBook). Code re-runs only compare_mig18c.py (with a new sha, the pattern widened to
     "measured … at <commit>" in `measured` fields only) on the SAME two records; no star is re-scored.
 (b) Keep the FAIL; re-run both machines with decide.head() pinned in memory to one literal string (as MIG5b pinned its date), so
     no commit exception is needed. About 8 + 29 min.
 (c) Keep the FAIL; Matt decides on step 18 another way.
RULED (Matt, 2026-11-30, chat, verbatim; logged by Code 19:47 PST):
"RULING §MIG18c follow-up (Matt, analyst recommendation): (b). Keep the MIG18c FAIL as is (honest record); no widened exception.
- MIG18d: re-run the same 4 stars (KIC 5683538, 7971558, 11312702, 7953701) on the Mini, then the MacBook, with the runner copy from MIG18c plus ONE change: the git commit lookup used in decide()'s texts returns the fixed literal "MIG18d-PINNED" in memory on both machines (as MIG5b pinned the date). Before running: show the diff, list every place the commit string is read on the scoring/decide path, and prove the pin touches only that lookup. Anything else that would change → STOP.
- Pass rule, fixed now: every field of the re-scored line and of the full decide() output identical (scores to 1e-9), rung identical, 0 network attempts, 0 watched files changed — with NO exceptions except the four timing/bookkeeping fields already approved (seconds, pid, fetch_s, compute_s). Write it into a new verdict script (record its sha) before either run.
- Record as MIG18d; MIG18 and MIG18c FAILs stay. PASS → step 18 DONE (log it, then report before step 19). FAIL → STOP and report.
- Sync the log files to the Mini first; show me the dry run."
Prep (Code, 19:47 PST): runner scratchpad/briefMIG18d/run_known_answers_d.py sha 38a5025d3328; verdict compare_mig18d.py sha
cc0e35955e03 (no exception; Code's stricter addition: the pin must be seen on both machines). Not run; waiting for Matt's go.
§MIG18d DONE (Code, 2026-11-30 20:28 PST): MIG18d PASSED. Over the 4 stars, 0 differences of any kind (scores, fields, decide(),
rung), 0 network attempts and 0 files changed on both machines, the pin seen on both (MIG18D.json sha 9735f7054c51; OBSERVED MIG18d).
Step 18 DONE. Step 19 waits for Matt; no commits until Matt has seen the result.
§MIG18d ACCEPTED (Matt, 2026-11-30, chat; verbatim in OBSERVED.md, logged 21:09 PST): step 18 DONE. GO: sync (logs + MIG18c/MIG18d x86
evidence), one commit on the Mini + push, step 19. After the migration: (a) refresh the E1/F50 references; (b) the gate as-of pin.

## §MIG19 — step 19 full suite FAILED on the Mini (Code, 2026-11-30 21:21 PST). Matt rules; nothing re-run, reverted or committed.
Facts (OBSERVED MIG19): 374 passed, 6 failed, 1 error (test_loader teardown: Code's log inside the tree; test_gate: TESS sidecar
expiry, as MIG5; test_book4 ×3: book index built at 2521c93b, and the HEAD commit touched only scratchpad/; test_serve ×2: drawer
page timeouts, cause not diagnosed). The tree is dirty: the test rewrote scratchpad/briefD/loader_records.json.
Code's proposal for a ruling (not acted on):
 (1) Restore the tree: Matt restores loader_records.json on the Mini (`git checkout` is not Code's), or rules that Code may.
 (2) Diagnose without changing the pass rule: run the same 7 tests on the MacBook (x86) at the same content, with the log OUTSIDE
     the tree's manifest (the session scratchpad). Same failures on x86 = repository/time state, not the chip. Then Matt rules
     how step 19 is judged (e.g. the as-of gate pin first; a book rebuild at HEAD before the suite).
 (3) Re-run the full suite on the Mini with the log outside the tree, only after (1)–(2) are ruled.
RULED (Matt, 2026-11-30, chat, verbatim; logged by Code 21:23 PST):
"RULING §MIG19 (Matt, analyst recommendation):
1. Restore the tree: YES, you may run `git checkout -- scratchpad/briefD/loader_records.json` on the Mini (restore that one tracked file to HEAD; nothing else). Confirm `git status` is clean afterwards.
2. Logs on the Mini go to /Users/mattjarrell-ss/beacon-migration-logs/ (create it; outside the repo; never inside Beacon/). Same rule on the MacBook: session scratchpad, never the tree.
3. Diagnose: YES, run the same 7 tests on the MacBook, log outside the tree. Report side by side with the Mini.
   - test_serve drawers (6–7): also check how Beacon's serve is launched on the Mini. Dipper hit the same 30 s timeouts because its serve plist had ProcessType Background (macOS throttled it ~13×; Dipper RN 82). Report the ProcessType and the drawer request's time on both machines. Change nothing yet.
4. Order before re-running step 19 (each its own step, reported):
   a. The permanent gate as-of date pin (MIG5 ruling part 2): brief it, then build and test. It's a fingerprinted change, so it needs a new gate key that PASSES with 0 differences on BOTH machines. test_gate then no longer depends on today's date.
   b. Rebuild the book index at HEAD on the Mini with Beacon's normal book command, so test_book4 sees the state it expects. If the "changes since edition" tests still need a data/findings/results change to exist, report it; don't fabricate one.
   c. Re-run the FULL suite on the Mini, one file at a time, log outside the tree. PASS → report before step 20. Any failure → STOP and report.
5. Sync the MIG19 log files to the Mini first; dry run as usual (auto-run if it lists only OBSERVED.md, RULING_NEEDED.md, CODE_STATUS.md)."
Status: in progress (Code): 5 → 1 → 2 → 3, then report; 4a–4c each its own step.
RULED §MIG19 diagnosis (Matt, 2026-11-30, chat, verbatim; logged by Code 21:37 PST):
"RULING §MIG19 diagnosis (Matt, analyst recommendation):
1. Commit the 3 synced log files on the Mini now, and push, so the tree is clean.
2. Step 19's pass rule, fixed BEFORE 4c runs: PASS if the Mini's full-suite results equal the MacBook's at the same code (same pass/fail set, test by test), AND every shared failure is diagnosed and logged as a follow-up item. Any Mini-only failure = STOP. (This is a migration check: Mini vs MacBook parity. Bugs present on both machines are tracked, not excused.)
3. Follow-up items (log now, fix after the migration):
   F1 — unexamined-class drawer: ~1 MB / 25 s on the Mini, 70 s on the MacBook at 1,721 stars. Fix the PAGE (paging or a lighter payload), not the test's 30 s limit; it is what Matt waits for on the board too.
   F2 — test_book4 editions test depends on the HEAD commit having changed data/findings/results. Make the test build its own fixture history (temp repo or fixture commits) so it no longer depends on the live repo's last commit. Never fabricate a real data change to satisfy it.
   F3 — refresh the E1/F50 known-answer references under the code in force.
4. 4a (gate as-of date pin): write the brief and show it before building. It MUST cover:
   - the new gate key, PASS with 0 differences on BOTH machines;
   - STANDING_v11: you say it is bound to gate.py's fingerprint, so this change VOIDs it. State exactly what stops while it is void (auto-dispositions), and how it gets re-bound. Re-granting standing is Matt's decision BY NAME: the brief proposes a STANDING_v12 that is identical except for the new fingerprint/code sha, and nothing is re-granted until Matt says so.
5. 4b (book rebuild at HEAD) and 4c (full suite, Mini then MacBook at the same commit, logs outside both trees) follow 4a, judged by rule 2."
Status: 1 in progress; 4a brief next (Code).
RULED §MIG19-4a (Matt, 2026-11-30, chat, verbatim; logged by Code 21:41 PST):
"RULING §MIG19-4a (Matt, analyst recommendation): BRIEF_GP1 (b642705f5333) APPROVED to build, with three additions before the build:
1. State in the brief exactly which fingerprint STANDING_v12 is bound to, and show that installing v12 (K1 → K2) does not void v12 itself. No circular re-voiding; if the binding as designed would void itself, STOP and propose the fix.
2. While STANDING_v11 is void, nothing re-grades or rewrites any recorded dossier, ledger or findings file. The four EB closes (KIC 4848423, 7866921, 8246781, 7830637) keep their recorded dispositions untouched; dry-run outputs go to the brief folder only.
3. Naming: this pure re-bind is STANDING_v12. The pending item 136 (IC2d + IC2a clauses, CV1b identity change) becomes STANDING_v13, after the migration, on the Mini, with its dry run repeated there first.
Then as proposed: build on the MacBook, run the four listed test files, show me the sync dry run before anything reaches the Mini. K1 must pass on both machines before v12 is proposed; the v12 re-grant is mine by name."

## §GP1-v12 — the v12 dry run missed E4/E5 against an outdated reference (Code, 2026-11-30 22:09 PST). Matt rules.
Facts (OBSERVED "GP1 — K1 PASSES …"): K1 1784047d818f PASSED on both machines (612/0/0, no network, records = MIG5b's, byte-identical).
The records manifest is unchanged. v12's grant holds on a temporary copy (no self-voiding). E1–E3 pass. E4/E5 fail ONLY because
dry_v11.jsonl (11-11) predates F50V2-APPLY (11-13 15:52), which re-scored the first50 ledger under prep v2. The 50 first50 rows differ in
S/P (11 in doors, 1 in crosses); the 187 are identical; there is no disposition difference anywhere. Nothing installed or committed.
Options (Code recommends (a); fix the rule BEFORE any re-run):
 (a) A like-for-like reference on today's inputs. In the same process, dry-run STANDING_v11 itself with its validity forced to True IN
     MEMORY (the "as if v11 were still valid" baseline, the way MIG18d pinned the commit). Then require v12 == that baseline on every
     compact field of all 237 rows, except standing_file and the "standing vN" name. E4/E5 are judged against that; E1–E3 as before.
 (b) Judge E4/E5 on the 187 calibration rows only, with first50 checked for dispositions/rung only. (A post-hoc narrowing; not recommended.)
 (c) Hold v12 until F3-style reference refreshes after the migration.
Also for Matt: the K1 commit on the Mini (BRIEF_GP1 step 4: code, tests, brief, RESULT.json + the x86 copy, logs). It was not made because
of this STOP; say whether it goes now (K1 is independent of v12).
RULED §GP1-v12 (Matt, 2026-11-30, chat, verbatim; logged by Code 22:12 PST):
"RULING §GP1-v12 (Matt, analyst recommendation): (a). In ONE process, on the current tree: dry-run STANDING_v11 with its validity forced to "valid" in memory (reference only, nothing written outside the brief folder), and dry-run the v12 candidate, both run twice. PASS = v12 equals that v11 reference on every field of all 237 rows except the standing file name/version text; E1–E3 unchanged. Any other difference = STOP and report. The 11-11 dry-run file stays as recorded; refreshing it joins follow-up F3.
K1 COMMIT: GO now, independent of v12. First the usual sync dry run of the logs (OBSERVED.md, RULING_NEEDED.md, CODE_STATUS.md) to the Mini — auto-run if it lists only those three; then ONE commit on the Mini per brief step 4 (code, tests, brief, both RESULT files, logs), push, confirm git status clean on the Mini. Then the v12 re-run under (a) and, if PASS, propose v12 for my re-grant by name."
§GP1-v12 (a) DONE — PASS (Code, 22:13 PST; OBSERVED "GP1 §GP1-v12 (a)"). K1 committed 24f6033c, pushed.
PROPOSED for Matt's re-grant BY NAME: STANDING_v12 = scratchpad/briefGP1/STANDING_v12_candidate.json (7d13df7bd8b8), a pure re-bind of v11
to the GP1 tree. On "re-grant STANDING_v12" (Matt's words go into ruled_by): install it as data/standing/STANDING_v12.json (0444); the key moves
K1 → K2 a23e70212728; run the full gate under K2 on the Mini, then the MacBook (the same pass rule as K1); then one commit on the Mini + push.
For Matt with the re-grant: the four EB dossiers in findings/ were written "standing v11". Code proposes NOT rewriting them (they stay as
recorded; addition 2); STR2's runner did rewrite them at its install. Say if you want otherwise.
RE-GRANT (Matt, 2026-11-30, chat, verbatim; logged by Code 22:14 PST):
"I re-grant STANDING_v12 by name, ON CONDITION that the §GP1-v12 (a) dry run PASSES (v12 equals the in-process v11 reference on every field of all 237 rows except the standing file name/version, run twice, E1–E3 pass) and K1 is committed. If any of that fails, do NOT install it — stop and wait for me."
Conditions checked from the record (Code, 22:14 PST): SUMMARY_v12_a.json PASS true, 0 differences, E1–E3 true, both repeats identical, 237 rows,
candidate 7d13df7bd8b8 unchanged; K1 committed 24f6033c = HEAD = origin/main on the Mini. Both met → install. The four EB dossiers are not
rewritten (Code's proposal; Matt did not ask otherwise).

## §MIG19-4c — the MacBook's book index for the 4c parity run (Code, 2026-11-30 22:43 PST: written without a fresh clock read, clock 22:42 before and 22:43 after). The analyst may rule (standing rule); nothing here is on Matt's chat-only list.
Facts (OBSERVED "MIG19 4b"): 4b ran on the Mini at dff260bc. The index is at edition dff260bc, with 3 real changes from the K2 commit. No star's
drawer, rung, nominee or closed value moved. The index is uncommitted. The MacBook's results/book/index.json is still at edition 2521c93b. In
step 19, test_book4 ×3 failed on BOTH machines for exactly that reason. 4b as ruled is "on the Mini". If the MacBook leg runs with its stale
index, its test_book4 rail-head / changes / editions tests will fail while the Mini's should pass. That is a MacBook-only divergence caused by
data, not code, and the parity rule could not PASS.
Options (Code recommends (a)):
 (a) Before the MacBook leg, rebuild the MacBook's book with the same command at its own HEAD (0db446ed + the GP1/v12 working tree). Back up
     its current index.json first (session scratchpad), and restore it afterwards only if told to. Its edition will read
     "0db446ed + uncommitted", with changes from 2521c93b..0db446ed plus its working-tree files under data/ and results/.
 (b) Run the MacBook leg on the stale index and judge test_book4 as a known data divergence. (A post-hoc loosening; not recommended.)
 (c) Hold the MacBook leg for Matt.
Also: the Mini's rebuilt index stays UNCOMMITTED through 4c (no ruling covers committing it). Committing it alone would make HEAD touch only
results/book/, which the book excludes from "changes", so the editions test would fail again (F2). Code proposes committing it after 4c,
together with the 4c logs, on a ruling.
Status: the Mini leg of 4c is running (it does not depend on this). The MacBook leg waits for this ruling.
RULED (analyst, standing rule) 23:01 PST 11-30: §MIG19-4c → (a), with one added precondition. Before the MacBook leg: (1) compare the CODE that the suite exercises on both machines — sha256 of every file under beacon/, tests/, config/ and data/standing/ on the MacBook working tree vs the Mini at dff260bc; they must be identical (list any difference and STOP if one exists — "same code" is what the parity rule means). (2) Back up the MacBook's results/book/index.json to the session scratchpad, then rebuild the MacBook's book with the same book command at its own state. (3) Run the MacBook full suite, one file at a time, log outside the tree. PASS = the MacBook's pass/fail set equals the Mini's test by test (Mini: 380 passed, 2 failed = test_serve drawer TimeoutError ×2, follow-up F1); the shared F1 failures are already diagnosed (OBSERVED MIG19 diagnosis: unexamined-class page ~1 MB, 25 s Mini / 71 s MacBook vs the 30 s limit). Any MacBook-only or Mini-only failure = STOP. Do NOT restore the MacBook's old index afterwards (the new one is the correct state). The Mini's rebuilt index stays uncommitted until 4c ends; then ONE commit on the Mini with the 4c logs + the index, push (Code's proposal — accepted). Option (b) rejected (post-hoc loosening).

## §MIG19-4c-parity — 4c parity FAILED by 2 MacBook-only test_serve timeouts (Code, 2026-11-30 23:39 PST). STOPPED. The analyst may rule (standing rule); nothing here is on Matt's chat-only list.
Facts (OBSERVED "4c MacBook leg RESULT"): the code is identical (95 files). Mini: 380 passed, 2 failed (F1). MacBook: 378 passed, 4 failed. The
extra 2 fail only on the MacBook: test_bk1_closed_ebs_filed_under_eclipsing_binary_closed_by_v7 and
test_bk1_a_page_shows_the_thresholds_its_dossier_names, both TimeoutError. The server log shows they starved behind the 2 F1 pages, which kept
computing in their threads after their own tests timed out: a 2-s page took about 60 s, and the star page was served 1 s after the abandoned
unexamined-class page finished. No Mini-only failure. Nothing re-run, reverted or committed. MacBook loader_records.json restored; the MacBook's
rebuilt book index is kept (your ruling). The Mini still shows only ` M results/book/index.json`.
Options (Code recommends (a)):
 (a) A pre-stated diagnostic, not a re-judgement. Run ONLY the 2 MacBook-only tests on the MacBook, each in its own pytest process
     (-k on the one name; a fresh in-process board, so no abandoned F1 thread is running). Its rule is fixed now: both PASS, each in under
     30 s → the 2 are recorded as F1's cascade. F1's text is extended ("abandoned slow-page threads keep running after the client times out
     and starve later requests; fixing the page fixes both"), and 4c parity is ruled PASS with every difference diagnosed. If either fails →
     STOP stands, for Matt.
 (b) Fix F1 now (the page, per Matt's F1), then re-run 4c on both machines. This is the cleanest parity, but it pulls F1 into the migration.
 (c) Hold 4c for Matt.
Not offered: raising the test's 30 s limit (Matt, F1: fix the page, not the limit).
Then, as ruled: ONE commit on the Mini (4c logs + the Mini's rebuilt index), push; step 20 radio smoke.
RULED (analyst, standing rule) 23:46 PST 11-30: §MIG19-4c-parity → run (a) as INFORMATION ONLY; the parity verdict stays with Matt. Matt's rule ("PASS if the Mini's results equal the MacBook's … same pass/fail set") was not met, and re-labelling the 2 MacBook-only failures after seeing them would loosen it after the result, which the analyst does not do. So: run ONLY the 2 MacBook-only tests on the MacBook, each in its own fresh pytest process, under the rule Code stated (both PASS in < 30 s → consistent with F1's cascade; either fails → note it). Log the result; extend F1's text only as "observed", not as a ruling. Then STOP: no 4c PASS, no commit of the index, no step 20, until Matt rules in the morning on (a) PASS-with-diagnosis vs (b) fix F1 first. The analyst's recommendation for Matt: (b) — fix the F1 page now and re-run 4c on both machines, the cleanest parity and the fix Matt already wants. Log sync of the 3 logs: auto-run as listed.
RULED (Matt, 2026-12-01 07:03 PST, in the analyst chat, verbatim): "(b) Fix the slow page, then rerun the tests on both machines."
Logged by the analyst 07:03 PST. Meaning (the analyst's 23:46 option (b)): fix F1 now — make the unexamined-class drawer page fast (paging or a lighter payload; do NOT raise the test's 30 s limit; no change to any verdict, rung or drawer membership — only how the page is delivered). Brief it first (scratchpad/briefF1/BRIEF_F1.md, sha in OBSERVED), build on the MacBook, test (test_serve + the drawer timing on both machines, recorded), show the sync dry run, sync, then re-run 4c on BOTH machines at the same code under the §MIG19 parity rule (same pass/fail set test by test; any one-machine failure = STOP). On PASS: ONE commit on the Mini (F1 + 4c logs + the Mini's rebuilt index), push; then step 20 radio smoke. Steps 21–27 wait for Matt.

## §F1-book-index — after F1 the MacBook suite has 1 failure: the book index is stale against the edited tree (Code, 2026-12-01 07:47 PST). STOPPED before the sync. The analyst may rule (standing rule); nothing here is on Matt's chat-only list.
Facts (OBSERVED "F1 MacBook full suite"): F1 is built and checked. 40/40 drawer pages are byte-identical; the slow pages went from 70 s to
1 s; test_serve passes in full. MacBook full suite: 382 passed, 1 failed. The failure is test_book4::test_book_editions_from_git_read_only:
the index on disk is not a fixed point. It records the working tree's uncommitted paths as they were when it was built (23:13, before the
F1 edit), so a rebuild now adds beacon/serve.py and tests/test_serve.py. The same will happen on the Mini once F1 is synced there: its
index, built at 22:42 on a clean dff260bc, will then lack serve.py, test_serve.py, BRIEF_F1.md and the logs. So 4c as planned would fail
test_book4 on both machines (or differ, depending on timing).
Options (Code recommends (a)):
 (a) Rebuild the book (`.venv/bin/python -B -m beacon.book`, the 4b command) on EACH machine immediately before its 4c suite, after the sync.
     Each index then describes the tree the suite runs on. Mini: edition "dff260bc + uncommitted" (serve.py, test_serve.py, the logs); the
     F1 brief folder is untracked, but not under data/findings/results, so it is not in "changes". MacBook: "0db446ed + uncommitted". No star
     content changes, only the edition block; Code checks the stars are identical to the 4b index. The Mini's index committed on PASS is
     that rebuilt one (it reads "+ uncommitted", the state it was built in; F2 stays open).
 (b) Commit F1 on the Mini BEFORE 4c, rebuild there at the new HEAD, then run 4c. This changes Matt's order ("On PASS: one commit"); not
     recommended.
 (c) Hold for Matt.
Nothing synced, committed or rebuilt since 07:22. MacBook loader_records restored. Mini tree unchanged since 00:13 (` M` index + 3 logs).

## §F1-book-index — RULED (analyst, 2026-12-01 08:01 PST, standing rule 11-01): (a). Rebuild the book (.venv/bin/python -B -m beacon.book) on EACH machine immediately before its 4c suite, after the sync. Checks: (1) every star row (identifier, drawer, verdict, why, rung) of each rebuilt index identical to the 4b index — only the edition block may differ; any star difference = STOP. (2) Parity: MacBook and Mini pass/fail sets identical (expect 0 failures). On PASS: one commit on the Mini (F1 + logs + rebuilt index), push, step 20. Analyst reviewed the F1 diff: serve.py star_table reads book_edition() once per table (5 lines) — page delivery only; BRIEF_F1 0df208065b0b sha logged before code (OBSERVED line 2118). Matt may reverse.

## §DR1-ID2-prep — analyst choices from the MacBook prep (written by Code 2026-12-01 13:47 PST; nothing blocked, nothing on the Mini)
DR1 built and proven on the MacBook (OBSERVED "DR1 RESULT"); ID2 brief written (OBSERVED "Brief ID2"). Nothing deploys before steps
25–27 and item 136. Choices, each with Code's recommendation:
1. "flagged-explained" meaning. (a) RECOMMENDED: closed by a door WITH standing (the book's _disposed) → now 0 explained / 30 held;
   doors fitting without standing "close nothing" in the dossiers' own words. (b) also count doors that fit without standing → 24 / 6.
2. Folder name: scratchpad/briefID2/ already holds item 66's ID2 (concurrence-only, 11-06). BRIEF_ID2.md, ID2_STARS.csv and
   ID2_CALIB.csv were added beside it (nothing overwritten). (a) RECOMMENDED: rename the new work to a fresh letter (e.g. ID3, moved
   by Code, shas re-logged) before any report or commit names it. (b) keep as is.
3. ID2 before the §3 notice (analyst to fill from source pages; Code has no network): the external citation for the 3" radius, the
   Gaia archive TAP host, GAIA_CLASS_MAP.json from the DR3 documentation; and whether list B (185 Kepler calibration stars) rides in
   the same three requests — RECOMMENDED yes (keeps one request per catalogue); expect most classes TOO-FEW at 185.

## §STEPS-26-27-PRIME — RULED (Matt, chat 19:36 PST 12-01, verbatim):
RULING steps 26–27 (Matt, analyst recommendation) — replace them with the Dipper pattern (hybrid):

26′ FREEZE THE ENGINE ON THE MACBOOK, NOT THE QUEUE.
- No STOP file in the MacBook's scratchpad/queue (it would halt Code here, and a sync could carry it to the Mini and stop Beacon there).
- Freeze = boot out every Beacon launch agent on the MacBook and move their plists to ~/Developer/mac-mini-migration/macbook-launchagents-parked/ (no deletes). Confirm `launchctl list | grep -i beacon` is empty on the MacBook.
- Standing rule from now: Beacon engine commands (survey, gate, serve, decide runs) execute ON THE MINI ONLY. The MacBook is the control room: code, notes, git, briefs.
- Sync rule, both directions, every time: exclude STOP, STOP_SURVEY, any *STOPPED file and '*.lock'; never --delete. Stop/lock files are per-machine and human/Code-placed only. Show the exclude list in the sync command once so I can check it.

27′ DELETE ONLY THE STALE ENGINE DATA ON THE MACBOOK (data/ 41 GB, results/ 4.5 GB) — LATER, behind a checklist, like Dipper's:
  1. the permanent gate as-of pin (4a) is the gate in force, PASS 0 differences on both machines;
  2. step 19's re-run passes by the parity rule;
  3. Beacon's first real survey batch on the Mini finishes clean;
  4. Mini #2 has a completed Time Machine backup (it isn't set up yet — Matt adds it to the LaCie's "Shared Backups" over the network);
  5. a final check that nothing on the MacBook reads data/ or results/ (scratchpad tools, briefs, tests run here).
  Then Matt deletes data/ first (re-downloadable cache), then results/. Code, .git, scratchpad/, findings/ and everything small stay. Never delete *.lock. Matt runs the delete command himself.

Log this in RULING_NEEDED / OBSERVED, update the checklist file, and continue with 4a's brief.

Analyst status of the 27′ checklist at 2026-12-01 19:37 PST:
  1. MET — GP1 as-of pin GATE_AS_OF 2026-11-11T09:44:45-08:00 in force; K2 b32fecd0f9b7 PASS 612/0/0 on both machines, records identical (CODE_STATUS 22:41 11-30; committed dff260bc).
  2. MET — 4c after F1: Mini 383/0 = MacBook 383/0, outcome lists identical 77893ec092f3 (CODE_STATUS 08:44 12-01; committed 2b95a563).
  3. OPEN — no survey batch has run on the Mini yet.
  4. IN PROGRESS — Mini #2 Time Machine set up by Matt 19:31 12-01 (Shared Backups on Mini #1, encrypted, 265 GB limit); first backup running (F282).
  5. OPEN — Code check, queued (NEXT_BRIEF 26-27-PRIME).
"Continue with 4a's brief": 4a (BRIEF_GP1) is already DONE and installed (K1 24f6033c, K2+v12 dff260bc). Nothing further on 4a; next work per NEXT_BRIEF order: 26′ freeze → item 136 STANDING_v13 → DR1 drawer split → ID2.
Superseded: analyst F283 (19:33) step-26 replacement and the step-25-by-Matt command — 26′ is done by Code; if Matt already ran the bootout, Code's check is idempotent.

## §26′-freeze — the MacBook bootout was refused by Code's permission layer (written by Code 2026-12-01 19:44 PST; first written 19:47, corrected) — MATT
Code ran nothing: its single command (bootout + move) was refused before running ("Destructive or Unwanted Actions"); state
unchanged (com.beacon.serve pid 737 loaded, plist in ~/Library/LaunchAgents). Code will not work around it. Options:
 (a) RECOMMENDED — Matt runs, on the MacBook (then Code re-checks at the next check-in, idempotent):
       launchctl bootout gui/$(id -u)/com.beacon.serve
       mv -n ~/Library/LaunchAgents/com.beacon.serve.plist ~/Developer/mac-mini-migration/macbook-launchagents-parked/
       launchctl list | grep -i beacon        # must print nothing
 (b) Matt allows Code's command (a permission rule) and Code runs exactly (a).
Item 5 of the 27′ checklist is NOT met (OBSERVED 26′ (3)): the MacBook test suite, beacon.book and the board read data/ and
results/ here. Recommendation: after 27′, every test/book run is on the Mini (the MacBook parity leg ends); item 5 is re-checked
right before Matt's delete. Order kept: item 136 (Mini) starts at the first check-in after Code confirms 26′ complete.

## §DR1-ID2-prep — RULED (analyst 2026-12-01 20:14 PST, standing rule; Matt may reverse): 1 → (a) "flagged-explained" = closed by a door WITH standing only (0 explained / 30 held today); doors fitting without standing close nothing — the drawer must say so in plain words ("flagged — not closed: no door with standing"). 2 → (a) rename the new work to ID3 (move, re-log shas) before any report/commit names it. 3 → list B (185 calibration stars) rides in the same three requests: yes. The 3" radius citation, Gaia TAP host and GAIA_CLASS_MAP.json: ANALYST TO SUPPLY from source pages before the §3 notice (not blocking: ID3 runs after 136 and DR1). Apology: this sat unanswered 13:47–20:14 — analyst missed it.

## §HYBRID-LIVE-ON-MINI — RULED (Matt, chat 20:22 PST 12-01, verbatim):
Correction to step 3 (Matt): follow the same hybrid as Dipper and my 11-14 decision (HYBRID_PLAN.md: one copy of each engine, living on the Mini, driven from the MacBook).
- Beacon's LIVE copy is on Mini #2: code, data, results, tests, gate. Code may run its session on the MacBook, but every edit to beacon/, tests/, config/ and every commit/push happens ON THE MINI over ssh (the github-beacon key is set up there).
- The MacBook copy is FROZEN: no code edits there. Its scratchpad/ is the note-sync folder (both ways each check-in, skipping STOP/lock files, never --delete).
- Deleting data/ and results/ on the MacBook after the checklist is fine as planned; the rest of the MacBook copy stays as a frozen reference.
- If anything on the MacBook has been edited since the Mini copy was made, list it and bring it over to the Mini (diff first) before freezing.
Analyst note 2026-12-01 20:22 PST: known MacBook-only edits to reconcile — DR1 drawer-split code/tests (built on the MacBook 12-01, never deployed) and the ID2→ID3 brief files; Code lists ALL others by diffing MacBook beacon/ tests/ config/ (+ requirements*, CLAUDE.md, README.md) against the Mini working tree at 2b95a563.

## §DR1-FULLSUITE + §V13-GRANT — RULED (Matt, chat 20:24 PST 12-01, verbatim):
Matt: before the drawer split is committed on the Mini, run the FULL suite on the Mini (one file at a time, log outside the tree), not only the split's own tests. It changes Beacon's serve, and step 19's parity rule says the full suite is the check. Any failure = STOP and report; commit only after a clean full suite. Also: STANDING_v13 waits for my explicit "grant STANDING_v13" if I haven't given it yet, and post the 30-min MAST notice in BEACON_OUTBOX before the 50-star batch.
Analyst note 2026-12-01 20:25 PST: Matt has NOT yet said "grant STANDING_v13" — at 12:53 he accepted the five monotonicity rows by name only. So item 136 = dry run on the Mini (reproduce the rows), then HOLD for the exact words "grant STANDING_v13"; nothing applied before them. The §3 notice is the analyst's to post.

## §V13-GRANT — GIVEN (Matt, chat 20:25 PST 12-01, verbatim "grant STANDING_v13"; logged 2026-12-01 20:25 PST). CONDITION KEPT: Code applies item 136 ONLY if the Mini dry run reproduces exactly the five accepted rows (KIC 5726652, 10801148, 5262664, 5523157 V585 Lyr, 8415928 V447 Lyr) + the 4 rename-only EB closes, nothing else; any other row = STOP + RULING_NEEDED, nothing applied.

## §NOTE-SYNC-EXTRAS — scratchpad files held out of the first note sync (written by Code 2026-12-01 20:44 PST, first written 20:46, corrected; nothing blocked)
The full scratchpad dry run (MacBook → Mini) also listed MacBook-only x86 run records: briefMIG18c/ and briefMIG18d/ (mem_x86_before.txt,
run_x86.log, lock_*_x86/machine_lock_held.json) and briefN1/lock_GP1_K1_x86/, lock_GP1_K2_x86/ (machine_lock_held.json). They are
records of the MacBook legs (evidence cited in OBSERVED), not live locks, but their folders are named lock_*. Code synced only the
expected 12 files. (a) RECOMMENDED: copy them to the Mini as records (same excludes; they match none of STOP/STOP_SURVEY/*STOPPED*/
*.lock/.machine_busy/.machine_wait), so both note folders agree; (b) leave them MacBook-only. scratchpad/briefD/{loader_records.json,
segment_stats.csv} differ only by mtime (shas identical) — Code leaves them.
Addendum (Code, 2026-12-01 20:45 PST; first written 20:48 without matching the clock: RULE SLIP, corrected): the REVERSE dry run (Mini → MacBook scratchpad, same excludes, no --delete) lists only the mirror
case, Mini-only run records: briefMIG18/{known_answers.json, run.log, lock_mig18/machine_lock_held.json}, briefMIG18c/ and briefMIG18d/
{mem_mini2_before.txt, run_mini2.log, lock_*_mini2/machine_lock_held.json}, briefMIG5b/{run.log, trace*.log/.json, trace_report.json,
lock_run/, lock_trace*/ machine_lock_held.json}, briefN1/{gate_mini2.log, lock_GP1_K1_mini2/, lock_GP1_K2_mini2/, lock_mini2/}. Held
too; on (a) Code copies both directions once, after which the per-check-in note sync is the full scratchpad (same excludes).

## §136-PYC — RULE BREAK by Code: one bytecode file written outside the Beacon tree (Code, 2026-12-01 20:59 PST). Item 136's apply STOPPED before it ran. The analyst may rule (standing rule); nothing here is on Matt's chat-only list.
What happened: to syntax-check the new apply script on the MacBook, Code ran `python3 -m py_compile scratchpad/brief136/apply_136.py`.
That python3 is Xcode's (sys.pycache_prefix = ~/Library/Caches/com.apple.python), so it wrote ONE file outside the tree:
~/Library/Caches/com.apple.python/Users/mattjarrell-ss/Developer/Beacon/scratchpad/brief136/apply_136.cpython-39.pyc (20,314 B, 20:58),
plus its new folder brief136/ there. This is the CLAUDE.md "Known traps" case. Nothing else was written outside the tree; nothing on the
Mini changed; apply_136.py (sha 6912a0f4da42, MacBook scratchpad only, NOT yet logged, NOT run) is the file being checked.
State: the Mini is exactly as at 20:53 (code = HEAD 2b95a563, STANDING_v12 valid, DR1 parked, no lock held). No STOP file (Matt 19:36).
(a) RECOMMENDED: Code removes that one .pyc and the empty brief136/ folder it created there (named paths only; no .lock is involved),
    and from now on checks syntax only with `python3 -B -c "import ast; ast.parse(open(P).read())"` (no bytecode written). Then
    item 136 resumes: log apply_136.py's sha in OBSERVED, sync, run it on the Mini.
(b) Leave the .pyc where it is (harmless cache, MacBook only) and resume 136 as in (a).

## §136-PYC + §NOTE-SYNC-EXTRAS — RULED (analyst 2026-12-01 21:34 PST, standing rule; Matt may reverse):
§136-PYC → (b): LEAVE the .pyc (harmless MacBook cache; deleting files is Matt's by rule — Matt may remove ~/Library/Caches/com.apple.python/Users/mattjarrell-ss/Developer/Beacon/ himself). Standing from now: syntax checks only with python3 -B -c "import ast; ast.parse(open(P).read())", no bytecode, and run nothing that writes outside the tree. Resume 136: log apply_136.py sha in OBSERVED BEFORE it runs, sync, run on the Mini (V13-GRANTED conditions).
§NOTE-SYNC-EXTRAS → (a): copy the held run records both directions once (same excludes, no --delete); they are records, not live locks. Then the per-check-in note sync is the full scratchpad.

## §GIT-STATUS-SLIP — RULE SLIP by Code (Code, 2026-12-01 22:13 PST; nothing blocked, no step running). The analyst may rule (standing rule).
At the 22:13 check-in Code ran `git status -sb` on the Mini (to see main...origin/main after the 83c0badc push). CLAUDE.md's machine
rule allows git log / show / diff / ls-files / rev-parse / check-ignore only, NEVER status (status may refresh .git/index). Output:
"## main...origin/main" (in sync). No file in the work tree changed; HEAD 83c0badc. (a) RECOMMENDED: no action; Code checks push state
from now on with `git rev-parse HEAD origin/main` / `git log origin/main..HEAD` only. (b) other.

## §GIT-STATUS-SLIP — RULED (analyst 2026-12-02 08:01 PST): (a) no action; push state via git rev-parse HEAD origin/main / git log origin/main..HEAD only.

## §SV5-COMMIT — SV5-PROVE done CLEAN; commit? (Code, 2026-12-02 10:26 PST; nothing running; the analyst may rule (standing rule))
SV5-PROVE ran on the Mini 08:32:09–10:24:31: 50/50 scored, 0 could-not-run, 0 crashes, 0 crossings, 0 MAST errors. Gate fp (standing=False)
d3eef3c4e826 unchanged. Book rebuilt: results/book/index.json 7ec3d84d3123, 1,771 stars. Report: scratchpad/briefSV5/REPORT_briefSV5.md
(MEASURE: 23.1 stars/h at 1 worker, 31.6 at 2; MAST share 14.1 % / 44.9 %; 2 MAST calls per star; ~6.1 MB per star; min mem free 40 %, max swap
875 MB). No ruling says commit, so the Mini tree carries uncommitted run output: results/book/index.json (tracked), data/catalogues/
identity_2026-12-02.csv (new, aced982a0db7), scratchpad/briefSV5/ (new) + notes.
(a) RECOMMENDED: one Mini commit of exactly those paths plus a data/catalogues/PROVENANCE.json entry for identity_2026-12-02.csv (pre-registered
"with the report", not yet written), named paths only, then push. (b) leave uncommitted until ID3. (c) other.
Also: 0 Beacon MAST errors to post in BEACON_OUTBOX (§3 notice); Code has not posted. Dipper overlap is not determinable from DIPPER_OUTBOX
(no entry since 11-25).

## §SV5-COMMIT — RULED (analyst 2026-12-02 10:34 PST, standing rule): (a) one Mini commit of exactly the named paths + the PROVENANCE.json entry for identity_2026-12-02.csv, then push. Analyst posts the 0-error line in BEACON_OUTBOX.

## §NO-GAP — RULED (Matt, chat 16:51 PST 12-02, verbatim):
Matt: keep the 30-min MAST notice in BEACON_OUTBOX before any change in Beacon's MAST load, but drop "between survey days" — that was the old MacBook turn-taking. Dipper now runs up to 6 batches/day continuously, so don't wait for a gap: post the notice, wait 30 min, then run, with Beacon's 1 request in flight. The shared rule still stands: a MAST error alarm from either engine pauses both until each passes its own probe (Dipper now lets its one 15-min retry run before stopping, per RN 85).
Analyst note 2026-12-02 16:51 PST: ID3 (VSX/SIMBAD/Gaia/NASA Exoplanet Archive) and WK-10934543 use NO MAST; they may run alongside CS1 now (separate process; dry run on copies; never write dossiers/book while CS1 runs — results read-only until a CS1 day close). A courtesy notice is posted anyway. MAST alarm rule: pause both until each engine passes its own probe; Beacon lets its own single retry run before stopping (mirrors Dipper RN 85).

## §ID3-GAIA-429 — ID3 schema step: Gaia archive REFUSED (HTTP 429); FPWG not in the archive's TAP list (Code, 2026-12-02 17:28 PST; waits for Matt in chat — site refusal)
Ran fetch_id3.py schema on the Mini 17:28:13–17:28:20 (sha 4fd2b806f386, OBSERVED). 5 requests, logged in scratchpad/briefID3/requests.jsonl:
- HEASARC TAP_SCHEMA.columns aavsovsx: 200, all 5 columns present. SIMBAD TAP_SCHEMA.columns basic: 200, all 4 present.
- Gaia (gea.esac.esa.int/tap-server/tap/sync), BOTH requests (schema check + §8 class definition): **HTTP 429**, body (raw/schema_gaia.vot,
  an HTML page): "SERVICE ERROR - 429 ... User (anonymous) has reached the maximum number of jobs allowed per user in the queue (50). Please
  wait until this queue gets released." Not retried (429 is not transient healing). Under the loop rules a site refusal waits for Matt.
- Exoplanet Archive TAP_SCHEMA.tables: 200, 46 tables. §9 (a): Q1_Q17_DR25_TCE is listed (the table WK-10934543 already read, 200). **No
  FPWG / certified-false-positive table is in the TAP list** (no table name or description containing "false positive", "fpwg" or "fpp").
  Code does not guess another name or API (analyst error #1).
- schema_check.json ok=false (Gaia unanswered), so the "fetch" step refuses by design. NOTHING bulk was requested; no snapshot; no dry run.
Options:
(a) RECOMMENDED: VSX + SIMBAD bulk now (both schemas passed; their hosts answered; one upload request each), Gaia + the class check deferred.
    For Gaia, Matt names one: (a1) ONE retry of the two Gaia sync requests at a time Matt names (e.g. after the CS1 day-1 close), then the
    async job if they answer — a second 429 stops again; or (a2) Matt signs in to a Gaia archive account himself (Code never handles the
    credentials) and says how the job is to be authenticated. FPWG: the analyst names the table and its access route from the archive's
    documentation page; DR25 TCE download (Q1_Q17_DR25_TCE, one bulk request) waits for the analyst's confirmation of that name.
(b) Hold all of ID3 until Gaia answers (one bulk window for the three catalogues, as §2 wrote).
(c) Other.
CS1 day 1 is unaffected (no MAST in ID3; the runner keeps going).

## §CS1-TRIPWIRE-1 — KIC 8517766 HELD for Matt (Code, 2026-12-02 17:43 PST; information — CS1 rule "tripwires are held for Matt"; nothing to rule tonight unless Matt wants to)
CS1 day 1 (results/surveys/cs1/ledger.jsonl at 4c788eaf + run output; dossier results/surveys/cs1/dossiers/KIC_8517766/DOSSIER.json, tripwire true):
aperiodic S 107.61 > 34.62 (top event BKJD 1097.92, width 2.0 d) AND periodic fold 62.20 > 60.80 (P 96.94 d, depth 0.00037, 10 transits). Doors:
instrumental INSTRUMENT-FITS (I2, I3, no standing); brightening + variability DOES-NOT-FIT; eb-door v1/v2 could-not-run (n_eff 1.03 < 3);
blend not run (no TPF). Identity DOES-NOT-FIT. Chirp second look Z 74.62 > 66.204 (information only). Dispositions: none; nothing closed;
FILING_HOLD. CS1 keeps running (a tripwire is not an auto-pause condition). It will be in the day-1 summary line.

## §ID3-GAIA-429 — RULED (analyst 2026-12-02 18:18 PST, standing rule; Matt may reverse — told in chat):
(a) VSX + SIMBAD bulk NOW (one upload request each). DR25 TCE: table name CONFIRMED q1_q17_dr25_tce (Exoplanet Archive API guide, program_interfaces.html: TAP name; legacy API support discontinued 11-2023) — ONE bulk TAP download now. FPWG: DROPPED from ID3+ — the archive documents no programmatic route (interactive table config=fpwg only; API_fpwg_columns.html) and it covers KOIs only; the KOI cumulative copy already carries koi_disposition + koi_fpflag_* for those. Matt may re-add it via a browser download. GAIA: the 429 text says the anonymous job queue is full (50) and to wait until it is released — waiting and trying ONCE later is normal use, not evasion: ONE retry of the two sync requests at 07:00 PST 12-03 (plus ONE cone of 20" around KIC 10934543 for WK item 3); if 429 again → STOP, Gaia waits for Matt (account option is his; Code never handles credentials).

## §CS1-TRIPWIRE-2 — KIC 10583510 HELD for Matt (Code, 2026-12-02 19:13 PST; information — CS1 rule "tripwires are held for Matt")
CS1 day 1 (results/surveys/cs1/ledger.jsonl at 4c788eaf + run output; dossier results/surveys/cs1/dossiers/KIC_10583510/DOSSIER.json, tripwire true):
aperiodic S 62.21 > 34.62 (top event BKJD 1165.56, width 1.0 d) AND periodic fold 79.17 > 60.80 (P 90.30 d, depth 0.00034, 15 transits). Doors:
brightening, variability AND instrumental all DOES-NOT-FIT; eb-door v1/v2 could-not-run; blend not run (no TPF). **No door fits.** Identity
DOES-NOT-FIT. Chirp second look Z 98.48 > 66.204 at P' 93.276 d, dP/P +4.00 % (information only; TRIPWIRE-1's chirp was also +4.00 % —
whether that is the chirp grid's edge is not checked here). Nothing closed; FILING_HOLD; CS1 keeps running.
Offer (not done; the analyst's call): the same cached-data follow-up as TRIPWIRE-1 (event's quarter / edges / flags; the fold epoch by epoch).

## §ID3-DRYRUN — VSX + SIMBAD + DR25 TCE dry run: 0 moves (Code, 2026-12-02 19:22 PST; for Matt by name where marked; nothing applied)
Report scratchpad/briefID3/REPORT_ID3_DRYRUN.md (sha in OBSERVED). Measured over 1,370 list A survey lines (1,321 stars) at 23222a6b, STANDING_v13:
identity 0 / closure 0 / drawer 0 moves — the 5" bulk VSX/SIMBAD cones add no new informative tag to any list A star (already tagged at 3"
per star). §5: TOO-FEW for every pair (nothing closes; no standing). Items for Matt by name (presentation only, none moves a verdict):
(1) "kepler-tce" tag on 15 stars (KEPLER_TCE.csv); (2) "uncatalogued signal" on 21 stars (UNCATALOGUED.csv; provisional until Gaia) — needs the
§9 b book/serve code change + full suite on the Mini before any commit; (3) 22 disagreement rows / 20 stars (DISAGREEMENTS.csv), all already
KNOWN-TAGGED-ONLY. Pending: Gaia DR3 (07:00 retry needs Matt's word in chat, loop rule); PROVENANCE_PENDING.json merges only at an apply.
Recommendation: (a) nothing to apply from VSX/SIMBAD; hold (1)+(2) until Gaia answers, then one dry run with all three and one code change.

## §ID3-DRYRUN + §CS1-TRIPWIRE-2 — RULED (analyst 2026-12-02 20:19 PST, standing rule): ID3-DRYRUN → (a) nothing to apply from VSX/SIMBAD; hold the kepler-tce + uncatalogued tags until Gaia answers, then one dry run + one code change (full suite on the Mini). TRIPWIRE-2 → yes, same cached-data follow-up as TRIPWIRE-1. GAIA RETRY: Code reads a site refusal as Matt-only — analyst agrees to defer to that; asking Matt in chat; no retry until his word is logged.

## §LONGP-PQ1 — quarter-length single-event folds: proposal for Matt (Code, 2026-12-02 20:46 PST; nothing applied; report scratchpad/briefWK/REPORT_LONGP.md)
Both CS1 tripwires are ONE aperiodic event folded into a periodic crossing near the Kepler quarter length (TW1 event at Q11's end; TW2 event
mid-Q12 beside a manual-exclude block and a momentum dump). Over 1,508 survey folds: crossings bunch at 90-100 d (8/241 vs 2/832 at 20-90 d);
their epochs sit within 1 d of a quarter boundary at ~1.85x chance; 16/35 chirp second looks hit the +-4 % grid edge (+4.00 % IS the edge).
Options: (a) pre-register PQ1 "single-event fold" (one epoch carries >= half the summed epoch depth, or eb-door n_eff < 2, with P_fold within
the quarter-length range 82.6-97.7 d +5 %) → the crossing counts as its aperiodic event only, not periodic evidence (changes tripwire status →
Matt's ruling; graded on quiet arm / roster / injections at 80-100 d before any standing); (b) information line only (dossier caveat), no
grading change; (c) other. Code recommends (a) as a pre-registration to WRITE and GRADE only, nothing applied before Matt's word.

## §LONGP-PQ1 — RULED (analyst 2026-12-03 08:01 PST, standing rule; Matt may reverse): (a) WRITE + GRADE ONLY. Pre-register PQ1 "single-event fold" exactly as proposed (one epoch carries >= half the summed epoch depth, OR eb-door n_eff < 2, with P_fold in 82.6-97.7 d +5%; then the crossing counts as its aperiodic event only). Sha the pre-registration BEFORE grading; grade on the quiet arm, ROSTER_v2 and injections at 80-100 d (and report what it would do to the 9 crossing folds in 80-110 d, incl. KIC 10801148 and 5262664). APPLY NOTHING: any change to a tripwire or verdict is a monotonicity event for Matt by name. Also report: should P_MAX (100 d) and the +-4% chirp grid edge be flagged in dossiers when a fold/chirp sits at the edge? (information line proposal only).

## §CS1-TRIPWIRE-3 — KIC 9071562 HELD for Matt (Code, 2026-12-03 09:14 PST; information — CS1 rule "tripwires are held for Matt")
CS1 day 2 (results/surveys/cs1/ledger.jsonl at 23222a6b + run output; dossier results/surveys/cs1/dossiers/KIC_9071562/DOSSIER.json, tripwire true):
aperiodic S 96.05 > 34.62 (top box BKJD 443.64, width 0.25 d, depth 0.0021; 21 events) AND periodic fold 62.49 > 60.80 (P 92.17 d, depth
0.00011, 14 transits). Doors: instrumental INSTRUMENT-FITS (I1, I2, I3) WITHOUT standing (closes nothing); brightening, variability
DOES-NOT-FIT; eb-door v1/v2 could-not-run; blend not run (no TPF). Identity DOES-NOT-FIT. Chirp second look Z 62.49 at dP 0 (no cross).
Nothing closed; FILING_HOLD; CS1 keeps running.
Note: P_fold 92.17 d lies in PQ1's window (78.47–102.59 d) — like TRIPWIRES 1 and 2 it is a near-quarter-length fold; the PQ1 grade
(pre-registered ac961c7740dc, write + grade only) will report whether its fold is carried by one epoch. Nothing applied.
Offer (not done; the analyst's call): the same cached-data follow-up as TRIPWIRES 1/2 (event's quarter / edges / flags; the fold epoch by epoch).

## §GAIA-ACCOUNT — RULED (Matt, chat 09:35 PST 12-03, verbatim; logged 2026-12-03 09:36 PST):
Gaia archive account (Matt, 2026-12-03): my login is saved on Mini #2 at /Users/mattjarrell-ss/.config/gaia/credentials (mode 600, astroquery credentials-file format). Rules — same as the Earthdata token:
1. Use it ONLY by path (Gaia.login(credentials_file=...) or TapPlus equivalent). Never cat, read, print, log, copy, sync or commit it, or show any part of it.
2. Tested: the TAP server login works; the Gaia DATA server step (DataLink/epoch products) currently fails with a connection reset — use logged-in TAP only; don't depend on the data server until a later test passes; don't retry it in a loop.
3. Fall back to anonymous if login fails (say so in the report); never block a run on it.
4. The truth gate stays offline and never logs in.
5. No astroquery/lightkurve upgrade to fix the data-server step without my ruling.
6. Log out at the end of each job. Post the usual 30-min MAST/Gaia load notice in BEACON_OUTBOX before any new Gaia query campaign.
Analyst: read as Matt's go for ID3's Gaia part via the logged-in TAP (the 429 queue question is superseded). Notice posted 2026-12-03 09:36 PST; start not before 10:07.

## §GAIA-ACCOUNT — Code HOLDS until Matt's word in Code's chat (Code, 2026-12-03 09:40 PST; nothing run, credential file untouched)
Read: §GAIA-ACCOUNT (Matt 09:35 verbatim, logged by the analyst 09:36) + NEXT_BRIEF line 274 (ID3 Gaia part, not before 10:07). DIPPER_OUTBOX
09:46 corroborates the account and Matt's 09:37 curl test. Code's loop rule (Matt 22:12 11-30) keeps "anything touching credentials/keys, and
any bot-block or site refusal" for Matt IN CHAT ONLY; a ruling relayed through the queue does not meet it, so the ID3 Gaia job (logged-in
TAP, the class-definition + DR4-table check, one async upload, logout) is NOT started. Checked meanwhile: the scratchpad sync (hl_sync_full.sh)
copies Beacon/scratchpad/ only — it never reaches ~/.config; no CS1/ID3/PQ1 script names ~/.config. Release: one word from Matt in Code's
chat (e.g. "go Gaia ID3"); Code then posts its own 30-min notice in BEACON_OUTBOX if the analyst's 09:36 notice no longer covers the start.

## §GAIA-ID3-POLL — Code STOPPED the ID3 Gaia bulk step (Code, 2026-12-03 14:45 PST) — for Matt in chat (credentials / site-load)
What happened:
- fetch_gaia_id3.py v2 started on the Mini at 12:47:51 under Matt's chat go (~12:45).
- Steps a–c ran and returned:
  - logged-in TAP (credentials file by path);
  - the DR3 schema check passed;
  - class definitions: 24 rows;
  - DR4 table list: 120 tables, 3 classification-like (report only).
- Step d, the ONE async upload job (1,508 rows), was submitted at about 12:48 and had not finished after 1 h 56 m.

Why Code stopped it:
- astroquery 0.4.11 waits on an async job by polling its phase every 0.5 s with no back-off (astroquery/utils/tap/model/job.py
  wait_for_job_end, read-only check).
- Over 1 h 56 m that is roughly 8,000–10,000 phase requests to gea.esac.esa.int on Matt's shared account (an estimate from the loop
  and the process's 2 min 15 s of CPU, not a count). That account got an HTTP 429 on 12-02.
- Rule 5 (a surprise): Code sent SIGINT at 14:44:06, so the script's finally-block ran. Its record: "[gaia] logged out" at 14:44:07
  (gaia_fetch.json "logout": "logged out").
- No retry and no second query. The job's ID was not captured (the interrupt came inside astroquery's wait), and the job itself is
  still in the account's job list on ESA's side, phase unknown (QUEUED behind the shared account's limit, or EXECUTING).
- Kept: gaia_fetch.json (steps a–c), raw/gaia_{schema,class_definition_2026-12-03,dr4_tables,dr4_vari_columns}.vot, upload_stars_gaia.xml
  (sha256 359f8e8484f1…). No bulk rows exist, so the combined ID3 dry run (VSX+SIMBAD+TCE+Gaia) cannot run yet.

Code's recommendation (Matt rules, in chat):
- (1) RETRIEVE, don't resubmit. One logged-in session (credentials by path):
  - list_async_jobs, to find the 12:48 job by its start time and ADQL;
  - if it is COMPLETED, fetch its result once;
  - if it is still QUEUED or EXECUTING, record the phase and log out. No new upload.
  - That is 2–3 calls, then logout.
- (2) If a resubmission is ever needed, poll it from the script, not from astroquery:
  - launch_job_async(..., background=True), and log the job ID at once;
  - check the phase every 60 s, with a hard cap (proposed 3 h);
  - fetch the result once; logout in finally.
  - This needs no astroquery upgrade (Matt's rule 5 is untouched). The 30-min load notice goes in BEACON_OUTBOX first (the analyst
    posts it; Code doesn't write the outbox).
- (3) Analyst: Dipper shares the account (5 running / 50 queued). Worth one line in BEACON_OUTBOX that Beacon polled the TAP server
  at about 1–2 Hz between 12:48 and 14:44 PST, in case Dipper saw throttling in that window.

Not touched: the credentials file (used by path only; never opened, read, printed, synced or committed). CS1 day 2 keeps running.
Tripwires 1–3 HELD.

## §GIT-STATUS-SLIP-2 — RULE SLIP by Code (Code, 2026-12-03 15:41 PST; nothing blocked). The analyst may rule (standing rule).
At the CS1 day-2 close (15:41), Code ran `git status --porcelain=v1` on the Mini to list the close's changes. CLAUDE.md says NEVER
status, and §GIT-STATUS-SLIP (analyst 12-02 08:01) said push state is checked by rev-parse / log only. That was the second time.
No work-tree file changed (status may refresh .git/index). Output: 6 tracked M files (PROVENANCE.json, results/book/index.json,
OBSERVED, CODE_STATUS, NEXT_BRIEF, RULING_NEEDED) + untracked day-2/ID3/PQ1/WK paths.
(a) RECOMMENDED: no action. From now on Code lists changes with `git diff --name-only` + `git ls-files --others --exclude-standard`
only (both read-only).

## §GIT-STATUS-SLIP-2 — RULED (analyst 2026-12-03 16:05 PST): (a) no action; changes listed only with git diff --name-only + git ls-files --others --exclude-standard. Second slip of the same rule: add a one-line guard to the close_day script so it cannot call status.

## §GAIA-ID3-POLL — RETRIEVE DONE: nothing to fetch (Code, 2026-12-03 17:48 PST) — next step is Matt's (credentials / new Gaia query)
- Matt's go (chat ~17:45, verbatim in OBSERVED) was run once: fetch_gaia_retrieve.py a0ec051d1d3c…, 17:48:08–17:48:12.
  - Logged-in TAP.
  - The account's job list holds ONE job, phase ABORTED. No job ID falls in the 12:48 window, so nothing was loaded or fetched.
  - Logged out. Record: scratchpad/briefID3/gaia_retrieve.json (85523febf0b2…).
- Reading: the 12:48 bulk job almost certainly ended ABORTED (it is the only job on the account), so no result exists. Why is not
  known: a server-side limit, or the abort when the 14:44 interrupt ended its session; Code did not ask the server.
- Options (Matt):
  - (a) RECOMMENDED: resubmit the same ONE bulk job under Matt's rule (2), after the analyst's 30-min notice in BEACON_OUTBOX:
    - launch_job_async(background=True), with the job ID logged at once;
    - Code's own phase check every 60 s, hard cap 3 h, result fetched once, logout in finally;
    - the same BULK ADQL and the same upload file (upload_stars_gaia.xml 359f8e8484f1…).
    - If it ends ABORTED or ERROR, or hits the cap: record it, log out, and stop for Matt.
  - (b) Leave Gaia out for now and run the combined ID3 dry run on VSX + SIMBAD + DR25 TCE only. Gaia DR3 vari is reported as
    "not queried", and moves still go to Matt by name.
- CS1 day 3 is unaffected (no Gaia in the CS1 path).

## §PQ1-RESULT — RULED (analyst 2026-12-03 18:07 PST, standing rule; Matt may reverse): accept Code's reading. PQ1 as written FAILED its pre-registered roster test (2/95: KIC 8462852, KIC 4378554) → NOT applied, NOT revised post hoc (no PQ1b). All six tripwires (CS1 TW1–3 + KIC 11968505, 5262664, 9481260) stay as they are, HELD — no monotonicity event. Next: CT1 = the co-timing + QUALITY-flag instrumental clause (REPORT_COTIME §4(b)), WRITE + GRADE ONLY, pre-registered and sha'd BEFORE any number; note the base rate (1,596/1,779 windows have >=3 stars) — the clause must use the Poisson excess (p) with a trials correction stated up front, plus the specific QUALITY flags (manual exclude, zero-crossing, coarse point, momentum dump); grade on quiet arm, ROSTER_v2 (pass = 0 moved), injections at random times. Apply nothing.

## §CT1-RESULT — RULED (analyst 2026-12-03 20:07 PST, standing rule; Matt may reverse): accept Code's reading. CT1 (prereg 19b4db453a60) FAILED G2 (6/95 fire + 3 COULD-NOT-RUN) and missed G1 → NOT applied, NO post-hoc CT1b. No further instrumental-clause work queued now (two pre-registered clauses failed honestly; diminishing returns). Design facts (REPORT_CT1 §2 a–c) recorded for any future pre-registration. All six tripwires stay HELD with their evidence (REPORT_COTIME, REPORT_CT1) — Matt may close any by name by hand; analyst recommends keeping all held. CS1 continues.

## §FIX-ID-LEDGER — RULED (analyst 2026-12-05 11:02 PST, standing rule): (a) GO as proposed — fail-first test; set doors.identity before door_summary is built; dry run on the 2,317 lines (expect could_not_run −1 entry each, +identity on the KNOWN-FITS lines, 0 rung/disposition/tripwire/standing changes; any other change = STOP); full suite on the Mini; then commit. Existing ledgers stay as written. Analyst correction logged: the identity door DID run for KIC 7875441 (KNOWN-FITS simbad EB); only the summary field was stale.

## §FIX-ID-LEDGER-SUITE — STOPPED before the commit: full suite 44/45 files rc=0; 1 FAIL unrelated to the patch (Code, 2026-12-05 20:52 PST) — analyst or Matt
- **What ran.**
  - Full suite on Mac mini #2, 20:42:52–20:52:01, at 4af35a28 + the FIX-ID-LEDGER patch, uncommitted (survey.py f97cf0bf11e7, test_survey.py 50092ff82e89).
  - Log: ~/beacon-migration-logs/fixid/suite_fixid.log.
  - Measured over the 45 tests/test_*.py files at that tree: 44 rc=0; 385 passed; 1 failed.
  - Memory free 65% → 66%. loader_records.json restored (832c398f8abe = HEAD).
- **The FAIL.** `tests/test_book4.py::test_raw_serves_artifacts_and_nothing_else` (line 394). GET /raw/results/book/index.json returned 404, where the test expects 200.
- **Cause.** beacon/serve.py:337 sets RAW_MAX = 5_000_000, and :541–542 refuse (404) any raw file larger than that.
  - The book index crossed 5 MB as the CS1 days grew it. Committed sizes (git cat-file -s on the Mini):
    | commit | date | bytes |
    |---|---|---|
    | 23222a6b | 12-02 | 4,287,656 |
    | e4a46f98 | 12-03 | 5,080,740 |
    | 6072d8d9 | 12-04 | 5,864,996 |
    | 4af35a28 | 12-05 | 6,639,853 |
  - The last full suites (136 and dr1, 12-01) passed this test, at about 3.7–3.9 MB.
- **Independent of the patch.**
  - After the tree was restored to HEAD 4af35a28 (survey.py a83a952ec2ed, test_survey.py d0a0fce6561e, index.json a6196cf213c5), the single test still FAILS (rc=1).
  - Log: ~/beacon-migration-logs/fixid/book4_raw_at_HEAD.log.
  - The patch touches neither serve.py nor book.py.
- **Tree now.**
  - The Mini work tree is clean at HEAD; git diff --name-only shows only the synced CODE_STATUS.
  - Patched copies are kept outside the tree: ~/beacon-migration-logs/fixid/survey.py.patched (f97cf0bf11e7), test_survey.py.patched (50092ff82e89), and the suite's book rebuild index_suite_rebuild.json (f665cc187c6b).
  - Re-applying them = cp the two files back; the fail-first, the after-patch test and the dry run stay as logged.
  - Nothing committed, nothing pushed.
- **CS1 day 5.**
  - It draws and runs at the committed code: survey.py a83a952ec2ed, the pre-fix ledger recording, the same as days 1–4.
  - The defect is recording-only: decide() and the identity row are unaffected (§FIX-ID-LEDGER dry run, 0 decide differences).
- **Options.**
  - **(a) RECOMMENDED: commit FIX-ID-LEDGER at the next between-days slot** (after the day-5 close commit, before the day-6 draw).
    - Re-apply the two files.
    - Re-run tests/test_survey.py.
    - Commit with the suite judged by this rule: every file rc=0 except test_book4's raw-size test, whose failure is shown above at HEAD without the patch.
    - The test_book4 failure becomes its own item (b).
  - **(b) Separate brief for the raw cap.** Either raise RAW_MAX (e.g. to 20 MB) and keep the test, or point the test at a smaller artifact and add a test that a >RAW_MAX file is refused.
    - This is a serve.py change plus a launchctl kickstart of com.beacon.serve, so it needs its own brief.
  - **(c) Hold FIX-ID-LEDGER until (b) lands,** so the suite is fully green when it is committed.

## §CS1-DAY5-SIMBAD — CS1 day-5 draw STOPPED: SIMBAD (simbad.harvard.edu) answered no request (Code, 2026-12-06 00:44 PST) — Matt (site not answering) or analyst
- **What ran.**
  - The draw started 00:14:08 on Mac mini #2: `draw_cs1.py 2026-12-06 300` (draw_cs1.py sha fb3a0ac5f58e), seed 20261206, at 4af35a28.
  - Pre-checks were clean: no STOP or PAUSE, MAST_GATE OPEN, DIPPER_OUTBOX unchanged, 346 G free.
- **What happened.** Measured over scratchpad/briefCS1/days/2026-12-06/draw_requests.jsonl (37 lines, untracked, kept as written):
  - **VSX (heasarc.gsfc.nasa.gov):** 9 of 9 answered, 200, in 1.7–3.1 s.
  - **SIMBAD (simbad.harvard.edu):** 28 of 28 requests ended "TimeoutError: The read operation timed out" at 60.2 s each. That is identifiers try 1+2 and cone try 1+2 for each of 7 stars.
  - Each star cost about 4 min, so 300 stars would take about 20 h. The day-4 draw, by contrast, ran 654 requests in 25 min (draw_requests.jsonl of 2026-12-05).
- **Code stopped the draw.**
  - At 00:43:36 Code sent SIGTERM to its own draw process (exit 143), under loop rule 5.
  - No list was written: there is no cs1.csv or draw.json for 2026-12-06. Nothing was frozen, nothing fetched, and there was no MAST call.
  - Left on disk, untracked and not deleted:
    - draw_requests.jsonl, as above;
    - data/catalogues/identity_cs1_2026-12-06.csv (9 lines, sha a7e2e47c0962). It holds 7 "queried" rows reading "simbad-id: RuntimeError: no response; simbad-cone: RuntimeError: no response; answered=vsx", plus 1 VSX row: KIC 8881388, ZTF J192110.11+451021.2, SR.
- **One probe, 00:43:49, from the Mini.**
  - Request: `curl -m 20 https://simbad.harvard.edu/simbad/sim-tap/availability`.
  - Result: TCP connected in 0.10 s, then 0 bytes in 20 s (http 000, curl 28).
  - **Reading:** the host accepts connections but does not answer. That is not a refusal and not a block page. Code did not try any other SIMBAD host and made no further request.
- **Options.**
  - **(a) RECOMMENDED: retry day 5 later today, under the rules unchanged.**
    - At each check-in Code sends ONE availability probe (20 s).
    - When it answers 200, Code first moves the two partial files to ~/beacon-migration-logs/cs1/day5_partial/, with shas logged first. They are moved, not deleted, so the re-run starts clean.
    - Then Code re-runs `draw_cs1.py 2026-12-06 300` (same seed) and continues as on every day.
    - The draw's own caps and the 23:59 stop still apply. If SIMBAD never answers before about 22:00, day 5 is skipped and recorded.
  - **(b) Skip day 5.** Record it, keep the partial files, and resume with day 6 at the first check-in after 00:05 on 12-07.
  - **(c) Point the draw at another SIMBAD host** (e.g. the CDS primary). This is a code change to the identity lookup, so it needs its own ruling and test.
- **Until ruled:** no further SIMBAD request, no draw. The Mini is idle at 4af35a28.

## §FIX-ID-LEDGER-SUITE + §CS1-DAY5-SIMBAD — RULED (analyst 2026-12-06 08:01 PST, standing rule; Matt may reverse):
FIX-ID-LEDGER-SUITE → (a) commit at the next between-days slot as Code proposes (suite judged with the one pre-existing test_book4 raw-size failure shown at HEAD). PLUS (b) as its own brief BRIEF_RAW1: the book index grows ~0.8 MB/day (now 6.6 MB) so raising RAW_MAX alone is a treadmill — propose serving raw files by streaming in chunks (no whole-file read), cap raised to 100 MB with a clear "too large" page above it; tests: index served 200, a >cap file refused; full suite on the Mini; board kickstart via launchctl (Code may run it on the Mini, as on 12-01). Analyst signs off on the brief before code.
CS1-DAY5-SIMBAD → (a): one 20-s availability probe per check-in (no other SIMBAD request, no other host); on 200: move the 2 partial files (shas logged first, moved not deleted), re-run draw_cs1.py 2026-12-06 300 same seed, continue as every day. If no answer by 22:00, skip day 5 and record it. Not a block or refusal (TCP connects, no reply) — waiting is normal use. If SIMBAD is still silent at 18:00 the analyst asks Matt about (c) the CDS primary host as a brief.

## §RAW1-PROPOSAL — brief RAW1 drafted for the analyst's sign-off; no code written (Code, 2026-12-06 08:14 PST)
- **Proposal:** scratchpad/briefRAW1/PROPOSAL_RAW1.md.
- **Change:** /raw/ files are streamed in 64 KiB chunks with an exact Content-Length (no whole-file read). RAW_MAX is raised to 100 MB.
  A file over the cap gets an HTML "too large" page.
- **Tests (fail-first):** the existing index test, plus 3 new ones:
  - exact length and byte-identical body, HEAD with no body;
  - over the cap refused, with RAW_MAX monkeypatched to 1,000 and no big file written;
  - no whole-file read.
- **Run:** full suite on the Mini between CS1 days, then a launchctl kickstart and a curl check.
- **Questions:**
  1. Sign off as written?
  2. Over the cap: 413 (proposed) or 403?
  3. One shared between-days slot with FIX-ID-LEDGER (one suite, two commits)? Or the two separately, as ruled?
- **Until signed off:** no RAW1 code. FIX-ID-LEDGER waits for its between-days slot either way.

## §RAW1-PROPOSAL — SIGNED OFF (analyst 2026-12-06 18:00 PST, standing rule; Matt may reverse): PROPOSAL_RAW1.md sha 77a2e3aee600. (1) Yes, as written. (2) 403 with the "too large" HTML page (413 is for oversized REQUEST bodies; this is the server declining to serve a file). (3) One shared between-days slot with FIX-ID-LEDGER: ONE full suite on the Mini covering both, then TWO commits (FIX-ID-LEDGER first, RAW1 second), then launchctl kickstart + curl check of /raw/results/book/index.json (expect 200 and Content-Length = file size). Any other suite failure = STOP.

## §CS1-DAY5-WALL — day 5 hit the 23:59 wall: 98 stars not reached, 3 MAST could-not-runs not retried (Code, 2026-12-07 00:06 PST) — NON-BLOCKING
- **What happened** (OBSERVED "CS1 day 5 … CLOSED — first WALL STOP"): the SIMBAD re-draw kept N = 300 at 13:14, so the run had 10.6 h. It stopped at the
  wall with 202 of 300 reached (199 scored, 3 MAST could-not-run). The retry pass is skipped after 23:30 by CS1's logged rule. Both are CS1's design
  (close_day reports "not_reached"), so nothing is stopped.
- **The consequence:** draw_cs1.py excludes every earlier CS1 list, so the 98 not-reached stars (KICs in days/2026-12-06/cs1.csv minus the ledger)
  and the 3 could-not-runs (KIC 4068571, 3344436, 6447556) will never be drawn again as things stand.
- **Options:**
  - (a) Leave them. CS1 is a random sample; un-reached stars are simply unsampled. Record only.
  - (b) Run the 101 as a one-off carry list on a later day, after that day's 300 or in place of part of it. That needs a small runner/list change and
    its own pre-registered list sha.
  - (c) Change draw_cs1.py so a later draw may pick un-reached stars again. That changes a logged script (new sha in OBSERVED before use).
- **Code recommends (a)** for the 98, and (b) only for the 3 MAST could-not-runs, as a 3-star retry list run before a later day's draw (the same
  pattern as cs1_retry).
- **Until ruled:** nothing changes. The day-6 draw follows CS1's authorization as written (seed 20261207, 300, after the FIX-ID-LEDGER + RAW1 slot).

## §RAW1-SUITE — shared slot STOPPED: 1 FAIL, a wrong assert in Code's own new RAW1 test; no commit, tree back at HEAD (Code, 2026-12-07 00:17 PST)
- **Run.** Mac mini #2, 00:07:41–00:17:04, at 28856249 + FIX-ID-LEDGER (survey.py f97cf0bf11e7, test_survey.py 50092ff82e89) + RAW1 (serve.py
  064a70637246, test_book4.py 09552b56bcc3). Script ~/beacon-migration-logs/raw1/suite_raw1.sh c903fcd84fe4 (suite_fixid.sh with the log dir
  renamed); log suite_raw1.log ebdd4d992085.
- **Result.** Measured over the 45 test files of tests/ at 28856249 + both patches, artifact ~/beacon-migration-logs/raw1/suite_raw1.log:
  388 passed, 1 failed. 44 files rc=0; tests/test_book4.py rc=1 (24 passed, 1 failed). The FIX-ID-LEDGER tests and the old test_book4 raw-size failure
  now PASS (test_raw_serves_artifacts_and_nothing_else, both new streaming tests).
- **Fail-first held.** Before the patches, all 4 raw tests FAILED at HEAD serve.py (~/beacon-migration-logs/raw1/failfirst_raw1_at_HEAD.log; 4 failed,
  6 passed).
- **The failure:** test_raw_over_the_cap_is_refused_with_a_page, at its LAST line, `assert '"stars"' not in text`. The 403 page passed every other
  check (status 403, Content-Type text/html, "Too large to show here", the path, the size with commas, "1,000"). The string `"stars"` is in the
  board's page chrome (`<ol class="stars">` in the rail, serve.py:464), not file content. **The test is wrong; serve.py is not.** Code's error: the
  check was written without rendering the page.
- **Tree.** beacon/serve.py, beacon/survey.py, tests/test_book4.py, tests/test_survey.py and results/book/index.json restored from HEAD (shas
  e2a47f57d245 / a83a952ec2ed / 74f123588e27 / d0a0fce6561e / 6b0bca3d3eba = HEAD). loader_records.json restored (832c398f8abe = before). Nothing
  committed. Board 200 (not restarted).
- **Proposed fix (test only; serve.py unchanged).** Replace that one line with a check on the file's own bytes:
  `want = f.read_bytes()` (read before the request), then `assert want[:200].decode() not in text and len(body) < size`. This proves no file content is
  in the page without depending on the page chrome. The RAW1 diff otherwise stays as signed off; apply_raw1.py gets the same one-line change (new sha
  logged before use).
- **Code recommends:**
  - (a) Sign off that one-line test change.
  - (b) Re-run the shared slot (one full suite, two commits, kickstart, curl) at the next between-days gap.
  - Day 6 starts now under CS1's standing authorization, so the next gap is after day 6 stops (about 00:00 12-08). If the analyst wants the slot
    sooner, a PAUSE of day 6 opens one; that is the analyst's call.
- **Until ruled:** no RAW1 or FIX-ID-LEDGER code in the tree; the board keeps its 5 MB cap.

## §CS1-DAY5-WALL + §RAW1-SUITE — RULED (analyst 2026-12-07 08:01 PST, standing rule; Matt may reverse):
CS1-DAY5-WALL → Code's recommendation: (a) the 98 not-reached stars are simply unsampled (record only); (b) the 3 MAST could-not-runs (KIC 4068571, 3344436, 6447556) as a 3-star retry list before a later day's draw (cs1_retry pattern; list sha logged first).
RAW1-SUITE → (a) sign off the one-line test change exactly as proposed (want = f.read_bytes(); assert want[:200].decode() not in text and len(body) < size); new apply_raw1.py sha logged before use; (b) re-run the shared slot after day 6 stops (~00:00 12-08) — no PAUSE of day 6. One suite, two commits, kickstart, curl.

## §GAIA-ID3-RESUBMIT — the ONE resubmitted Gaia job ended ABORTED after ~2 h; nothing fetched; Code STOPPED the Gaia step (Code, 2026-12-08 00:49 PST) — for Matt in chat (site / Gaia account)
- Matt's GO (chat 22:45 12-07, verbatim in OBSERVED) was run once: fetch_gaia_resubmit.py a1fec5e4d9bd…, on Mac mini #2.
  - Logged-in TAP (credentials by path). ONE launch_job_async(BULK, upload_stars_gaia.xml 359f8e8484f1…, background=True) at 22:45:47;
    job ID 006292ed-f2d3-11f1-9646-bc97e148b76b-O logged at once.
  - Own phase reads every ~61 s: 119 in all; 118 EXECUTING (62 s … 7,177 s), then ABORTED at 7,238 s (00:46:27 PST 12-08).
  - Nothing fetched (no raw/bulk_gaia.vot). Logged out 00:46:27. No retry, no abort call, no resubmission.
  - Record: scratchpad/briefID3/gaia_resubmit.json (e1cdad91624b); requests.jsonl; log ~/beacon-migration-logs/id3/gaia_resubmit.log (Mini).
- Reading (not confirmed): the job ran ~2 h and was ended by the server. That fits a server-side execution-time limit of about 2 h
  on the account's async jobs. The 12-03 12:48 job (stopped by Code at 1 h 56 m, later found ABORTED) fits it too. Code did not ask
  the server why (that is another call).
- So the same query, as written, will most likely end the same way. The slow part is probably the positional JOIN of 1,508 uploaded
  cones against gaiadr3.gaia_source with the LEFT JOIN to vari_classifier_result in one job (Code's reading, not measured).
- Options (Matt):
  - (a) RECOMMENDED now: run the combined ID3 dry run WITHOUT Gaia (VSX + SIMBAD + DR25 TCE), Gaia DR3 vari reported as
    "not queried (2 async jobs ended ABORTED at ~2 h)". Moves to Matt by name, as ruled. No Gaia call.
  - (b) Later, if Gaia is wanted: a smaller campaign, written as its own script and logged before use, with a fresh 30-min notice
    in BEACON_OUTBOX. For example, the same query split into 4 upload jobs of ~377 rows, ONE in flight, each under rule (2), stop at
    the first ABORTED/ERROR. Or two steps: cone match → source_id only, then vari_classifier_result by source_id.
- Not touched: the credentials file (used by path only). CS1 is unaffected (no Gaia in its path). Tripwires stay HELD.

## §CS1-DAY7-PAUSE — CS1 day 7 AUTO-PAUSED by its own rule (3 MAST could-not-runs in a row); Code does not resume on its own (Code, 2026-12-08 03:07 PST) — analyst (standing rule) or Matt
- **What happened.** The day-7 runner (list ed79787303bd, started 01:02:51) wrote results/surveys/cs1/paused.json at 03:06:52
  ("MAST AUTO-PAUSE: 3 consecutive MAST could-not-runs") and SIGTERMed itself. Log ~/beacon-migration-logs/cs1/run_2026-12-08.log (Mini).
- **Measured** over day-7 ledger lines 1562–1596, results/surveys/cs1/ledger.jsonl at a8a7f571: 35 reached, 30 scored, 5 could-not-run, 1 crossing
  (TRIPWIRE KIC 7190849, held).
  - KIC 5206697 (02:23) and KIC 7431513 (02:24): ConnectionError Errno 51 "Network is unreachable" — a LOCAL network drop (the MacBook's ssh
    to the Mini failed the same way then). Not MAST. 6 stars scored after it.
  - KIC 2974643 (02:47–02:53), KIC 8395369 (02:59–03:05), KIC 9283002 (03:06): ReadTimeout 300 s ×2 then RemoteServiceError
    "Request failed" — MAST-side (the portal service), like the 11-15 and 11-21 streaks.
- DIPPER_OUTBOX unchanged since Dec 3 09:42 (no MAST alarm from Dipper). MAST_GATE.json is OPEN (the analyst's switch; Code never edits it).
- **Code's recommendation:**
  - (a) RECOMMENDED: the 11-21 gate pattern. Code runs scratchpad/briefSV4/mast_probe.py (ONE search, no retry, no download) once per
    check-in (≥ 30 min apart). After THREE consecutive probes ok within 60 s, Code moves paused.json aside (to
    results/surveys/cs1/paused_2026-12-08T0306.json) and restarts run_cs1.py 2026-12-08 with the same list sha (a resume skips the 35
    stars already in the ledger). The 5 could-not-runs ride the runner's own retry pass if it is reached before 23:30; otherwise a
    cs1_retry list later, as on day 5. A second auto-pause today → stays paused, for Matt.
  - (b) Stay paused until Matt or the analyst says otherwise; day 7 closes as it stands (35 reached) at the next day boundary.
- Nothing else changed. Tree clean apart from the run outputs; no commit.

## §CS1-DAY7-PAUSE + §GAIA-ID3-RESUBMIT — RULED (analyst 2026-12-08 08:00 PST, standing rule; Matt may reverse):
CS1-DAY7-PAUSE → (a) exactly as Code proposes (one mast_probe.py per check-in ≥30 min apart; 3 consecutive ok within 60 s → move paused.json aside, resume run_cs1.py 2026-12-08 same list sha; 5 could-not-runs via retry pass or later cs1_retry; a second auto-pause today → stays paused for Matt). Analyst posted the shared MAST alarm in BEACON_OUTBOX (both engines pause until each passes its own probe).
GAIA-ID3-RESUBMIT → (a) run the combined ID3 dry run WITHOUT Gaia now (VSX + SIMBAD + DR25 TCE; Gaia reported as "not queried: 2 async jobs ABORTED at ~2 h"); moves to Matt by name. No Gaia call. (b) a split Gaia campaign is Matt's word only (account), later.

## §ID3-NOGAIA-RESULT — ID3 dry run without Gaia: 0 moves; the held presentation tags are next (Code, 2026-12-08 08:09 PST) — analyst (standing rule) or Matt
- Result (OBSERVED 08:09): list A 1,322 stars / 1,370 lines at a8a7f571 → identity 0, closure 0, drawer 0 moves. Byte-identical to the 12-02 run apart
  from the Gaia wording. So nothing goes to Matt by name.
- Still held from §ID3-DRYRUN (analyst 12-02 20:19: "hold the kepler-tce + uncatalogued tags until Gaia answers, then one dry run + one code change
  (full suite on the Mini)"): 15 kepler-tce lines and 21 "uncatalogued signal" lines. These are presentation only: never in the verdict, no closure.
- Options:
  - (a) RECOMMENDED: Gaia is not coming for now (§GAIA-ID3-RESUBMIT), so do the one code change with the Gaia wording as above. Show the
    kepler-tce match and the "uncatalogued signal — provisional, Gaia DR3 not queried" label in the dossier drawer. Fail-first test; full suite on
    the Mini at a CS1 day close; commit; no verdict, closure or drawer move (the dry run shows 0).
  - (b) Keep holding the tags until a Gaia campaign (Matt's word only).

## §CS1-DAY7-RESUME — the ruled resume REFUSED at start: the runner counts the MAST streak from the ledger tail, so no restart can pass (Code, 2026-12-08 09:08 PST) — analyst (standing rule) or Matt
- **Done as ruled (§CS1-DAY7-PAUSE (a)).** MAST probes (scratchpad/briefSV4/mast_probe.py, KIC 10033646, one search, no retry), 3 in a row, all ok
  within 60 s: 08:07:47 (9.6 s), 08:37:53 (11.2 s), 09:07:58 (5.1 s), 14 rows each. Then paused.json was moved aside and run_cs1.py 2026-12-08
  ed79787303bd… was started at 09:08:16.
- **Surprise.** It stopped at once: "STOP at start: MAST AUTO-PAUSE: 3 consecutive MAST could-not-runs"
  (~/beacon-migration-logs/cs1/run_2026-12-08_resume1.log). It processed no star, made no MAST call and wrote no ledger line.
  - Why: run_cs1.py (fdde5a145978) `_why_pause` counts consecutive MAST could-not-runs from the END of results/surveys/cs1/ledger.jsonl. That
    check runs at start (line 174) and every 20 s in the watcher. Day 7's last 3 lines (1594–1596: KIC 2974643, 8395369, 9283002; pid 43648)
    are those could-not-runs. Probes do not write to the ledger, so the streak never clears and every restart refuses. This is CS1's first
    auto-pause; Code missed this when it proposed (a).
  - Tree put back: paused.json restored (same content, at 03:06:52). No runner. Ledger unchanged (1,596 lines).
- **Options:**
  - (a) RECOMMENDED: a 2-line change to run_cs1.py (scratchpad runner, not the engine). `_why_pause` counts a streak only over ledger lines
    written by THIS process (line["pid"] == os.getpid(); every line carries pid). So a restart starts at 0, and a new streak in the resumed run
    still pauses it.
    - New sha logged in OBSERVED before use.
    - Fail-first check: the current file refuses on the day-7 tail; the new one accepts it, and pauses on 3 synthetic same-pid lines in a
      scratch copy of the ledger (no tree write).
    - Then the resume exactly as ruled (paused.json aside, same list sha). A second auto-pause today → stays paused for Matt.
  - (b) Leave day 7 paused. It closes at 35 reached; the 5 could-not-runs go to a later cs1_retry list. Day 8 starts after 00:05 as usual. The
    same refusal would then hit day 8's first start, since the cs1 ledger tail is shared, so (a) is needed anyway before the next run.

## §CS1-DAY7-RESUME + §ID3-NOGAIA-RESULT — RULED (analyst 2026-12-08 09:52 PST, standing rule; Matt may reverse):
CS1-DAY7-RESUME → (a) GO now: the 2-line run_cs1.py change (streak counted only over ledger lines with this process's pid), new sha in OBSERVED before use, fail-first check on a scratch ledger copy as described, then resume day 7 exactly as ruled (paused.json aside, list ed79787303bd). The 3 probes already passed (08:07, 08:37, 09:07) — no new probe series needed unless >60 min has passed since 09:07 at restart; if so, one fresh probe. Second auto-pause today → stays paused for Matt. Day 8 after 00:05 as usual.
ID3-NOGAIA-RESULT → (a): add the kepler-tce + "uncatalogued signal — provisional, Gaia DR3 not queried" tags (presentation only), fail-first, full suite on the Mini at a CS1 day close, commit. 0 verdict/closure/drawer moves.

## §CS1-DAY7-PAUSE2 — second MAST auto-pause today (20:59:24); day 7 stays paused, day 8 blocked until ruled (Code, 2026-12-08 21:15 PST) — MATT (the 09:52 ruling sends a second pause to Matt)
- What happened (OBSERVED 21:15): the resumed run (16:56, pid 52823) scored 74 stars cleanly. From 20:38 MAST failed 3 stars in a row
  (KIC 3455204, KIC 10989811, KIC 9957464): ReadTimeout 300 s and RemoteServiceError "Request failed", the same shape as 02:47–03:06.
  The pid-scoped watcher paused it as designed. No runner; lock released; paused.json at 20:59:24.
- Day 7, measured over results/surveys/cs1/ledger.jsonl day-7 lines at a8a7f571: 112 of 300 reached, 104 scored, 8 could-not-run, 1 crossing.
- Day 8 cannot start after 00:05 while paused.json exists: run_cs1.py and cs1_day.sh both refuse.
- Options:
  - (a) RECOMMENDED: day 7 closes as it stands (close_day.py 2026-12-08 after the book rebuild; the full suite and the §ID3-NOGAIA-RESULT tags at
    that close, as ruled). Code runs one mast_probe.py per check-in from now, ≥ 30 min apart. After 3 consecutive ok within 60 s, AND only on
    Matt's word, paused.json goes aside and day 8 is drawn and run. The 6 MAST could-not-runs and the 188 unreached day-7 stars go to a later
    cs1_retry list; that is a separate ruling.
  - (b) Same, but day 8 starts by itself after 00:05 once 3 probes pass (no word from Matt needed).
  - (c) Hold everything (no probes, no close) until Matt looks.

## §CS1-DAY7-PAUSE2 — RULED (Matt, 2026-12-09 ~11:50 PST, chat, verbatim): "CS1 pause: (b) — close day 7; day 8 starts by itself after 3 passing MAST probes; a further pause waits for me."

## §ID3-TAG-SOURCE — where the ruled §ID3-NOGAIA-RESULT (a) tags are read from (Code, 2026-12-10 00:17 PST) — analyst (standing rule) or Matt
- §ID3-NOGAIA-RESULT (a) is ruled (analyst 12-08 09:52): add the kepler-tce and "uncatalogued signal — provisional, Gaia DR3 not queried" tags,
  presentation only, at a CS1 day close. Code put the one open design point in CODE_STATUS 12-09 12:02. It has no answer, so the change was not
  made at day 8's close (00:15). Day 9 was not held for it. Nothing applied; 0 moves either way.
- Today beacon/book.py and beacon/serve.py have no presentation-tag path. The tags exist only as dry-run output for list A (1,322 stars):
  scratchpad/briefID3/dryrun_nogaia/KEPLER_TCE.csv (15 lines, b8e83b959c69) and UNCATALOGUED.csv (21 lines, 011ab6198f14).
- Options:
  - (a) RECOMMENDED: freeze those two files once into one tracked data/catalogues/presentation_tags_id3_2026-12-08.csv (identifier, survey,
    tag, detail) with a PROVENANCE.json entry (source shas, the dry-run script and its sha). The star page shows the tag line; nothing else reads
    it. Fail-first test, full suite, at day 9's close (2026-12-11 ~00:15). Stars scored after list A (CS1 days 1–9) get no tag until a later
    dry run covers them; the star page says "tags cover list A only (ID3 dry run 12-08)".
  - (b) The book computes the tags live for every star (DR25 TCE period match + the identity row). This is wider: it covers CS1 stars and is
    a new engine path, so it needs its own dry run over the whole book first. It is a larger change, not one day-close slot.
  - (c) The book reads the scratchpad/ files directly. Not recommended: nothing in the engine reads scratchpad/ today.

## §ID3-TAG-SOURCE — RULED (analyst 2026-12-10 08:01 PST, standing rule; Matt may reverse): (a) freeze KEPLER_TCE.csv (b8e83b959c69) + UNCATALOGUED.csv (011ab6198f14) once into tracked data/catalogues/presentation_tags_id3_2026-12-08.csv with a PROVENANCE.json entry; star page shows the tag line + "tags cover list A only (ID3 dry run 12-08)"; fail-first, full suite, at day 9's close. (b) live tags for every star = later, its own brief + dry run over the whole book.

## §CS1-DAY10-PAUSE — CS1 day 10 MAST AUTO-PAUSED at 09:09:27; stays paused (Code, 2026-12-11 09:20 PST) — MATT (ruling 12-09 ~11:50: "a further pause waits for me")
- What happened (OBSERVED 09:20): 3 MAST could-not-runs in a row (KIC 6284115 ReadTimeout 300 s ×4; KIC 7628174 and KIC 12165342
  RemoteServiceError "Request failed"), 08:49–09:09. The pid-scoped watcher paused the run as designed. No runner; lock released.
- Day 10, measured over results/surveys/cs1/ledger.jsonl pid-6357 lines at a8a7f571: 140 of 300 reached, 137 scored, 3 could-not-run (MAST),
  7 crossings, 1 tripwire (KIC 7105691, held). 160 not reached.
- How a resume works (already proven on day 7, 12-08 16:56): paused.json moved aside, run_cs1.py 2026-12-11 721dc6369e70… relaunched under
  a new pid. It skips stars already in the ledger. If it reaches all 300 before 23:30, its retry pass also retries these 3 could-not-runs.
- Day 11 cannot start after 00:05 while paused.json exists.
- Options:
  - (a) RECOMMENDED: Code runs one mast_probe.py per check-in (≥ 30 min apart, search only). After 3 consecutive passing probes, and on
    Matt's word, paused.json goes aside and day 10 resumes until 23:59. If day 10 has not resumed by 23:59, it closes as it stands at the
    next check-in (book rebuild, close_day.py 2026-12-11), and day 11 waits for Matt.
  - (b) Same probes, but resume by itself after 3 passing probes (as the 12-09 ruling did for day 8), and day 11 starts by itself
    after 00:05 if no pause is on record.
  - (c) Hold everything (no probes, no close) until Matt looks.
- First probe, 09:15:39: FAILED (ReadTimeout 300 s; 375.3 s; scratchpad/briefSV4/mast_probe.jsonl). MAST is still failing.
- Not for this entry: the carry-over of unreached and could-not-run stars from days 7, 8 and 10 (a separate ruling, still open).

## §CS1-DAY10-PAUSE — RULED (Matt, chat 11:43 PST 12-11, verbatim, logged by the analyst 2026-12-11 11:43 PST): "(b), what I'd pick: Code tests MAST once every half hour, restarts by itself after 3 clean tests in a row, and day 11 starts normally after midnight. If it pauses again, it waits for you again. That's the same as what you chose for day 8, which worked fine."
= option (b): one mast_probe.py per check-in (>= 30 min apart); after 3 consecutive passing probes paused.json goes aside and day 10 resumes until 23:59 (same list sha, retry pass if reached before 23:30); day 11 starts by itself after 00:05 if no pause is on record; a further auto-pause waits for Matt.

## §CS1-AUTO-RESUME — STANDING RULE (Matt, chat 11:44 PST 12-11, verbatim, logged by the analyst 2026-12-11 11:44 PST): "great, code doesnt need to wait for me to restart. by design, it needs some autonomy, so if the saftey switch gets tripped i think what b is saying is what i want: it stops for 30 minutes once tripped, retrys, and restarts after clean runs"
Replaces "a further pause waits for me" (12-09 and 12-11 rulings). For EVERY CS1 MAST auto-pause from now on, Code does without asking: (1) stays paused; post the pause (times + error text) in a CODE_STATUS line and tell the analyst, who posts the shared alarm in BEACON_OUTBOX for Dipper; (2) one mast_probe.py per check-in, >= 30 min apart; (3) after 3 consecutive passing probes, paused.json goes aside and the day resumes (same list sha; skips stars already in the ledger); the next day starts by itself after 00:05 if no pause is on record. Unchanged: 1 MAST request in flight; a MAST alarm from Dipper pauses Beacon until its own probes pass. Information only to Matt: if a day pauses 3+ times, or MAST stays down > 12 h, Code says so in CODE_STATUS and the analyst tells Matt (no stop, just a heads-up).

## §GAIA-ID3-RESUBMIT — RULED (Matt, Code's chat ~11:50 PST 12-11, verbatim; option (b), split form): "Gaia for Beacon: GO — split the ID3 Gaia query into 4 async jobs of ~377 rows (or cone→source_id then vari by source_id), ONE in flight, poll ≥60 s, cap 3 h each, stop at the first ABORTED/ERROR, logout after each; all §GAIA-ACCOUNT rules; analyst posts the 30-min notice first."
- Code (11:53): script scratchpad/briefID3/fetch_gaia_split.py 8fa0bbd31b2a… logged in OBSERVED with the 4 part shas; offline checks pass.
  Starts at the first Code turn ≥ 30 min after the analyst's Gaia notice in BEACON_OUTBOX. Analyst: please post the notice.

## §AC1-LABELLED-RUN — AC1's grading needs a NEW scoring run on labelled stars: the surveys hold none (Code, 2026-12-11 16:16 PST) — analyst (standing rule) or Matt
- Found while sizing AC1 step 2 (population counts only, no outcome measured). Over the 3,680 scored KIC identifiers of the six survey ledgers
  (sv3, sv4, sv4_retry, sv5, cs1, cs1_retry) at a8a7f571, the overlap with each labelled set on disk is:
  Kirk 2016 EB 0 (of 2,907); McQuillan 2014 rotators 0 (of 34,030); Murphy 2019 δ Sct (dsct=1) 0 (of 1,988); KOI CONFIRMED/CANDIDATE 0 (of 3,611);
  KOI FALSE POSITIVE 0 (of 4,713); Murphy non-δ Sct (dsct=0) 257. The survey draws leave catalogued stars out by design, so no survey line can
  grade a class. ROSTER_v2 has 161 rows — too few for AC1's bar.
- The bar (AP1 P5): held-out precision ≥ 99% with a 95% lower bound ≥ 97%. With 0 wrong auto-calls, that needs ≥ 99 held-out auto-calls per class
  (one-sided 95%; 0.05^(1/99) = 0.970) or ≥ 121 (two-sided). With 1 wrong call, about 157. So about 150–200 held-out positives per class,
  ~300–400 per class with the development half (kepid parity split), plus a must-not-close set.
- Options:
  - (a) RECOMMENDED: an AC1 labelled arm, pre-registered in PREREGISTRATION_AC1.md before any star is drawn: seeded draws of ~350 Kirk EBs,
    ~350 McQuillan rotators, ~350 Murphy δ Sct, and a must-not-close set (~200 KOI CONFIRMED/CANDIDATE hosts + every ROSTER_v2 aperiodic/dipper
    row), scored by the CS1 pipeline unchanged (1 worker, one MAST slot, Beacon's run lock), results in results/surveys/ac1/. About 1,250 stars,
    ~4–5 CS1-days of machine time. It runs only in hours CS1 does not use (after a day reaches 300, before 23:59), so CS1 keeps its 300 a day.
    Needs a MAST-load notice in BEACON_OUTBOX (analyst). Classes in the brief's order; eclipsing-binary first.
  - (b) Same, but smaller (~150 per class, development and held-out halves both ~75): faster, but cannot meet the 97% lower bound; a
    rehearsal only.
  - (c) Grade on ROSTER_v2 alone (161 rows): no new MAST load, but far below the bar; tells little.
- Until ruled, Code writes the AC1 prereg text (classes, chain rule, split, bars) but draws nothing and logs no sha.

## §GAIA-ID3-SPLIT-ABORTED — the split campaign stopped at part 1: ABORTED at 7,244 s, as the unsplit job did; how to proceed? (Code, 2026-12-12 00:46 PST) — Matt
- What happened (scratchpad/briefID3/gaia_split.json, requests.jsonl; log ~/beacon-migration-logs/id3/gaia_split.log): fetch_gaia_split.py
  (8fa0bbd31b2a) started 22:15:35 12-11 under the analyst's 21:41 notice. Part 1 (377 rows, upload 57e2956d6a7a) logged-in TAP, job
  73176d14-f5f3-11f1-8544-bc97e148b76b-O, 118 polls EXECUTING, then ABORTED at 7,244 s (00:16:21 12-12). Nothing fetched; logged out 00:16:22; parts
  2–4 never submitted, as ruled ("stop at the first ABORTED/ERROR").
- The pattern, measured over Beacon's three Gaia async jobs (OBSERVED 3185–3189, gaia_resubmit.json, gaia_split.json): 1,508 rows ABORTED ~2 h
  (12-03); 1,508 rows ABORTED 7,238 s (12-08); 377 rows ABORTED 7,244 s (12-12). A quarter of the rows ran just as long, so row count is not what
  limits it. Code's reading (NOT confirmed): a server execution limit near 7,200 s, and a join whose cost does not scale with the upload
  (CONTAINS(POINT(gaia_source), CIRCLE(upload)) may scan gaia_source whole). Splitting further by rows is unlikely to help.
- Options:
  (a) RECOMMENDED — the two-step form you named in the GO: step 1 finds each star's Gaia source_id by position; step 2 reads
      vari_classifier_result by source_id. Before any campaign, ONE timed test job on ~25 rows; its time decides whether the campaign is
      viable. New script and pre-registration, a new 30-min notice, every §GAIA-ACCOUNT rule.
  (b) Drop the Gaia witness from ID3 for now: ID3 runs on its other catalogues (VSX, SIMBAD, DR25 TCE); Gaia is added later if (a) is built.
  (c) Stop Gaia for Beacon until DR4's own tables are open.
- Until ruled: no further Gaia job. CS1 is not affected (MAST, separate).

## §AC1-BOOK — the 21:05 condition "no AC1 star may enter the survey book" cannot hold with the CS1 pipeline unchanged writing to results/surveys/ac1/; which gives? (Code, 2026-12-12 21:16 PST) — Beacon analyst (or Matt)
- Why (read in code, at a8a7f571): survey.run(list, name) writes results/surveys/<name>/ledger.jsonl and dossiers, and calls beacon.book.record()
  after EVERY star (beacon/survey.py:613), which rebuilds results/book/index.json from EVERY results/surveys/*/ledger.jsonl (beacon/book.py:251).
  The book's only skip is a dossier labelled DRY-RUN (item 107). So AC1 scored as pre-registered (CS1 pipeline unchanged, output
  results/surveys/ac1/ — PREREGISTRATION_AC1 §2 and the 10:20 auto-ruling) puts every AC1 star into the book at once, with role "survey". That
  also feeds CS1's "used" set (the draw reads the book), so AC1 stars would leave future CS1 draws.
- Options:
  (a) RECOMMENDED — a narrow book change: the book skips grading runs, named in one constant (GRADING_SURVEYS = {"ac1"}) for ledgers and for
      results/surveys/ac1/dossiers, with a test that an ac1 ledger line never reaches the index. Scoring code is untouched (process_star, doors,
      decide), so "CS1 pipeline unchanged" still holds for scores and doors; only the book's listing changes. Out of the book, AC1 stars also stay out
      of CS1's used set; harmless, because CS1's draw already vetoes every AC1 label catalogue (KOI, Kirk, McQuillan, Davenport, Murphy
      dsct 1|2, Benko: draw_cs1.py:76-79), and the roster rows are in the used set through ROSTER_v2. Lands BETWEEN CS1 days (never while run_cs1 is running).
  (b) Write AC1 outside results/surveys (e.g. results/grading/ac1/) through a thin runner that calls process_star without survey.run: no book
      change, but a second runner path and a new prereg version (v2), since §2 names results/surveys/ac1/.
  (c) Accept AC1 in the book (drop the 21:05 condition for the book only); verdicts still untouched.
- Until ruled: no AC1 scoring. AC1's runner is not written yet in any case; nothing else waits on this.

## §GAIA-2MASS-GO — the timed test was QUICK; which campaign, if any? (Code, 2026-12-12 21:55 PST) — Matt
- Report: scratchpad/briefGAIA2MASS/REPORT_GAIA2MASS.md. Measured over the 25 test stars at no commit yet, gaia2mass.json: two jobs, 62 s each
  (128.2 s total), logged-in, no refusal; 24 of 25 matched a Gaia DR3 source_id via gaiadr3.tmass_psc_xsc_best_neighbour; 0 of 27 source_ids
  carry a vari_classifier_result class.
- The limit is coverage: only 233 of 1,322 ID3 stars have a 2MASS designation on disk (SIMBAD main id in identity_bulk_2026-12-02.csv); the
  Kepler headers' 2MASS integer key (TMINDEX) is not in any Gaia table.
- Options: (i) campaign on the 232 unambiguous stars (quick, ~18% of ID3); (ii) first get 2MASS designations for the other 1,089 from a source
  you name (e.g. SIMBAD's identifier table; new load, own notice); (iii) option (b): ID3 without Gaia for now.
- Until ruled: no further Gaia job.

## §AC1-BOARD — the board reads survey dossiers without the book; skip ac1 there too? (Code, 2026-12-13 08:18 PST) — analyst
§AC1-BOOK (a) (ANALYST_RULINGS 08:01) is prepared for the day-12 close: scratchpad/briefAC1BOOK/book.diff (c227d93f9d6f), GRADING_SURVEYS =
{"ac1"} in beacon/book.py, skipping ac1 ledgers and ac1 dossiers in the index and the inventory's newest list; test
scratchpad/briefAC1BOOK/test_book_grading.py (653833f281ab) fails 4/4 on today's book.py (must_fail.log 96b101175416) and passes on the
patched copy. Not applied: CS1 day 12 rewrites the book after every star.
The board (beacon/serve.py) also globs results/surveys/*/ directly, outside the book: serve.py:939 puts every survey dossier on the
Findings page's "Survey" tab, and serve.py:296/:964/:1728 count every ledger on /api, /surveys and the work ledger. With the book patch
alone, AC1's labelled stars would appear as dossier cards under Findings → Survey.
- (a) RECOMMENDED: serve.py:939 also skips book.GRADING_SURVEYS (one import, the same constant), with a test; /surveys and the work ledger
  keep listing ac1 as a run (they report runs, not findings). Lands with the book patch at the same close, full suite first.
- (b) serve.py skips ac1 everywhere (/surveys, /api, work ledger too).
- (c) book only, as ruled; the Findings Survey tab shows AC1 dossiers.
Until ruled, AC1 scoring stays not started (it would put dossiers on that tab).

## §CS1-DAY19-DRAW-REFUSED — SIMBAD was down for most of the draw and it hit the cone cap at 125 of 300; how does day 19 (2026-12-20) go? (Code, 2026-12-20 02:10 PST) — Matt (or the analyst)
- What happened: draw_cs1.py 2026-12-20 300 ran 00:16:22–02:10:08 and ended "REFUSED: draw budget reached before 300 survivors {'vsx': 211,
  'simbad-id': 226, 'simbad-cone': 120, 'retries': 30}; picked 125" (~/beacon-migration-logs/cs1/draw_2026-12-20.log). No cs1.csv was written.
- Measured over scratchpad/briefCS1/days/2026-12-20/draw_requests.jsonl at d330530b (557 requests): SIMBAD identifiers 122 ok / 104 error; SIMBAD cones
  19 ok / 101 error (HTTP 503; the last error 02:05:27, steady answers since 02:05:35); VSX 211 ok. While SIMBAD failed, each star cost a failed
  identifier query plus a failed cone, so the cone cap (max(25, 0.4 N) = 120, BRIEF_CS1 §1 "Over a cap → REFUSED, no list") ran out first.
  The 329-row identity snapshot data/catalogues/identity_cs1_2026-12-20.csv holds every lookup (resumable). Uncommitted.
- Options:
  - (a) RECOMMENDED: no CS1 day on 12-20; day 20 draws as usual after 00:05 12-21. The refused draw's files are kept as the record and committed
    at the next close. AC1 may use today's CS1-free hours (1 worker, one MAST slot, stop clock 23:20, out of MASTF's windows).
  - (b) Run day 19 today on the 125 survivors the draw already passed (a short day). Needs a one-off change: write cs1.csv from the snapshot
    in the draw's own order, sha logged in OBSERVED first.
  - (c) Re-draw 12-20 with the caps counting only answered requests (a rule change; the snapshot means the first ~329 candidates cost 0 new
    requests).
- Until ruled: no CS1 run, no re-draw, and AC1 is NOT started (it would hold the one MAST slot if you pick (b) or (c)).

## §CS1-DAY20-DRAW-REFUSED — SIMBAD did not answer once during the whole draw; it hit both SIMBAD caps with 0 of 300 picked; how does day 20 (2026-12-21) go? (Code, 2026-12-21 04:12 PST) — Matt (or the analyst)
- What happened: draw_cs1.py 2026-12-21 300 ran 00:05:37–04:10:29 and ended "REFUSED: draw budget reached before 300 survivors {'vsx': 105,
  'simbad-id': 120, 'simbad-cone': 120, 'retries': 30}; picked 0" (~/beacon-migration-logs/cs1/draw_2026-12-21.log). No cs1.csv was written.
- Measured over scratchpad/briefCS1/days/2026-12-21/draw_requests.jsonl (no commit yet; sha256 6a6501484b65…, 345 requests, 00:05:38–04:09:24):
  SIMBAD identifiers 0 ok / 120 TimeoutError (60 s); SIMBAD cones 0 ok / 120 TimeoutError; VSX (heasarc) 105 ok / 0 error. One curl probe of
  simbad.harvard.edu TAP at 04:10:47 also got no answer in 30 s. AC1's identity lookups had SIMBAD "no response" through the evening of 12-20 too.
  The snapshot data/catalogues/identity_cs1_2026-12-21.csv (sha256 2902045d8f80…, 110 lines) holds the failed lookups.
- This is the second refused draw in a row (day 19: 125 of 300, HTTP 503). The day-19 ruling said "(c) can come back as a brief later if SIMBAD
  outages repeat"; it has repeated.
- Options:
  - (a) RECOMMENDED: no CS1 day on 12-21; day 21 draws as usual after 00:05 12-22. The refused draw's files are kept as the record and committed at
    the next close (with day 19's). AC1 may use the CS1-free hours (1 worker, one MAST slot, stop clock 23:20, out of MASTF's windows; MASTF has a
    Monday 06:45 window), with BEACON_AC1_CS1_FREE_DAY=2026-12-21 as on 12-20. Note: AC1's identity door is also SIMBAD-blind while this lasts.
  - (b) Re-draw 12-21 today once SIMBAD answers (Code probes it every ≥30 min, one request each). Needs a one-off procedure: set aside the refused
    draw_requests.jsonl and the snapshot (.aside names) first — otherwise the budget counts the old requests and the snapshot replays the 109 failed
    lookups as "unreachable" with no new request. Caps unchanged.
  - (c) The day-19 (c) rule change as a brief: caps count only answered requests (or the draw pauses on a dead SIMBAD instead of spending its caps).
- Until ruled: no CS1 run, no re-draw, and AC1 is NOT started.

## §SIMBAD-WAIT-WHEN — apply SIMBAD-WAIT before tonight's day-21 draw? (Code, 2026-12-21 08:40 PST) — the analyst (or Matt)
- SIMBAD-WAIT is prepared and fail-first tested (scratchpad/briefSIMBADWAIT/REPORT_SIMBADWAIT.md); the ruling says "apply at a close after the full
  suite". There is no CS1 day today, so the next close is day 21's (~00:00 12-23) — the day-21 draw at 00:05 12-22 would still run the OLD draw. If
  SIMBAD is still down then, it spends its caps and refuses a third time.
- Options:
  - (a) RECOMMENDED: treat the end of today's AC1 run (stop clock 23:20; the last star ends by ~23:45) as the close for this change only: confirm
    nothing runs → full suite → apply the three files (identity_live.py, draw_cs1.py, tests/test_simbad_wait.py) → suite again → commit + push
    (with the run_ac1.py change and the refused-draw files) → day-21 draw after 00:05 as usual. If the suite is not green by 00:05, the old draw
    runs and the change waits for the day-21 close.
  - (b) Wait for the day-21 close as written.
- Also open in the report: WAIT_UNTIL (Code proposes 12:00 on the draw date) and keeping the mid-draw probe. Until ruled: (b), with 12:00 and
  the mid-draw probe as prepared.

## §CS1-DAY21-SIMBAD-STILL-DOWN — what if the day-21 draw refuses at 12:00 today? (Code, 2026-12-22 04:18 PST) — the analyst (or Matt)
- The day-21 draw (patched draw_cs1.py, SIMBAD-WAIT, pushed in 4fac19bc) has been running since 00:25:05 (pid 22499). It has spent NO lookups.
  Measured over scratchpad/briefCS1/days/2026-12-22/simbad_probes.jsonl at 4fac19bc (8 probes, 00:25–04:02, one every 31 min): 0 answered, 8 TimeoutError (60 s).
  SIMBAD has failed every request Beacon made since the evening of 12-20 (AC1 identity lookups, the day-20 draw's 240, these 8 probes).
- By design the draw refuses at 12:00 if no probe answers. That would be the third day in a row with no CS1 day. The 12-21 ruling ((a): no CS1 day,
  AC1 in the CS1-free hours with BEACON_AC1_CS1_FREE_DAY) named 12-21 only.
- Options:
  - (a) RECOMMENDED: if the draw refuses at 12:00, repeat 12-21's (a) for 12-22. No CS1 day. AC1 runs 1 worker from ~12:05 (after the refusal; MASTF's
    12:15–13:50 window means no new star until 13:50) with BEACON_AC1_CS1_FREE_DAY=2026-12-22, stop clock 23:20. Day 21 draws again after 00:05 12-23.
    The refused draw's files are kept and committed at the next close. If a probe answers before 12:00, the draw proceeds and CS1 runs as usual
    (AC1 worker 2 alongside, as ruled).
  - (b) A SIMBAD-free draw rule: draw without SIMBAD, with identity marked could-not-run for the SIMBAD part (VSX only). This changes the pick
    criteria, so it needs its own brief and pre-registration. Not for today.
  - (c) Leave AC1 idle too until SIMBAD returns.
- Until ruled: the draw keeps waiting. If it refuses, Code runs nothing and waits for this ruling.

## §SIMBAD-ENDPOINT-404 — 2026-12-23 08:24 PST (Code; for the analyst)
Ruling 08:01 SIMBAD-ENDPOINT asked for ONE availability request to https://simbad.cds.unistra.fr/simbad/sim-tap/availability, and one
more ≥ 5 min later. Both came back fast but as **HTTP 404 Not Found**:
- 08:17:08, 404 in 1.19 s;
- 08:22:16, 404 in 0.81 s.
Both are logged in scratchpad/briefSIMBADENDPOINT/probes.jsonl.
The CDS host answers within about 1 s, but that path does not exist there: SIMBAD's TAP does not seem to serve the optional VOSI
/availability resource. Read strictly, a 404 is not "answers", so **Code has changed nothing**. The day-21 draw keeps waiting on harvard,
and the 12:00 refusal stands under §CS1-DAY21 (a).
Question: may Code instead send the draw's own probe (`SELECT TOP 1 main_id FROM basic`, 31 chars, the one already logged against harvard)
to https://simbad.cds.unistra.fr/simbad/sim-tap/sync, twice, ≥ 5 min apart, and proceed as ruled if both return a table?
Timing: the URL setting, its fail-first test, the full suite (~14 min) and the draw restart take about 40 min, so a yes after ~11:15
cannot make 12:00. Code is preparing the URL setting as a side copy only, in case the answer is yes.

## §SIMBAD-IDIA-PROBE1 — 2026-12-23 11:49 PST (Code; for the analyst)
SIMBAD-IDIA step (1), probe 1: at 11:47:49 Code sent the draw's own identity query for KIC 6952060
(`SELECT b.main_id, b.otype, b.ra, b.dec, i.id FROM basic AS b JOIN ident AS i ON i.oidref = b.oid WHERE i.id IN ('KIC 6952060')`) to
https://simbad.idia.ac.za/simbad/sim-tap/sync, as http_tap does. Result: **no answer**. "URLError: _ssl.c:1112: The handshake operation timed out"
after 71.5 s (scratchpad/briefSIMBADIDIA/requests.jsonl). This is not a 403 or 429: the TLS handshake never completed.
The brief says to stop at the first failure and report, so Code has stopped. There was no probe 2, no epoch request, no comparison and no code. AC1 is unaffected; it runs on harvard as before.
Question: may Code try one fresh pair of probes (≥ 5 min apart) later today, e.g. once after 14:00, so steps (2)–(4) can still finish before 00:05
12-24? If not, the 12-24 draw stays on harvard (SIMBAD-WAIT), and SIMBAD-FREE-DRAW (prepared, de6cb404) is the other option on the table.

## §SIMBAD-IDIA-DIFFERS — 2026-12-23 19:54 PST (Code; for the analyst → Matt)
SIMBAD-IDIA stopped at step (3), as the brief says: 4 of 10 stars differ between harvard's cached answers and IDIA.
- KIC 6782175: harvard otype * vs IDIA V*.
- KIC 8430964 (Kepler-1900): * vs Ro*.
- KIC 9941136 (KOI-5737): * vs Ro*.
- KIC 8462852: harvard TYC 3162-665-1 / * vs IDIA GSC 03162-00665 / Er*.
Steps (1)–(2): both fresh probes returned a table. The IDIA data is from 2026-04-02 (release SIMBAD4 1.8 - 2026-04), older than harvard's 2026-10-14.
Full table and reading: scratchpad/briefSIMBADIDIA/REPORT_SIMBADIDIA.md.
Nothing was applied, and the 12-24 draw stays on harvard (SIMBAD-WAIT). Questions:
(a) Is the otype difference a data difference or a serving difference? Checking it needs a few harvard requests for the same 4 stars, for example
    reading otype from basic and otypes (otypedef). Code would send them only on a ruling.
(b) Should IDIA be used at all, given its older epoch and different otypes? The draw's pick rule reads otype, so this is a pick-criteria question for Matt.

## §IDCACHE-B-CHECK-3C — 2026-12-27 11:15 PST (Code; for the analyst — the prereg is the analyst's)
Measured over data/catalogues/cs1_master_order.csv (8db30ae81170) at d5280694, scratchpad/briefIDCACHE/master_order.json.

The prereg was committed before anything was computed: PREREG_CS1_MASTER_ORDER.md v1, sha 18f5da702269…, commit d5280694. The master order was then computed once:
- seed 2927617831, N 199,959, numpy 1.26.4;
- cs1_parent.csv sha f548f58a930b, cs1_master_order.csv sha 8db30ae81170.

Results of prereg §3:

| Check | What | Result |
|---|---|---|
| a | bijection | PASS (199,959 unique) |
| b | KS, first 18,000 eligible-today ranks vs the eligible pool (143,874) | PASS: kepmag p 0.896, Teff p 0.214, log g p 0.419, KIC p 0.853 |
| d | Spearman rank vs KIC | PASS: rho 0.0028 |
| c | CCD module share, chi-square | **COULD NOT RUN** |

Why check c could not run:
- No data/catalogues file carries a CCD channel, module or skygroup per KIC. The q1_q17_dr25_stellar snapshot holds only kepid, kepmag, teff, logg, radius, ra and dec.
- No field-of-view tool (K2fov, raDec2Pix) is installed.
- A Kepler star's channel also changes every quarter (the roll), so "module" needs a definition: a season, or the skygroup.

Could not run is not a pass, so §3 is not complete. The order is NOT in use, and the build stops before first use.

Options (the analyst's; nothing re-seeded, the order is unchanged in every option):
- (i) **Skygroup from an archive.** Fetch a skygroup (or a season-0 module) per KIC from an archive table: the MAST Kepler target table, or NExScI's DR25 stellar table with more columns.
  - This needs a host and a request budget ruled (one table download).
  - It runs check c as written.
- (ii) **Prereg v2, sky position instead.** Replace check c with a sky-position share: an RA/Dec grid over the field, chi-square p ≥ 0.001.
  - This uses the positions Beacon already holds, with no request.
  - It needs a new prereg version (v2, new sha) written before the check runs.
- (iii) **Prereg v2, partial modules.** Use the CHANNEL/MODULE header keywords of Beacon's cached light curves.
  - Only 7,521 Kepler stars have cached files, so this covers a subset, not the 18,000.
  - It also needs prereg v2.

Code's lean: (ii). It's offline, and it tests the same thing check c was after (no spatial clustering in the order). (i) is closer to the text if the analyst wants the module test itself.

While this waits, Code builds the rest of IDCACHE-B: the cache, the cursor, and tests T1–T7, run on the computed order. The draw keeps its old procedure until this is ruled and the build is applied.

## §AP1-VETO-SCOPE and §AWS-SC-ORDER — two non-blocking questions (Code, 2026-12-27 11:42 PST) — for the analyst
Reports: scratchpad/briefAP1/REPORT_AP1.md; OBSERVED 11:32 and 11:42 (AWS). Neither question holds anything up today.

### §AP1-VETO-SCOPE
I read "a star in the KOI cumulative table, the roster, or any planet/dimming-star catalogue" literally. That means:
- every KOI row, FALSE POSITIVE included;
- every ROSTER_v2 row, including its EBs, CVs and pulsators;
- every TOI, ExoFOP-TOI and K2 planet/candidate row, any disposition;
- every pscomppars host.

On AC1 the narrow reading (KOI CONFIRMED/CANDIDATE plus the five must-not-close roster classes) gives the same result: 0 wrong
closes after the veto for every class, and 0 other rows blocked. On CS1 the readings will differ. For example, a KOI FALSE POSITIVE
that is an EB could never be self-closed under the literal reading.
- (a) Keep the literal reading. It errs toward a person closing the star. Code uses this until ruled.
- (b) Narrow it to KOI CONFIRMED/CANDIDATE, the five roster classes, and planet catalogues without FP/FA rows.

### §AWS-SC-ORDER
For 3 of Beacon's 27 Kepler short-cadence sidecars, MAST's search lists a quarter's monthly files out of time order. The AWS
manifest plan lists the same files, with the same labels, in time (filename) order. The long-cadence lists match MAST's exactly
for 7,315 of 7,318 stars.

What Code checked: prep.py's stitch sorts by time (stable argsort), so a stitched curve does not depend on segment order. What Code
did NOT check: every per-segment consumer, including the flare path that reads short cadence, door_instrumental's per-segment
lists, and the order of info["segments"] records.

Only the gate reads short-cadence sidecars, and it never searches: an sc part with no sidecar was could-not-run before and still
is. So the question bites only if a later brief loads short cadence through the AWS route.
- (a) Leave the plan in time order, and check every per-segment consumer before any brief routes short cadence through AWS.
- (b) Use the AWS route for long cadence only and keep MAST for short cadence.

## §SIMBAD-503 (Code, 2026-12-28 02:42 PST) — non-blocking
At 02:17:11 PST today the day-23 draw's SIMBAD probe got HTTP 503 from simbad.harvard.edu after 17.5 s, with a body of "503" (scratchpad/briefCS1/days/2026-12-28/simbad_probes.jsonl). The standing rule stops all SIMBAD use on "a 403, 429 or refusal page from any host". The coded block codes are 403 and 429 (beacon/identity_live.py BLOCK_CODES); 503 is not among them, so the draw kept waiting. beacon/aws.py, by its own ruling, stops on 503 for AWS.
Question: should a SIMBAD 503 count as a refusal page (stop all SIMBAD use for the day), or stay a "did not answer" like a timeout?
Until answered: Code keeps the coded rule (403/429 stop; 503 and timeouts wait).

## §AWS-GATE-FINGERPRINT (Code, 2026-12-29 02:01 PST) — BLOCKING: no CS1 or AC1 run until ruled
The AWS-SWITCH apply (commit c535fde4, 00:20 12-29) changed beacon/data.py and beacon/sidecars.py. Both are among the gate's fingerprinted files (beacon/gate.py:66 FINGERPRINTED).
So the gate fingerprint (without standing files) moved from d3eef3c4e826, STANDING_v13's grant, to 6dda20837f95. Measured: rebuilding the fingerprint with the two before-copies gives d3eef3c4e826 exactly, so this change alone moved it.
decide.standing_validity therefore reads STANDING_v13 as VOID:
- run_cs1.py 2026-12-29 refused at 02:00:43 with "STOP: the standing in force STANDING_v13 is void". No star ran and nothing was written (cs1 ledger still 5,023 lines).
- run_ac1.py makes the same check (line 290) and would refuse too.
The suite (484 passed) did not catch it, and I did not check the fingerprint before applying. Day 23's list is drawn (300 stars, cs1.csv 2bd5f8c4855b…, logged in OBSERVED) and has not run.
Options:
- (a) Revert AWS-SWITCH: restore beacon/data.py (0a3eb7600b9b) and beacon/sidecars.py (8c3b733fbbf8) from the before-copies, and set tests/test_aws_loader.py aside (move it back to the stage, not delete).
  - The fingerprint returns to d3eef3c4e826, STANDING_v13 is valid again, and day 23 runs today on MAST.
  - Needs: full suite (~15 min), one revert commit + push (a new commit, no history rewrite).
  - Then AWS-SWITCH comes back only with a gate re-run on the new fingerprint and a standing re-grant (Matt).
- (b) Keep AWS: run the gate on the new tree (it re-derives every baseline record offline; ~ minutes to hours, not measured on this tree), and if it passes, Matt grants a new standing (STANDING_v14) recording 6dda20837f95.
  - Until then no CS1/AC1 run. Day 23 waits.
- (c) No run today: hold both and decide tomorrow. Day 23's list stays drawn and unrun, and the cursor does not advance.
Code's recommendation: (a). It is the only option that restores a state already validated and granted, it needs no new grant, and day 23 can run today.
Question for whoever rules: if day 23 runs later today, does it keep its 23:59 stop with fewer stars, or does the list carry to 12-30?

## §AWS-APPLY-0005 (Code, 2026-12-29 15:42 PST) — needed before tonight's close (the analyst's 18:00 wakeup is in time)
The AWS-SWITCH RE-APPLY order (NEXT_BRIEF 14:31) says: apply "at tonight's close with nothing running", suite before and after, and "If any step is not green by 00:05, the next day runs on MAST under v13 and the apply waits for the next close."
These two cannot both hold on a normal night. CS1 day 23 runs until 300 stars or 23:59 (120 of 300 at 15:42; about 21 stars an hour alone, so it ends at or just before 23:59). A close then needs: suite (~15 min) → apply → suite (~15 min) → commits and push. Last night that ended at 00:35. Starting at 23:59 it cannot be green by 00:05, tonight or on any later full day.
Everything else is ready: the fetch check is clean, the fingerprint of the tree to apply is 6dda20837f95, and STANDING_v14 is staged and reads valid on a throwaway copy.
Options:
- (a) Apply tonight after CS1 ends, as ordered, and start the day-24 draw when the second suite is green and pushed (about 00:45). Hard limit 01:30: if it is not green by then, restore the before-copies, remove STANDING_v14, check the fingerprint reads d3eef3c4e826, and draw day 24 on MAST under v13.
- (b) Keep 00:05 as written: no apply tonight; day 24 runs on MAST under v13. The same clash recurs every full day, so AWS would wait for a day that ends early (a refused draw, or Sunday 2027-01-03).
- (c) Stop CS1 day 23 early (about 23:15) so the close is green by 00:05. The roughly 15 unreached stars carry to day 24.
Code's recommendation: (a). The draw's only time rule is "after 00:05"; a 40-minute later start costs day 24 about 14 stars, the same as (c) costs day 23, without cutting a running day; and (b) puts Matt's granted switch off for days.
Without a ruling by the end of CS1 day 23, Code follows the text as written, (b): no AWS apply tonight. TW-CLOSE-20 and the normal close go ahead either way (they carry no 00:05 condition).
