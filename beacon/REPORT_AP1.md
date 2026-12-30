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
