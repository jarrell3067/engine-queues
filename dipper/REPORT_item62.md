# REPORT — item 62: hermetic truth gate (option (b)) + KIC 3729724 re-base

Ruled by Matt 2026-11-22 17:12 PST ("lets go option b"; REPORT_item61 §4).
Built 17:10–17:35 PST, gated 17:35–19:36 PST, on BOTH machines.

## Headline

**New gate key `189af0f19e39`** (full `189af0f19e39feb9719126c52cfed316ff66e3fbefa3f280520a1783a1948005`, identical on both machines).

| machine | arch | started | finished | result | compared | diffs | errors | network | wall | workers |
|---|---|---|---|---|---|---|---|---|---|---|
| **Mini** (primary) | arm64 | 17:35:05 | 18:31:50 | **PASS** | 192/192 (truth 113, signal-free 79) | 0 | 0 | 0 | 3403 s | 7 |
| MacBook | x86_64 | 17:35:33 | 19:35:43 | **PASS** | 192/192 (truth 113, signal-free 79) | 0 | 0 | 0 | 7207 s | 11 |

On both: all 192 records answered the shared-ephemeris rule from the pinned
catalogue `71c5fd9e192dbe85` (`catalogue.n_records_answered` = 192), and
the KIC 3729724 re-base was applied exactly once (truth arm, shard 1).
Sources: `results/gate/189af0f19e39/RESULT.json` on each machine (Mini
RESULT.json sha256 c961601c…, 11969 B; MacBook 11969 B); logs
`logs/gate_189af0f19e39_{mini_20261122_173505,macbook_20261122_173533}.log`.

**No production verdict changed.** KIC 3729724 and its three siblings
(KIC 3540492, 9711850, 10800931): every star JSON under results/ is
unmodified (mtimes 09-20 … 11-17; git clean where tracked). The gate
writes only under results/gate/ and plots/gate/.

Survey loops stayed STOPPED on both machines throughout
(scratchpad/queue/STOP_SURVEY present on both; no survey process; the
MacBook's com.dipper.surveyloop not running; nothing dipper loaded on the
Mini). No MAST calls (network_connects 0 on both gates).

## What was built (fingerprinted: checkpoint.py, survey.py; plus cli.py)

**(1) Snapshot + pin.** `results/shared_ephemerides.json` as it stood
today (content_hash 71c5fd9e192dbe85, built 2026-11-21T17:05:19, 3532
stars, 4108 entries; file sha256 24be2b77… — byte-identical on both
machines) copied byte-for-byte to
`results/gate/catalogue/71c5fd9e192dbe85.json`
(`checkpoint.snapshot_catalogue`, refuses to overwrite different bytes).
Pinned as `checkpoint.GATE_CATALOGUE` beside `TRUTH_ARMS`, with its
provenance; its hash is a new `truth_fingerprint()` component
(`"catalogue"`), so a new pin is a new gate key.

**(2) Explicit argument, no global patch.**
`survey.shared_ephemeris_refusal(..., catalogue=None)`; `analyze_star(res,
contour, catalogue=None)` resolves the catalogue ONCE per decision
(`_shared_ephemeris_init` → `_resolve_catalogue`) and threads that one
object to all four gate sites (passing blocks, `_accept_corroborated_
signals`, `_duo_shared_refused`, the bls_full dip count);
`decide_star(..., catalogue=None)` passes it down. `checkpoint._gate_one`
passes `catalogue=<snapshot path>`. Production's default (None) is the
live file, as before — `concur.py` and the survey runner are unchanged.
Side effect worth naming: production now reads the live catalogue once
per decision instead of once per gate site, so a rebuild mid-star can no
longer give one decision two answers.

