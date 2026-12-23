# BRIEF item 77: why the workup battery closed tier-3 trial 38, and the fix

Ruled by ANALYST_RULINGS 2026-12-23 08:15 PT, RN 114 (b). Written by
Code on 2026-12-23. The diagnosis was read-only: in-memory replays from
cached data, offline, with 0 network connects. Nothing was written to
results/, data/, the ledger or any star JSON.

**Fix branch:** `item77-duration-merge` at 92ba8ea6c, pushed and NOT
deployed. Deploying needs a ruling and an RN 83 window; see the last
section.

**Evidence:** everything is in scratchpad/item77/.

| File | What it holds |
|---|---|
| replay38.json | trial 38, every merged structure |
| replay_candidates.json | all 13 candidacy trials |
| host_window.py, host_lows.py | the uninjected host's own bins |
| held_cost_main.json, held_cost_fix.json | per-row cost |
| variant_V1_needs_review.diff | the rejected variant |
| test_before_fix.txt, test_after_fix.txt | the test, run both ways |

## 1. What made the 15.7 h

The replay reproduces trial 38 exactly. The battery auto-disposes on one
deciding vote: duration supports-activity, 7.68 against 1.5.

**The structures.** The battery merged 8 detector events into 8
structures.

- Seven measure **1.5–2.5 h**: the injected box is 2.58 h and the ceiling
  is 2.04 h.
- The duration test voted on structure #6, at BKJD 2959.868 (injected
  epoch 21, +0.93 h). It was selected by F106's nearest-epoch rule with a
  margin of 12.3 min.
- It measures **15.7 h at 0.998**, but only 4.4 h at 0.9985 and 0.999.

**The span runs from BKJD 2959.521 to 2960.175.** The injected box at
epoch 21 covers only 2959.776–2959.883. The 0.998 group joined, in time
order:

1. a **single bin at 2959.521** (0.29% deficit), right after a 2.4 h data
   gap;
2. the **injected transit**;
3. a **ramp from 2959.889 to 2959.97** that deepens to 0.60% and runs
   straight into a 2 h data gap;
4. across that gap, a **second ramp ending at 2960.175** (0.31%), which
   runs into a 3.4 h gap.

**Items 1, 3 and 4 are the HOST, not the planet.** The same bins in the
UNINJECTED host (own families unmasked, per PREREG A2) read 0.29%, 0.60%
and 0.31% (host_window.py). They are K2 thruster-sawtooth ramps ending in
quality-masked thruster gaps. The star is otherwise very quiet: the local
point-to-point sigma is 0.016% per 30-min bin. So 0.998 sits at about
12 sigma, and the only bins that cross it are systematics.

**The rule that joined them** is merge_events' `gap_d=0.3` chaining.
Below-threshold bins up to 7.2 h apart are joined into one group, with no
requirement that the bins between them are low or that the data are
contiguous. Here it bridged about 6 h of baseline-level bins to reach the
2959.521 spike, and a 2 h data gap to reach the second ramp.

The other mechanisms were not involved:

- **Threshold:** 0.998 is the convention, unchanged.
- **±2 d window:** it only bounds the search.
- **Closure / edge logic:** the structure is `closed: True` on both sides,
  so F70 routing never fires.

**How 7.68 was formed.** It is NOT a median or a maximum over structures.
It is ONE structure's span (15.7 h) over the 2.04 h ceiling. Under a
periodic ephemeris (n_epochs 30 ≥ SELECTION_MIN_EPOCHS 2), F106 votes on
the single structure nearest a predicted epoch. Its seven siblings, which
measure the same periodic event at 0.73–1.22x, play no part in the vote.

This is the Kepler-30 shape again: seven clean measurements and one
outlier, with the vote on the outlier. Variant B (F46/F47) closed it only
for a core SHORTER than its broad span (`db > 2 * dur`). Here the core is
LONGER than the broad span (15.7 h vs 4.4 h), which nothing checks.

The mechanism is general on this host. Its flattened, binned series has
25 bins below 0.998 out of 3,597. Nearly all are isolated one-bin
excursions of 0.21–0.29%, plus the 0.60% sawtooth episode. Any injected
transit within 7.2 h of one of them inherits it.

## 2. The other 12 candidacy trials

All 13 candidacy trials are on host 0. Seven of the 13 (trials 1, 3, 5,
13, 16, 21, 27) built at least one long chained structure, 4.9–15.7 h,
each chained to one of the host bins above:

- trial 1: 2931.49 and the 2959.85 episode;
- trial 16: 2932.47;
- trial 21: 2952.08;
- trials 3, 5, 13 and 27: the 2959.97 sawtooth itself. Trial 13 is 30.8 h
  from any injected epoch, so the detector picked up the host ramp as an
  event.

