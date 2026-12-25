# BRIEF item 81: a local cache of the TIC cool-dwarf table

**2026-12-25 ~08:45 PT**, written by Code against ANALYST_RULINGS 12-25 08:10 PT, RN 119 (b)(iii) ("Write the local-TIC-cache brief NOW (BRIEF_item81.md, nothing built)").

This is a BRIEF ONLY: nothing is built in `dipper/`. Nothing here queried MAST: every number comes from logs, code and files already on disk.

## (a) The problem, measured

tess-mdwarf has lost three turns in a row to RN 99 (`dipper next` rc 5):

| Skip | `dipper next` log | What happened |
|---|---|---|
| 12-24 17:21 | `logs/surveyloop_next_2026-12-24T17-21-14.log` | Gate PASSED, then the TIC `query_criteria` ran past 600 s |
| 12-24 22:58 | `logs/surveyloop_next_2026-12-24T22-58-38.log` | Same |
| 12-25 04:49 | `logs/surveyloop_next_2026-12-25T04-49-00.log` | Same |

The slow call is a single one: `targets.query_cool_dwarfs`, i.e. `Catalogs.query_criteria(catalog="Tic", Teff=[2500,4000], rad=[0.08,0.6], Tmag=[4.0,11.5], objType="STAR")` under `TIC_QUERY_TIMEOUT_S = 600` (`dipper/targets.py:1457`).

**It returns the same table every time.** Every logged successful run printed `8486 TIC candidates`:

- `targets_v2` (2026-07-27) and `targets_v3` (2026-07-28);
- `surveyloop_next` 12-21 21:28, 12-22 07:43 and 12-24 00:38 (the last success, before survey_v37).

So for five months the one query that now fails has paid for an unchanged result. MAST has no exposed version tag for it, but TIC v8.2 has been the live release throughout.

## (b) What the cache is (the design to rule on)

