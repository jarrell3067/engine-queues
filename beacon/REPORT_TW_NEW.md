# REPORT_TW_NEW — closer look at the two day-15 tripwires (Code, 2026-12-16 08:24 PST)

The brief is TW-NEW-WORKUP, NEXT_BRIEF line 309 (analyst, 08:02 PST 12-16). It extends Matt's TW12-WORKUP order of 21:35 PST 12-12.

How it was run:
- **Data:** cached only. MAST access was refused in code: grade_ct1's raiser was installed, and every load had to be answered by its sidecar. Run under nice -n 10 on Mac mini #2, alongside CS1 day 15 (pid 78252).
- **Scope:** read-only on ledgers, dossiers and the book. **Nothing was closed or moved. Both stars stay HELD for Matt.** FILING HOLD.
- **Mirror:** this report is in scratchpad/queue only. The brief asks for a mirror "to beacon/", but beacon/ is the Python package. I'll mirror it once the analyst names the path.

Where the numbers come from:
- **Scripts:**
  - scratchpad/briefWK/tw12.py (34b4b114c785): the same script, unchanged, run on the two stars at 08:20:25.
  - scratchpad/briefWK/tw_new_extra.py (c4525026c076): new, for this brief's extra checks.
- **Outputs:**
  - scratchpad/briefWK/tw12/wk_10979733.json (a32ef3d07c90)
  - scratchpad/briefWK/tw12/wk_5788332.json (32d328f1b307)
  - scratchpad/briefWK/tw12/extra_checks_new.txt (e23716495d1d)
- **Commit:** 70922c1e (no commit yet for these files).
- **Population:** each star's own prepared and raw Kepler long-cadence flux. The co-timing pool is every scored line in the six survey ledgers (sv3, sv4, sv4_retry, sv5, cs1, cs1_retry) as they stood at 08:20. The cs1 ledger had 3,781 lines at 08:19.
- **Re-score check:** for both stars, the re-score of the prepared flux reproduces the ledger's S exactly: 193.54 and 220.93.
- **Terms:** as in REPORT_TW12. "share" is one epoch's share of the fold's positive signal; n_eff is 1/Σshare². For co-timing, N is the number of unrelated stars with a top event within ±Δ, M is how many other modules they sit on, and "fires" means K and Q are both true. The p cut for this pool is 9.78×10⁻⁶.
- **Quality flags:** bit names come from lightkurve's KeplerQualityFlags table. My first pass of the extra checks used a hand-written bit table that was wrong. It was rewritten and re-run before any number below was taken.

| star | ledger:line | best reading (one word) |
|---|---|---|
| KIC 10979733 | cs1:3728 | instrument (quarter 2 only); not certain |
| KIC 5788332 | cs1:3756 | instrument (start of quarter 5) |

## KIC 10979733 (Kp 11.42; Teff 5780 K; R★ 1.00 R☉ from the DR25 stellar row)

**What the ledger has:**
- Scores: S 193.54 and P 176.16. Both cross.
- Fold: 47.673 d, 30 epochs. Every door's standing is none.
- Doors: brightening, variability and instrumental do not fit. Instrumental's clause I3 is met, but the door does not fit. Its I4 comparison had too few stars: only 1 on the same channel.
- Identity: DOES-NOT-FIT. SIMBAD names it only "2MASS J19351153+4824257", type "*".
- Local catalogues: no row in Kirk 2016 EB, KOI cumulative, DR25 TCE, McQuillan 2014, Davenport 2016, Murphy 2019 or Benko 2010.