**(3) Refusal, never a fallback.** `checkpoint.gate_catalogue()` proves
the snapshot is the pinned content (entries re-hashed, must equal both the
pin and the file's own content_hash) and raises `GateRefused` on a
missing, unreadable or mismatched file. `run_truth_gate` calls it (and
`gate_pins()`) BEFORE writing anything; `dipper checkpoint --truth`
prints `TRUTH GATE REFUSED: …` and exits 4. Belt and braces inside
`_gate_one`: a Kepler record whose `shared_ephemeris` block is not
`status: checked` from the pinned content_hash is an ERROR, never a match.

**(4) Every other registry the gate reads — audited, then pinned or
stated.** Measured by hooking `open`/`io.open`/`os.open` through one
`_gate_one` per arm stratum (KIC 3729724 truth non-planet, KIC 6105462
truth planet, KIC 6432059 truth non-planet, KIC 9540243 signal-free;
`scratchpad/item62/audit/`, 0 network on all four). Beyond library files,
the FITS cache and the gate's own plots, the decision path opened exactly
three mutable files:
- `results/shared_ephemerides.json` → pinned (above);
- `results/tic232608943_injections.csv` + `.meta.json` (the contour,
  `survey.load_contour`; `dipper inject` APPENDS to it) → **pinned the
  same way**: byte snapshots in `results/gate/inject/1abc8ed274ed/` (same
  basenames — mission/mode are inferred from the filename), sha256 in
  `checkpoint.GATE_PINS`, in the fingerprint (`"pins"`), verified before
  every run, same refusal. Contour from the snapshot verified equal to
  the live one.
Static, with the reason recorded in RESULT.json `reads`, and per-file
sha256 recorded in RESULT.json `static_inputs` (20 files):
- baselines `results/gate/4128cd0c2bf3/*/records.jsonl` — written once by
  that gate run, never rewritten (GATE_ROOT/<fp12> is keyed by a
  fingerprint no later code reproduces);
- rosters and target rows (`truth_targets_v2_s*.csv`,
  `quiet1_targets_v1_s*.csv`, `results/quiet1_s*/corroboration_k.csv`) —
  study inputs written once, git-tracked, read only by `_truth_items`;
- the light-curve cache — MAST products are immutable; any fetch would
  show in `network_connects` (0).
Static inputs are hashed into RESULT.json rather than the fingerprint on
purpose: `truth_fingerprint()` runs on every launch check (serve polls),
and ~6 MB of baselines would be re-hashed each time.

**(5) The re-base — exactly 4 fields.** `checkpoint.TRUTH_REBASES`, one
entry: truth arm, KIC 3729724 — `detection_class` candidate→null,
`periodic_candidate` 1→0, `decider.winning_period_d` 492.3238→null,
`decider.winning_source` primary→null; provenance verbatim: "Matt option
(b) 2026-11-22 17:12; REPORT_item61 §3: shared spacecraft event (KIC
3729724, 3540492, 9711850, 10800931; two events at BKJD ~231.4 and
~1215.5, four modules)". Applied in `compare()` to the BASELINE side
only; the baseline files on disk are untouched. Guarded: if a stored
baseline value does not equal the re-base's "from", the gate raises
`GateRefused` rather than apply it. The table's hash is a fingerprint
component (`"rebases"`). Every applied re-base is listed in RESULT.json
`rebased`. No other baseline field changed.

**(6) Not done, as briefed:** the cross-chip periodogram tie-break.

## Tests

- New `tests/test_item62_hermetic.py`: 43/43 (pin, fingerprint
  sensitivity, snapshot idempotence/refusal, missing/changed/unreadable
  refusal, `run_truth_gate` refuses and writes nothing, the explicit
  catalogue decides — K=3 refused with the snapshot, K=2 clear with a
  copy minus KIC 3540492 — production default is live, no module-global
  assignment, `_gate_one` errors on a record not answered by the pin,
  exactly-4-field re-base with from-guard, `compare` 0 diffs on the
  re-run's null answer and 4 on the old candidate answer).
- Shadow pre-check: the 17 tests touching the changed APIs + the new one,
  18/18, run from a scratch root whose dipper/ WAS the shadow. (A first
  pass with PYTHONPATH alone was discarded: every one of those tests does
  `sys.path.insert(0, ROOT)` and so imported the LIVE code.)
- Full sequential suite (`tests/run_suite.sh`, MacBook, after the PASS):
  **186 files, 186 passed, 0 failed** (19:36:12–20:59:03 PST, scratchpad/suite/2026-11-22item62); every dipper/*.py CLEAN before/after. Observed during the suite: results/shared_ephemerides.json was rebuilt at 20:46:19 with the SAME content_hash 71c5fd9e192dbe85 (only built_at moved; the file was already modified-in-git before this item, and the suite lists it under F188 'results touched — reported, not reverted'). The pin is unaffected either way — the gate reads its own snapshot, verified by content.
- `dipper checkpoint` gate_status after the suite: `passed 189af0f19e39`.

## Files

- dipper/checkpoint.py, dipper/survey.py, dipper/cli.py (pre-swap copies
  in scratchpad/item62/pre_swap/ on each machine; swap script
  scratchpad/item62/swap62.sh)
- tests/test_item62_hermetic.py
- results/gate/catalogue/71c5fd9e192dbe85.json,
  results/gate/inject/1abc8ed274ed/{tic232608943_injections.csv,.meta.json}
- results/gate/189af0f19e39/ (MacBook run; the Mini holds its own)

The Mini's working tree carries the same three dipper files, the test and
the snapshots (sha256-identical to the MacBook's), uncommitted; its git
is not touched from here.
