# REPORT — AP1-VETO and AP1-EB-TIGHTEN (Code, 2026-12-27 11:42 PST)

Ruled by Matt 10:55 12-27 (NEXT_BRIEF "AP1-VETO", "AP1-EB-TIGHTEN"). Shadow mode, grading files only. No CS1 door, book or ledger
changed. Every number below is measured over results/surveys/ac1/ledger.jsonl lines 1–372 (sha256 of lines 6656f1878732), at
d5280694 (the new files are not yet committed). Artifacts are in scratchpad/briefAP1/.

## AP1-VETO (beacon/ap1.py 239724e681df, tests/test_ap1_veto.py 8c4a314e432c)
- The fail-first test is in place (collection error with no module), then 6 passed. All 14 crossing rows of MUST_NOT_CLOSE_FITS
  give "veto: not closable", each through a catalogue hit.
- Would-be wrong closes per class, crossing rows, before → after the veto (veto_measure.json):

| class | before | after |
|---|---|---|
| identity | 12 | 0 |
| variability | 5 | 0 |
| instrumental | 6 | 0 |
| eb-door-v1 | 8 | 0 |
| eb-door-v2 | 2 | 0 |

- On all scored rows the before counts are variability 20, instrumental 33, identity 12, eb-door-v1 8 and eb-door-v2 2. Every
  after count is 0.
- On the full ledger, 20 crossing must-not-close rows have a door that fits, not 14. The 12-20 table and its update did not cover
  lines 1–152 or 358–372.
  - The 6 extra rows are lines 25, 72, 110, 127, 131 and 368 (names in OBSERVED, 11:36).
  - All 20 are vetoed.
- Cost on the other AC1 arms: none are blocked. This holds by construction, because the AC1 draw excluded every KOI star from the
  EB, rotation and pulsator arms. It says nothing about what the veto costs on CS1.
- Scope: I read the ruling literally (the broad reading). The veto covers:
  - every KOI cumulative row, any disposition;
  - every ROSTER_v2 row;
  - every row of toi, exofop_tois and k2pandc;
  - every pscomppars host, matched by TIC or within 2".
- The narrow reading (KOI CONFIRMED/CANDIDATE plus the five must-not-close roster classes) also gives 0 after the veto for every
  class. See RULING_NEEDED §AP1-VETO-SCOPE.

## AP1-EB-TIGHTEN
1. **Measured** (eb_clauses.json). On crossing rows, the counts are must-not-close / Kirk-labelled EB / other:
   - eb-door-v1 odd-even ALONE: 6 / 9 / 6.
   - eb-door-v1 secondary alone: 1 / 49 / 2.
   - eb-door-v2, the whole door: 2 / 57 / 2.
2. **Pre-registered** before scoring: PREREG_AP1_EB_CLOSE_v1.md, sha256 b59272c1b34fb007c208957b976d9d879fcb824e268e83b6bd6895a98f995f7c,
   logged in OBSERVED 11:38. Rule v1 requires all three:
   - an EB door fits;
   - a secondary clause fits, OR the star has a Kirk 2016 / VSX EB tag;
   - the veto says closable.
3. **Re-scored** (eb_close_v1.json), crossing rows:
   - **Must-not-close:** v1 fits 3, against 8 under the current rule. After the veto the count is 0, so the bar PASSES. The 3 are
     KIC 11769890 and KIC 11811382 (both KOI, secondary clause) and KIC 11442793 (planet-host roster, through the Kirk tag).
   - **Kirk-labelled EBs:** 63 of 63 retained. 54 of the 63 are retained on the light curve alone, without the tag path.
   - **Others:** 9 → 3.
- Not out-of-sample: step 1 saw all 372 lines. The forward test is `score_eb_close.py 373` at each AC1 summary.
- v1 is not tuned. Two KOI hosts with a secondary clause are still fit before the veto. They are the class's own errors, and the
  veto backstops them.

## From now on
Every AC1 summary carries two things:
- veto_measure.py's per-class before → after table;
- score_eb_close.py on the lines after 372.

---

# REPORT — AP1-MIRA (Code, 2026-12-30 08:18 PST)

Asked by the Beacon analyst, 08:01 12-30 (NEXT_BRIEF line 388): measure only, cached data, no door change. Nothing in the ledger, the book or any door was changed.

