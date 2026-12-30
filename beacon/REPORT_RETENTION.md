# REPORT_RETENTION — a design for a standing retention rule (Code, 2026-12-30 11:50 PST)

Asked by Matt, 11:14 PST 12-30 (verbatim in ANALYST_RULINGS): a design for a standing rule that does not keep re-downloadable files once a star is scored and its result is stored, with the gate-fingerprint impact stated first. **Design only. Nothing was built, deleted or moved.** Everything below was measured read-only.

## The short answer

- **There is no hurry.** Beacon has 286 GiB free and adds about 1.7 GiB on a full CS1 day. The 50 GiB floor is about 130 survey days away.
- **Almost all of what grows is one class:** Kepler long-cadence light curves, 43.5 GiB of Beacon's 80 GiB. Pixel files are 0.9 GiB in all, so a rule that drops only pixel files buys nothing.
- **Recommendation: option C with a protected set.** Keep every protected star for good; drop an unprotected, scored star's light curves 30 days after scoring; re-fetch from AWS when needed. It needs one new tool and no change to any gate-fingerprinted file.
- **Before any deletion:** Matt's word on a dated list, and a restore test on 20 stars.

## Disk floor today (DISK-FLOOR (a))

- `run_cs1.py` and `run_ac1.py` each stop themselves below **40 GiB** free (checked every 20 s; the run writes paused.json). Each also stops after 4 GB of new data in one run.
- The loaders, the draw and the auto-settle fetch scripts enforce no floor.
- The analyst's new floor is 50 GiB. The two runners are not gate-fingerprinted; I raise 40 to 50 in both at tonight's close. Until then the 30-minute check-in enforces 50 GiB (a STOP file) and writes a heads-up at 100 GiB.

## 1. Inventory

Measured over the Beacon tree on Mini #2 at c7d71ade, `scratchpad/briefRETENTION/inventory.json` (46006daeef44), 11:43 12-30. The volume is 494.4 GB with 307.0 GB (285.9 GiB) free. Beacon's tree holds 80.4 GiB.

| Class | On disk | Files | Note |
|---|---|---|---|
| Kepler long-cadence light curves | 43.50 GiB | 107,887 | 7,730 stars, 5.6 MiB a star |
| Radio data (data/radio) | 21.95 GiB | 192 | unchanged since 11-13 |
| Radio results (results/radio) | 4.34 GiB | not counted apart | du of the folder |
| TESS light curves and products | 3.97 GiB | 2,182 | |
| TESS cutouts (data/tesscut) | 1.75 GiB | 237 | |
| Python environments | 1.30 GiB | 43,073 | includes 0.25 GiB of astropy/astroquery caches |
| Kepler pixel files | 0.93 GiB | 682 | 673 stars |
| PRF models (data/prf) | 0.84 GiB | 1,001 | |
| Gate worktree (results/gate_aws) | 0.40 GiB | 13,250 | kept for the analyst |
| TESS pixel files | 0.28 GiB | 5 | |
| .git | 0.21 GiB | 338 | |
| HLSP products | 0.20 GiB | 352 | |
| Kepler short-cadence light curves | 0.19 GiB | 47 | 19 stars |
| scratchpad | 0.17 GiB | 2,708 | |
| Survey ledgers and dossiers | 0.09 GiB | 21,993 | |
| Sidecars | 0.06 GiB | 10,277 | |
| AWS state and manifest | 0.06 GiB | 24 | |
| Catalogues (with the SIMBAD cache and Gaia neighbour tables) | 0.04 GiB | 90 | |
| K2 light curves | 0.03 GiB | 81 | |
| Logs (~/beacon-migration-logs, outside the tree) | 2.32 GiB | 332 | |

**Growth** (by file date in data/mastDownload):
- A full CS1 day (300 stars) adds 1.68 GiB on average (12 full days; 1.59 to 1.75). All of it is long-cadence light curves.
- An AC1 day adds 0.15 GiB on average (17 days; at most 0.40).
- Since the AWS switch: 12-30 is the only CS1 day on AWS so far, 1.10 GiB for 191 stars by 11:43, the same bytes per star as before (the files are identical). AC1 has not run on AWS yet.
- Pixel files: 2 added in the last two days (2.7 MB each). The auto-settle cap of 15 a day would be 0.04 GiB a day.
- Since 12-02 Beacon's downloads added 32.8 GiB. The volume lost 71 GiB in the same time, so more than half of that loss is not Beacon's downloads (MASTF has shared this machine since 12-15).

**Room:**

