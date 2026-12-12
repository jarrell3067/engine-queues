# REPORT — NEXT_BRIEF item 55, BACKLOG AUTOMATION

Written by the Dipper code session, 18:31 PST 11-17 (`date`). HEAD b68e00e2.

**Nothing was applied.** No record, verdict, ruling, outcome or board row changed. No dipper/*.py was edited, so the survey loop was not paused. v32 kept running (state.jsonl: running at 18:25:17, pid 44811).

## Populations

| source | value |
|---|---|
| coverage.csv | mtime 17 Nov 17:06:21; 9183 rows, 9143 visible |
| coverage outcomes | null 7450, auto-closed-pending 777, fp-resolved 619, candidate 151, set-aside 127, superseded-by-regen 17, known-recovered 1, error 1 |
| board homes | `results/star_homes_cache.json`, snapshot mtime 18:24:13; 6045 stars; read from the cache file directly |

The homes cache was read directly because `ledger.star_homes_cached` recomputes in about 2 min on every call while a survey writes records.

All scripts and outputs are in `scratchpad/item55/`.

## Premise corrections (measured before the work, reported first)

1. **The brief says "14 open RNs". The record shows 2 open at 32+, plus 13 old items with no ruling found. With RN 71 (decided today by item 59), the total is 16.**
   - RN 44 and 45: RULED 10-30. The RULED line sits inside RN 46's body.
   - RN 49, 50, 52: DECIDED 11-02 19:30 and applied by brief FB.
   - Detail is in the digest.
2. **The brief says Candidates 443. Measured: 493.**
   - Shelves: Closed by automation 221, Set aside 121, Open 82, Single/two-transit 61, Extra signal on a known host 8.
3. **The brief says the old "93 prompts / 24 holds". Measured: 91 prompts over 151 open candidate rows.**
   - The ladder prompts:
     - "write the proposal" (cmd) 59
     - escalation dossier 57
     - FOLD-RECOVERED 30
     - HUMAN RUNG reopened 4
     - pixel workup (cmd) 1
   - Kinds: prompt 91, cmd 60.
   - RN 51 holds: still 24, all open candidates.
4. **The pending population grew.** 777 rows / 595 stars today, against FL's 750 / 568 on 11-15.

## (a) RN digest

`scratchpad/queue/RN_DIGEST_2026-11-17.md` has one paragraph per open item: what is asked, Code's rec, what changes if accepted, and MONOTONIC yes/no.

| | items |
|---|---|
| Open, numbered 32+ | RN 51, RN 72 |
| Recorded as decided | RN 71 (item 59) |
| No ruling found (pre-32) | 1, 2, 3, 4, 5, 8, 9, 10, 11, 15, 17, 18, 21 |
| Non-monotonic as recommended (analyst can decide) | RN 72; items 1, 2, 3, 8, 11, 15, 17, 18, 21. For 1, 9, 18 and RN 51 only the alternative is monotonic. |

## (b) Auto-close pending: why the activity door's null fails, and the smallest fix

The FL tier-1 scan was re-run unchanged (`pending_scan.py`, `tier1.py`; output `tier1.out`, `tier1_bundles.json`).

**Population:** 777 pending rows / 595 stars.
- By robot reason: activity 731, flare-artifact 31, off-target 15 (sum 777, from `b_split.json`).

**The nulls are unchanged from FL:**

| bundle | planet hosts it fires on |
|---|---|
| B1, VSX non-eclipsing variable at ≤ 2″ | 37 of 92 measured |
| B2, SIMBAD Ro*/BY*/RS*/V* | 82 of 138 measured |
| B3 | 1 of 92 |
| B4 | 2 of 403 |

**What drives the failure** (`b_null_drivers.json`). It is physical, not a coding artefact: catalogued planet hosts are rotators.
- **B1's 37 hits, by VSX type:** EP+ROT 27, EP 8, ROT+UV 1, ROT 1.
  - EP is Gaia DR3's "exoplanet transit" class. It is the planet itself.
- **B2's 82 hits:** every one is SIMBAD Ro*. One star also carries V*.

**Dry-run doors, each measured against the 403-host planet union:**

| door | planet-null hits | pending rows it would fire on | rows free of every hold |
|---|---|---|---|
| F1: B1 without EP | 2 (KIC 11253827 Kepler-396, KIC 9775938 Kepler-258) — **FAILS** | 52 | 27 |
| F2: SIMBAD Ro* | 82 — **FAILS** | 484 | 230 |
| **F2: SIMBAD BY* ≤ 2″** | **0 of 138 measured — PASSES** | 24 rows / 16 stars | 15 |
| F2: SIMBAD RS* | 0 | 0 | — |
| F2: SIMBAD V* | 1 — FAILS | 97 | — |
| F3: (B1 without EP) AND B2 | 2 — FAILS | — | — |

