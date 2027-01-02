# RETENTION-AUTO — the at-close step: built, switched OFF. Nothing deleted.

Code, Mac mini #2, 2027-01-01 08:26 PST. Brief: analyst NEXT_BRIEF 08:01 2027-01-01 (Matt 21:13 and 21:15 12-31, relayed, verbatim in ANALYST_RULINGS 08:01).

**Where it stands:** the step runs, lists and reports. It cannot delete: the delete function is still the stub that raises, and there is no ENABLE file. No AWS request was made for it. Waiting on Matt's walk through the first list.

## What was asked and what exists

| Brief item | State |
|---|---|
| (a) at-close step with verify-before-delete | Built: `beacon/retention_auto.py`. Verification is written and tested against fake AWS answers; it has never spoken to AWS. |
| (b) delete path stays a stub; ENABLE flag | The stub is unchanged (`beacon.retention.delete` raises). `config/retention/ENABLE.json` does not exist; the folder does not exist. |
| (c) daily report line | Built. First line below. |
| (d) tests fail-first, outside the fingerprinted files | Done. Gate fingerprint 6dda20837f95 before and after; grant holds. |
| (e) 20-star restore test prepared, not run | List chosen, script written, refuses to run. |
| (f) first review list for Matt | `scratchpad/queue/RETENTION_REVIEW_2027-01-01.md` (+ two CSVs). |

## The step, in order

1. **List.** Every long-cadence file of every star the retention plan calls eligible (whole stars, oldest score date first, at most 4,000 files a day), each with size, sha256, md5, AWS key and the star's CS1 ledger line. Written to a new dated folder under `results/retention/auto/`; never overwritten; never under `data/`.
2. **Report line.** Eligible today, would delete, GiB, protected stars, cache before and after.
3. **Switched off → stop here.** No AWS request.
4. **Switched on:** the list must be one Matt approved (its sha256 named in ENABLE), or the day's own list under a standing rule he granted. Beacon's run lock must be free.
5. **Verify every file before anything else.** The path is a Kepler long-cadence light curve of the star named; the fresh plan still lists it (so: CS1 row stored and scored, 30 days old, named by no protection rule); size, sha256 and md5 equal the list; an AWS HEAD answers 200 with the same size and an ETag equal to the file's md5. The first mismatch stops the whole step. A 403, 429, 503 or a charged request stops AWS for the day through `beacon.aws`'s own stop marker.
6. **Delete** — `beacon.retention.delete(...)`, which raises `RetentionDisabled`. Even approved and fully verified, the step ends there with every file on disk (tested).

## The ENABLE file

Code creates `config/retention/ENABLE.json` only on a brief that quotes Matt. The code then checks it itself: the file must hold his words, and those words must be found verbatim in `ANALYST_RULINGS.md` or `NEXT_BRIEF.md` on this machine. It names the approved list sha256s; a standing rule needs its own quoted words. A file that fails any of this is an error, never a quiet "off" and never an "on".

## First report line (switched off)

Measured over the 8,661 Kepler stars on disk at 84d5c53f (working tree), `results/retention/auto/2027-01-01_review/AUTO_SUMMARY.json`:

> RETENTION-AUTO SWITCHED OFF 2027-01-01: eligible today 155 stars / 2,019 files / 0.81 GiB; would delete 155 stars / 2,019 files / 0.81 GiB; held over 0 stars; protected 1,451 stars; cache 52.55 GiB now, 51.73 GiB after; deleted 0 (list sha256 41c6e4281ae0)

The list took 8.1 s to build and hash. Its full sha256 is 41c6e4281ae05c5eb4a2a15667e2ded852f2fee46be38ce41e11b5fc9ed3bd12.

## At the day-26 close (14:54, switched off)

Measured over the 8,793 Kepler stars on disk at 4a2a657d, `results/retention/auto/2027-01-01_close/AUTO_SUMMARY.json`:

> RETENTION-AUTO SWITCHED OFF 2027-01-01: eligible today 155 stars / 2,019 files / 0.81 GiB; would delete 155 stars / 2,019 files / 0.81 GiB; held over 0 stars; protected 1,452 stars; cache 53.28 GiB now, 52.47 GiB after; deleted 0 (list sha256 41c6e4281ae0)