**Answer in three lines.**
1. The variability door cannot see KIC 7033135's wave: its search stops at 100 d and the star's period is 289.5 d, and the per-quarter preparation leaves quarter-edge steps instead of a wave. The EB doors then read those steps as an eclipse, and one single event at phase 0.5 as a "secondary".
2. Of 26 scored long-period variables in the CS1 ledger, 4 cross a threshold, and all 4 fold at one Kepler quarter (91.9–94.0 d).
3. **Neither the tightened EB rule nor the veto would have stopped an EB self-close of KIC 7033135.** Only the tripwire rule held it.

Measured over the CS1 ledger's first 5,380 lines (5,284 scored; sha256 of lines 4e401ac1e8e9) and the 27 CS1 identity snapshots, at c7d71ade. Artifact: `scratchpad/briefAP1/mira_measure.json` (49a8ece5f12d) from `mira_measure.py` (8cc8fdb8de59), 08:16:31–08:17:01, cached loads only (no MAST, no AWS). The doors' verdicts are the ledger's; the variability and EB diagnostics were recomputed on the prepared flux and reproduce the ledger verdict for all 26 stars.

## (A) Why variability does not fit KIC 7033135 and the EB doors do

**The star** (VSX "HQ Lyr", type M, period 289.5 d):
- Raw flux, 18 quarters: inside one quarter it changes by up to a factor 7.65 from start to end (Quarter 4; 6.69 in Quarter 7; 2.39 in Quarter 14).
- Prepared flux: the 5th-to-95th percentile spread is 2.9%. The preparation works quarter by quarter, so it flattens the wave and leaves steps where quarters meet.

**Variability door** (R1: a Lomb-Scargle peak AT the fold period, half or double it; R2: a sinusoid at that period removes ≥ 80% of the box depth):
- The door searches 0.25–100 d (MAX_PERIOD). The catalogued period is 2.9 times that limit.
- The fold period is 92.75 d. R1's three candidates:
  - 92.75 d: the nearest peak is at 98.66 d, not at the candidate.
  - 46.37 d: the nearest peak is at 45.24 d, not at the candidate.
  - 185.49 d: outside the door's range.