**One home, unchanged callers.** The cache lives inside `targets.query_cool_dwarfs`. Both callers go through `targets.tess_mdwarf_catalog` (brief CT's one home), so they get it without a second copy:

- `select_targets`;
- `pools.derive_tess_mdwarf`.

**Storage: the catalogue-snapshot precedent, not a new mechanism.** `data/catalogues/` already holds dated, never-overwritten snapshots with `PROVENANCE.json` (`catalogues.py`, RN 13 / brief EA). The TIC table goes there the same way:

- `data/catalogues/tic_cool_dwarfs_<YYYY-MM-DD>.ecsv`, the full astropy table as returned and before the sort, so nothing is re-derived from a lossy copy;
- a `PROVENANCE.json` entry with the query criteria verbatim, `fetched_at`, rows, sha256, bytes, and the astroquery version (no upgrade; RN standing rule).

A new snapshot is a NEW file. An old one is never edited or deleted.

**Read path, in order:**

1. **At most once per calendar day, try the live query first** (same call, same 600 s timeout).
   - Success: write a new dated snapshot and use the live table.
   - The "once a day" is derived from the newest snapshot's `fetched_at` and the newest recorded attempt. Nothing new is stored to track it.
2. **Live failed, or already tried today:** use the newest snapshot, if it is within the age ceiling (below).
3. **No usable snapshot:** behave exactly as today. Raise `NetworkTimeout`, rc 5, and RN 99 records a skipped turn.

The cache can only turn a skip into a batch. It never turns a batch into anything else.

**This is CLAUDE.md's "store the observation, derive the rest" case, not a cached derivation.** The stored thing is a dated observation of an external service (what MAST returned on day D). Selection is still derived from it at read time.

**The cache never outranks its source.** A successful live query always wins and always replaces the snapshot in use (CLAUDE.md 2026-08-04: "A cache must never outrank its source").

## (c) How selection results would differ from a live query

**If the TIC has not changed since the snapshot, they don't differ at all.** The rows are the same, so the Tmag sort, the exclusion step and the per-star checks are the same. The five-month record in (a) says that is the expected case.

**If the TIC has changed, the ruled asymmetry holds: a stale cache must never ADD a star a live query would reject.** Four guards make that true by construction rather than by hope:

1. **The exclusion list stays LIVE, uncached.** `known_planet_tics()` (pscomppars + toi) is a different, fast endpoint (Exoplanet Archive, not MAST TIC) and is the list that actually moves. A planet host announced yesterday is still excluded. If that query fails, selection fails exactly as it does today. The exclusion list is never served from cache.
2. **Re-filter on read.** Cached rows are re-cut against the CALLER's Teff/rad/Tmag/objType ranges before use. A snapshot taken under wider criteria can never leak rows outside the current ones. A snapshot taken under narrower criteria is refused, because it could only omit stars.
3. **Every selected star is still checked live per star.** `sector_search` (MAST lightkurve search) and `measure_star` run for each candidate, unchanged. A star with no light curve or too few sectors is rejected exactly as today. The cache only shortens the list-of-names step.
4. **Age ceiling: proposed 30 days** (analyst to set). Past it the cache is refused and the turn skips under RN 99 as today. This bounds the one residual risk: a TIC revision that moves a real star's Teff/R out of range. That shows up only on a live query, so the cache stops being usable before such drift can accumulate unseen.

Guards 1–3 cover the "add" direction completely for exclusions, criteria and data availability. Guard 4 covers stellar-parameter revisions. The OMIT direction (a new TIC row a stale cache lacks) is the safe direction: one star missed this turn and found on the next live success.

**Every live refresh diffs against the snapshot it replaces** and logs rows added, rows removed, and rows whose Teff/rad/Tmag moved across a cut. That is the measurement of how stale a stale cache actually got. It is reported, never acted on.

## (d) Provenance in every batch

Every tess-mdwarf batch records which table it used:

- `tic_source`: `live` or `cache`;
- `tic_snapshot` (file name), `tic_fetched_at`, `tic_rows` and `tic_sha256`.

These go in the same per-run provenance block selection already writes (`st_out["tic_rows"]` is already recorded; this adds four keys beside it). They are mirrored as one line in the `dipper next` log, for example (illustrative values) `TIC table: cache tic_cool_dwarfs_2026-12-24.ecsv (8486 rows, fetched 2026-12-24T00:4x), live attempt 12-25 04:49 timed out`.

The batch report then quotes it, so a cache-sourced batch is visible on the same line as its outcomes and never looks like a live one.

## (e) Load on MAST

At most one cool-dwarf TIC query per day, down from one per tess-mdwarf turn (up to 3 a day under RN 112 rotation, each now running 600 s before timing out). Its outcome no longer decides whether the turn runs.

The per-star `sector_search` and `measure_star` calls are unchanged. They are paced per star and charged to the check budget, not the one call that times out (v48's whole 80-check selection took 53 min). This helps MAST as much as it helps Dipper, as the ruling notes.

## (f) Bootstrap: there is no snapshot today

No TIC table was ever written to disk. `results/pools.json` holds only the pool COUNT (8,312, 2026-12-02), not rows. So the first snapshot can only come from the first live success. Options:

- **(i)** Wait for one. The design does this automatically on the first turn the query succeeds. Recommended; zero extra MAST load.
- **(ii)** A ruled one-shot manual query outside the loop, in a quiet hour. That is RN 119 (b)(ii), which the 08:10 ruling did NOT approve. Code does not propose it again here.

## (g) Build cost and risk

**Size:**
- `targets.py`: ~60–90 lines (read/refresh/refilter/age/provenance).
- `catalogues.py`: a PROVENANCE entry writer, reused from `dipper catalogues --refresh`'s.
- Tests: about 10, all offline with a fake `Catalogs` —
  - live success writes a snapshot;
  - a timeout falls back to the snapshot;
  - a second attempt the same day is skipped;
  - over age → rc 5 as today;
  - no snapshot → rc 5 as today;
  - wider snapshot is re-filtered, narrower snapshot is refused;
  - exclusion failure still fails;
  - provenance keys are present;
  - the refresh diff is computed.

**Truth gate: unaffected.** `targets` is not in `checkpoint.TRUTH_FINGERPRINT_MODULES` (`dipper/checkpoint.py:768`). Key 54758e44191b stays, and Code asserts it before and after.

**Deploy:** RN 83 rule — Code-placed STOP window, full suite 0 failed, `dipper checkpoint`, launch gate, then commit/push/rm STOP_SURVEY/kickstart. Counts against item 52's 2 cycles/day.

**Not changed:**
- `TIC_QUERY_TIMEOUT_S` stays 600;
- RN 99 semantics are untouched;
- no astroquery upgrade;
- no new dependency, since astropy ECSV is already in the env.

## Rulings needed

1. **Build item 81 as designed?** Code recommends yes.
2. **Age ceiling:** Code proposes **30 days**.
3. **Bootstrap (f):** Code recommends (i).
4. **Window:** after the RN 118 writes and RN 117 re-score windows that already hold today's item 52 budget. Code proposes 12-26 if those finish.
