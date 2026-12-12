# REPORT — item 57, SET-ASIDE SHELF + REVISIT BATCHES ((a) built; (b) check + re-run + report built per RN 76 (A)+(i) — DONE 2026-11-18 10:00 PST)

Dipper code session, written 2026-11-18 05:22:34 PST (times from `date` and file mtimes). The 18:59 11-17 status report is kept at scratchpad/item57/REPORT_item57.status_1859.md.

## Count

- **116 stars on the "Set aside (held)" shelf** (`cabinet.held_rows`, 02:57). That is 121 `set-aside` rows in results/coverage.csv: 5 stars are set aside on two runs.
- The 18:59 census said 121 stars. The 5 gone since are Matt's item 56 closes applied 19:07: KIC 2581191, 4586482, 6965293, 7025526 and 7700871.
- The test asserts three things agree on 116 stars: the shelf, the candidate table's held shelf, and coverage's set-aside outcome.

## (a) Board — built, live since 02:04:20

| file | change |
|---|---|
| dipper/cabinet.py | `held_sources`, `held_rows`, `held_shelf`. The new section sits on the Campaign desk right after "Waiting for you". It groups stars by their verbatim set-aside reason (13 groups, largest first), each a collapsible `<details>`. Every star links to `/star/<slug>`, with its run, set-aside date and the new-data sources for its mission. |
| dipper/ledger.py | `.held` CSS: lists, not tables, and `overflow-wrap:anywhere`, so it fits at 320 px. |

The reason is the decision's own text: the last set-aside history note, read through `decisions.read_decision`. The sources are built from structured fields only (mission + archcheck stage 4):
- **TESS stars:** new TESS sectors on the star; a new TOI/cTOI list; Gaia DR4.
- **Kepler/K2 stars:** new TESS sectors over the field; a new KOI/K2 candidate list or disposition update; Gaia DR4.
- **No stage 4 on record:** the line says "no cross-mission photometry check on record". It never says zero.

The phone view is the same page. Width check (finished by 05:22), on the board rendered by the live code (`ledger.render_html` over coverage.csv) and served locally, with the desk open and all 13 groups expanded. At 320/390/768/1280/1440 px the page's scrollWidth equals the viewport, no element of the section extends past it, and all 116 star links are present. Live serve was still warming its caches at that time (/status 503).

## (b) Revisit — the CHECK is built; the RE-RUN waits on RN 76

`.venv/bin/python -m dipper revisit --check [--offline] [--out P]` (new dipper/revisit.py, swapped 03:31:17).

**What it does:**
- For each held star it asks whether new data exists, and **writes nothing to any record, sidecar or coverage row**.
- It deliberately does not write the light-curve sidecar. That keeps brief EA's `reconsider_awaiting_sectors` re-entry armed.

**The two triggers:**
- **A new TESS sector:** every product of the sector was first released (MAST `t_obs_release`) after the set-aside date, or the sector is missing from the stored archcheck stage-4 list.
- **Catalogue releases are information, not triggers.** A snapshot newer than the set-aside is listed, but it does not trigger until a per-entry diff exists, because a routine re-fetch is not a release. Gaia DR4 is reported as not on disk.

**Not triggers:**
- A timer is never a trigger.
- A re-release of an already-public sector (e.g. TARS) is reported as a "reduction" only.