Why only trial 38 closed:

- **10 of 12:** nearest-epoch selection picked a clean structure. Their
  ratios are 0.63–1.04: supports-real, which blocks.
- **Trial 27 voted supports-activity at 4.6x** on the 2959.97 structure
  (7.8 h against siblings at 1.5 h). It escalated ONLY because raw-truth
  happened to return needs-review on that trial, so it was one coin-flip
  from a second FAIL.

So the duration vote failed on 2 of 13 candidacy trials (15%), and
closed one of them.

## 3. The fix, and why this one

**Proposed (branch 92ba8ea6c, `dipper/workup.py` only; duration
calibration bumped to v6):**

> Under a periodic ephemeris (selection applies), when the voted structure
> spans more than `SIBLING_OUTLIER_FACTOR = 2.0` × the median of
> ≥ `SIBLING_MIN = 2` measured siblings, a `supports-activity` reading is
> DECLINED (`measurement-inadequate`: reported, not counted). The value,
> the sibling median and the sibling count stay on the vote.

What it leaves alone:

- **"Measured siblings"** excludes bump structures, threshold-sensitive
  spans and merge placeholders. An unmeasured span cannot judge another.
- **It is one-directional twice over.**
  - *Span:* chaining only ever lengthens a span, so only a LONG outlier
    is caught.
  - *Verdict:* a long outlier that still reads supports-real or marginal
    is left exactly as it is. The change can only ever withdraw a CLOSING
    vote.
- **The orphan path is untouched.** "Longest" selection does not apply
  there. Orphans are outside the 13:55 guard's allowed region anyway
  (n ≥ 12).
- **2.0 is not a fitted number.** It is the factor the core/broad
  divergence already uses (`threshold_sensitive`).
- **`DURATION_GUARD_REASONS` is unchanged.** This is a decline, not a
  guard.

**Why decline and not needs-review (variant V1, measured and set aside;
diff in variant_V1_needs_review.diff).**

V1 demoted the outlier to needs-review, following F104/F106's
"demote, never decline". That rule exists because an abstention can
silently drop the block a supports-real vote gives. Withdrawing an
ACTIVITY vote drops no block, so the rule's reason does not arise.

V1 would also escalate past every other strong test, because needs-review
is checked before the decisive flare-artifact. Measured on the held rows,
**V1 stops 28 closures and V2 stops 8.** In 20 of V1's 28, independent
strong evidence closes the star anyway:

| Other deciding vote | Rows |
|---|---|
| raw-truth | 12 |
| decisive flare-artifact | 4 |
| rotation | 3 |
| raw-truth only (duration was already inconclusive) | 1 |

V1 is strictly more conservative. If you prefer it, it is one diff away.

**Not proposed here, for a later priced item:** fixing the chaining
itself. That would mean requiring the bins between low bins to be low, or
not bridging data gaps. It is the root of the measurement, but it moves
every stored span: KIC 11824220's 27.5 h depends on generous chaining, and
F42's undercount history is the reason it exists. On trial 38, smoothed
strict contiguity still reads 4.4 h = 2.15x, because the host ramp is
contiguous with the transit. A chaining fix alone would not have saved
trial 38; the vote-layer decline does.

## 4. The test (fail-first)

**Files:** `tests/test_item77_sibling_outlier.py`, with the fixture
`tests/fixtures/item77_tier3_trials.json`. The fixture holds the exact
duration-test inputs and full vote lists for trials 27 and 38, captured
from the replay.

| Run | Exit | Result |
|---|---|---|
| Today's code (main bc2754db6) | 1 | 9 FAIL lines (test_before_fix.txt) |
| With the fix | 0 | 26 checks pass (test_after_fix.txt) |

Lines from today's code:

```
FAIL SIBLING_OUTLIER_FACTOR == 2.0 (got None)
FAIL trial 38: duration does NOT vote supports-activity (today 7.68; got supports-activity 7.68)
FAIL trial 38: battery no longer auto-disposes the injected planet (got auto-dispose)
FAIL trial 27: duration does NOT vote supports-activity (today 4.60; got supports-activity 4.6)
```

Lines with the fix:

```
ok   trial 38: declined as a sibling outlier (got inconclusive / counts=False / measurement-inadequate)
ok   trial 38: battery no longer auto-disposes the injected planet (got escalate)
ok   control 1: 8 mutually consistent 20 h structures still vote supports-activity
ok   control 8: a sibling outlier reading supports-real (1.17x) is left voting
0 checks failed
```

**The controls**, all passing with the fix:

