# REPORT — NEXT_BRIEF item 59, ACCEPT THE AUTO-CLOSES (with amendments d, e)

Written by the Dipper code session, 18:58 PST 11-17 (`date`), at HEAD 3b95da6b.

**Nothing was applied. No verdict, ruling or board row changed. No `dipper/` module was touched.** All scripts and outputs are in `scratchpad/item59/`.

Population: `auto-closed-pending` rows in `results/coverage.csv` (mtime 17 Nov 17:06:21) — **777 rows / 595 stars**. By robot reason: activity 731, flare-artifact 31, off-target 15.

## Why nothing was applied (read this first)

1. **There is no engine writer for "Matt accepts an automation close."**
   - `decisions.resolve` refuses a star that already has a verdict, and every pending row already has the robot's verdict.
   - `close_by_concurrence` is a machine path, so it cannot carry Matt's OK as provenance.
   - A direct JSON write would bypass the "every change through the engine's normal path" rule.
   - This is **RULING_NEEDED 73**. Code's rec is (a): a `decisions.accept_auto_close` writer plus `dipper accept`, built under shadow + truth gate.
2. **As literally written, guard (a)'s "no C4/C6 score" excludes every remaining row.**
   - 652 of the 777 rows have C4 = COULD-NOT-RUN. 339 have C6 = COULD-NOT-RUN.
   - If COULD-NOT-RUN counts as "no score" (PROTOCOL: could-not-run is never a pass), **0 rows qualify**.
   - Three readings were measured (below). The choice is the analyst's, or Matt's.

## (a) Dry run (`dryrun59.py` → `dryrun59.json`)

Guard hits, counted over all 777 rows (a row can hit several):

| guard | rows |
|---|---|
| no C4/C6 score (None or COULD-NOT-RUN) | 760 |
| human ruling in dossier store | 308 |
| monotonic (previous grade open/held) | 77 |
| other-run verdict conflict | 23 |
| C4/C6 DISAGREE | 17 |
| planet host (KOI CONF/CAND, truth roster, planet union of 403) | 15 |
| RN 51 row | 10 |
| neighbour-only tag | 7 |
| RN 56/57 reopen | 3 |
| filed | 1 |

C4 and C6 values over the 777 rows:

| | COULD-NOT-RUN | AGREE | DISAGREE | None (never scored) |
|---|---|---|---|---|
| C4 | 652 | 3 | 13 | 109 |
| C6 | 339 | 325 | 4 | 109 |

Accept list under each reading of "no C4/C6 score" (all other guards applied unchanged):

| reading | definition of "no score" | rows | stars | by robot reason |
|---|---|---|---|---|
| **V2 (literal, PROTOCOL-consistent)** | None or COULD-NOT-RUN | **0** | 0 | — |
| V1 | None only | 330 | 176 | activity 318, off-target 9, flare-artifact 3 |
| V1b | V1, plus at least one of C4/C6 AGREE | 218 | 96 | activity 212, flare-artifact 3, off-target 3 |

- **Code's rec: V1b.** Of the three, it is the only reading where every accepted row has a measured second opinion agreeing with the door.
- V1 would accept 112 rows with no AGREE anywhere (both scores COULD-NOT-RUN).
- The per-row lists are in `dryrun59.json` (`variant_V1`, `variant_V1b`).
- Applying any of them waits on RN 73's writer.

## (b) SHEET_02 — monotonic rows by name

Files: `SHEET_02a.md` (30), `SHEET_02b.md` (30), `SHEET_02c.md` (17). Data in `sheet02.json`.

- **77 rows / 57 stars.** Each row's acceptance would move an open or held star to closed.
- Code's recs: **D 47, L 23, A 7.**
- How the recs were set:
  - The same signal is open on another run → D (decide it there).
  - The other run's open copy is a different signal → A.
  - EC k (i) machine reopen: C4 now AGREE → A, DISAGREE → D, otherwise L.
  - Matt's set-aside → D (route to item 57's revisit shelf).
  - A restore that was a write-path test → L.
  - Grading mark R → L.
- The amendment (e) section ("catalogue says not-a-planet, your earlier ruling kept it open") is **empty**; see (e).

## (c) What stays pending

| reading | accepted | still pending |
|---|---|---|
| V2 (literal) | 0 | 777 rows / 595 stars |
| V1 | 330 / 176 stars | 447 rows |
| V1b | 218 / 96 stars | 559 rows |