- The strongest peak inside the range is at 55.48 d. So R1 fails, and R2 never runs (it needs R1's period).
- Beyond 100 d the prepared flux has little left: Lomb-Scargle power 0.017 at 289.5 d (peak 0.027 at 135.9 d).

**EB doors** (fold 92.75 d, depth 2.94%, 12 epochs in the box, the door's n_eff 4.04):
- **"secondary" (both doors):** the door measures a secondary depth of 0.51% at SNR 61 (bar: 5). That depth comes from ONE epoch: of the 15 phase-0.5 epochs, the one at 1419.0 BKJD is 7.7% deep and the other 14 lie between −0.24% and +0.43%. The door counts epochs for the primary (n_eff ≥ 3) but not for the secondary.
- **"odd-even" (door v1):** odd depth 2.68%, even 3.21%, z 26.5 (bar: 3). Door v2's stricter odd-even' is not met (difference 0.53% against a per-epoch scatter of 5.2%).
- The primary itself is the quarter-edge steps: 4 quarter-edge epochs carry 96% of the fold (workup, REPORT_TW_NEW addendum 03:19).

## (B) Long-period variables in the CS1 ledger

**Who they are.** 31 stars on CS1 day lists carry a VSX type M, SR (any), L (any) or LPV. 26 are scored; 1 could not run (KIC 8904619); 4 are on today's list and not reached yet (KIC 4919243, 5212374, 8500614, 10727973). By type among the 26: SR 12, SRS 1, LPV 5, M 4, L 4. One more scored star has a SIMBAD long-period type without a VSX one: no crossing, no door fits.

**Gaia:** not measured. No Gaia DR3 variability class is on disk for the CS1 survey stars (the survey asks VSX and SIMBAD only).

**What each door says (26 stars):**

| Door | Fits | Does not fit | Could not run |
|---|---|---|---|
| variability | 9 | 17 (8 pass R1 only, 9 pass neither) | 0 |
| eb-door-v1 | 2 | 20 | 4 |
| eb-door-v2 | 1 | 21 | 4 |
| instrumental | 6 | 12 | 8 |
| brightening | 0 | 1 | 25 |
| blend | 0 | 0 | 26 |
| identity | — | 19 known-tagged-only | 7 |

- **Variability by type:** Mira 0 of 4; LPV 0 of 5; SR/SRS 7 of 13; L 2 of 4.
- **When it fits, it is usually not the catalogued wave.** Of the 12 stars with a VSX period over 100 d, the door fits 4, each on a fold of 15.9–24.4 d; only 1 of the 12 folds within 10% of the VSX period, half or double it. Of the 10 with a VSX period of 100 d or less, 4 do.
- **No door fits** 9 of the 26. None of the 9 crosses a threshold.

**The crossers (4 of 26), all folding at one quarter:**

| Star | VSX | Scores | Fold | Door that fits |
|---|---|---|---|---|
| KIC 7033135 | M, 289.5 d | S 91.1 and P 293.0 (tripwire) | 92.75 d | eb-door-v1, eb-door-v2 |
| KIC 4937327 | M, 210 d | P 142.4 | 91.86 d | instrumental |
| KIC 4919121 | SR, 47.85 d | P 61.9 | 92.98 d | eb-door-v1 (odd-even only) |
| KIC 8950928 | LPV, 45.32 d | P 73.4 | 94.01 d | instrumental |

- All 4 Miras fold at 90.5–93.9 d whether or not they cross. In all, 7 of the 26 fold within 88–98 d.

## (C) Would the tightened EB rule and the veto have stopped an EB self-close?

The rule of PREREG_AP1_EB_CLOSE_v1.md (b59272c1b34f; the file re-hashed and checked before this ran) applied to these CS1 rows exactly as score_eb_close.py applies it to AC1 rows. Shadow mode; it closes nothing.

| Star | Current rule (any EB door fits) | v1 rule (secondary or EB tag) | Veto | v1 after veto |
|---|---|---|---|---|
| KIC 7033135 (Mira) | would close | **would close** (secondary clause) | no hit: closable | **would close as EB** |
| KIC 4919121 (SR) | would close | stopped (odd-even only, no tag) | no hit | stopped |

- **KIC 7033135: no.** The secondary clause satisfies v1's light-curve path, and the star is in no KOI, roster or planet catalogue, so the veto has nothing to say. What held it was the tripwire rule (both scores cross).
- **KIC 4919121: yes,** v1 stops it. It crosses on one score only, so the tripwire rule would not have.
- The star's own catalogue class is not consulted: VSX and SIMBAD both call KIC 7033135 a Mira, and neither the EB doors nor v1 nor the veto reads that.

## What the measurement points at (for the analyst; nothing was changed)

1. **The secondary clause has no epoch count.** One event at phase 0.5 passes it. A count like the primary's (n_eff ≥ 3) would have failed here: one epoch carries about 90% of the secondary.
2. **A fold at one Kepler quarter (88–98 d) is the signature here:** all 4 crossers and all 4 Miras. That is a preparation artefact on large-amplitude, long-period stars.
3. **A contrary catalogue class does not block an EB self-close.** A VSX M, SR or L tag could (as the veto does for planets).
4. **The variability door's 100-d limit** leaves every Mira outside it by design; raising it would not help while the preparation removes the wave quarter by quarter.

Any of these as a rule change is a new pre-registration (v2), and a change to a CS1 door is a monotonicity event listed for Matt by name first.

## AP1-EB-TIGHTEN-2 — two extra conditions for an EB self-close (Code, 2026-12-30 18:20 PST)

Asked by the Beacon analyst, 18:01 PST 12-30. Shadow mode only: no CS1 door, ledger, book or verdict changed.

**Result: with both conditions the EB class makes 0 would-be wrong closes on the CS1 crossings and 0 must-not-close closes on AC1. Condition 1 does that by itself. Condition 2 costs one known EB and blocks nothing that condition 1 misses.**

- Pre-registration: `scratchpad/briefAP1/PREREG_AP1_EB_CLOSE_v2.md`, sha256 795bfed854f9…, logged in OBSERVED (line 5851) before any re-score.
- Scorer: `scratchpad/briefAP1/score_eb_close_v2.py` (5cf4cadfc3d0); output `eb_close_v2.json` (ebaa8c6c75ed); cached light curves only, 104 s.
- Base rule: v1 (b59272c1b34f) with the veto. Condition 1 (class conflict): a non-EB variability tag blocks the close unless a Kirk or VSX EB tag is present. Condition 2 (quarter fold): blocked when the fold is 88–98 d (2a), or n_eff < 3 (2b), or ≥ 50% of the fold signal lies within 1 d of a quarter edge (2c).

### AC1
Measured over the 159 crossing rows in ac1 ledger lines 1–466 at 309e2755, scratchpad/briefAP1/eb_close_v2.json:

| Group | Crossing rows | An EB door fits | v1 + veto | + condition 1 | + condition 2 | + both |
|---|---|---|---|---|---|---|
| Must-not-close | 35 | 9 | 0 | 0 | 0 | 0 |
| Labelled EB (Kirk) | 91 | 81 | 81 | 81 | 80 | 80 |
| Other (rotation and pulsator arms) | 33 | 14 | 5 | 1 | 5 | 1 |

- **Bar, 0 must-not-close closes after the veto: PASS** (0).
- **"Must keep the 63": 62 kept.** On lines 1–372 v1 kept 63 labelled EBs and v2 keeps 62. On all 466 lines it is 81 and 80. Dev: 48 of 48. Held-out: 32 of 33.
- **The one lost: KIC 4054905** (line 54, held-out, Kirk EB). Its fold is 91.48 d, so 2a blocks it; 2c also holds (67% of its secondary signal is within 1 d of a quarter edge); n_eff is 5.0. Condition 1 does not touch it. A real long-period EB at the quarter length is exactly what 2a cannot tell from the artefact.
- **Condition 1 removes 4 of the 5 "other" closes**, all wrong closes of stars from the rotation and pulsator arms: KIC 4949295 (VSX ROT), KIC 5620711 (VSX ROT), KIC 10213964 (VSX DSCT|GDOR|SXPHE; SIMBAD dS*), KIC 11093203 (VSX DSCT|GDOR|SXPHE). Condition 2 removes none of them.
- **Still closed under both: KIC 9956120** (line 405, dev, fold 0.73 d, secondary clause): it carries no VSX or SIMBAD variability tag, so condition 1 has nothing to read.

### CS1
Measured over the 147 crossing stars in cs1 ledger lines 1–5,564 at 309e2755, scratchpad/briefAP1/eb_close_v2.json. Class: the answer key first (23 stars ruled by Matt), then an EB tag, then a non-EB tag, else unlabelled.

| Rule | Would-be wrong closes | Which |
|---|---|---|
| Today's rule (any EB door fits) | 8 | instrument 2, pulsator 3, pulsator/rotation 1, rotation 1, rotational-spots 1 |
| v1 + veto | 3 | KIC 7033135 (the Mira, ruled instrument), KIC 8255839, KIC 2721835 (both VSX DSCT|GDOR|SXPHE) |
| + condition 1 | 0 | |
| + condition 2 | 2 | KIC 8255839, KIC 2721835 remain |
| + both | 0 | |

- **Bar, 0 would-be wrong closes under both conditions: PASS** (0). KIC 7033135 is in-sample (the conditions were written after it); the two pulsators are not.
- **Stars each condition changes:** condition 1 blocks KIC 7033135, KIC 8255839 and KIC 2721835. Condition 2 blocks only KIC 7033135 (fold 92.75 d; 86% of its primary signal within 1 d of a quarter edge; n_eff 4.0).
- **Still closed under both, 12 stars:** 2 EB-tagged (KIC 8129631, VSX ELL; KIC 8630455, VSX E) and 10 unlabelled (KIC 10934543, 5739026, 4842735, 9605643, 9782947, 8556061, 8509694, 7620801, 11020521, 12117243). The unlabelled ones are neither right nor wrong: no catalogue or ruling says what they are.
- 2b (n_eff < 3) fired on no star in either survey.

### What to take from it
1. **Condition 1 carries the result.** It removes every known wrong close in both surveys and costs no labelled EB.
2. **Condition 2 adds nothing here and costs KIC 4054905.** As pre-registered it is kept in the tally; I would not adopt 2a as a block. If a quarter-fold guard is wanted, 2c is the part that describes the artefact, and it needs its own test.
3. **Condition 1 is only as good as the catalogues.** It cannot help a star with no tag (KIC 9956120 on AC1; the 10 unlabelled on CS1). Gaia DR3 variability classes are not on disk for these stars and were not used.
4. **The out-of-sample evidence is thin:** two CS1 pulsators and four AC1 stars. The forward test (AC1 lines after 466, CS1 lines after 5,564, same file) is the fair one.

### Choices of mine inside the analyst's wording
- VSX RS and BY count as a conflict; VSX ELL counts as an EB tag, as in the identity door's table. That rescues KIC 8129631 (VSX ELL, SIMBAD dS*).
- SIMBAD cone matches are not read (they can be a neighbour); only the star's own SIMBAD entry.
- Types met that are in neither list (neutral by the rule): SIMBAD "TT?" once on AC1; VSX "roAm" and "roAp" once on CS1, on a star already in conflict through ACV and SXARI.

### One fault of mine
The first run (18:15–18:17) could not compute condition 2 for any row: the scorer read the cached segments the wrong way. Condition 1's numbers were on screen at that point. I fixed the scorer, not the rule, and re-ran; the first output is kept as `eb_close_v2_run1_c2_could_not_run.json`. Condition 1's numbers are the same in both runs.

### AP1-EB-TIGHTEN-2 — first forward rows (Code, 2026-12-30 23:45 PST)

Measured over the 11 crossing rows in ac1 ledger lines 467–494 (tonight's run, scored after the pre-registration) at 309e2755, scratchpad/briefAP1/eb_close_v2_to494_5564.json; same file 795bfed854f9, unchanged:

- Must-not-close: 0 closes (bar holds).
- Labelled EBs (Kirk): 4 closed by v1, 4 kept under both conditions. None lost.
- **One would-be wrong close gets through: KIC 9410527** (line 481, pulsator arm, held-out; fold 0.99 d, secondary clause). Condition 1 had nothing to read: VSX has no entry for it, and SIMBAD did not answer that night (both lookups "no response"). Condition 2 does not apply (n_eff 1,157).
- **What that shows:** as pre-registered, a failed catalogue lookup counts the same as "no conflict tag". That breaks "could-not-run is not a pass". A v3 would have to say that a star whose SIMBAD lookup failed is "condition 1 could not run" and is not closed. I have not changed v2.
- Also tonight: KIC 5640750 (line 483), a Kirk EB that crosses both scores with n_eff 2.15, so neither EB door runs on it. It is never an EB self-close under any version, and 2b never gets to act on it.

## AP1 EB self-close: FORWARD test (Code, 2026-12-31 08:18 PST; analyst ruling 08:01 12-31)

**The rule tested:** v1 + veto + condition 1 (class conflict), frozen at pre-registration 795bfed854f9. Condition 2 (quarter fold) is a warning flag only. Shadow mode: no ledger, door, dossier or book changes. Script `scratchpad/briefAP1/forward_eb_close.py` (98dbabecac72), which runs the unchanged v2 scorer and tallies the new lines.

**Words:** "would close" = the rule closes the row as an eclipsing binary. Right = a Kirk 2016 EB (AC1), or an EB in the answer key or catalogues (CS1). Wrong = a must-not-close row or a rotation / pulsator arm row (AC1), or a non-EB class (CS1). Unlabelled = no class anywhere (CS1 only). Precision = right / (right + wrong); the 95% lower bound is the one-sided exact (Clopper-Pearson) bound.

### Per day

| Day | Lines | Rows v1 + veto would close | Blocked by condition 1 | Would close | Right | Wrong | Unlabelled |
|---|---|---|---|---|---|---|---|
| AC1, night of 12-30 (scored after the pre-registration; before the ruling's start date) | 467–494 | 5 | 0 | 5 | 4 | 1 | n/a |
| CS1, 12-31 so far | 5,565–5,674 | 2 | 2 | 0 | 0 | 0 | 0 |
| AC1, 12-31 | none yet (runs tonight) | | | | | | |

Measured over those ledger lines at 309e2755: `scratchpad/briefAP1/forward/eb_forward_2026-12-30_night.json` (824b188aa39c) and `eb_forward_2026-12-31_to5674.json` (a65c93fa014e). The CS1 row is the day so far; the day's final row is written at the close.

### The rows

- **AC1 right (4):** KIC 5374999, 8097902, 9935245, 3956545: all Kirk EBs with a VSX EB type.
- **AC1 wrong (1): KIC 9410527** (line 481, pulsator arm, held-out; fold 0.99 d). Condition 1 did not block it because it had nothing to read: VSX has no entry, and both SIMBAD lookups failed that night ("no response"). **The 08:01 ruling's count of wrong closes (one, KIC 9956120) was written before this row was reported; with it the count on AC1 "other" rows is two.**
- **CS1 blocked by condition 1 (2):** KIC 7274171 (the held Mira HN Lyr; VSX M, SIMBAD Mi*; fold 92.05 d) and KIC 4990101 (VSX SRB, SIMBAD LP*; fold 89.20 d). Both also carry the quarter-fold flag. Without condition 1 both would have closed as eclipsing binaries.

### Precision on AC1 held-out, forward rows only

| Rows | Would close | Right | Wrong | Precision | 95% lower bound |
|---|---|---|---|---|---|
| Lines 467–494 (night of 12-30) | 4 | 3 | 1 | 75% | 25% |
| From 12-31 on | 0 | | | not measurable yet | |

Four rows is too few to say much: the lower bound is 25%.

### One point for the rule (not changed by Code)

A failed catalogue lookup is read as "no conflict tag". That is how KIC 9410527 got through. Under "could-not-run is not a pass", a row whose SIMBAD lookup failed should count as "condition 1 could not run" and not close. That would be a change to the frozen rule, so it is the analyst's or Matt's to make; the forward tally keeps the rule as frozen and counts the row as wrong.

### Forward test, CS1 2026-12-31 final (Code, 17:22 PST)

Measured over cs1 ledger lines 5,565–5,864 (day 25, all 300 stars) at 51341592, `scratchpad/briefAP1/forward/eb_forward_2026-12-31_cs1.json` (c5a19d2c8bc7); rule and pre-registration unchanged.

| Day | Lines | Rows v1 + veto would close | Blocked by condition 1 | Would close | Right | Wrong | Unlabelled |
|---|---|---|---|---|---|---|---|
| CS1, 12-31 (final) | 5,565–5,864 | 3 | 2 | 1 | 0 | 0 | 1 |

- **Blocked (2):** KIC 7274171 (held Mira) and KIC 4990101 (semi-regular), as in the morning's table.
- **Would close, unlabelled (1): KIC 8682132** (line 5683; fold 0.601 d; eb-door-v1 secondary clause; variability also fits; SIMBAD type "*", no VSX row, no answer-key row). There is no label to grade it against, so it counts neither right nor wrong. A 0.6-d fold with a secondary is what a contact binary looks like, and also what a spotted rotator or a pulsator at twice its period can look like; I have not examined it.
- Precision on CS1 today: not measurable (no labelled would-close row). AC1 from 12-31 on: tonight's run, reported when it ends.

## Forward test, AC1 night of 2026-12-31 (lines 495–526) — 23:29 PST 12-31

Rule frozen at pre-registration 795bfed854f9: v1 + veto + condition 1; condition 2 a warning flag only. Measured over ac1 ledger lines 495–526 (32 scored) at 84d5c53f, `scratchpad/briefAP1/forward/eb_forward_2026-12-31_ac1.json`.

| | Count | Stars |
|---|---|---|
| v1 + veto would close | 2 | KIC 5041843 (515), KIC 8285394 (520) |
| Blocked by condition 1 | 1 | KIC 8285394 (rotational-spots arm; VSX says ROT) — the block is right |
| **Would close** | **1** | KIC 5041843 (eclipsing-binary arm, held-out; Kirk EB; fold 0.91 d) |
| Right | 1 | |
| Wrong | 0 | |
| Unlabelled | 0 | |

- AC1 held-out tonight: 1 right of 1; precision 100%, 95% lower bound 5% (one star).
- The three must-not-close rows that crossed with an EB door fitting (KIC 8780959, KIC 8494142, KIC 6061773; lines 498, 506, 518) are not closed: none is a close under v1 + veto.
- Running forward total on AC1 held-out since the rule was frozen (12-30 night and 12-31 night): 4 right of 5 would-close rows; the one wrong is KIC 9410527 (12-30).
- CS1 on 12-31 was reported above (1 would close, unlabelled).

## Forward test, CS1 day 26, 2027-01-01 (lines 5,865–6,164) — 14:54 PST 01-01

Rule frozen at pre-registration 795bfed854f9: v1 + veto + condition 1; condition 2 a warning flag only. Measured over cs1 ledger lines 5,865–6,164 (day 26, all 300 scored) at 4a2a657d, `scratchpad/briefAP1/forward/eb_forward_2027-01-01_cs1.json` (d75d74bb5217).

| Day | Lines | Rows v1 + veto would close | Blocked by condition 1 | Would close | Right | Wrong | Unlabelled |
|---|---|---|---|---|---|---|---|
| CS1, 2027-01-01 | 5,865–6,164 | 1 | 0 | 1 | 0 | 0 | 1 |

- **Would close, unlabelled (1): KIC 11235671** (line 6,036; periodic score 77.39 against 60.80; fold 12.96 d; both eclipsing-binary doors fit on the secondary clause; no conflict tag). It is the day's only crossing. There is no label to grade it against, so it counts neither right nor wrong; I have not examined it.
- Precision on CS1 today: not measurable (no labelled would-close row).
- AC1 for 01-01: tonight's run, reported when it ends.

## Forward test, AC1 night of 2027-01-01 (lines 527–581) — 23:40 PST 01-01

Rule frozen at pre-registration 795bfed854f9: v1 + veto + condition 1; condition 2 a warning flag only. Measured over ac1 ledger lines 527–581 (55 scored) at 5a14ef67, `scratchpad/briefAP1/forward/eb_forward_2027-01-01_ac1.json`.

| | Count | Stars |
|---|---|---|
| v1 + veto would close | 10 | lines 527, 535, 539, 543, 547, 555, 559, 563, 565, 575 |
| Blocked by condition 1 | 0 | |
| **Would close** | **10** | |
| Right | 9 | nine Kirk eclipsing binaries (KIC 10854621, 3232823, 11247386, 3353233, 6615041, 8654097, 4936680, 7591456, 9346655) |
| **Wrong** | **1** | **KIC 4752731** (line 565; pulsator arm, held-out; fold 1.15 d; secondary clause) |
| Unlabelled | 0 | |

- **The wrong one:** KIC 4752731 is on the list as a pulsator, and VSX types it EW, so condition 1 sees an eclipsing-binary tag and no conflict tag and lets the close through. Either the list's label or the VSX type is wrong for this star; I have not examined its light curve. Under the frozen rule it counts as wrong.
- AC1 held-out tonight: 6 right of 7 would-close rows; precision 86%.
- Running forward total on AC1 held-out since the rule was frozen (nights of 12-30, 12-31, 01-01): 10 right of 12 would-close rows; the two wrong are KIC 9410527 (12-30) and KIC 4752731 (01-01).
- The three must-not-close or non-EB rows that crossed tonight without closing: KIC 6921944 and KIC 9289704 (must-not-close-koi arm; no EB door fits), KIC 12018805 (rotational-spots; no EB door fits), KIC 10989859 (pulsator; no EB door fits).
- CS1 day 26 was reported above (1 would close, unlabelled).
- **SIMBAD did not answer on 17 of tonight's 55 rows** ("no response" on the identifier lookup on 17, on the cone lookup on 15; no 403 or 429 in the run log, so it is "did not answer", not a refusal). Six of the ten would-close rows are among them (lines 527, 535, 547, 563, 565, 575), **including the wrong one, KIC 4752731**: for it condition 1 saw VSX only. This is the point already raised for KIC 9410527 on 12-30: a failed lookup is read as "no conflict tag". If a row whose SIMBAD lookup failed counted as "condition 1 could not run" and did not close, tonight would be 4 would-close rows, 4 right, 0 wrong (and 5 right closes would be lost). I have not changed the frozen rule; whether to change it is the analyst's or Matt's.