1. Consistently long periodic activity still closes.
2. Consistent planet-length structures still vote supports-real.
3. Exactly 2.0x is not an outlier.
4. A single sibling cannot outvote the selected structure.
5. The orphan path is untouched.
6. A short outlier is not declined.
7. Unmeasured siblings cannot form the median.
8. A supports-real outlier keeps its vote.

**Also run on the branch:** test_f106_selection, test_f106_pinned,
test_battery_regression, test_f179_k2_roll, test_f187_k2_flare_series,
test_f28_secondary_sign and test_rn81d_stale_floor. Every one returned rc 0
with 0 FAIL. The FULL suite has NOT been run on the branch; it is part of
the RN 83 deploy step.

## 5. Cost on the real held rows

Held means dry66 ACCEPT in k2-orphan or tess-mdwarf: **532 rows**.

| Closer | Rows | Touched? |
|---|---|---|
| F (pixelvet activity auto-disposition) | 288 | no: F never reads the battery's duration |
| Off-target | 19 | no |
| B (workup battery) | 225 | re-cast from stored structures |

**Method for the 225:** each row's duration vote was re-cast from its
STORED merged structures, with the ceiling pinned to the stored
`ceiling_h`, then re-aggregated with its stored other votes and run
through `route_closure`. It is read-only, with no light curves. Today's
code reproduces all 225 closures. It matches 214 of 225 stored duration
values exactly; the other 11 have the same verdict and differ by at most
0.19 in value.

**Under the fix:**

- **27 duration votes are declined.**
- **19 of those 27 still close** on independent strong evidence:
  raw-truth 12, flare-artifact 4, rotation 3.
- **8 of 225 battery-held rows, 8 of 532 held in all, would no longer
  close.** They would escalate. All are k2-orphan, all were decided by
  duration alone, and every one has 5–8 live structures whose median
  sits under half the voted span:

| Star | Run | Stored ratio |
|---|---|---|
| EPIC 201566722 | k2_survey_v16 | 2.68 |
| EPIC 228801324 | k2_survey_v17 | 4.22 |
| EPIC 212721552 | k2_survey_v27 | 16.02 |
| EPIC 211696209 | k2_survey_v35 | 3.22 |
| EPIC 211337259 | k2_survey_v36 | 1.66 |
| EPIC 214859892 | k2_survey_v37 | 11.56 |
| EPIC 248799204 | k2_survey_v41 | 9.43 |
| EPIC 215092405 | k2_survey_v42 | 2.73 |

Each is a closure resting on ONE structure that its own siblings
contradict. That is the same shape that closed trial 38.

**V1 (needs-review) by comparison:** 28 of 225 stop closing.

## 6. Does F have an analogous merged-duration path?

**Not one that fails this way.** F's light-curve evidence comes from two
places.

- **`vetting.duration_test` is a FOLDED FWHM.** It is the median per
  phase bin over every epoch, then the width at half-maximum. One
  contaminated epoch out of 30 is median-suppressed. There is no merge
  and no per-structure vote.
- **`vetting.rotation_phase_test`'s spot-length criterion DOES chain.** It
  measures each event's own 0.998 span with an even more generous 0.5 d
  gap. But it aggregates by the MEDIAN over events (`med_dur`), so a
  minority of contaminated events cannot move it. That matches what
  happened: on trial 38, F reached and did not close.

**Residual exposure:** with only 2–3 events, a median offers little
protection. tier 3 (c) will measure this directly.

## 7. Recommendation

1. **Rule the V2 fix in principle now.** It is the smallest change that
   removes the observed failure (B closing an on-target injected planet
   on one structure its siblings contradict). It can only withdraw a
   closing vote, and its real cost is 8 escalations, each of the same
   shape as the failure.
2. **Run (c) first, as ruled.** The remaining 502 trials run as a
   NOT-A-PASS measurement under a dated A3, with the fix NOT applied.
   That gives the true rate across all 6 hosts, including the
   chaining-on-host-systematics rate on the TESS and Kepler hosts, which
   this host alone cannot show. The 13:55 guard stays as it is, and 78c
   stays paused.
3. **Then a fresh pre-registration (new seeds) for the fixed closer**,
   per RN 114 (c).
4. **Price the root chaining fix as its own item** if (c) shows the
   decline is not enough.

**Deploying needs a ruling AND the RN 83 window:**

- a Code-placed STOP;
- the full suite with 0 failed;
- `dipper checkpoint` passing;
- the launch gate.

The calibration bump to duration v6 means `workup.stale_tests` will
report every stored battery's duration as stale. That is intended: a
content change must not hide behind an unchanged version. But it will
show on the dashboard, so the ruling should say whether the 225
battery-held rows (or all battery rows) are re-run after deploy, or left
stale-flagged until touched.

Code will not deploy, merge or apply this without that ruling. 78c's
pause and its pile are Matt's by name.