| Rate | To the 100 GiB heads-up | To the 50 GiB floor |
|---|---|---|
| Beacon alone, CS1 and AC1 every day (1.8 GiB a day) | about 103 days (mid-April 2027) | about 131 days (early May 2027) |
| The whole volume's rate since 12-02 (2.5 GiB a day) | about 74 days (mid-March 2027) | about 94 days (early April 2027) |

The CS1 master order has 199,959 stars. At 5.6 MiB a star that is about 1,100 GiB of light curves, more than twice the volume. So some retention rule (or a larger disk) is needed before the survey can finish, whatever is decided now.

## 2. What reads what

| Reader | What it reads from disk | After a drop |
|---|---|---|
| The gate (612 baseline records) | the light curves of its population stars (roster, signal-free, NEB sets): Kepler, K2, TESS | never dropped (protected) |
| Scoring a star (CS1, AC1) | that star's own light curves | re-fetched on the next load |
| Instrumental door, comparison stars | the signal-free stars on the same channel | never dropped (protected) |
| Workup of a tripwire (tw12) | that star's own light curves; ledgers; sidecars | the star is protected once it crosses |
| Co-timing test | ledgers and sidecars only, no light curve | unaffected |
| Neighbour checks (Checks N6, N7, N8) | EVERY cached star's file for one quarter (6,032 to 6,235 stars today) | the population shrinks to protected stars plus the window |
| Pixel checks | the held star's own pixel file | protected |
| AC1 re-score, AP1 measurements | AC1's labelled stars | protected |
| The book and the board | no light curve per star; one inventory page counts files by kind | the counts change; no star's entry changes |
| The test suite | 34 stars named in tests/ that are on disk | protected |
| Sidecars | list each star's files; a load with a listed file missing searches again and fetches it | no code change needed |

**What re-downloads byte for byte:**
- **Kepler long-cadence light curves: yes.** 271 of 271 identical in the fetch check (12-29), and today 40 of 40 sampled AWS files match their recorded sha256, size and ETag. The ETag is the file's MD5, so a file on disk can be checked against AWS without downloading it.
- **Kepler pixel files: likely, thinly tested.** All 678 on disk then were found in the AWS manifest; 3 of 3 compared were identical (REPORT_AWS). Beacon still fetches pixel files through MAST.
- **Kepler short cadence:** in the manifest (47 of 47); only a few compared.
- **K2: no.** 0 of 3 identical (headers differ).
- **TESS, HLSP, tesscut: not verified.** MAST only.
- **Not recorded today:** only the 2,754 files fetched through AWS have a provenance line (key, ETag, sha256, version). The 105,000 files that came through MAST have none. The draft manifest below now holds a sha256 for every file.

## 3. The never-delete set (draft manifest)

`scratchpad/briefRETENTION/NEVER_DELETE_draft.json` (a0fa2542e950) and `NEVER_DELETE_draft_files.jsonl` (111,252 lines; sha256 1955eba5c079): every product on disk with its sha256, size and the rules that protect it. Built by `never_delete.py` (9f36b53f9e1b), read-only.

Measured over the 8,026 Kepler stars with files on disk at c7d71ade:

| Rule | Stars on disk | Size |
|---|---|---|
| Gate: the 612 baseline records' stars | 188 | 1.59 GiB |
| Gate: its population files (roster v1, signal-free, NEB sets) | 832 | 4.57 GiB |
| Roster in force (ROSTER_v2) | 96 | 0.83 GiB |
| AC1 must-not-close arms | 103 | 0.68 GiB |
| AC1's other labelled stars | 309 | 1.83 GiB |
| Answer key and pending auto-settle rows | 23 | 0.18 GiB |
| findings/ | 27 | 0.21 GiB |
| Every star that crossed a threshold in any ledger | 323 | 2.13 GiB |
| Book: held or explained | 163 | 1.08 GiB |
| Named in tests/ | 34 | 0.27 GiB |
| Workups | 19 | 0.15 GiB |
| Has a pixel file on disk | 673 | 3.39 GiB |
| Has short-cadence files | 19 | 0.31 GiB |
| **Protected (union)** | **1,380** | **7.98 GiB** |
| **Not protected** | **6,646** | **36.49 GiB** |

- The unprotected 36.49 GiB: 5,214 stars scored in CS1 without crossing (28.69 GiB) and 1,432 stars from the earlier surveys (7.80 GiB).
- Also kept whole, by class: every K2, TESS and HLSP product (4.47 GiB; not verified re-downloadable), the radio data, the PRF models, and all ledgers, results, the answer key, logs and pre-registration files. No option below touches them.
- A star moves INTO the protected set the moment it crosses, is held, gets a pending row, or joins a list. Nothing moves out without a ruling.
- It is a draft: the rules are mine from the brief's list. Two I added: stars named in tests/, and stars with short-cadence files.