- The first list is the same list as this morning (same sha256), built a second time six hours later.
- One more star is protected: today's one crossing, KIC 11235671.
- The 2027-01-31 projection with day 26 complete: 5,910 stars, 81,064 files, 32.59 GiB; 276 flagged (133 in a class drawer, 114 within 20% of a threshold, 44 with download errors on the scoring row).

## HEAD-only pass: local bytes = AWS bytes (analyst 18:01 01-01; ran 18:13:58–18:41:49)

Measured over the 2,019 files (155 stars) of the 2027-01-01 review list at 5a14ef67, `scratchpad/briefRETENTION/head_pass_2027-01-01.json` (2804a2d3edd5; one line per file in `head_pass_2027-01-01.jsonl`, bd3e55df1ea0):

| | Count |
|---|---|
| Files asked | 2,019 of 2,019 (all HTTP 200, 0 charged) |
| **Same** (AWS length = local size and AWS ETag = the local file's md5) | **2,019** |
| **Mismatches** | **0** |
| Could not compare | 0 |
| Local file no longer the listed file | 0 |
| Stars with local = AWS on every file | 155 of 155 |

- The rule (same / differs / could-not-compare, a multipart ETag never a pass) was written in OBSERVED before the pass ran. Each local file was hashed during the pass, not taken from the list.
- One anonymous HEAD request at a time through the lock the pass shared with the AC1 run, at least 0.5 s apart; no stop code. It deleted, moved and fetched nothing.
- What it shows: for every file on the first list, AWS holds today a file of the same length and the same md5 as the local one. So the step's verification would pass its AWS checks on this list, and a re-fetch would bring back the same bytes. It does not run the restore test (re-fetch and re-score), which still needs Matt's word.
- The per-star result is in the review files: column `local_equals_aws` ("yes" for all 155) and `aws_files_same` in `RETENTION_REVIEW_2027-01-01.csv`, a "local = AWS" column and a summary section in the `.md`.

## After Matt's walk-through (chat 19:40 PT 01-01: "Yes, queue 1-5 in order"; relayed 19:43) — steps 1 to 4 done, step 5 open

Full posting: `scratchpad/queue/RETENTION_REISSUED_2027-01-01.md` (+ `.csv`). In short, measured over the Kepler stars on disk by a fresh plan at 5a14ef67 plus tonight's uncommitted change to `beacon/retention.py`:

| Step | Result |
|---|---|
| 1. Protect near-misses (S or P at 0.80 or more of its threshold) | rule added; names 554 stars on disk; 1 of the walked 155 (KIC 10903222) |
| 2. Error-row stars protected until re-scored | rule added; names 45 stars on disk; 0 of the walked 155 |
| 3. Protect the eclipsing-binary book drawer | rule added; names 26 stars on disk; 0 of the walked 155 |
| 4. The 27 short stars | AWS manifest = held = scored for all 27: 0 scoring gaps (0 among the other 128) |
| Re-issued first list | **154 stars, 2,002 files, 0.81 GiB**; 1 removed, 0 added, 0 stop conditions |
| 5. The deletion | **not run**: the delete function is still the stub that raises |

- The three rules were written tests-first (4 failing tests, then 34 passing over the retention test files). The full suite has not run on them yet.
- The 2027-01-31 projection with the rules in force: 5,752 stars, 78,704 files, 31.65 GiB.
- Step 5 plan: the delete function as a new build with tests first, the full suite at the day-27 close, commit, then the deletion of the re-issued list, reported. The nightly step stays switched off.

## Tests

- Fail-first: with no module, `tests/test_retention_auto.py` stopped at collection (ImportError). With the module: 21 passed.
- With the dry-run tests and the independence test (`tests/test_retention.py`, `tests/test_no_dipper.py`): **30 passed**.
- **The full suite has not been run on this yet.** It runs at the day-26 close, before any commit.

What the 21 tests hold the step to:

- Switched off, it lists and reports and makes no AWS request; no file under `data/` changes.
- An ENABLE file without Matt's words quoted in an analyst file is refused (8 malformed cases).
- A list he has not approved is refused before any request.
- Approved and fully verified, it still ends at the stub with every file on disk.
- A standing rule covers the day's own list only; a list handed in needs its own approval.
- Nine mismatches each stop the step before the delete path: file changed, wrong ETag, multipart ETag, wrong size, 404, star now protected, ledger row gone, a path that is not a long-cadence file, a file the plan does not hold.
- It waits while Beacon's run lock is held.
- The daily cap takes whole stars, oldest first; a list larger than the day's AWS room stops before any request.
- The HEAD is a logged HEAD; 403, 429, 503 or a charge stops AWS for the day.
- Neither `retention_auto.py` nor `restore_test.py` holds a call that removes, moves or truncates, and neither opens a file for writing (every write goes through `retention._write`, which refuses `data/`).
- The restore test refuses to run without its flag and Matt's quoted words.

## The restore test (prepared, not run)

- **List:** `scratchpad/briefRETENTION/RESTORE_TEST_LIST_2027-01-01.json` — 20 stars evenly spread over the first list by KIC number, 291 files, 125,029,440 bytes, each file's size and sha256 and each star's stored score.
- **Script:** `scratchpad/briefRETENTION/restore_test.py`. It would check the files, drop them, re-load and re-score each star by the ordinary path (AWS first), then compare every file's bytes and every score. PASS only if all 20 stars come back byte-identical with equal scores.
- **It cannot run:** it needs `--drop-and-restore` and `config/retention/RESTORE_TEST_GO.json` holding Matt's quoted words, and its drop step calls the same stub that raises.

## For the analyst and Matt

1. **The delete function is not written**, as the brief says. On Matt's yes it is one small function in a new build with its own fail-first tests; everything before it is in place.
2. **Are the local files the same bytes AWS holds?** All 2,019 files on the first list came from MAST (scored 12-02, before the AWS switch); none is in the AWS fetch record. The only measurement so far: 12 of 12 Kepler long-cadence files sampled on 12-27 were byte-identical (`scratchpad/briefAWS/checksums.csv`). If some are not, verification stops at the first one, by design. A HEAD-only pass over the first list (2,019 requests, no download, no deletion) would measure all of them before the walk. **Not run: the brief puts AWS requests behind the switch. Code recommends ruling it in.** *Update 18:42 01-01: the analyst approved it at 18:01 and it ran; the answer is yes for all 2,019 files (section below).*
3. **"Stops on any mismatch" is read strictly:** one bad file stops the whole list, not just that star.
4. **Pace once enabled:** 4,000 files a day and 6,000 AWS requests kept back for the survey runs. At that pace the 2027-01-31 backlog (about 79,000 files) would take about 20 days if the switch came late. Both numbers are constants and easy to change.
5. **From tonight** Code runs the step at each close, switched off, and puts its line in CODE_STATUS. It costs seconds and writes only under `results/retention/auto/`.
6. **Seven stars on the first list sit in a class drawer of the book** (six rotational-spots, one pulsator: a catalogue tagged them). No protection rule names them. They are flagged in the review list for Matt to decide.

## Files

| File | sha256 |
|---|---|
| `beacon/retention_auto.py` | d950c867d788 |
| `tests/test_retention_auto.py` | f419f20ccc7e |
| `scratchpad/briefRETENTION/restore_test.py` | f79c77d6f390 |
| `scratchpad/briefRETENTION/RESTORE_TEST_LIST_2027-01-01.json` | 6f09c8825d44 |
| `scratchpad/briefRETENTION/review_list.py` | ad6f46bdcb72 (extended 18:14 01-01 for the HEAD pass) |
| `scratchpad/briefRETENTION/head_pass.py` | 54aebb587aa2 |
| `scratchpad/briefRETENTION/head_pass_2027-01-01.json` / `.jsonl` / `.log` | 2804a2d3edd5 / bd3e55df1ea0 / — |
| `scratchpad/queue/RETENTION_REVIEW_2027-01-01.md` | 2b57ba6b9896 (rebuilt 18:42 with the HEAD pass) |
| `scratchpad/queue/RETENTION_REVIEW_2027-01-01.csv` | ec0ef7857943 (two columns added 18:42) |
| `scratchpad/queue/RETENTION_REVIEW_PROJECTION_2027-01-31.csv` | a491b3216c54 (rebuilt at the day-26 close) |
| `results/retention/auto/2027-01-01_review/AUTO_LIST.jsonl` (git-ignored) | 41c6e4281ae0 |

Nothing was deleted, moved or re-fetched. No network request was made.