**Why three doors could not run (the ledger's own reasons):**
- **eb-door-v1 and eb-door-v2:** "n_eff 2.16 < 3 (effective epochs carrying the dip)". The fold's signal sits in only 2 of its 30 epochs (shares 0.52 and 0.44), and both EB doors need at least 3.
- **blend:** "not run in the survey: the blend door needs pixel files (TPFs) the survey does not fetch; see KG1". It never runs in CS1.

**Second event: yes, but only in quarter 2.**
- All ten of the scorer's strongest events lie in quarter 2. They form three clusters: about 170.8–172.8 BKJD, 184.2–187.2 and 231.6–233.2. The quarter runs 169.51–258.48 BKJD.
- The 47.67-day fold is just the gap between the second and third clusters. The other fold epochs carry nothing: median depth 9×10⁻⁶. The one exception is epoch 29 (Q16, 1519.05), at 0.12%.
- The scorer's 39 events by quarter: Q2 has 19 (max z 193.5) and Q16 has 17 (max z 14.7). Q1 has 2 (max z 9.9) and Q11 has 1 (max z 7.5).

**The top event** (184.221 BKJD, width 1.0 d; Q2, 14.7 d after the quarter starts; channel 65, module 19):
- **Depth:** the deepest 1-h bin of the prepared flux is 9.1% below the local baseline, with a mean of 6.8% over the half-width. The dip has no clean ingress: it starts at the edge of a 2.2-d data gap (181.51–183.72) and takes 1.75 d to recover.
- **SAP vs PDCSAP:** mean depth in the inner ±0.25 d is 3.8% in SAP and 7.2% in PDCSAP. Across the ten Q2 events PDCSAP is 1.8× to 3.6× deeper than SAP; at the four deepest it is 1.8× to 1.9×.
- **Centroid:** shifted −6.4σ (column) and +5.8σ (row) during the dip.
- **Flags within 1 d:** Safe mode and Earth point 0.64 d before, at the gap; one momentum dump 0.85 d after.
- **Co-timing ±0.25 d:** N 34 other stars, spread over 16 other modules; p rounds to 0 in double precision; fires.
- **Co-timing ±2 d:** N 85, 19 other modules; p 4×10⁻¹⁶; fires.

**The second event** (231.643 BKJD, width 0.5 d; Q2):
- Mean depth in SAP 3.2% and in PDCSAP 6.0%. Centroid −4.5σ and +2.2σ. No flag within 1 d.
- The event at 170.765 BKJD (width 2.0 d), 1.3 d after the quarter starts, has centroid shifts of −7.5σ and +8.1σ.

**Occulter size:** if the 9.1% dip were a non-grazing transit, the occulter would be 0.30 R☉ (2.9 R_Jup).

**Changing-period check** (second look, for the reader only): Z 286.64 at P′ 15.393 d, dP/P −4.00%.

**Reading:** I lean towards an instrument cause, but this is a lean, not a closure.
- For it: deep dips confined to one quarter, centroid motion during each, PDCSAP about twice as deep as SAP, and co-timing that fires strongly.
- Against it: the dips are deep (several percent) and the co-timing pool is our own survey stars, not a pixel-level check. The blend door, which would test this, cannot run without pixel files.

## KIC 5788332 (Kp 10.13; Teff 9514 K; R★ 2.45 R☉; BD+40 3702)

**What the ledger has:**
- Scores: S 220.93 and P 139.31. Both cross.
- Fold: 92.805 d, 1.044 d duration, 12 epochs with data.
- Doors: instrumental fits on I1, I2 and I3, but without standing, so it closes nothing. Brightening and variability do not fit. eb-door-v1, eb-door-v2 and blend could not run.
- Identity: DOES-NOT-FIT (VSX and SIMBAD).
- **Local catalogues: two rows the identity door does not read.**
  - **DR25 TCE:** planet 1 has period 564.116 d, epoch 443.805 BKJD, depth 65.78 ppm, duration 7.175 h, model SNR 8.81, MES 12.57, impact 0.85 and tce_rogue_flag 1. The TCE's epoch is the same moment as our top event (443.76 BKJD), so the Kepler pipeline saw this dip too.
  - **Murphy 2019:** dsct 0, so not a δ Scuti star in that catalogue.

**The 12 epochs against the Kepler quarters** (from extra_checks_new.txt):
- **Epoch 3 (444.023 BKJD) carries 95% of the fold's signal** (share 0.949, n_eff 1.11). It sits 0.54 d after Q5 starts.
  - Within 1 d there are 21 reaction-wheel zero-crossing cadences and one momentum dump, 0.92 d later. 12 of the 24 in-transit cadences carry a non-zero quality flag.
  - Centroid shifts +5.1σ and −5.8σ.
  - Mean depth is 0.15% in SAP and 0.13% in PDCSAP, so the two agree within 15%. The deepest 1-h bin of the prepared flux is 0.27%.
- **Three of the 12 epochs fall within 1 d of a quarter edge:** 258.41 (0.06 d before Q2 ends), 444.02 (0.54 d into Q5) and 1557.69 (0.29 d before Q16 ends). The fold's period is close to a Kepler quarter, 92.8 d against about 93 d, so the epochs land near the same place in each quarter.
- **The other epochs are empty.** Depths run from −3×10⁻⁵ to 4×10⁻⁵, and the largest share is 0.019. Momentum dumps sit within 0.21 d of epochs 1, 4, 10, 12, 14 and 15, but none of those epochs has any depth.
- **Little or no data:** epochs 5 and 9 have only 5 and 8 prepared cadences and fall outside every one of the star's quarter files, so they got no raw check. Epochs −1, 0, 2, 6, 13 and 16 have no prepared data.

**SAP vs PDCSAP at the top event:** mean depth in the inner ±0.25 d is 0.20% in SAP and 0.17% in PDCSAP. The deepest cadence within 1 d is 0.31% in SAP and 0.27% in PDCSAP. The dip is in both fluxes, at about the same depth.

**Event census:** 14 of the scorer's 31 events are in Q5, including the top event at z 220.9. Outside Q5 the largest z is 13.9, in Q11.

**Co-timing:**
- ±0.25 d: N 10 other stars, 8 other modules, p 8.3×10⁻⁶ against the 9.78×10⁻⁶ cut; fires, barely.
- ±2 d: N 38, 17 other modules, p 3.3×10⁻¹³; fires.

**Occulter size:** if the 0.27% dip were non-grazing, the occulter would be 0.13 R☉ (1.2 R_Jup) on a 2.45 R☉ star.

**Changing-period check** (second look, for the reader only): Z 142.10 at P′ 90.687 d, dP/P +0.50%.

**Reading: instrument.**
- One event, 0.5 d after quarter 5 starts, inside a run of reaction-wheel zero crossings, with half its cadences flagged.
- Centroid motion during the dip, and co-timing that fires at both windows.
- The 92.8-day fold is not a real period: it is an artefact of that one event plus the quarter length.
- The DR25 TCE on the same epoch shows the Kepler pipeline found the dip. It says nothing more about the cause.

**Both stars stay HELD for Matt.** Nothing in this report moves a verdict. The analyst's line says both join Matt's walkthrough after KIC 12012052.

## Addendum, 2026-12-17 01:55 PST — KIC 10454901 (CS1 day 16, cs1:3970)

Worked up under the analyst's TW-NEW-WORKUP standing rule. I ran the same tw12.py (34b4b114c785, unchanged) at 01:50, cached data only, under nice and alongside CS1 day 16. Output: scratchpad/briefWK/tw12/wk_10454901.json (41b4e7057318). The re-score reproduces the ledger S (36.41). The extra checks script was not re-run; it covers only the two day-15 stars. **HELD for Matt; nothing moved.**

**Best reading: instrument (a dip in PDCSAP only, right after an 11-day data gap).** Kp 10.73; Teff 5767 K; R★ 2.45 R☉.

**What the ledger has:**
- Scores: S 36.41 and P 64.16. Both cross, just over their thresholds.
- Fold: 81.29 d, 7 epochs with data.
- Doors: instrumental fits on I3 and I5, but without standing. Brightening and variability do not fit. eb-door-v1, eb-door-v2 and blend could not run.
- Identity: DOES-NOT-FIT. The only local catalogue row is the DR25 stellar row.

**The top event** (1488.834 BKJD, width 0.25 d; Q16, 16.7 d after the quarter starts):
- **Timing:** it sits 0.125 d after the end of an 11.4-d gap in the prepared flux (1477.31–1488.71). An Earth point flag falls 0.17 d before it, and a momentum dump 0.96 d after.
- **SAP vs PDCSAP:** mean depth in the inner ±0.25 d is 0.007% in SAP and 0.20% in PDCSAP. The deepest cadence within 1 d is 0.02% in SAP and 0.27% in PDCSAP. **The dip is essentially absent from SAP.**
- **Centroid:** +1.3σ and +4.7σ.
- **Co-timing ±0.25 d:** N 14 other stars, 7 other modules, p 1.8×10⁻⁸; fires.
- **Co-timing ±2 d:** N 23, 12 other modules, p 0.042; does not fire.
- **Event list:** the scorer's next events at 1489.10 and 1489.37 are the same recovery, continuing.

**Fold:** the top epoch carries 75% of the signal (share 0.75, n_eff 1.66), and epoch 7 (757.6 BKJD) carries 20%. The other epochs carry almost nothing, with depths of 0.03% or less.

**Occulter size:** if the dip were non-grazing, the occulter would be 0.13 R☉ (1.2 R_Jup).

**Changing-period check** (second look, for the reader only): Z 76.00 at P′ 83.855 d, dP/P −1.00%.

## Section, 2026-12-17 13:25 PST — KIC 10454901: the extra checks (TW-10454901-WORKUP)

Ordered by Matt at 12:57 PST 12-17 ("Order the workup for KIC 10454901"). The analyst's item TW-10454901-WORKUP (12:58) asks for the same standard as the day-15 pair.

**How it was run:**
- **Script:** scratchpad/briefWK/tw_10454901_extra.py (daf5c2d2a21c). It uses the same helpers as tw_new_extra.py; that committed file is unchanged.
- **Run:** 13:22 PST under nice, cached data only (grade_ct1's MAST raiser installed), read-only, alongside CS1 day 16.
- **Output:** scratchpad/briefWK/tw12/extra_checks_10454901.txt (bff74b1f833d).
- **QUALITY bit names:** from lightkurve's KeplerQualityFlags table: Safe mode 2, Coarse point 4, Earth point 8, Zero crossing 16, Desaturation event (momentum dump) 32, Manual exclude 256.
- **Number rule:** every number below is measured over KIC 10454901's cached Kepler long-cadence files at b08042a1, from that output file.

**HELD for Matt; nothing moved.**

**Best reading, unchanged and firmer: instrument.**
- The signal lives in PDCSAP, not in SAP. That holds for the top event, for the fold's second epoch, and for 22 of the scorer's 29 events.
- No catalogue on disk lists the star as an eclipsing binary, planet host or TCE.
- SIMBAD types it **SB\*** (spectroscopic binary; TYC 3545-2301-1). That is context, not an explanation of the dips; see below.

### 1. Every fold epoch (81.286 d, 1.016 d)

- **Epochs with no prepared data:** of 19 epochs (k −1 … 17), 12 have none. Two fall outside every quarter; the other ten fall in quarters but in the prepared-data holes.
- **Epochs with data:** k 3, 4, 7, 8, 13, 16 and 17.

| epoch | BKJD | quarter (d from start / to end) | prepared depth | share | SAP mean depth | PDCSAP mean depth | flags within 1 d |
|---|---|---|---|---|---|---|---|
| 16 (top) | 1489.199 | Q16 (17.1 / 68.8) | 0.154% | 0.749 | −0.015% | **0.142%** (min 0.30%) | Earth point −0.53 d; momentum dump +0.59 d |
| 7 | 757.621 | Q8 (22.3 / 44.7) | 0.032% | 0.198 | −0.001% | −0.020% | momentum dump +0.55 d |
| 8 | 838.908 | Q9 (30.4 / 67.0) | 0.006% | 0.031 | 0.005% | 0.007% | none |
| 17 | 1570.486 | Q17 (11.3 / 20.5) | 0.002% | 0.013 | 0.003% | −0.001% | momentum dump −0.82 d |
| 3 | 432.476 | Q4 (80.1 / 9.7) | 0.002% | 0.009 | 0.000% | −0.011% | momentum dump +0.55 d |
| 4 | 513.762 | Q5 (70.3 / 24.4) | −0.001% | 0.000 | 0.002% | −0.002% | momentum dump −0.96 d |
| 13 | 1245.340 | Q13 | −0.001% | 0.000 | no cadences | no cadences | inside a 0.9-d prepared gap; Earth point +0.50 d |

**Epoch 7 (20% of the signal) is not a dip in the archive's flux.**
- Over the epoch's duration, SAP's mean depth is −0.001% and PDCSAP's is −0.020%: both slightly bright.
- Its 0.032% "depth" exists only in the prepared (detrended) flux. Beacon's own prep made it.
- It is not at a quarter edge (22.3 d in) and not at a gap. A momentum dump falls 0.55 d after it.

**Epoch 16 is the top event (§2):** PDCSAP 0.142% against SAP −0.015%, centroid +2.6σ / +4.1σ.

The fold's 81.3-d period therefore rests on one PDCSAP-only event and one prep artefact. It is not a repeating dip.

### 2. Every event in the scorer's list

The re-score reproduces the ledger: S 36.41, 29 events.

**Census by quarter:**

| quarter | events | max z |
|---|---|---|
| Q4 | 8 | 16.4 |
| Q8 | 6 | 16.1 |
| Q16 | 14 | 36.4 |
| Q17 | 1 | 6.3 |

No event falls in any other quarter.

**SAP vs PDCSAP:** 22 of 29 events have a SAP mean depth below 0.02%, and every one of those 22 has a PDCSAP depth of 0.02% or more. Of the 11 events with z > 10, 8 are PDCSAP-only in this sense. The rest:
- **SAP deeper than PDCSAP:** 360.36 (Q4, z 12.3) and 739.55 (Q8, z 11.0), each SAP ≈ 1.0–1.4% over a 4-d window. That is the uncorrected SAP trend, not a dip: PDCSAP shows 0.10% and 0.22%. Also three small Q16 events at 1498.3–1498.9 (z 5.2–8.9) next to Coarse point flags (within 0.06 d).
- **In both, PDCSAP deeper:** 1472.26 and 1472.53 (Q16 start, 0.2 d into the quarter): SAP 0.03%, PDCSAP 0.10% / 0.08%.

**The top three events** (1488.83, 1489.10, 1489.37; z 36.4, 25.5, 18.7) are one feature: the PDCSAP recovery after the 11.4-d Q16 gap (01:55 addendum).
- PDCSAP depths 0.196%, 0.145%, 0.098%, falling as it recovers; SAP 0.007%, −0.006%, −0.013%.
- Centroid MOM_CENTR2 +4.7σ, +3.9σ, +3.4σ.

**Flags:** 24 of 29 events have a momentum dump or a zero crossing within 1 d. In Kepler, momentum dumps come every ~3 d, so this alone is weak evidence.

**Doors that could not run** (ledger):
- eb-door-v1 and v2: "n_eff 2.14 < 3 (effective epochs carrying the dip)";
- blend: "not run in the survey: the blend door needs pixel files (TPFs) the survey does not fetch; see KG1".

### 3. Catalogue rows on disk

| source | rows for KIC 10454901 |
|---|---|
| DR25 TCE (q1_q17_dr25_tce_2026-12-02) | 0 |
| KOI cumulative (2026-10-28) | 0 |
| Kirk 2016 EB | 0 |
| McQuillan 2014 rotation | 0 |
| Murphy 2019 δ Sct | 0 |
| Davenport 2016 flares | 0 |
| Benkő 2010 RR Lyr | 0 |
| DR25 stellar | 1: Kp 10.731, Teff 5767 K, log g 3.760, R★ 2.451 R☉ |
| VSX (day-16 identity snapshot, identity_cs1_2026-12-17.csv) | answered, no row |
| SIMBAD (same snapshot) | TYC 3545-2301-1, type **SB\*** (spectroscopic binary), position 284.53786 +47.69171 |

**Reading the SIMBAD type:** a spectroscopic binary can eclipse. But no EB catalogue lists the star, and the "dips" are absent from SAP. So the SB\* type does not explain this signal; it is recorded as context. (Identifier and type are from the snapshot, not from memory.)

### Recommendation (Code's; Matt rules)

**Instrument: PDC-introduced features, mostly at the restart after the 11.4-d Q16 gap. No astrophysical dip in SAP.**
- **What would settle it beyond doubt:** the pixel-level (TPF) look the blend door needs, around 1488.8 BKJD. That needs a MAST download and a ruling; it is not done here.
- **AP1 answer key:** if Matt rules "instrument", the star would be a labelled instrument example. Its witnesses would be the SAP/PDCSAP split (§1, §2), the co-timing p 1.8×10⁻⁸ at ±0.25 d (01:55 addendum), and the 0 catalogue rows.

## Addendum, 2026-12-29 09:44 PST — KIC 5390438 (CS1 day 23, cs1:5032)

Worked up under the analyst's TW-NEW-WORKUP standing rule. I ran the same tw12.py (34b4b114c785, unchanged) at 09:42:58, cached data only, under nice and alongside CS1 day 23 and AC1 (6.0 s; log ~/beacon-migration-logs/wk/tw_new_2026-12-29.log). Output: scratchpad/briefWK/tw12/wk_5390438.json (06bee11cdf00). The re-score reproduces the ledger S (136.74). **HELD for Matt; nothing moved.**

**Best reading: instrument (a settling ramp in the first days of Quarter 4, straight after the gap between quarters).** The co-timing test does not confirm it at its pre-set cut, so this is a reading, not a verdict. Kp 10.54; Teff 4889 K; log g 3.38; R★ 3.75 R☉.

**What the ledger has:**
- Scores: S 136.74 (threshold 34.62) and P 81.86 (threshold 60.80). Both cross.
- Fold: 93.217 d, 1.05 d long, 0.077% deep, 13 epochs with data.
- Doors: instrumental fits on I2 and I3, but without standing. Brightening and variability do not fit. eb-door-v1 and eb-door-v2 could not run (n_eff 1.08 < 3); blend could not run (no pixel files in the survey).
- Identity: DOES-NOT-FIT. SIMBAD tags it TYC 3141-2188-1, type HB* (identity_cs1_2026-12-29.csv). The only local catalogue row is the DR25 stellar row; the other 7 catalogues (Kirk EB, KOI, DR25 TCE, McQuillan, Davenport, Murphy, Benko) have 0 rows.

**The top event** (353.397 BKJD, width 2.0 d; Q4, channel 75, module 22):
- **Timing:** it sits 1.03 d after Quarter 4 starts (352.367) and right after a 2.9-d gap in the prepared flux (349.50–352.40). The light curve begins the quarter already low.
- **Shape:** no ingress is seen; the flux climbs back over 2.6 d (egress 90→10%). Mean depth 0.70% in the inner ±1 d; deepest 1-h bin 0.87%, 0.60 d before the event's centre. Baseline scatter 0.12%.
- **SAP vs PDCSAP:** mean depth in the inner ±0.5 d is 0.87% in SAP and 0.68% in PDCSAP. The deepest cadence within the width is 1.21% in SAP and 0.90% in PDCSAP. **The dip is in both**, so it is not a PDC artefact; it is in the raw photometry.
- **Centroid:** −5.4σ and −5.8σ (−0.006 px and −0.017 px), so the star's image moved with the dip.
- **Quality flags within ±2 d:** a desaturation event and "no fine point" 0.98 d before; a zero crossing 0.96 d before; a detector anomaly 0.41 d before; rolling-band flags on 18 cadences (optimal aperture) and 24 (full mask); an Argabrightening 0.39 d after.
- **Co-timing ±0.25 d:** N 2 other stars (KIC 5384365 on the same module, KIC 8974777 on module 16), p 0.58; does not fire.
- **Co-timing ±2 d:** N 27, 12 other modules, p 1.0×10⁻⁴ against a cut of 7.9×10⁻⁶; does not fire.

**Event list:** 8 of the scorer's top 10 events fall in Quarter 4 (352.37–442.21): 353.40 (z 136.7), 371.25 (71.3), 355.40 (46.8), 367.19 (33.7), 410.55 (20.1), 382.31 (18.5), 390.69 (12.3) and 431.14 (11.0). The other two are at 781.27 (17.5) and 802.30 (9.2). The second event (371.25, width 4 d) is 0.34% deep on average and about 5.2 d wide at half depth. So the whole of Quarter 4 is disturbed for this star, not one moment.

**Fold:** the periodic crossing is the same single event. The top epoch (352.94 BKJD, 0.57 d from the quarter edge, 0.46% deep) carries 91% of the signal (share 0.908, n_eff 1.21). The other 12 epochs have a median depth of −0.004% and none deeper than 0.024%. Nothing repeats at 93.2 d.

**Occulter size:** if the dip were non-grazing, the occulter would be 0.35 R☉ (3.4 R_Jup).

**Changing-period check** (second look, for the reader only): Z 87.80 at P′ 86.729 d, dP/P +4.00%; crosses THRESHOLD_chirp_v1 (66.204). With one epoch carrying the fold, this is the same event again.

**What would settle it:** the pixel-level (TPF) look around 353.4 BKJD, and the same Quarter 4 days on other stars of channel 75. Both need a MAST download and a ruling; neither is done here.

## Addendum, 2026-12-30 03:19 PST — KIC 7033135 (CS1 day 24, cs1:5298)

Worked up under the analyst's TW-NEW-WORKUP standing rule. I ran the same tw12.py at 03:16:43, cached data only, under nice and alongside CS1 day 24 (5.4 s; no MAST and no AWS request by it). Output: scratchpad/briefWK/tw12/wk_7033135.json (76c153fefbbf). The re-score reproduces the ledger S (91.08). **HELD for Matt; nothing moved.** The star was carried from day 23 and its files came from AWS.

**Best reading: instrument / processing.** The top event is the recovery after the Quarter-2 safe mode, and it exists only in the corrected (PDCSAP) flux; the 92.75-d fold is the star's quarter-edge steps. The star is a catalogued Mira (VSX "HQ Lyr", type M, period 289.5 d; SIMBAD "V* HQ Lyr", Mi*), a giant: R★ 115 R☉, Teff 3,688 K, log g 0.22, Kp 13.18.

**What the ledger has:**
- Scores: S 91.08 (threshold 34.62) and P 292.97 (threshold 60.80). Both cross.
- Fold: 92.747 d, 1.04 d long, 2.94% deep, 12 epochs.
- Doors: eb-door-v1 fits (secondary, odd-even) and eb-door-v2 fits (secondary), neither with standing here. Brightening, variability and instrumental do not fit. Blend could not run (no pixel files in the survey).
- Identity: KNOWN-TAGGED-ONLY (the two tags above; identity_cs1_2026-12-30.csv). Tags are context only.

**The top event** (183.972 BKJD, width 0.5 d; Q2, channel 21, module 8):
- **Timing:** it begins where a 2.2-d gap in the data ends (181.52–183.72). The file's quality column flags "Safe mode", "Earth point" and "No fine point" at 183.58, 0.39 d before the event.
- **SAP vs PDCSAP:** over ±0.25 d, PDCSAP is 17.1% low (deepest bin 23.1%) while raw SAP is 1.7% HIGH. **The dip is not in the raw photometry.** It is made by the correction.
- **Centroid:** +3.0σ and −5.1σ (+0.008 px and −0.039 px).
- **Shape:** no ingress (the gap hides it); recovery over 1.2 d.
- **Co-timing ±0.25 d:** 52 other survey stars on 16 other modules have their own top event there (2.9 expected; p ≈ 1×10⁻¹⁶). The test's flag clause is not met at ±0.25 d (no flag inside the window), so it does not fire there. At ±2 d: 110 stars on 20 other modules, with zero-crossing and desaturation flags; it fires.

**Event list:** after 183.97 (z 91.1), the next events are six at 352.52–353.87 (z 66–54; the first days of Quarter 4), two at 630.70 and 631.70 (z 58, 53; a quarter start) and one at 1418.59 (z 52.6). They sit at quarter starts.

**Fold:** 9 of the 12 epochs have data. The 4 within 1 d of a quarter edge (352.46, 537.96, 630.70, 1001.69) carry 96% of the signal (11%, 28%, 44%, 13%); the other epochs have a median depth of 0.2%. n_eff 3.30. 92.75 d is one Kepler quarter, so the fold is the quarter boundary repeating, not the star.

**Catalogues on disk:** DR25 TCE table 10 rows (pipeline threshold crossings at 321.5 d, 427.6 d and others; none is a KOI). 0 rows in Kirk EB, KOI, McQuillan, Davenport, Murphy, Benko.

**Occulter size:** if the 23% dip were a non-grazing transit, the occulter would be 55.5 R☉. Not a physical reading; given for completeness.

**Changing-period check** (second look, for the reader only): Z 391.74 at P′ 79.25 d, dP/P +4.00%; crosses THRESHOLD_chirp_v1 (66.204). With the fold carried by quarter edges, this is the same structure again.

**Note for the analyst (not acted on):** the variability door does not fit this catalogued Mira. Its 289.5-d period is longer than a quarter, so the per-quarter preparation leaves steps at quarter edges and no cycle for the door to see.

**What would settle it:** the same Quarter-2 half day on the other stars on disk (cached, no download). Queued under §AUTO-SETTLE; result in REPORT_TW_SCRUTINY.md.

## Addendum, 2026-12-30 04:00 PST — KIC 3938173 (CS1 day 24, cs1:5304)

Worked up under the analyst's TW-NEW-WORKUP standing rule: tw12.py at 03:54:58, cached data only, under nice and alongside CS1 day 24 (5.6 s; no MAST and no AWS request by it). Output: scratchpad/briefWK/tw12/wk_3938173.json (44a48c280322). The re-score reproduces the ledger S (37.41). **HELD for Matt; nothing moved.** The star was carried from day 23 and its files came from AWS. Second tripwire of the day.

**Best reading: instrument.** The top event is the recovery after the Quarter-4 Earth-point gap: a 1% dip that begins where a 0.92-d data gap ends and fades over about 2 d. The settling checks are split, so the verdict under the pre-set rule is UNCLEAR (REPORT_TW_SCRUTINY.md).

**What the ledger has:**
- Scores: S 37.41 (threshold 34.62) and P 61.33 (threshold 60.80). Both are just over.
- Fold: 84.879 d, 0.95 d long, 0.12% deep, 15 epochs.
- Doors: instrumental fits (clause I3), no standing here. Brightening and variability do not fit. eb-door-v1, eb-door-v2 and blend could not run.
- Identity: DOES-NOT-FIT (SIMBAD "2MASS J19044702+3903207", type *; no VSX row).

**The top event** (384.561 BKJD, width 0.25 d; Q4, channel 72, module 20; 32.2 d into the quarter):
- **Timing:** it begins where a 0.92-d gap ends (383.39–384.31). Quality flags before the gap: "Desaturation event" and "No fine point" at 383.33; "Earth point" and "Zero crossing" at 383.50.
- **A ramp, not a dip:** the scorer's next four events are 384.83, 385.09, 385.36 and 385.62 (z 32.8 falling to 14.2), one recovery after the gap.
- **SAP vs PDCSAP:** 1.03% low in raw flux and 1.09% low in corrected flux (scatter 0.21%). Unlike KIC 7033135, the dip is in the raw photometry.
- **Centroid:** −1.6σ and −0.7σ against a baseline 0.75–2.5 d away.
- **Co-timing ±0.25 d:** 26 other survey stars on 14 other modules have their own top event there (2.0 expected). The test does not fire at ±0.25 d (no flag inside the window); at ±2 d (45 stars, 17 modules, desaturation and zero-crossing flags) it fires.

**The second event** (1246.00 BKJD, z 27.9, Quarter 13, channel 12), looked at in the cached file at 04:00:
- It also begins where a 0.92-d gap ends (1244.92–1245.84), with the Earth-point flag at 1245.84.
- There the corrected flux is 0.85% low while the raw flux is 0.37% high (inside its scatter of 0.57%).
- So the star's two largest events both follow an Earth point.

**Fold:** the epoch at 384.72 (the top event) carries 73% of the signal; n_eff 1.78. The other 14 epochs have a median depth of −0.01%. One event, not a period.

**The star:** DR25 stellar row R 3.20 R☉, Teff 5,370 K, log g 3.63, Kp 12.74. DR25 TCE table: 2 rows (one at 447.3 d); neither is a KOI. 0 rows in Kirk EB, KOI, McQuillan, Davenport, Murphy, Benko.

**Occulter size:** if the 1.2% dip were a non-grazing transit, 0.35 R☉ (3.4 R_Jup). Given for completeness.

**Changing-period check** (second look, for the reader only): Z 77.57 at P′ 94.74 d, dP/P −0.50%; crosses THRESHOLD_chirp_v1 (66.204).

**What would settle it:** the same Quarter-4 half day on the other stars on disk (cached), and the star's own Quarter-4 pixel file (one download). Both queued under §AUTO-SETTLE; results in REPORT_TW_SCRUTINY.md.

## Addendum, 2026-12-31 02:46 PST — KIC 7274171 (CS1 day 25, cs1:5592)

Worked up under the analyst's TW-NEW-WORKUP standing rule: tw12.py at 02:42:31, cached data only, under nice and alongside CS1 day 25 (6.2 s; no MAST and no AWS request by it). Output: scratchpad/briefWK/tw12/wk_7274171.json (29a32529629c). The re-score reproduces the ledger S (75.09). **HELD for Matt; nothing moved.** First tripwire of the day.

**Best reading: a catalogued Mira (HN Lyr) whose own 18-fold yearly swing is misread at the starts of data stretches. The star does not dim at any of its ten largest events.** The settling check came back UNCLEAR under its pre-set rule, because my explanation of why those starts fire was wrong in part (REPORT_TW_SCRUTINY.md).

**What the ledger has:**
- Scores: S 75.09 (threshold 34.62) and P 191.16 (threshold 60.80).
- Fold: 92.050 d, 1.04 d long, 1.8% deep, 15 epochs. One Kepler quarter.
- Doors: eb-door-v1 fits (secondary, odd-even) and eb-door-v2 fits (secondary); instrumental fits (IC2d). None has standing here. Brightening and variability (R1) do not fit. Blend could not run.
- Identity: KNOWN-TAGGED-ONLY. VSX "HN Lyr", type M, period 387.0 d; SIMBAD "V* HN Lyr", type Mi*.

**The star:** DR25 stellar row Teff 3,273 K, log g 0.12, R 154 R☉, Kp 10.57. 0 rows in Kirk EB, KOI, DR25 TCE, McQuillan, Davenport, Murphy, Benko.

**Its raw flux over the mission:** from 217,659 to 3,886,853 e⁻/s, a factor 17.9. Maxima in Quarters 2, 6, 10 and 14; minima at the Quarter 4/5, 8/9, 12/13 and 16/17 boundaries. One cycle a year, as catalogued.

**The top event** (170.868 BKJD, width 2.0 d; Q2, channel 38, module 12; 1.36 d into the quarter):
- **Raw flux:** rises without a break from 1,809,053 e⁻/s (169.75) to 2,480,155 e⁻/s (178.00), 3.6% a day. No 0.25-d bin is more than 0.16% below a smooth curve. There is no dip.
- **Corrected flux (PDCSAP):** agrees with the raw flux within 0.2% here.
- **Why the workup says "10.4% low":** its baseline lies 2.0–3.75 d later, where the star is brighter. The number is the slope.
- **Centroid:** drifts smoothly (column 308.090 → 308.069 px, row 46.683 → 46.622 px over 8 d); the workup's 6.4σ and 3.2σ are that drift.
- **Co-timing ±0.25 d:** 9 other survey stars on 7 other modules (3.0 expected); does not fire.

**The other large events:** 443.66 and 443.92 (Quarter 5 start), 476.41 and 476.68, 1064.39, 1183.25 and 1183.76 (Quarter 13 start), 258.38 (Quarter 2 end). Nine of the ten sit within 2.1 d after a data stretch starts.

**Fold:** n_eff 4.02. The epochs that carry signal sit 0.33–1.25 d from a quarter edge (1183.31: 38%; 170.76: 24%; 1275.36: 16%; 907.16: 15%; 631.01: 6%). The other epochs have a median depth of −0.01%.

**The EB doors:** both fit on the secondary clause. The star's catalogue class (Mira) contradicts an eclipsing binary, and the fold is the quarter length. This is the case AP1-EB-TIGHTEN-2 was written for (class conflict and quarter fold); the forward measurement is made at the day's close.

**Occulter size:** if the 6.5% "dip" were a non-grazing transit, 39 R☉. Given for completeness; there is no dip in the raw flux.

**Changing-period check** (second look, for the reader only): Z 209.97 at P′ 90.69 d, dP/P +0.25%; crosses THRESHOLD_chirp_v1.

**What would settle it:** the star's own raw flux at each event (cached). Queued under §AUTO-SETTLE as Check C9; result in REPORT_TW_SCRUTINY.md. No pixel file was downloaded: there is no dip in the raw flux to place.
