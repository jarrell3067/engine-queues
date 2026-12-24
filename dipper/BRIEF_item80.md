# BRIEF item 80: an active host buries a long-period planet

**2026-12-23 ~17:35 PT**, written by Code against NEXT_BRIEF ITEM 80 (analyst, 16:40 PT) and ANALYST_RULINGS 16:40 RN 115 1'''.

This is a BRIEF ONLY: nothing is built in `dipper/`. Every measurement here was read-only and offline: nice'd, one process at a time, cached data only, 0 network connects. Nothing was written to results/, data/, the ledger or any star JSON.

Evidence is in scratchpad/item80/. The replay files keep the harness's 0-based host index (synth_h3_* / base_h3 = H4, synth_h4_* / base_h4 = H5); this brief uses PREREG_TIER3's H1–H6 names, so it writes synth_h4_* / synth_h5_* for the same trials.

| File | What it is |
|---|---|
| `proto80_replay.py` | Replay of the 4 trials plus 2 no-injection baselines through tier-3's machinery (main tree) |
| `replay80.json` | Its output |
| `proto80_check.py` | The prototype check |
| `check80_synth.json` | The check on the 6 replays |
| `check80_held.json` | The check on 93 sampled held rows |

## (a) The finding, measured more closely

Matt's example is a ~5 h dip every ~190 d (0.6% deep, 2–3 transits in the data). It was planted into the two active tier-3 hosts, H4 = TIC 288344202 and H5 = TIC 359313701 (PREREG_TIER3 numbering), whose own activity family is at P_A = 1.306 d and 1.803 d.

- **The planet's dips ARE detected.** On every one of the 4 trials, 2–4 dips land on the injected epochs (`dips_on_injected`). The dip detector sees the planet.
- **They never reach the residual.** `resid_dips` holds 0 of them on all 4 trials. The reason is geometric: the activity family is masked with 2-duration windows (2 × 0.345 d = 0.69 d), every 1.306 d on H4 and every 1.803 d on H5. That mask covers ~100% of H4's phase circle and ~77% of H5's. On a short-Prot active star, "mask the family, search the rest" leaves almost nothing to search. **The residual search as built cannot see a planet on such a star, whatever threshold it uses.**
- **The closer then judges the star by its activity family:**
  - **F** closes all 4 trials on main and 0 with item 77 rev 2.1. F's LC flags are declined on a family of 12 or more events.
  - **B** closes synth_h4_0 on main and still closes it with rev 2.1. The other three escalate.
  - Neither item 77 rule nor the 13:55 guard can see this. The family being judged (hundreds of events at 1.3–1.8 d) is genuinely activity, so the guard and both rules are right about IT. The planet is never the thing being judged.

## (b) The proposed check: hold when a dip is not explained by the star's rotation

**Idea.** A spot dip recurs at the rotation period, because spots live for many rotations. A transit by an unrelated long-period body does not recur at P_A. So instead of masking the activity family by phase, which fails above, **predict each dip from the same star one, two and three rotations earlier and later, and hold the star if any dip is much deeper than that prediction.**

**Prototype (in memory, `proto80_check.py`).** For a star an activity closer is about to close:

1. P_A = the BLS ephemeris the closer judged (`res["bls_full"]`).
2. Candidates = every detected dip (`res["dips"]` ∪ `res["resid_dips"]`).
3. For each dip at time t:
   - d0 = `pipeline.event_depth(bt, bf, t)`;
   - prediction = median of `event_depth` at t + kP_A for k = ±1, ±2, ±3, over the epochs that have data (at least 2);
   - **excess = d0 − prediction.**
4. z = excess against the robust spread (MAD) of the excess over all of this star's own dips. That needs at least 5 dips with a prediction; with fewer, the check has not run.
5. **HOLD (escalate instead of closing) if any dip has z ≥ 5.**

**What it sees on the 6 replays** (`check80_synth.json`):

| Trial | Host noise (MAD of excess) | z of the planted dips | Highest z among the star's own activity dips | HOLD at z ≥ 5 |
|---|---|---|---|---|
| synth_h4_0 | 0.08% | 5.7, 6.5, 6.1, 5.9 | 4.0 | **yes, held** |
| synth_h4_1 | 0.08% | 6.2, 6.4 | 4.0 | **yes, held** |
| synth_h5_0 | 0.15% | 2.4, −0.5, 3.6 | 4.6 | no |
| synth_h5_1 | 0.15% | 1.8, 2.5, 3.7, −1.5 | 4.7 | no |
| base_h4 (no planet) | 0.08% | — | 4.1 | no (correct) |
| base_h5 (no planet) | 0.15% | — | 4.6 | no (correct) |

Reading the table:

- **H4:** the planted dips separate cleanly from every activity dip (5.7–6.5 against a maximum of 4.0). The check holds both trials and not the planet-free baseline. synth_h4_0 is the trial that rev 2.1's B still closes, so **this check is what would stop the "1 of 4" left after item 77.**
- **H5:** a 0.6% dip on a host whose rotation residue scatters at 0.15% is within its activity noise (z ≤ 3.7). The per-dip check cannot see it.
- **What would reach H5 is a stacked version:** the same excess series, searched for a few dips at one common period (a residual BLS on the excess, not on the phase-masked flux). It is not prototyped here. The two H5 trials have 3–4 planted dips at z 2–3.7, which is the regime where stacking helps.
- **The first prototype rule** (raw recurrence ratio < 0.3) held NOTHING on any trial. A planet dip sits on top of a spot dip, so its raw ratio stays ~0.5–0.7. The excess form is what works; the ratio form should not be built.

**The prototype constants are NOT calibrated:** z ≥ 5, k = ±1..3, at least 5 dips, at least 2 comparison epochs. They were chosen once, before the held-row run, and must be pre-registered and measured on fresh injections before any use.

**Named cases:**

- **KOI-456.04 on Kepler-160 (KIC 7269974).** WE HOLD ITS CACHED DATA: 18 Kepler long-cadence files in data/mastDownload, plus a sidecar. Dipper surveyed it in kepler_ttv_v3 and its regens.
  - The outcome is null: 0 dips, 0 residual dips, BLS 480.9 d at 0.044%, no verdict.
  - It is NOT a closure case today. KOI-456.04 is ~0.02–0.03% deep, below the dip detector's 0.35% threshold, so Dipper never sees it to close it.
  - It belongs to the fresh pre-registration as a sensitivity/known-answer case (ITEM 79 (c)), not as a test this check can pass.
- **KOI-5715.01 (KIC 9832379).** NO CACHED DATA (no kplr009832379 files). A one-time light-curve fetch is needed, under normal MAST pacing, done by Code between batches.
  - Its shape (P 190 d, ~12.5 h, 0.07%) is the 13:55 guard's case. Its 0.07% depth is also below the dip detector's threshold, so this check would not run on it.
  - Item 77 rev 2 already showed that its shape reads 1.62× the duration ceiling, so only the guard holds it.

## (c) Cost on the held rows (read-only, SAMPLED)

Sample: every 6th of the 556 held rows (dry66 after survey_v36), 93 rows, ~3 s each, cached light curves, 0 errors, 0 network. The binning matches the stored record: clip, then a flatten at `dip_gate.window_d` when present, or always on K2.

| | Rows |
|---|---|
| Sampled | 93 |
| Not judged (fewer than 5 dips with a ±kP_A prediction; mostly long-P_A families whose t ± kP_A falls outside the data) | 36 |
| Judged | 57 (32 tess-mdwarf, 25 k2-orphan) |
| **HOLD at z ≥ 5** | **10 of 57 = 18%** (4 tess-mdwarf, 6 k2-orphan) |
| at z ≥ 4 / 6 / 8 | 18 / 7 / 5 |

- **Scaled to the 556:** about 60 rows would be held instead of closed, out of ~340 judgeable. Roughly 18%, with a Wilson 95% interval of ~10–30% of judged rows. This is a sample estimate, not a count.
- **Held examples** (z): TIC 233068870 (32.1; this is tier-3 host H3 itself), EPIC 205931660 (27.9), TIC 436248798 (13.1), TIC 12863257 (10.6), EPIC 220316208 (9.8). These are rows where at least one dip is far deeper than the same star's rotation predicts. Some will be flares' recoveries, gaps or edge dips. A real build must exclude dips within a gap or edge window first. Each of them is exactly the kind of row a person should glance at once; none is a claim.
- **The ruling must say what "not judged" means.** It is 39% of the sample: stars with too few predicted dips. The project's rule is that could-not-run is not a pass. Read strictly, a not-judged star would also be held, raising the cost to ~60% of rows. Read as "this gate abstains", it keeps today's behaviour for those stars. Code recommends ABSTAIN for those with fewer than 5 dips, **with the not-judged count shown on the dashboard**, because those stars mostly have long-P_A families where the masking problem in (a) does not arise.

## Fail-first test design (not written; it goes with the build)

1. **Replay fixture:** the 6 replays' binned light curves and stored `res` fields (synth_h4_0/1, synth_h5_0/1, base_h4/h5), frozen as fixtures in the same way as `item77_tier3_trials.json`.
   - (i) synth_h4_0 closes on main (B auto-disposes) and escalates with the check;
   - (ii) synth_h4_1 holds;
   - (iii) base_h4 and base_h5 still close (no false hold on the planet-free host);
   - (iv) H5 stays a STATED, KNOWN MISS: asserted as "not held by the per-dip form" until a stacked form is built, so the test cannot silently claim it.
2. **Synthetic:** a 1.3 d spotted sinusoid plus noise, with 2 and 3 box dips of 0.6% × 5 h at P 190 d. Held at host noise ≤ 0.08%, documented miss at ≥ 0.15%. Plus a control with no dips (not held), and a control with one dip placed exactly at a spot minimum.
3. **The could-not-run state is tested explicitly:** fewer than 5 predicted dips reports "not run", never a pass.
4. **The fresh pre-registration** (RN 115 1'') carries active-host planet twins at P 100–400 d, depth 0.3–1%, 2–4 transits, on H3/H4/H5 (the active TESS hosts). The check is scored there with bar 1 unchanged.

## Recommendation

1. Build the per-dip excess check as a pre-closure gate in BOTH closers (F and B), after item 77 rev 2.1 deploys. Use the recorded could-not-run state, and exclude gap and edge dips. The constants are pre-registered.
2. Prototype the STACKED excess search next. It is the only form that reaches H5-class hosts.
3. Fetch KOI-5715.01 once (Code, between batches) for the named-case set.

**Nothing built; deploying anything needs a ruling.**
