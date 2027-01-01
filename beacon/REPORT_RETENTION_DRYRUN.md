# REPORT_RETENTION_DRYRUN — the retention tool's first dry run (Code, 2026-12-31 23:28 PST)

Ordered by Matt, 21:08 PST 12-31, verbatim: "Yes to the dry run". **Nothing was deleted, moved or re-fetched. No network request of any kind was made.** The tool cannot delete: see "What the tool can and cannot do".

## The short answer

- **As of today the list is empty: 0 stars are eligible.** CS1 began on 12-02, so no star is yet 30 days past its score.
- The first 155 stars (0.81 GiB) become eligible on 2027-01-01. After that about 280–290 stars and 1.5–1.7 GiB become eligible on each CS1 day.
- Projected to 2027-01-31, every star scored by today would be eligible: 5,611 stars, 76,847 files, 30.90 GiB.
- No protected star is on either list. An independent check against the 12-30 manifest (built by a different script) agrees: 0 of the 5,611 are protected there.
- Every file hashed today that was also hashed on 12-30 has the same bytes: 111,252 of 111,252.
- Not done, each waiting for Matt's word: any deletion, the 20-star restore test, a standing rule.

## Settings (as ruled; Matt can change any before a real list)

- Window: 30 days after scoring. "Scored on" = the last CS1 day list that names the star.
- Scope: CS1 stars with a stored score only, and only their Kepler long-cadence light curves.
- Protected for good: the 14 rules below (REPORT_RETENTION §3), including AC1's labelled stars.
- Kept whole and never listed: every non-Kepler product; ledgers, results, logs and everything outside `data/mastDownload/Kepler`.

## The list as of 2026-12-31

Measured over the 8,493 Kepler stars with files on disk (115,211 files, 47.11 GiB) at 84d5c53f, `results/retention/dryrun_2026-12-31/DRYRUN_SUMMARY.json`; run 23:24:11–23:25:18, 67.6 s, with no survey worker running.

| Class | Stars | Files | Size | Why not listed |
|---|---|---|---|---|
| **Eligible today** | **0** | **0** | **0 GiB** | |
| CS1 scored, unprotected | 5,611 | 76,847 | 30.90 GiB | not yet 30 days old |
| Protected | 1,451 | 18,953 | 8.42 GiB | a protection rule names the star |
| CS1 could-not-run | 45 | 642 | 0.26 GiB | no stored score |
| Not a CS1 star | 1,386 | 18,769 | 7.54 GiB | out of scope (earlier surveys) |
| Non-Kepler products | — | 2,620 | 4.47 GiB | kept whole |