**The smallest door that passes its null is "robot says activity AND SIMBAD types the star BY* at ≤ 2″".**
- **Floor caveat:** 265 of the 403 planet-union hosts have no SIMBAD stage measured. "0 of 138" is a measured floor, not a proof over the 403.
- It is proposed only. Building it as a door would touch fingerprinted code (workup/decisions), so it needs shadow + gate and a brief.

**Three-way split of the 777 rows** (`b_split.json`):

| bucket | rows | stars | by robot reason | detail |
|---|---|---|---|---|
| closeable (BY* door, no holds) | 15 | 7 | activity 15 | EPIC 211081593, KIC 11190713, KIC 11856076, KIC 7421325, TIC 206605718, TIC 289726188, TIC 290970527 |
| monotonic | 77 | 57 | activity 65, flare 10, off-target 2 | another run holds the star open 37; latest ruling supersede → open 36; grading mark R 4 |
| needs a human | 685 | 531 | activity 651, flare 21, off-target 13 | held by some guard 260; no null-passing tag 425 |

- Planet-union stars: closeable 0, monotonic 0, needs-human 3.
- Nothing was applied. Item 59 now decides the bulk accept under Matt's OK, with its own guard list. This split is the read-only evidence behind it.

## (c) Human review stack

Files: `scratchpad/item55/REVIEW_01.md` … `REVIEW_05.md`. Data in `c_sheets.json`, ladder counts in `c_open_ladder.json`.
- They are named REVIEW_ because item 59(b) owns SHEET_02.

**Population.** Every Candidates-drawer star except the "Closed by automation" and "Set aside (held)" shelves, minus SHEET_01's 25 stars (item 56 applies those). That leaves 145 stars, sorted by value:
- known-planet hosts first: 8;
- catalogue disagreements next: 0 (SHEET_01 already took every one);
- then uncatalogued: 137.

**What each row carries:**
- the doors (auto-vet flags, pixel, workup outcome, archive tags);
- the catalogue tags;
- a light-curve thumbnail path from the star's own run (90) or another run (55), never a truth-gate copy (0 missing);
- the ladder's current prompt;
- Code's suggested mark.

**Code's marks:**

| mark | stars |
|---|---|
| LOOK | 63 |
| set aside (needs-data) | 31 |
| resolve as pdc-artifact | 23 |
| resolve as activity | 16 |
| keep open | 8 |
| resolve as flare-artifact | 4 |

- **Every row is an open candidate, so any close or set-aside Matt marks is MONOTONIC by name.** The sheet header says so.
- Prompts in the stack: 86. The other 5 of the 91 prompts sit on SHEET_01 stars.

## (d) Candidates drawer, organised and classified (display only)

`d_classify.json` places each of the 493 drawer stars in one class:

| class | stars |
|---|---|
| catalogued variable (VSX/SIMBAD tag on the star) | 243 |
| uncatalogued | 204 |
| KOI FALSE POSITIVE on the star | 19 |
| extra signal on a known host | 14 |
| neighbour-only catalogue tag | 8 |
| catalogue names an EB (period unknown or different) | 4 |
| catalogue EB at our period | 1 |

**Movers under a display-only regroup: 0.**
- The one star whose classification argues for a different OUTCOME is KIC 8559863 (catalogue EB at our period). It is on the MONOTONICITY_LIST below, and SHEET_01 row 2 already closes it as EB by Matt's mark (item 56). No separate action is needed.
- Rendering this regroup on the board needs a `dipper/ledger.py` edit, which is not fingerprinted but does pause the loop. It is deferred to item 57(a)'s board edit, so both land under one loop pause instead of two.

## MONOTONICITY_LIST (for Matt by name; nothing here was applied)

1. **KIC 8559863** — open candidate → closed as EB. Already Matt's mark on SHEET_01 row 2, applied by item 56.
2. **The 77 monotonic pending rows / 57 stars** in `b_split.json` (bucket "monotonic"). Accepting any of them would close a star that another run or a later ruling holds open. Item 59's guards exclude these, and item 59(b) builds SHEET_02 from them.
3. **The 145 REVIEW_01..05 stars.** Every close or set-aside mark there moves an open candidate.
4. **From the RN digest:**
   - RN 51, if it is decided other than (a) (24 open → closed);
   - item 4's re-read (20 dossiers);
   - item 5's marks;
   - item 10's two withdrawals: EPIC 245946528 on k2_survey_v2 and TIC 402104884 on survey_v4 (closed → open).

## Verification

- Every number above was re-measured today from the files named, at the mtimes named.
- No dipper/ module was touched. `git diff --stat dipper/` is empty, so the suite was not run and no gate is due.
- `results/` files that show as modified in git are the survey loop's own writes (v32), not this item's.