Under every reading the 308 human-ruled rows keep Matt's ruling, and the 77 SHEET_02 rows wait for his marks.

**RN 71 is recorded as DECIDED** (by Matt's 18:10 OK with the analyst's guards, this item), in `RULING_NEEDED.md` under RN 71.

## (d) Planet-host rows: engine check (`planethosts59.py` → `planethosts59.json`)

- **15 pending rows sit on known planet hosts, all on kepler_ttv runs** (v1 2, v3 4, v4 4, v5 2, v6 2, v7 1).
- **The engine masked all 33 known KOIs on those hosts TTV-aware.**
  - The masks come from the run's registry (`kepler_ttv_targets_vN.csv.json`) or the record's `known_signals_ttv`.
  - No closed signal is itself a known planet (1:1).
  - **Recall misses: 0.** Recovery is not the test on these runs, because the TTV campaign masks known planets by design.
- **One flag — possible mask leak: KIC 9839821 on kepler_ttv_v5.**
  - The closed signal is P = 547.816 d. That is 3:1 of masked K02012.02 (CONFIRMED, P = 180.922 d), 0.93% off 3P.
  - A real TTV system's transit wings leaking past the mask would look like this.
  - The same star is (e)'s one "says planet" row.
  - **Improvement work:** check the K02012.02 mask width at that star's epochs.
- These rows are not bulk-closed under any reading.

## (e) The 308 human-ruled rows (`human59.py` → `human59.json`)

**Population:** 308 rows / 291 stars (KIC 276 rows, EPIC 28, TIC 4).

What counts as an AUTHORITATIVE classification of OUR signal, verifiable on disk:
- the local KOI cumulative snapshot (`data/catalogues/cumulative_2026-10-15.csv`): same KIC, period 1:1 or harmonic p/q (p, q ≤ 3) within 1%;
- the Kepler EB catalogue (Kirk+2016) or the TESS EB catalogue (Prsa+2022): same rule.
- **SIMBAD/VSX with a period: none usable.** The stored archcheck stage-1 SIMBAD rows and stage-3 VSX rows carry no period field (checked on a VSX row, e.g. KIC 3641130: type ROT, no period). A typed tag without a period does not count, per the amendment.
- EPIC stars have no KOI, and neither EB catalogue lists them. So all 28 EPIC rows land in bucket 4 by construction.

| bucket | rows | stars |
|---|---|---|
| 1. agrees with closing → CLOSE | **0** | 0 |
| 2. says planet → do not close | **1** | 1 |
| 3. would move a graded verdict → SHEET_02 section | **0** | 0 |
| 4. no authoritative classification → keep Matt's ruling | **307** | 290 |

**Bucket 2:**
- **KIC 9839821, kepler_ttv_v5**, robot activity.
- K02012.02 is CONFIRMED at P = 180.9217 d. Ours is 547.8164 d (3:1). Matt's last ruling: 2026-10-29, holding open.
- Same star as (d)'s mask-leak flag. It is listed as possible engine error, not ruling error.

**Bucket 4, near misses:**
- **23 rows have a KOI on the star but not at our period.**
  - 9 are TTV-campaign hosts whose confirmed planets were masked; our closed signal is something else.
  - 10 are koi_fp hosts; their KOI is a FALSE POSITIVE at a different period.
  - 4 are other runs (kepler_survey_v7 1, kepler_active 3); each has a FALSE POSITIVE KOI at a different period.
- **1 row has an EB-catalogue entry at a different period:** KIC 7678434.
- The list is in `human59.json` (rows with bucket 4 and `koi_on_star`).

**Tolerance check.** At 2% and 5% (instead of 1%), the buckets would change:

| tolerance | moves |
|---|---|
| 2% | KIC 7456380 (K05391.01 FP nt, 368.73 vs ours 375.21) → bucket 3 |
| 5% | adds KIC 9392016 (K07935.01, 350.65 vs 360.97) → bucket 1; KIC 5364090 (K05153.01, 354.63 vs 366.31) → bucket 3 |

- Every extra match at the looser tolerance is a **~1-year KOI against a ~1-year signal of ours**: the Kepler-year alias family of item 58.
- A 2–5% period mismatch over a 4-year baseline is a different ephemeris, not the same signal.
- So 1% stays the bar; the looser matches are reported here, not acted on.

**Answer to Matt's question.** For his 308 early rulings, the catalogues on disk give **no authoritative classification at our period that agrees with closing**. They give one that says planet, on a star the engine itself is suspect on. Matt's rulings stand as they are.

