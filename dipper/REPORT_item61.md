# REPORT — item 61: Mini truth gate failed on KIC 3729724

Code session, 2026-11-22. Read-only for the board: no record, coverage row,
catalogue, gate RESULT or fingerprinted module was written. All runs
were offline (the gate's own socket counter read 0 connects every time).
They wrote only under `scratchpad/item61/`. The survey loop stayed
stopped on both machines (STOP_SURVEY present on both), and nothing
touched MAST.

## Answer in one paragraph

**The chips agree. The board moved.** KIC 3729724's decision path gives
byte-identical records on the MacBook (x86_64) and the Mini (arm64). It
was re-run today on both machines through `checkpoint._gate_one`, the
gate's own per-star call. The two records match on 1232 of 1232 leaves;
the only difference is the timestamp `stellar.as_of`.

**The MacBook no longer reproduces "candidate" either.** Today it returns
`null`, exactly as the Mini does.

The first stage that differs between the passing gate (MacBook,
2026-11-18 00:59) and the failing one (Mini, 2026-11-22 00:02) is the
**shared-ephemeris check**. It reads the live board catalogue
`results/shared_ephemerides.json`, which is **not in the gate key**:

- Between the two runs, kepler_survey_v32 added **KIC 3540492**
  (P 491.82184 d, t0 BKJD 231.5318).
- That made it the third OTHER star sharing KIC 3729724's ephemeris
  (P 492.3238 d, t0 BKJD 231.39715).
- `SHARED_EPHEMERIS_K = 3` → the primary is refused → the decider has no
  admitted winner → `null`.

The size of the divergence is one star: 2 → 3 other sharers, which
crosses K = 3 exactly.

## 1. What was run

| run | machine | catalogue read | gate fields | secs | net |
|---|---|---|---|---|---|
| `scratchpad/item61/macbook` | MacBook, x86_64, macOS 26.5.2 | live `71c5fd9e192dbe85` (built 11-21 17:05, 3532 stars) | **null** | 245.9 | 0 |
| `scratchpad/item61/mini` | Mini, arm64, macOS 27.2.1 | live `71c5fd9e192dbe85` (Mini copy, same hash) | **null** | 88.1 | 0 |
| gate 11-18 00:59 (MacBook, `results/gate/c8e3e313ef20`) | x86_64 | `a1ee34dce8537006` (built 11-17 06:59, 3283 stars) | candidate, 0 diff/192 | — | 0 |
| gate 11-22 00:02 (Mini, Mini's `results/gate/c8e3e313ef20`) | arm64 | `71c5fd9e192dbe85` | null, 4 diff/192 (all KIC 3729724) | — | 0 |

Both machines ran the same key, `c8e3e313ef20`. The two passing gates
(4128cd0c2bf3 and c8e3e313ef20, both on the MacBook) recorded
`shared_ephemeris.checked = clear, n_other 2` (KIC 9711850,
KIC 10800931). Both of today's runs recorded `refused, n_other 3` (the
same two plus KIC 3540492).

**Environment** (`env.json` on each machine):

| | MacBook | Mini |
|---|---|---|
| Python | 3.9.6 | 3.9.6 |
| numpy / scipy / astropy | 1.26.4 / 1.13.1 / 6.0.1 | same |
| lightkurve / numba / matplotlib | 2.6.0 / 0.60.0 / 3.9.4 | same |
| BLAS | openblas64 | openblas64 |
| numpy CPU baseline | SSE, SSE2, SSE3 | NEON, NEON_FP16, NEON_VFPV4, ASIMD |
| thread env vars | none set | none set |

There is no numba or fastmath anywhere in `dipper/`. Every intermediate
the decider uses came out identical on both machines:

| intermediate | value |
|---|---|
| BLS | P 492.32380 d, power 1199.47, t0 BKJD 231.39715 |
| periodogram grid | 129,796 periods |
| ephemeris_corroboration | mes 20.08, mes_epoch **18.53**, 2 of 5 predicted epochs covered |
| decider threshold | mes_epoch ≥ 11.04 |
| duo pair_z | **16.10** (threshold ≥ 11.16), 2 of 30 rungs live (984.73 / 492.37 d) |

**Every score is far above its threshold on both machines. The only
gate that changed state is the catalogue count.**

## 2. Proof the migration is clean — pinned-catalogue gate

The truth gate's own per-star call and its own `compare()` against the
committed baselines (`scratchpad/item61/pinned_gate.py`). The shared-
ephemeris lookup was pointed at a frozen copy of the catalogue the
passing gate read: `git show b68e00e2:results/shared_ephemerides.json`,
`a1ee34dce8537006`, built 11-17 06:59, 3283 stars. `build_catalogue` was
disabled inside the workers. The hash each worker READ is taken both
from `ephemcat.load().meta` and from the record's own
`shared_ephemeris.catalogue` block, so the pin is evidenced and not
assumed.

| machine | stars | compared | differences | errors | catalogue read (every worker + every record) | net | secs |
|---|---|---|---|---|---|---|---|
| Mini (arm64, 7 workers) | 192 | 192 | **0** | 0 | `a1ee34dce8537006` only | 0 | 3500 |
| MacBook (x86_64, 11 workers) | 192 | 192 | **0** | 0 | `a1ee34dce8537006` only | 0 | 7268 |

**Pinned to the board state the baseline was taken against, both machines
pass the full gate: 192/192, 0 differences.** The red gate is entirely the
unpinned catalogue.

### 2a. The 11-18 "PASS" was itself a race against the same catalogue

The 11-18 gate's own records (`results/gate/c8e3e313ef20/*/records.jsonl`)
were read under two different catalogues:

| catalogue | built | stars that read it |
|---|---|---|
| `a1ee34dce8537006` | 11-17 06:59 | 123 |
| `72a51c3140e52a93` | 11-18 00:15, mid-gate | 69 |

`72a51c3140e52a93` (committed in 1c71cdd8) ALREADY lists KIC 3540492
as a sharer: `others()` gives [3540492, 9711850, 10800931], so it would
refuse. KIC 3729724 read `a1ee` only because shard 1 reached it before
the rebuild. If it had run 20 minutes later, the MacBook would have
failed the 11-18 gate the same way.

**The pass and the fail are the same code reading two different board
states. The gate has been non-hermetic in time, not just across
machines.**

### 2b. The two chips are NOT bit-identical — no gate field moved

KIC 3729724 itself is byte-identical across the chips (section 1). Over
all 192 pinned records, however, MacBook vs Mini differ in 2,895 of
271,452 leaves. Every star differs in `stellar.as_of`; the real
differences are on a subset.

The same-chip control is clean. MacBook pinned (11-22) vs the MacBook's
own 11-18 gate records shows **zero** numeric differences; the only
differences are catalogue metadata (path, and the 69-star rebuild
above). So the remaining differences are chip-to-chip, not run-to-run.

**First divergent stage: the BLS periodogram's float summation**
(SSE3 vs NEON code paths):

| field | stars identical / 192 | differences |
|---|---|---|
| `bls_full.power` | 142 | 50 differ, relative size 4e-16 median, 1.6e-9 max (last-bit) |
| `bls_full.depth` | 142 | 50 differ, last-bit |
| `bls_full.period` | 189 | 3 moved |
| `bls_resid.period` | 185 | 6 moved |

The three moved `bls_full` periods are near-tied peaks where a last-bit
power difference flips the argmax:

| star | MacBook | Mini |
|---|---|---|
| KIC 5780304 | 430.806 d | 360.595 d |
| KIC 8223328 | 373.4166 d | 373.3975 d |
| KIC 9540243 | 732.5168 d | 732.5544 d |

A flipped peak then cascades into a different nominee set, duo ladder
and odd/even blocks for that star.

**Gate-field impact: none.** Every decider statistic that differs stays
on the same side of its threshold:

| star | statistic | MacBook | Mini | threshold | closest margin |
|---|---|---|---|---|---|
| KIC 7303287 | pair_z | 9.83 | 10.01 | 11.16 | **1.15** |
| KIC 8223328 | mes_epoch | 3.57 | 3.40 | 11.04 | 7.47 |
| KIC 5780304 | pair_z | 2.16 | -1.89 | 11.16 | 9.00 |

Some prose fields differ too (8 `residual_refused` strings, 5
`duration_veto` booleans inside nominee blocks); none of them is a gate
field.

So the migration passes today, but cross-chip agreement rests on
near-ties landing on the same side. It does not rest on the arithmetic
being identical. The thinnest margin seen is KIC 7303287's
pair_z = 1.15 below threshold.

## 3. Science: the four stars sharing ~492 d

Today's catalogue (`71c5fd9e192dbe85`): each of the four stars lists the
other three as sharers.

| star | P (d) | t0 (BKJD) | added by | ledger outcome(s) |
|---|---|---|---|---|
| KIC 3729724 | 492.3238 | 231.397 | kepler_survey_v9, regen_v1, truth_v1-v3_s1 | v9 null; regen_v1 **set-aside** |
| KIC 9711850 | 491.7717 | 231.621 | kepler_survey_v9, regen_v1 | v9 auto-closed-pending; regen_v1 fp-resolved |
| KIC 10800931 | 491.8720 | 231.501 | kepler_survey_v15, regen_v2 | null, null |
| KIC 3540492 | 491.8218 | 231.532 | kepler_survey_v32 (11-17) | null |

**Every one of them is two events, ~983.7 d apart, at the same two
moments on the focal plane:**

| | event 1 | event 2 |
|---|---|---|
| time (BKJD) | ~231.4-231.5 | ~1215.2-1215.8 |
| quarter position | Q2, ~62 d after start, ~27 d before end | Q13, ~32 d after start, ~57 d before end |

The fitted middle epoch (~723.4) falls in the Q7/Q8 gap (719.5-735.4),
which is why a 2-event pair reads as a 492 d "period".

**The four stars sit on four different CCD modules in both quarters:**

| quarter | modules (KIC 3729724 / 3540492 / 9711850 / 10800931) | channels |
|---|---|---|
| Q2 | 6 / 2 / 14 / 19 | 16 / 1 / 46 / 65 |
| Q13 | 4 / 10 / 18 / 17 | 12 / 29 / 62 / 57 |

So this is not one detector's defect. It is a spacecraft-level event,
seen focal-plane-wide. The stars' own SAP_QUALITY bits within ±0.6 d of
each event say so:

| event | flags on all four stars |
|---|---|
| Q2 ~231.4 | *Detector anomaly* (plus rolling band / collateral cosmic-ray bits on three) |
| Q13 ~1215.2 | *Earth point + Desaturation + No fine point + Zero crossing* — a downlink pointing event and its momentum dump |

lightkurve's default mask drops the flagged cadences themselves. The
thermal/pointing recovery in the cadences around them is not flagged.

**Item 58's Kepler-year door does not explain them, and correctly does
not fire.** `vetting.kepler_year_alias_test` returns `flag False` for all
four:

- P is 12.7% (ln 0.127) from the nearest alias, 1.5 × 372.5 = 558.75 d,
  far outside the 3% window.
- Neither in-coverage epoch is near a quarter edge (62 d and 32 d in).

The mechanism here is different: two dated spacecraft events plus a gap
epoch, not the yearly quarter-gap pattern. **This is the case the
shared-ephemeris rule exists for**, and the refusal is scientifically
right. The 11-17 "candidate" was "clear" only because the catalogue did
not yet hold the third sharer.

Production: no live verdict on KIC 3729724 or KIC 3540492 changes in
this item. KIC 3729724's live board row is already set-aside, and
KIC 3540492's is null. A survey re-run would leave both non-candidate,
so nothing here is a monotonic move needing Matt by name. Only the
**truth baseline's** expectation for KIC 3729724 (candidate) is now
stale against the current board.

## 4. Proposal (NOT applied) — make the truth gate hermetic

The defect is the recurring class: a gate whose answer depends on
mutable board state that is not in its key. The same code can now pass
on Tuesday and fail on Saturday. The cause is not the code changing; it
is a batch somewhere adding a star.

**Smallest fix** (fingerprinted: `checkpoint.py` + `survey.py`, via
shadow + gate on BOTH machines):

1. **Snapshot.** Add `results/gate/catalogue/<content_hash>.json`, a
   frozen copy of `shared_ephemerides.json`. Take it once, at the moment
   a baseline is re-based. Record its hash in `checkpoint.TRUTH_ARMS`
   beside the baseline path.
2. **Pin.** `_gate_worker_init` points the shared-ephemeris lookup at
   that snapshot. Do this through an explicit argument that `_gate_one`
   passes down to `survey.shared_ephemeris_refusal` (`catalogue=` /
   path); avoid a module-global patch, so production cannot be pinned by
   accident.
3. **Key.** Add the snapshot's `content_hash` to `truth_fingerprint()`'s
   components. A new snapshot then yields a new key, and the gate
   re-runs instead of silently answering differently.
4. **Refuse if missing.** If the pinned snapshot is absent, the gate
   **refuses** (could-not-run is never a pass). It does not fall back to
   the live catalogue.

Audit the other registries the gate reads, and pin each the same way,
or state in RESULT.json why it is static: `inject` maps, the KOI/known
tables, and `segment_spans`. Production (survey, next, workup) keeps
reading the live catalogue unchanged.

**Two decisions this leaves for Matt / the analyst:**

- **(a)** Pin to `a1ee34dce8537006`, the catalogue both passing gates
  read. The gate goes green immediately with no baseline change.
  Section 2 measures that.
- **(b)** Pin to today's catalogue and re-base KIC 3729724's truth
  expectation candidate → null (a 4-field baseline change, with
  provenance). That is scientifically right per section 3, but it is a
  baseline edit and needs a ruling.

Either way, the pin is what stops this happening again.

**Second, smaller proposal (NOT applied; separable; also fingerprinted):
a deterministic tie-break for periodogram peak selection.**

1. Pick the argmax over power rounded to a relative quantum. The
   quantum must sit above the observed cross-chip spread (1.6e-9 max)
   and below real peak separations. Measure it on the 3 flipped stars
   first; do not guess.
2. Among the tied peaks, take the lowest period.

That would make the 3 flipped peaks above chip-independent. It would not
make the arithmetic identical, so the gate would still compare
decisions, not bits.

**Decision for Matt:** whether cross-chip bit-equality matters at all.
The truth gate compares decisions, and decisions agree 192/192. If only
decisions matter, the tie-break is optional hardening and the hermetic
pin is the real fix. Recommended: the pin now; the tie-break only if a
gate field ever flips across chips.

Until one of these lands, **a fresh `dipper checkpoint --truth` will
fail on EVERY machine** (not just the Mini) against the current
catalogue. The MacBook's stored `results/gate/c8e3e313ef20/RESULT.json`
still says PASSED (11-18). That is a cached answer about an older board,
not today's. Surveys are paused anyway for the migration.
