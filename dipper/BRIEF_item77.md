# BRIEF item 77, revision 2: Matt's rules for the closers, implemented

**Revision 2, 2026-12-23**, written by Code against ANALYST_RULINGS
08:16 PT (Matt's design principles, relayed and specified by the Dipper
analyst) and the 08:18 correction (Matt's example is a ~5 h dip every
~190 d). It replaces revision 1's fix (the sibling-outlier decline, "V2"),
which did not meet rule 1 or rule 2. Revision 1's diagnosis still stands
and is kept below as Appendix A, unchanged.

All work was read-only and offline: nice'd, one process at a time, cached
data only, 0 network connects. Nothing was written to results/, data/,
the ledger or any star JSON.

**Fix branch:** `item77-duration-merge` at a145bd6f5 (rev 2.1; rev 2 was 574ffa1ae), pushed, NOT
deployed and NOT merged. Deploying needs a ruling and an RN 83 window
(section 7).

## Revision 2.1 (2026-12-23 ~17:00 PT): ruling 1'(b), the shared input

**Ruled (ANALYST_RULINGS 16:40, RN 115 1'(b)):** duration and rotation count as two indicators only if the rotation test uses no duration, span or merge output. If it does, the pair counts as ONE.

**Answer: rotation DOES read duration-, span- and merge-derived inputs, in both closers.** So under rule 2 the pair now counts as ONE.

- **B: `workup.rotation_test_loose`** (the battery's rotation vote) reads four such inputs:
  1. Its event times are the MERGED structures' `t_min`, which is a merge output.
  2. Its windowed-Prot branch gates `supports-activity` on the median merged `dur_h` over Prot (`ROTATION_DUR_FRAC_ACTIVITY`).
  3. Its matched-period branch gates on `vetting.rotation_phase_test`'s `dur_frac_of_period`. That is the median per-event 0.2%-deficit SPAN over the matched period.
  4. It takes the duration test's own verdict (`duration_verdict`) to decide `supports-real`.
- **F: the survey-time `auto_vetting.rotation_phase` flag** comes from the same `vetting.rotation_phase_test`, gated on `dur_frac_of_period` (span-derived duration).

**What changed on the branch** (commit a145bd6f5, on top of 574ffa1ae; still NOT deployed or merged):

- **`workup.py`:** added `SHARED_INPUT_GROUPS = ({duration, rotation},)` and `independent_indicators(tests)`, which collapses each group to one. `aggregate`'s rule 2 now counts INDEPENDENT indicators, not distinct test names, and its escalation reason says when duration + rotation were collapsed. A family of 12 or more events now needs duration or rotation PLUS raw-truth, flare-artifact or flare-shape, or two of those three.
- **`pixelvet.py`:** F's only two light-curve indicators are exactly that pair. So on a family of 12 or more events, F now declines EVERY LC flag to the battery, whether one flag fired or both. Before, it declined only when a single flag fired.
- **Tests:** `tests/test_item77_rules.py` adds R2.1 1–5 (B) and R2.1 F (two-flag case plus controls), and the old R2 control 3 ("duration + rotation closes a 30-event family") is inverted to R2.1 1.
  - main: exit 1, 22 FAIL / 28 ok;
  - branch at rev 2: exit 1, 3 FAIL, exactly the new R2.1 1, R2.1 5 and R2.1 F;
  - branch at rev 2.1: exit 0, 50 ok.
  - Outputs are in scratchpad/item77/v21_test_{main,rev2,branch}.txt.
  - The full suite was not re-run here; Code runs it in the deploy window.

**Recounted cost, on the CURRENT 556 held rows** (dry66 after survey_v36; read-only; rule 1 re-measured from cached light curves on all 102 periodic battery rows, 0 network; scratchpad/item77/held_cost_v21_merged.json):

| Path | Closures now | No longer close with rev 2.1 | Split |
|---|---|---|---|
| B (battery) | 233 | **36** (28 k2-orphan, 8 tess-mdwarf) | rule 1 only 16 · rule 2 only 11 · either 3 · only both together 6 |
| F (fast path) | 303 | **122** leave F for the battery (111 tess-mdwarf, 11 k2-orphan) | every F closure with ≥ 12 events; all have the duration flag alone, so rev 2.1 adds none on today's rows |
| off-target (pixel) | 20 | 0 | not touched |

- **At least 378 of the 556 still close.**
- **What 2.1 itself moved, against rev 2 on the same rows:** 2 battery rows, TIC 353011409 (survey_v24) and TIC 25200252 (survey_v32). Both closed on duration + rotation alone and now escalate.
- **The rest of the growth since the 532 count is the 3 new batches** (survey_v35, k2_survey_v43, survey_v36). Their 8 new battery closures all still close; their new F rows are counted above.
- The 122 F rows still need the battery run on them between batches (RN 115 point 2) before the true escalation count is known.

**Re-run policy with 2.1:** the 2 rows above are already inside the ruled re-run set (the 225 → now 233 battery-held rows, and the 117 → now 122 F rows with 12 or more events).

## The requirements, one by one

| Matt's rule (08:16 / 08:18) | Met? | How | Test |
|---|---|---|---|
| 1. No mixing dips with spots: measure the duration on one ephemeris's events, and discard a merged value more than ~1.5x the per-event one, so the vote does not count | **Met, for periodic families** | New per-structure field `dur_h_event` in `merge_events`. It uses the SAME 0.998 threshold as `dur_h`, but is smoothed with strict contiguity and no 0.3 d chaining, so the only difference between the two numbers is the chaining. If `dur_h > 1.5 x dur_h_event`, a supports-activity reading is declined ("reported, not counted"). It applies where an ephemeris exists (F106 selection, at least 2 epochs). Orphans are unchanged; see 3.3. | R1a, R1b (trials 38 and 27), R1 controls 1-5 |
| 2. A repeating short-period transit is not dismissed on one vote: with at least 12 events on one ephemeris, closing needs at least two independent discriminating indicators, otherwise it escalates | **Met, in B and in F** | B: `workup.aggregate(votes, n_events=)` escalates any auto-dispose that has fewer than 2 DISTINCT strong tests (STRONG_TESTS) voting to close. That covers every closing branch, including a decisive flare-artifact alone. F: `pixelvet.activity_auto_disposition(..., n_events=)` declines when its one LC indicator is the only one. The pixel arm is not counted as an indicator. The event count has one home, `workup.family_events(res)`. | R2a (trials 38 and 27, rule 2 alone), R2 controls 1-6, R2 F x3 |
| 3. Long-period, few-transit signals stay held by the 13:55 guard | **Unchanged, as ruled** | The guard is not in `dipper/`. It lives in the tier-3 harness and 78c's guarded closer, which is undeployed. Rule 2 does not reach below 12 events, so for those stars **the guard is the only protection.** Section 3.4 shows a real case (KOI-5715.01's shape) where that matters. | rule 4 (ii) |
| 4 (i). Trial 38's replay closes today and does not close with the fix | **Met** | Full replay through tier3's machinery under each tree: main auto-disposes, the fix escalates. Rule 1 alone and rule 2 alone each stop it. | v2_replay_main/fix.json; R1b, R2a |
| 4 (ii). A synthetic 2-3-dip ~5 h case at P ~190 d never auto-closes | **Met on a quiet star; NOT met on an active host** | On a quiet star it already holds on main, through the physics and not the guard: 5 h is 0.58x the 7.7 h ceiling for a K dwarf at 190 d, so duration votes supports-real. Injected into two REAL active tier-3 hosts, the planet is never found as its own family, and the star is closed as the host's activity. Main closes 4 of 4 trials, the fix 1 of 4. Neither rule, nor the guard, can see this (section 4.2). | rule 4 (ii) x8; v2_synth_*.json |
| 4 (iii). The fix still closes the clear real activity rows; state what it no longer closes | **Met; the cost is stated** | 34 of the 225 battery closures stop: 28 k2-orphan, 6 tess-mdwarf. 117 of the 288 fast-path closures (107 tess-mdwarf, 10 k2-orphan) leave F and go to the battery, whose outcome is not measurable from stored data. At least 381 of the 532 held rows still close. | section 5 |
| 5. A fresh pre-registration (new seeds, the same 6 hosts, plus the 502-trial measurement), bar 1 unchanged | **Not this brief** | It is Code's next step under RN 114 (c) and RN 115, after the ruling on this fix. The ITEM 78/79 known-answer cases join it (section 8). | — |

## 3. What changed on the branch

Revision 2 **replaces** V2. It does not extend it. The sibling-outlier
decline, its two constants and its test are removed (the diff is in the
branch history at 92ba8ea6c). Rule 1 catches the same two trials directly,
on the quantity Matt named, so keeping V2 too would leave two rules
answering one question.

Three files under `dipper/` change, plus a test and a fixture:

- `dipper/workup.py`:
  - `merge_events` gains `dur_h_event`. The 0.998 threshold joins the
    existing smoothed strict-contiguity loop beside 0.9985 and 0.999.
  - `_true_duration_test` gains the rule 1 decline.
  - `aggregate(votes, n_events=None)` becomes a wrapper. The old body is
    now `_aggregate`, and rule 2 is applied once, to its result.
  - `family_events(res)` is the one home for the event count. The
    battery's `sig_epochs` now reads it too.
  - New constants: `MERGE_INFLATION_MAX = 1.5`,
    `REPEATING_MIN_EVENTS = 12`, `CLOSING_VERDICTS`.
  - The duration calibration moves to **v6**.
  - `compute_battery`, and the dossier's outcome re-derivation, pass
    `n_events`.
- `dipper/pixelvet.py`: `activity_auto_disposition(..., n_events=None)`
  applies rule 2, and `vet()` passes `family_events(res)`.
- `dipper/checkpoint.py`: the corpus replay passes `n_events` to both
  paths, so the P8 tally measures what production now does.
- `tests/test_item77_rules.py`, plus `tests/fixtures/item77_rules.json`,
  which holds trial 38's binned flux over ±2.5 d of the voted structure
  and both trials' per-event spans. `tests/test_item77_sibling_outlier.py`
  is deleted.

### 3.1 Rule 1 in one paragraph

`dur_h` is the merged 0.998 span, with low bins up to 7.2 h apart chained
into one group. `dur_h_event` is the same event at the same threshold,
after a 5-bin running median, with strict 0.05 d contiguity around its
deepest point. This is how `dur_h_mid` and `dur_h_broad` have always been
measured.

When `dur_h > 1.5 x dur_h_event`, the merged value is discarded. A
supports-activity reading becomes `inconclusive`, `counts: False`,
`decline: measurement-inadequate`. It is still reported: `value` keeps the
ratio, and `merged_h`, `event_h` and `event_ratio` are recorded.

| Trial | Merged span | Per-event span |
|---|---|---|
| 38 | 15.7 h | 4.4 h |
| 27 | 7.8 h | 2.9 h |

The other 14 structures of those two trials are unchanged: their merged
and per-event spans are equal.

**One-directional.** A supports-real or marginal reading is left alone,
because chaining only lengthens a span, and declining a supports-real
vote would silently drop its block (F104/F106).

**Decline reason.** Matt wrote "the vote is not-discriminating". The
branch uses the registered `measurement-inadequate`, because that is the
accurate one: the merged measurement is unusable, not ambiguous between
hypotheses. Both are "reported, not counted", and `aggregate` treats
them identically. One word changes it if the ruling prefers the other.

**Not a box/trapezoid fit, stated plainly.** Matt allowed "a per-event
box/trapezoid fit, or the folded profile". `dur_h_event` is neither.
It is the event's own contiguous profile, at the threshold `dur_h`
uses.

- **Why not a box fit:** a local box fit's duration depends on how much
  baseline the fit window includes, and that is a new free parameter.
- **Why not the folded profile:** it fails on exactly the stars this
  battery exists for. Spot dips that are not phase-coherent with the BLS
  period smear out in a fold, so the folded duration would read near
  zero, and rule 1 would decline nearly every real activity duration
  vote.
- **Caveat:** on trial 38 the per-event span (4.4 h) still includes the
  ramp contiguous with the transit, so it is 2.15x the ceiling. Rule 1
  only DISCARDS the merged value; it never votes with the per-event one.

### 3.2 Rule 2 in one paragraph

**In B.** After `_aggregate` decides auto-dispose, if
`n_events >= 12` and fewer than 2 distinct STRONG_TESTS (duration,
rotation, raw-truth, flare-artifact, flare-shape) cast a counted
supports-activity or supports-artifact vote, the outcome becomes
**escalate**. The reason line names the one indicator and the family
size.

- The indicators are counted over ALL votes, not just `deciding`. The
  decisive-flare branch returns only the flare vote as `deciding`, and
  the first draft missed a raw-truth vote beside it. The test caught it
  (R2 5).
- The same test twice is one indicator.
- Weak tests (diffuseness, secondary, recurrence) never count.

**In F.** The fast path has exactly two light-curve indicators
(folded-FWHM duration, rotation-phasing). With `n_events >= 12` and only
one of them, it declines and records why, and the star goes to the
battery. The pixel arm (on-target, diffuse) is NOT counted as a second
indicator: a real transit on the target produces the same pixels, and
`classify` says so in its own disposition line.

**Default.** `n_events=None` keeps today's behaviour, the same
conservative-default convention as `sig_epochs=0`. Every production
caller passes it.

**Independence, a stated limit.** The rule counts distinct TESTS. Of the
strong tests, rotation is not fully independent of duration:
`rotation_test_loose` receives the duration verdict and uses the merged
spans' median for its spot-length criterion. This revision counts
duration + rotation as two indicators. If the ruling wants them to count
as one, it is a one-line grouping. The cost would rise by the rows that
close on exactly that pair; 4 of them are named in section 5.

### 3.3 Scope: why rule 1 is periodic-only

Rule 1 asks for the duration "on the events of ONE ephemeris". An orphan
has no ephemeris, so the branch applies the rule where F106's selection
applies (at least 2 epochs) and leaves orphan/longest exactly as it was.

The other reading, applying it to orphans as well, would also decline
the chained multi-day structures that orphan activity stars are found by
(F42). Its cost is not measured here. The ruling may want it priced
before choosing.

### 3.4 A finding for rule 3: Matt's own example is exposed below 12 events

**KOI-5715.01** (P 189.96 d, T14 12.46 h, host ~0.64 R_sun K dwarf;
ITEM 78 b) has ~3–8 transits, depending on the data span, so rule 2
never reaches it.

| T14 | Ceiling | Ratio | Duration vote |
|---|---|---|---|
| 12.46 h | 7.71 h (R 0.64, M 0.65) | 1.62x | **supports-activity** (cut 1.5x) |
| 20.5 h (Holczer 2016) | 7.71 h | 2.66x | **supports-activity** |

That reading needs only one more strong activity-or-artifact vote and no
supports-real vote for the battery to auto-dispose it. In today's
production chain that becomes "auto-closed-pending" for Matt. The ONLY
thing that would stop a guarded closer from acting on it is the 13:55
guard (P > 80 d). Rule 3 is therefore load-bearing, not belt-and-braces.
ITEM 78's real-data run on KIC 9832379 will show which votes actually
fire.

## 4. Tests and replays, both ways

### 4.1 `tests/test_item77_rules.py` (fail-first)

The test runs against main's code through a copy of the test with a
symlinked `dipper/`; the copy is not in the repo. Outputs are in
scratchpad/item77/ as `v2_test_before_fix.txt` and
`v2_test_after_fix.txt`.

| Tree | Exit | Result |
|---|---|---|
| main | **1** | **15 FAIL** |
| branch | **0** | **42 ok, 0 FAIL** |

What fails on main:

- R1a: there is no `dur_h_event`.
- R1b: both trials still vote supports-activity, and trial 38 still
  auto-disposes.
- R2a: trials 38 and 27 under rule 2 alone. `aggregate` has no
  `n_events` on main.
- R2 2-6 and R2 F.

On the branch, the controls show what must not move:

- consistent long spans still vote activity;
- exactly 1.5x still votes;
- orphan/longest is untouched;
- an inflated supports-real reading keeps its block;
- a pre-fix stored structure is not declined;
- 11 events, or no `n_events`, closes as today;
- two strong tests close;
- the same test twice counts as one.

### 4.2 Full replays through the tier-3 machinery (rule 4 (i) and (ii))

`replay_v2.py` loads either tree's `dipper` before tier3, so the only
harness change is passing `n_events` to F, as `pixelvet.vet` does.
Offline, 0 network connects.

**Trial 38** (`v2_replay_main.json` / `v2_replay_fix.json`):

| Tree | B | Duration vote |
|---|---|---|
| main | **auto-dispose** | supports-activity 7.68 |
| fix | **escalate** | declined (15.7 h merged vs 4.4 h per event), "no test both discriminates here and ran adequately" |

F does not close in either tree.

**Trial 27:**

| Tree | B | Duration vote |
|---|---|---|
| main | escalate (raw-truth needs-review) | supports-activity 4.6 |
| fix | escalate | declined (7.8 h merged vs 2.9 h per event) |

**Rule 4 (ii), quiet synthetic (unit test).** 2 or 3 dips of 5 h at
P 190 d on a K dwarf:

- the merged span is 4.5 h, against a 7.7 h ceiling;
- duration votes **supports-real** (0.58x);
- neither closer acts, on main or the fix.

On a quiet star it already holds on main, through the physics and not
through the guard.

**Rule 4 (ii) on two REAL active hosts (FINDING, NOT MET).** This
injected the same ~5 h / 190 d box (depth 0.6%, 2–3 transits in data)
into tier-3 hosts H4 (TIC 288344202) and H5 (TIC 359313701), 4 trials
(`v2_synth_main.json` / `v2_synth_fix.json`). **Neither host's search
finds the 190 d planet as a family.** The closers see the HOST's own
short-period activity family:

| Host | Activity family seen | 13:55 guard |
|---|---|---|
| H4 | P 1.306 d, 441 epochs | "allowed" |
| H5 | P 1.803 d, 329 epochs | "allowed" |

| Trial | Main | Fix |
|---|---|---|
| H4, first | F closes; B auto-disposes on duration + rotation | F declines (rule 2: one indicator over 441 events); **B still auto-disposes** (two indicators) |
| H4, second | F closes; B escalates (a truncated structure) | F declines; B escalates |
| H5, both | F closes; B escalates (flare-artifact needs-review) | F declines; B escalates |

So on main the star, and with it the injected long-period planet, is
closed in 4 of 4 trials. With the fix it is closed in 1 of 4, by a
battery that is right about the host's activity and blind to the
planet.

- **This is star-level hiding, not a wrong vote.** Neither rule 1 nor
  rule 2 can catch it, and the 13:55 guard does not either, because the
  guard reads the period the closers saw (1.3 d).
- **The case Matt described:** on an active host, a planet the search
  never separated from the activity disappears inside a correct activity
  closure. EPIC 246494296 is the standing reminder.
- **What would catch it** is a rule that an activity closure may not
  dispose events that are not members of the closed family. It would
  need a per-event membership test and its own pricing. It is not on
  this branch, and the ruling should say whether it becomes its own item.
- tier-3 bar 1 would not score this as a FAIL (the closed period is not
  the injected one), so (c) and the fresh pre-registration should add a
  star-level count: an injected planet present on a star that is
  auto-closed, whatever period was closed.

## 5. Cost on the real held rows (rule 4 (iii))

Held means dry66 ACCEPT in k2-orphan or tess-mdwarf: 532 rows.

| Path | Rows |
|---|---|
| B (battery auto-dispose) | 225 |
| F (fast-path auto-disposition) | 288 |
| Pixel off-target verdicts | 19 |

The 19 off-target verdicts are a blend claim, not an activity closure, so
neither rule touches them.

**How it was measured.** `held_cost_v2.py` re-cast each stored battery
block read-only: the duration vote from the stored structures (with the
ceiling pinned to the stored value), then re-aggregation with the other
stored votes, with and without `n_events`. F was re-run on the stored
auto-vet block and pixel events.

Stored structures predate `dur_h_event`, so rule 1 first used
`dur_h_mid` as a proxy. Then **all 98 periodic battery rows** (the only
rows rule 1 can touch) were re-measured from the CACHED light curves by
`held_cost_v2_verify.py`. It rebuilt bt/bf exactly as `compute_battery`
does, then ran the branch's `merge_events` on the same event basis.

- The stored `dur_h` reproduced on 98/98 rows, every structure.
- The proxy disagreed on 2 duration declines and 1 outcome. The numbers
  below use the re-measured values.
- 0 network connects.

### B: 34 of 225 stop closing, and all of them escalate

| Campaign | Rule 1 alone | Rule 2 alone | Either rule alone | Only the two together | Total |
|---|---|---|---|---|---|
| k2-orphan | 15 | 5 | 1 | 7 | **28** |
| tess-mdwarf | 1 | 2 | 2 | 1 | **6** |
| **Total** | 16 | 7 | 3 | 8 | **34** |

"Only the two together" means rule 1 removes the duration vote, which
leaves one strong indicator on a family of 12 or more, so rule 2 then
escalates it.

Rule 1 declines the duration vote on 62 battery rows (55 k2-orphan,
7 tess-mdwarf). 35 of them still close on other strong votes.

**191 of the 225 battery closures still close.**

Named examples:

| Group | Star | Run | Events | What happens |
|---|---|---|---|---|
| Rule 1 alone | TIC 290183777 | survey_v19 | 2 | 38.4 h merged vs 3.8 h per event; duration + diffuseness only |
| Rule 1 alone | EPIC 201566722 | k2_survey_v16 | 2 | 11.8 vs 6.9 h; duration alone |
| Rule 1 alone | EPIC 205931660 | k2_survey_v17 | 11 | 8.8 vs 2.9 h |
| Rule 2 alone | TIC 146559012 | survey_v27 | 49 | duration + diffuseness |
| Rule 2 alone | TIC 115980439 | survey_v31 | 57 | duration + diffuseness |
| Rule 2 alone | EPIC 206480132 | k2_survey_v17 | 14 | duration alone |
| Together | TIC 156067195 | survey_v27 | 16 | duration + rotation; 34.6 vs 16.3 h |
| Together | EPIC 213870204 | k2_survey_v18 | 17 | duration + rotation; 57.9 vs 16.2 h |
| Together | EPIC 247239471 | k2_survey_v19 | 18 | raw-truth + duration; 41.7 vs 5.4 h |

The first two "together" rows close on exactly the duration + rotation
pair from 3.2. If the ruling counted those two tests as one indicator,
2 more held rows (12 or more events, closing on exactly that pair) would
also stop closing.

Rule 2's literal reading also stops a decisive flare-artifact closing a
large family alone. One row is among the 34 for that reason:
EPIC 245933951, 12 events, flare-artifact only.

Three tess-mdwarf rows whose `deciding` list shows only flare-artifact
still close, because a second strong test beside it also votes to close.
Those rows are TIC 230200897 (53 events), TIC 112603237 (53) and
TIC 7647775 (48). The decisive branch reports only the flare vote, and
rule 2 counts every vote.

Matt's words were "no single vote (duration or any other)". If the ruling
wants a decisive mechanism to keep its override, that is one line.

### F: 117 of 288 leave the fast path

| Campaign | Rows |
|---|---|
| tess-mdwarf | 107 |
| k2-orphan | 10 |

That is **every** F closure with 12 or more events (117 of 117). Each
closed on the duration arm alone (folded FWHM at least 1.5x), with no
rotation-phasing. The families are short-period and large: median 35
events, range 12–669. The largest are:

- TIC 233068870 (669; also tier-3 host H3);
- TIC 288344202 (442; H4);
- TIC 406857100 (412);
- TIC 359313701 (329; H5).

**What happens to them next is NOT measured.** Under rule 2 they go to
the battery, which may close them with two indicators or escalate them.
None of the 117 has a stored battery block, because F closed them first.
Pricing it means running the battery on 117 stars. That is minutes each
from cached data, which is too heavy beside a live batch, so it was not
done. **117 is the upper bound on new escalations from F, and 0 is the
lower bound.** Code can price it between batches before deploying.

**Summary.** At most **151 of 532** held rows (34 + 117) would stop
auto-closing, and at least 34. Every one of them escalates to a person,
and none is reopened as a planet claim. **At least 381 still close**:
191 B, 171 F, plus the 19 off-target verdicts.

## 6. F under rule 2

**Yes, F could close a family of 12 or more on one indicator, and today
it does so 117 times among the held rows.**

The fast path fires on one light-curve flag (duration at least 1.5x the
ceiling, or rotation-phasing) plus on-target diffuse pixels. The pixels
are not a discriminating activity indicator: a real transit on the
target looks the same, and `classify` says so in the disposition it
prints. So rule 2 applies, and the branch applies it there.

Revision 1's finding still stands: F has no merged-span path that fails
the way B's did (Appendix A §6). Its duration is a folded FWHM, and its
rotation arm takes a median over events.

## 7. Deploy notes

**Deploying needs a ruling and an RN 83 window:**

- a Code-placed STOP;
- the full suite with 0 failed;
- `dipper checkpoint` passing;
- the launch gate.

Before deploying, three more things:

- **workup is in `checkpoint.TRUTH_FINGERPRINT_MODULES`**, and so are
  pixelvet and checkpoint. A deploy changes the truth key, so the launch
  gate's baseline 36d8c5365648 no longer applies. The gate must be re-run
  to a new key in the same window, which makes this a longer window than
  the A + D deploy.
- **The duration calibration moves to v6**, so `workup.stale_tests` will
  flag every stored battery's duration vote as stale. That is intended: a
  content change must not hide behind an unchanged version. The ruling
  should say whether the battery rows are re-run after deploy.
- **The 117 F rows** need the battery run on them, or an explicit
  decision to leave them held as they are. 78c accepts nothing either way.

**Full suite on the branch:**

**208 test files on the branch worktree: 198 passed, 10 failed.**

For a like-for-like baseline, the suite also ran on a clean main worktree
at the branch's base, bc2754db6: **207 files, 202 passed, 5 failed.**

**The same 5 fail in both.** These are environmental: a worktree lacks
the live untracked `results/coverage.csv` and `results/public/`.

- test_at_one_home
- test_bf_paste_ready
- test_bs_validation_batch
- test_ev_surveyloop
- test_f116_validation

**The 5 extra on the branch all trace to ONE cause: the truth key
changed.** workup, pixelvet and checkpoint are fingerprinted, and no
gate result exists yet for the new key 28b88ebf4d3c.

- **test_fi_turns, test_fk_disk_line, test_rn66_retry:** the survey
  loop's launch gate refuses with "no truth-gate result for the code on
  disk (28b88ebf4d3c)". It is meant to.
- **test_ew_phone, test_fg_board:** they fail at 320 px only.
  - **Why:** the page now carries the BLOCKING "Truth gate not run for
    the code on disk" notice, expanded by default. Its unbreakable
    command string widens the page to 370 px. Rendering the same
    coverage.csv with each tree, that notice is the only difference
    between the two pages. fg_board passes again on main when re-run.
  - **A latent layout defect, worth its own small fix:** that notice
    overflows a phone whenever it shows.

All 5 should clear once the gate is re-run in the deploy window. **The
suite must then be re-run on main** for RN 83's 0-failed bar, which this
worktree run cannot certify.

The suite runs also rewrote tracked `results/` and scratchpad files
INSIDE the two worktrees only. None of that was committed, and the main
checkout was not touched.

Code will not deploy, merge or apply this without that ruling. 78c's
pause and its pile are Matt's by name.

## 8. ITEM 78 / 79 known-answer cases (queued, not run here)

The 9 named stars are queued for Code to run between batches. Some need
a one-time light-curve fetch under normal MAST pacing, and there was no
network in this pass.

- Kepler-1658 b, KIC 3861595 (KOI-4.01)
- KOI-5715.01, KIC 9832379
- Kepler-108 c (still to be verified against the Exoplanet Archive)
- Kepler-1649 c, KIC 6444896
- Kepler-90, KIC 11442793
- Kepler-80, KIC 4852528
- Kepler-160 / KOI-456.04, KIC 7269974
- PH1 / Kepler-64, KIC 4862625
- KOI-5, KIC 8554498

**Monotonicity check, done by Code before this pass:** none of the 9
stars carries an auto-closed or fp-resolved verdict in our records.
Kepler-90, -80 and -160 appear only in kepler_ttv, as null. The rest were
never surveyed. So none is a case for Matt.

Each joins the fresh pre-registration's named cases (rule 5) as a planet
twin. KOI-5715.01 (3.4) and KOI-456.04 are the two that test rule 3
directly.

## 9. Recommendation

1. **Approve rules 1 and 2 as implemented on the branch**, with three
   choices for the ruling to state. Code's recommendation is in each
   case:
   - **Duration + rotation count as two indicators** (as built). The
     alternative costs at least 2 more held rows. Revisit with (c)'s
     numbers.
   - **A decisive flare-artifact does NOT override rule 2** (Matt's
     literal "any other"). This costs 1 held row (EPIC 245933951).
   - **Rule 1 stays periodic-only** (as built). Price the orphan scope
     separately if it is wanted.
2. **Before any deploy, run the battery between batches on the 117 F
   rows rule 2 releases**, so the real cost replaces the 0–117 bound.
3. **Open a new item for star-level hiding** (section 4.2): an activity
   closure must not silently dispose dips that are not members of the
   closed family. It is the one way Matt's own example still disappears
   with this fix. Also add a star-level count to (c) and to the fresh
   pre-registration: any injected planet on a star that auto-closes,
   whatever period was closed.
4. **Then RN 114 (c)**, with the fix NOT applied, as ruled. After it, the
   fresh pre-registration with new seeds, the 6 hosts, the ITEM 78/79
   planet twins, and bar 1 unchanged.
5. **Deploy only in an RN 83 window**, with a new launch-gate key and the
   re-run policy stated.

---

## Appendix A: revision 1, kept verbatim

Revision 1 is below exactly as delivered (main ade265641). Its
diagnosis (sections 1, 2 and 6) still stands. Its fix (sections 3-5
and 7, the sibling-outlier decline "V2") is SUPERSEDED by revision 2
above, and V2 is no longer on the branch.

## BRIEF item 77: why the workup battery closed tier-3 trial 38, and the fix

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

### 1. What made the 15.7 h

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

### 2. The other 12 candidacy trials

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

### 3. The fix, and why this one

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

### 4. The test (fail-first)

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

### 5. Cost on the real held rows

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

### 6. Does F have an analogous merged-duration path?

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

### 7. Recommendation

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