The list for review (one row per star: class, score date, age, the date it becomes eligible, files, size, the rules that protect it or why it is not listed):
- `scratchpad/queue/RETENTION_DRYRUN_LIST_2026-12-31.csv` (sha256 07ac2cf3173d…, 8,493 rows) — as of today.
- `scratchpad/queue/RETENTION_PROJECTION_LIST_2027-01-31.csv` (c6a1400a3f93…, 8,483 rows; made at 21:47, before AC1's last ten stars) — the same rule as of 2027-01-31, so the stars that would be listed can be read now.

## When stars become eligible

| Becomes eligible | Stars | Size |
|---|---|---|
| 2027-01-01 | 155 | 0.81 GiB |
| 2027-01-02 | 291 | 1.58 GiB |
| 2027-01-03 | 293 | 1.66 GiB |
| … 22 dates in all … | | |
| 2027-01-30 | 291 | 1.62 GiB |
| **Total** | **5,611** | **30.90 GiB** |

The full table by date is in `DRYRUN_SUMMARY.json` under `becomes_eligible_by_date`.

## Protected set, by rule

A star can be named by several rules. "On disk" counts stars with Kepler files here.

| Rule | Listed | On disk | Size |
|---|---|---|---|
| Gate: baseline records | 189 | 188 | 1.59 GiB |
| Gate: population files (roster v1, signal-free, NEB) | 3,791 | 837 | 4.61 GiB |
| Roster in force | 97 | 96 | 0.83 GiB |
| AC1 must-not-close arm | 206 | 118 | 0.78 GiB |
| AC1 labelled star | 1,256 | 472 | 2.87 GiB |
| Answer key or pending row | 24 | 24 | 0.19 GiB |
| findings/ | 30 | 30 | 0.24 GiB |
| Crossed a threshold in any survey ledger | 353 | 353 | 2.33 GiB |
| Book: held or explained | 171 | 171 | 1.14 GiB |
| Named in tests/ | 45 | 34 | 0.27 GiB |
| Workup on file | 20 | 20 | 0.16 GiB |
| Has a pixel file | 674 | 674 | 3.41 GiB |
| Has short-cadence files | 19 | 19 | 0.31 GiB |
| Has another kind of file | 0 | 0 | 0 GiB |
| **Union** | | **1,451** | **8.42 GiB** |

Stars protected by exactly one rule: AC1 labelled 214; crossed a threshold 16; gate population files 12; named in tests 3.

## Proof that nothing protected is listed

- Today's list is empty.
- In the projection, 0 of the 5,611 eligible stars have a pending row, 0 are on the AC1 list, 0 are held or explained in the book.
- Independent check: the 12-30 draft manifest was built by a separate script (`never_delete.py`). 0 of the 5,611 are protected there. Every star it protects is protected now; 71 more are protected now (new crossers, AC1 rows and checks since 12-30).
- 0 eligible rows lie outside `data/mastDownload/Kepler`; every eligible star holds long-cadence light curves only.
- A protection list that cannot be read stops the tool instead of protecting nothing (tested).

## Manifest and provenance

- Final never-delete manifest: `results/retention/dryrun_2026-12-31/NEVER_DELETE_files.jsonl`, 21,573 files (protected Kepler stars and every non-Kepler product), each with size, sha256 and its rules; file sha256 e1f0546fe2f3….
- Provenance for every Kepler long-cadence file on disk: `PROVENANCE_kepler_llc.jsonl`, 114,481 lines (path, size, sha256, AWS key); file sha256 229be093837b…. No ETag: that needs one request per file and is for the step that prepares a real list.
- Both are in `results/` (not in git; 6 MB and 34 MB). The list, summary and restore proposal are copied to `scratchpad/briefRETENTION/dryrun_2026-12-31/`.

## Steady state (an estimate, not a measurement)

- Today `data/mastDownload` holds 51.59 GiB. With the rule running daily it would hold the protected set (8.42 GiB), the out-of-scope stars (7.54 GiB), could-not-run stars (0.26 GiB), non-Kepler products (4.47 GiB) and a 30-day window of unprotected CS1 stars.
- The window: 5,611 stars over 22 scoring days is 1.40 GiB a scoring day, so about 42 GiB for 30 full days. Total: about 63 GiB, reached near the end of January, then flat.
- The protected set still grows slowly (new crossers, and AC1 to about 7 GiB when complete).
- Disk free today: 281.8 GiB. Without the rule the cache grows by about 1.4–1.7 GiB on each CS1 day.
- **Re-fetches from AWS:** none in routine running. A dropped star is fetched again only if something later loads it (a re-score of CS1, or a new list that names it). How often that has happened so far was not measured.

## Anything odd, flagged by Code

1. **The tool found no odd rows:** 0 scored CS1 stars outside every day list; 0 scored stars with no file on disk; 0 eligible stars with a file that is not a long-cadence light curve.
2. **The 1,386 out-of-scope stars (7.54 GiB) never become eligible** under "CS1 only". They stay for good unless Matt rules them in.
3. **The 45 could-not-run stars (0.26 GiB) never become eligible** either: they have files but no stored score.
4. **Neighbour checks lose stars.** Tonight's check on KIC 7274171 read all 6,748 other stars with a Quarter 2 file and found 82 on the same channel. After the rule has run, such a check sees only protected stars plus the 30-day window. This is the one thing the rule takes away from a queued auto-settle check.
5. **"Scored on" is the last day list naming the star.** A star carried to the next day takes the later date, so it is never dropped early.
6. The projection list is 10 stars shorter than today's because AC1 scored ten more stars after it was made. All ten are AC1 rows, so protected.

## What the tool can and cannot do

- `beacon/retention.py` (31a9ac3f72e1), `tests/test_retention.py`. Not in the gate's fingerprinted set: fingerprint 6dda20837f95 before and after, STANDING_v14 valid.
- `delete()` is a stub that raises. The source has no call that removes, renames, moves, truncates or copies a file, and no shell call. One function writes, it refuses any path under `data/`, and it never overwrites a dated list.
- The tests run every mode with every such call under `data/` guarded, and the data tree comes out with the same files, bytes and modification times.
- Tests: written first (failed with no module), then 9 passed. **The full suite has not run on it yet** (a survey was running). It runs at the day-26 close; the tool is committed only after it passes.

## The 20 stars proposed for a later restore test

Evenly spread over the projected list by KIC number: 1025816, 3329057, 4067234, 4772014, 5268865, 5702111, 6207640, 6756847, 7258594, 7742198, 8142683, 8451473, 8882051, 9350405, 9713121, 10026071, 10416552, 10859590, 11349485, 11905942. Proposed only; the test drops files and needs Matt's word.

## Not built

The automatic at-close step (Matt 21:13: "let's queue the work for an automated deletion that keeps everything running indefinitely") is not in NEXT_BRIEF yet. Nothing was built for it.
