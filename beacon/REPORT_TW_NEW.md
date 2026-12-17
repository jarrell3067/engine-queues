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