## Commit

The item 59 artifacts are committed with items 57/58 under PROTOCOL "Git, automated". The suite was not run, because no `dipper/` change was made. Gate: none.

## RN 75 (a) — the 8 refused V1b rows (applied 2026-11-18 07:51:26–07:59:19 PST)

Decided by the analyst at 07:40 (RN 75 (a) then (b)), under Matt's 18:10 11-17 V1b OK.

**Dry run first.** scratchpad/item59/rn75_dryrun.json, 07:50, read-only, coverage.csv mtime as stamped in the file. All 8 records were auto-closed-pending, FP pending-matt, catalogue guard no-match. Each was served the sibling accept RN 75 names, so each would get affirm + accept.

**The affirm notes record the differences rather than denying them.** Each served sibling accept was about a detection that differs from this record's:
- 5 of 8 differ in period by 81–186 grid steps.
- TIC 77957301 differs by 1.300 → 1.937 d, about a 3/2 alias.

So no affirm claims the detections are the same. Each says this record is itself a V1b row, accepted on its own row (its own C4/C6 agree). The differences are stored in the affirm's `affirms.differences`.

**Apply.** Log: scratchpad/item59/rn75_apply.jsonl.
- 6 records: affirm written, then accept written.
- 2 records (TIC 231017428 regen_v2 v6, TIC 290970527 regen_v2 v7): the affirm refused with "nothing to affirm". Once their regen_v1 sibling was accepted, the newest ruling's basis matched them, so no banner was served. The script wrongly skipped their accept (lesson L0545).
- I re-probed those 2 (dry: would write) and accepted them separately (rn75_apply2.py, 07:54:32).

**Before → after.** Coverage diff against scratchpad/item59/coverage_before_rn75.csv:
- **exactly 8 rows moved, all auto-closed-pending → fp-resolved**;
- 1 new row (kepler_survey_v33, null — the running survey);
- 0 rows gone.

Tally after: fp-resolved 845, auto-closed-pending 561, over 9220 rows.

**V1b is now 218/218 applied.**

**Banners.** Re-audit: scratchpad/item59/banner_audit_after_rn75.json, over the 135 stars item 60 touched. 14 → **6** records with a "decision about a different detection" banner. The 6 left are exactly RN 75's non-V1b ones, which (b) addresses:
- KIC 11296561 / kepler_survey_v8 (auto-closed-pending)
- KIC 11296561 / regen_v1_kepler-duotransit_kepler_targets_v8 (null)
- KIC 4352328 × 2 regen copies (null)
- KIC 11190713 × 2 regen copies (null)

**Still open in item 59 / RN 75: (b).** Scope accept/note rulings to their own run's detection so they are not served on sibling records. decisions/dossier are fingerprinted, so this needs its own shadow + truth gate cycle.

## RN 75 (b) — accept/note scoped to their own detection (live since 08:08:07)

**The change: `dipper/dossier.py` only** (0d03acc0f436, backup scratchpad/item59/pre_swap). It is NOT fingerprinted, so there is no gate; c8e3e313ef20 still PASSED.

`governing_ruling` now drops an `accept` or `note` decision ruling (`OWN_DETECTION_ACTIONS`) from a record's walk when its basis EXPLICITLY differs from that record. Such a ruling stays in the store and governs its own record, and any identical regen copy, since the basis matches there. Every other action keeps its existing behaviour: concur, affirm, supersede, and the star-scoped set-aside/restore/close/submit.

**Test:** tests/test_rn75_scope.py, 13/13. It covers:
- accept and note not served on a different detection;
- each still governing its own record and an identical regen copy;
- concur and affirm unchanged;
- an earlier real banner not hidden by a later accept.

**Corpus sweep** (all 9220 coverage rows, live vs shadow, 08:03; scratch run59b):
- live had 6 stale-decision banners, shadow **0**: exactly the RN 75 (b) six (KIC 11296561 ×2, KIC 4352328 ×2, KIC 11190713 ×2);
- 0 banners new, 0 changed;
- outcomes identical for all 9220 rows.

**Suite:** scratchpad/suite/2026-11-18item57c, 185/185. test_fb_basis_live_copy, which failed on the RN 75 banners in the last two suites, now passes.

**Item 59 is DONE:**
- (a) V1b is 218/218 accepted.
- (b) SHEET_02 and (c)–(e) were reported above.
- RN 75 (a)+(b) are applied.

Sweep script and outputs: scratchpad/item59/sweep/.