## 4. Options

Sizes are for Beacon's own growth of 1.8 GiB a day.

| Option | Saves | Room it buys | Cost | Risk |
|---|---|---|---|---|
| **A.** Drop only pixel files, N = 30 days after Matt rules the star | 0.003 GiB a day now; at most 0.04 at the cap | under 1 day | a MAST fetch if wanted again | lowest; also pointless |
| **B.** Drop a scored star's raw files after N = 14 days; keep a small derived array per star | about 1.0 GiB a day (derived arrays about 40% of raw, estimated) | floor moves from about 130 days to about 300 | a new derived store, and every reader taught to use it | highest build risk: new code paths for the neighbour checks |
| **C.** Rolling window: drop unprotected stars' light curves N = 30 days after scoring | about 1.6 GiB a day once running; 36 GiB at the first pass | steady state near 60 GiB of light curves; years of room | re-fetch through AWS when an old star is read again | low; see "what breaks" |
| **D.** Change nothing; move the cache to a larger volume | nothing | depends on the disk; the full master order needs about 1,100 GiB | hardware; a move of the data tree | none to the science; does not scale |

**What breaks, and how it comes back:**
- **Neighbour checks.** Under C with N = 30 the cache holds about 9,000 recent stars plus the 1,380 protected: more than the 6,000 the checks use today. Under B they would read the derived arrays. A check on an event older than the window still has every star, because all stars share the same quarters.
- **Re-scoring after a door or preparation change.** A dropped star is fetched again: 18 files, 5.6 MiB, through AWS. At today's cap of 20,000 GETs a day (CS1 uses about 4,200) the 5,214 unprotected CS1 stars take about 6 days to bring back. Scoring them takes longer than fetching them.
- **Reproducibility.** Each dropped file keeps its manifest line (path, size, sha256, AWS key and ETag). A re-fetch is checked against it and refused if it differs.
- **Roster and gate.** Untouched: all of it is protected.

## 5. Gate-fingerprint impact

- **None for A, B, C or D as designed.** The fingerprint covers five modules (beacon/data.py, sidecars.py, mast.py, atomicio.py, gate.py), requirements.lock, the population csv files, thresholds, standing files and the roster. No option changes any of them. The fingerprint stays 6dda20837f95, STANDING_v14 holds, and no gate run or grant is needed.
- **The design keeps it that way:** one separate tool (scratchpad/briefRETENTION/, or a new beacon/retention.py, which is not a fingerprinted module) and one manifest. The loader already re-fetches a star whose listed files are missing, so beacon/data.py and sidecars.py stay as they are.
- **What WOULD move it:** putting the disk floor or a restore step inside the loaders. Not proposed.
- The gate's own inputs are protected, so a gate run reads exactly the bytes it reads today.

## 6. Safety

1. **Dry run first, always.** The tool's default lists exactly what would go (star, files, bytes, rule check) and deletes nothing.
2. **Verify before delete, per file:** its sha256 matches the manifest; one HEAD request shows the object is still on AWS with the same size and an ETag equal to the file's MD5; the star's ledger row is scored and stored; no protection rule matches.
3. **Delete only from a dated manifest Matt approves by word.** The approved list's sha256 is logged first; the tool refuses any other list.
4. **Restore test before any standing rule:** drop 20 stars, fetch them back, files byte-identical and scores identical to the ledger.
5. **Never:** a protected star, a non-Kepler file, a ledger, a result, a log, a lock, anything outside data/mastDownload/Kepler.
6. **Stops:** any 403, 429 or charge on AWS stops it for the day, as for the survey. The verify step's HEAD requests count against the daily cap (the first pass, 90,775 files, takes about 6 days beside CS1).

## Code's recommendation

1. **Now: nothing is deleted.** Keep the 50 GiB floor and the 100 GiB heads-up. There are about three to four months of room.
2. **Adopt option C with the protected set**, N = 30 days. It is the only option that both solves the growth and needs no new reader code.
3. **Skip option A** (it saves nothing) and **option B** (it builds a second copy of the data that every check must learn to read).
4. **Order of work, each step on Matt's word:** (i) settle the protected rules and make the manifest final; (ii) build the tool with dry run only, suite green; (iii) the 20-star restore test; (iv) a first dated list for approval; (v) the standing rule.
5. **Questions for Matt:** Are the earlier surveys' 1,432 unprotected stars (7.8 GiB) in scope, or CS1 only? Is 30 days the right window? Should AC1's labelled stars stay protected for good (1.83 GiB now, about 7 GiB when AC1 is complete)?