**Result, live run 02:11:58–02:57:02** (one search per star, archcheck stage 4's query, 15″):
- **0 of 116 have new data, 116 have none, 0 could not check.**
- The per-star table is scratchpad/item57/revisit_check_2026-11-18.md: TESS sectors now, the stored stage-4 list, the verdict, and the sources that could help. The raw output is scratchpad/item57/check_online.json.
- **Positive control:** EPIC 201655504 re-checked with a 2023-06-01 set-aside date fires on Sector 72, first released 2024-05-22.

**The re-run batch itself is not wired.** A registered revisit run would become the canonical record for its stars (`starindex.canonical` takes the newest registered run). Its auto-vet chain could then write verdicts that move held stars off the shelf, which is a monotonicity question. **RULING_NEEDED 76** asks how a re-run may touch the board, with options A/B/C and an EA sub-question. My recommendation there is (A)+(i). With 0 stars currently having new data, nothing is waiting on that ruling.

## A bug found on the way — the homes cache (lesson L0543)

**What happened:** `ledger.star_homes_cached(rows)` stored results computed from the CALLER's rows under a stamp built from the live files. `alerts([])`, which tests/test_cd2_gate_guard.py calls, therefore wrote an empty classification into results/star_homes_cache.json.

**When:** the 02:04 swap had moved the stamp. From 02:13:53 to 03:01:06 every reader got a Candidates drawer of 0, and that is why test_eq_board and test_fh_board failed in the first suite.

**The fix (live 03:31:17):** rows that are not the live coverage are classified directly and never touch the cache. `alerts` also now computes the homes once instead of twice.

**The test:** tests/test_item57_homes_cache.py. It passes 8/8 on the fix and fails 5/8 on the old code.

## Verification

- **First suite** (scratchpad/suite/2026-11-18item57, after (a)): 178/181. The three failures are all explained:
  - fb_basis_live_copy shows 14 banners from RN 75's data change.
  - eq_board and fh_board failed on the homes-cache poisoning above; both pass standalone (scratchpad/item57/rerun/).
- **Second suite** (scratchpad/suite/2026-11-18item57b, after the 03:31 swap, 03:31:32–05:13:44): **183 files, 182 passed, 1 failed**. The failure is test_fb_basis_live_copy, the same 14 RN 75 banners as before, and is not caused by this change. test_eq_board and test_fh_board now pass in-suite, which confirms the homes-cache fix. All dipper/ sources are CLEAN.
- **New tests:**
  - tests/test_item57_held.py (16 checks);
  - tests/test_item57_revisit.py: the pure rule, and that a check with a fake search changes neither coverage.csv, runs.json nor any held star's sidecar;
  - tests/test_item57_homes_cache.py.
- **Gate:** none. cabinet, ledger, cli and revisit are not fingerprinted.
- **Serve:** restarted 05:13:53 with `launchctl stop` + `start` (pid 25996, started 05:13:58). It was still warming its caches at 05:22; earlier warm-ups took 44 s to 3449 s.

## (b) part 2 — the re-run and the report (RN 76 DECIDED (A)+(i), analyst 07:40 11-18). Live since the swap at 08:08:07

**Design.** A revisit run is an UNREGISTERED study dir, `results/revisit_<stamp>/`, holding three files:
- STUDY.json: a valid `ledger.study_marker`, so `unclaimed_results` does not flag the dir.
- records.jsonl: one line per star.
- REPORT.md/json.

The dir has no runs.json entry and no survey_results.csv, so it never produces a coverage row. It holds no per-star `<slug>.json` either: `starindex` globs `results/*/*.json`, so such a file would become canonical. Each star goes through `survey.star_gate` + `survey.decide_star` with its held run's OWN campaign flags. Those flags are parsed from `ledger.CAMPAIGNS[..]["batch"]["flags"]`, and an unknown flag refuses. This is the same detection path the truth gate replays, and it never reaches run_survey's auto-vet chain, which is the only path that writes verdicts. So "the revisit only reports" holds by construction.

**Commands:**
- `dipper revisit --batch [--from-check P] [--limit N]`: re-runs ONLY stars whose newest check verdict is "new data".
  - No such star → it prints "0 stars to re-run — no revisit run created (a timer is never a trigger)" and makes no dir.
  - The 10 `[awaiting-sectors]` TESS stars are skipped and left to EA's restore path (RN 76 (i)).
  - The truth gate must pass, the machine lock is taken, and the run yields between stars when asked.
- `dipper revisit --report [--run D]`: compares each record with the held row (`survey.resolved_rows`):
  - **"new evidence -> proposed change"** when a detection class flips, a periodic period moves by more than 1%, or the same signal gains matching transits;
  - otherwise **"new data, verdict unchanged"**.

  It writes REPORT.md/json into the run dir only. The "For Matt, by name" table lists every proposal. Nothing is written to any record.
- **Desk:** the "Set aside (held)" section now carries one line, built at render time by `revisit.last_status`: the last check (time, held stars with new data, could-not-check count) and the last revisit run with its report counts. It says "no revisit run yet" when there is none, never a fabricated count.

**Files:**
- dipper/revisit.py e0c0bfa958ff, dipper/cli.py 2ecf0a4b3aba, dipper/cabinet.py 83407e56de41 (backup scratchpad/item57/pre_swap3);
- tests/test_item57_batch.py (30 checks).

None of these is fingerprinted, so there is no gate; c8e3e313ef20 still PASSED.

**Integration (real data, scratch root).** KIC 11135491 / kepler_survey_v17 was forced through `revisit.batch` with gate and lock on, into a scratch dir.
- It queued on the machine lock 07:48–09:52 behind Beacon sv4, then took 243.1 s.
- The re-run reproduced the held record: P 373.166 d, depth 6.990%, 1 dip at BKJD 1096.79.
- REPORT: "1 re-run: 0 proposed, 1 new data with the verdict unchanged".
- Nothing live moved: no results/revisit_*, the held record and its CSV keep their October mtimes, git clean for both.

**Live state.** The newest check found 0 of 116 held stars with new data (see part 1), so no live revisit run exists, which is correct by the rule. The first real one will be made when a check finds a new TESS sector for a held star.

**Verification.** Full sequential suite scratchpad/suite/2026-11-18item57c (08:08:53–09:53:36): **185 files, 185 passed, 0 failed**. That includes test_fb_basis_live_copy, which was the one failure in the two earlier item 57 suites; RN 75 (b) cleared it (REPORT_item59). Serve: `launchctl stop` 09:53:47, KeepAlive restart pid 77109. Survey loop: paused 08:04:05 → SURVEY_LOOP_STOPPED 08:06:51 (v33 had already yielded to Beacon at 07:41, nothing in flight) → STOP_SURVEY removed and kickstarted 09:54:03 (state 'started' 09:54:07, pid 77208).

## Status

- (a) is done.
- (b) is done: the check, the re-run (unregistered study dirs) and the report for Matt by name.
- Item 57 is DONE.

Integration evidence copied to scratchpad/item57/integration/ (STUDY.json, records.jsonl, REPORT.md/json, run.py, run.out).

**Desk line, placed 10:39 PST.** The 02:57:01 check had been written to scratchpad/item57/check_online.json via `--out`, so the live desk read "no new-data check on record yet". That same file (unchanged, mtime kept) was copied to results/revisit/check_20261118_025701.json, the path a default `--check` writes, and `revisit.last_status` reads it from there. The desk now reads: "Revisit: last check 2026-11-18 02:57:01 — 0 of 116 held star(s) with new data. No revisit run yet (one is made only when a check finds new data)." Future `dipper revisit --check` runs without `--out` land there directly.
