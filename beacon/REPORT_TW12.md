# REPORT_TW12 — closer look at the 13 held tripwires (Code, 2026-12-14 08:40 PST)

Matt's order: "look closer on all 12 and resume when the reports are in" (21:35 PST, 12-12). The brief is in NEXT_BRIEF lines 307–308. The analyst's addendum of 12-14 08:01 added KIC 12012052.

How it was run:
- **Data:** cached only. MAST access was refused in code: every load was answered by its sidecar, with grade_ct1's raiser installed. Run under nice on Mac mini #2, 08:17:47–08:18:21, alongside CS1 day 13.
- **Scope:** read-only on ledgers, dossiers and the book. **Nothing was closed or moved. All 13 stay HELD for Matt.** FILING HOLD.

Where the numbers come from:
- **Scripts:**
  - scratchpad/briefWK/tw12.py (34b4b114c785)
  - scratchpad/briefWK/tw12_extra.py (326eb66109b7)
- **Per-star outputs:** scratchpad/briefWK/tw12/wk_<kic>.json. Their shas are in the table below.
- **Extra checks:** scratchpad/briefWK/tw12/extra_checks.txt (f447c55e07df).
- **Commit:** 5f087ee0 (no commit yet for these files).
- **Population:** each star's own prepared and raw Kepler long-cadence flux.
- **Co-timing pool:** every scored line in the six survey ledgers (sv3, sv4, sv4_retry, sv5, cs1, cs1_retry) as they stood at 08:17:47. The cs1 ledger had 3,184 lines at 08:15. The pool is larger than CT1's, so N differs from REPORT_CT1 for the three SV stars.
- **Re-score check:** for all 13 stars, the re-score of the prepared flux reproduces the ledger's S exactly.

Terms used below:
- **share:** the share of the fold's positive signal carried by one epoch.
- **n_eff:** 1/Σshare².
- **co-timing:** CT1's method. N is the number of unrelated stars with a top event within ±Δ; M is how many other modules they sit on; p is against the cut of 2.77×10⁻⁵.
- **fires:** K and Q are both true.
- **depth:** the deepest 1-h bin of the prepared flux, unless a line says otherwise.
- **occulter:** R★·√depth, valid only if the dip is not grazing. R★ is from the DR25 stellar row.

| star | ledger:line | wk json sha | best reading (one word) |
|---|---|---|---|
| KIC 9343968 | cs1:844 | 36e7272cc269 | instrument |
| KIC 4826257 | cs1:1014 | fb7b73ebc57b | instrument (aperiodic) + spots/rotation (periodic) |
| KIC 7378071 | cs1:1023 | 9ee6d9cf821e | instrument |
| KIC 8183116 | cs1:1267 | 08aff470d6b5 | instrument |
| KIC 6224785 | cs1:1302 | 8b9ae6f5538f | pulsator / rotation |
| KIC 7190849 | cs1:1576 | 09344e25ffdf | instrument (on a δ Sct star) |
| KIC 9838483 | cs1:1722 | f01b376e5764 | instrument |
| KIC 4731138 | cs1:1896 | 01362b84e54f | instrument |
| KIC 7105691 | cs1:2191 | 0023253f4253 | eclipsing binary |
| KIC 11968505 | sv4:175 | b2f223f01580 | **unexplained** |
| KIC 5262664 | sv4:534 | 16d1a37611bb | instrument |
| KIC 9481260 | sv3:106 | 9f160932ae88 | **unexplained** (leaning instrument) |
| KIC 12012052 | cs1:3068 | 8f8908c08b92 | **unexplained** (leaning contamination or instrument) |

These are Code's readings for Matt to weigh. None is a verdict, and no door was changed.

---

## KIC 9343968 — cs1:844 (S 67.50, P 105.90)

**(1) Top event**
- At BKJD 1526.268 (Q16), width 0.25 d.
- Depth 11.5%; mean within the half-width 10.7%; FWHM 1.88 d. Asymmetric: 1.21 d from half-depth down to the minimum, 0.67 d back up.
- It begins 0.13 d after a data gap (1524.96–1526.14). An Earth-point flag and a detector-anomaly flag sit at −0.145 d.
- **SAP 4.75% vs PDCSAP 10.14%** (mean ±0.25 d): PDC doubles the dip.
- Centroid shifts 6.6σ (column) and 7.8σ (row).
- Second event at 763.89, 10.5% deep.

**(2) Fold** (98.88 d)
- 1526.63 carries 0.649 of the signal and 735.57 carries 0.278. The second sits 0.21 d from a quarter edge.
- n_eff 2.0: a two-event fold, not a repeat.

**(3) Co-timing**
- ±0.25 d: N 18 on 11 other modules, p 2.1×10⁻¹³, so K is true. But Q is false (none of the four CT1 flags within ±1 d), so it does not fire.
- ±2 d: N 25, p 2.0×10⁻³.

**(4) Flags:** besides the Earth point and detector anomaly at −0.145 d, an Argabrightening-on-CCD flag falls within ±2 d.

**(5) Catalogues:** no Kirk, KOI, TCE, McQuillan, Murphy or flare row; no identity hits. Star: Kp 15.96, Teff 5095, R 0.78 → occulter 0.26 R☉.

**(6) Best reading: instrument.** The dip starts right as the data resume after a gap, 18 unrelated stars dip at the same time, and SAP and PDCSAP disagree by a factor of 2.
- **What would settle it:** the TPF frames at 1526.1–1528, and the SAP of the 18 co-timed stars.

## KIC 4826257 — cs1:1014 (S 247.91, P 348.12)

**(1) Aperiodic event**
- At 170.626 (Q2), 1.12 d after quarter start and 0.33 d after a gap (164.98–170.30) ends.
- Depth 4.6%, FWHM 1.21 d. Strongly asymmetric: 0.21 d down to the minimum, 1.00 d back to half-depth. SAP 6.2% vs PDCSAP 4.4%; centroid 1.9σ.
- Further events at 184.32 (4.9%), 172.89 and 171.38: a cluster in early Q2.

**(2) Periodic fold** (2.2905 d × 585 transits; 582 epochs with data)
- Largest share 0.034, n_eff 50.5: genuinely repeating.
- Odd 0.157% vs even 0.136% (per-side error about 0.010%, so about 1.5σ apart).
- Phase 0.5: **−0.166%**, i.e. the star is brighter there.
- The phase-binned profile is a smooth wave: about +0.21% near phase ±0.5, −0.15% at phase 0. It has no flat bottom.
- Lomb–Scargle top periods: **2.2764 d** (power 0.043), then 2.334 and 2.221 d.

**(3) Co-timing at 170.63: fires.**
- ±0.25 d: N 12 on 8 other modules, p 1.3×10⁻⁶, K and Q.
- ±2 d: N 46 on 17 modules, p 1.8×10⁻¹³.
- Manual-exclude flags at −0.90 d.

**(5) Catalogues:** DR25 TCEs at 368.5, 368.7 and 364.2 d — Kepler-year periods. No Kirk or KOI row. SIMBAD "*". Star: Kp 14.60, Teff 6195, R 1.03.

**(6) Best reading:**
- Aperiodic: **instrument.** It sits at the start of a quarter, right after a gap, and is co-timed with many stars.
- Periodic: **spots/rotation.** The 2.28-d signal is a smooth wave that peaks at phase 0.5, not an eclipse; Lomb–Scargle finds it on its own. (Ellipsoidal variation would show two minima per cycle; this has one.)
- **What would settle it:** prewhiten the 2.28-d wave and re-score; the Q2 TPF at 170–172.

## KIC 7378071 — cs1:1023 (S 96.99, P 173.31)

**(1) Top event**
- At 1418.586 (Q15), width 0.25 d.
- It begins **0.13 d after a gap (1412.80–1418.46)**. A **safe-mode flag at −0.186 d**, plus 3 coarse-point flags.
- Depth 3.9%. The left half-depth is lost in the gap; the right side recovers over 1.33 d.
- SAP 2.4% vs PDCSAP 3.1%. Centroid 4.7σ / 5.3σ.

**(2) Fold** (96.62 d)
- The top event is not in the fold (share 0).
- The fold rests on 1470.60 (0.623) and 1373.97 (0.300). Both are within 0.55 d of a quarter edge.
- n_eff 2.1.

**(3) Co-timing: fires.**
- ±0.25 d: N 15 on 8 other modules, p 9.6×10⁻¹¹, K and Q.
- ±2 d: N 25, p 8.0×10⁻⁴.

**(5) Catalogues:** none. SIMBAD "*". Star: Kp 13.92, Teff 5804, R 0.97.

**(6) Best reading: instrument.** It is the recovery after a safe mode, co-timed across 8 modules, and the fold is two quarter edges.
- **What would settle it:** nothing more is needed beyond Matt's review. This one is the cleanest instrument case after 9838483.

## KIC 8183116 — cs1:1267 (S 139.23, P 81.01)

**(1) Top event**
- At 444.202 (Q5), width 4.0 d, 0.72 d after Q5 starts and after a gap (442.20–443.51).
- Depth 0.53%; FWHM 5.17 d; roughly symmetric (ratio 0.80).
- **43 zero-crossing flags within ±2 d**, plus one Argabrightening flag.
- 28 of the 81 SAP cadences in the window are flagged.
- SAP 0.71% vs PDCSAP 0.64%. Centroid 8.0σ / 12.3σ.

**(2) Fold** (94.11 d): 444.81 carries 0.842; n_eff 1.40. A single-event fold.

**(3) Co-timing** (does not fire):
- ±0.25 d: N 6 on 3 other modules, p 3.7×10⁻³.
- ±2 d: N 22 on 12 modules, p 2.76×10⁻⁵. That is just under the cut, but K is false and nothing fires.

**(5) Catalogues:** DR25 TCE at 377.2 d (a Kepler year). No Kirk or KOI row. Star: Kp 13.06, Teff 6351, R 1.51.

**(6) Best reading: instrument** — a quarter-start ramp with zero crossings and a large centroid shift. The ledger's instrumental door already fits (I2, I3).
- **What would settle it:** the Q5 first-days TPF.

## KIC 6224785 — cs1:1302 (S 92.10, P 67.58)

**(1) Aperiodic top event**
- At 515.335 (Q5), width 4.0 d. Weak: mean depth 0.22% over the 4 d.
- The deepest 1-h bin, 1.1% at −1.98 d, is a single bin (FWHM 0.17 d). An impulsive-outlier flag sits at −1.59 d.
- SAP 0.11% vs PDCSAP 0.22%; no centroid shift.

**(2) Periodic fold** (4.3147 d × 321)
- Largest share 0.04, n_eff 165: genuinely repeating.
- Odd 0.013% = even 0.012%. Phase 0.5: −0.008%.
- The profile is a **smooth sinusoid** of semi-amplitude about 0.012%.
- Lomb–Scargle top period: **4.3146 d** (power 0.113, far above the next).

**(3) Co-timing:** none (±0.25 d N 1; ±2 d p 0.94).

**(5) Catalogues:**
- **Murphy 2019 δ Sct member.** DR25 TCE at 0.942 d (6.7 ppm), which matches a Lomb–Scargle peak at 0.9423 d.
- SIMBAD **Pe\*** (emission-line star).
- Star: Teff 8753, R 2.76, Kp 11.75.
- The ledger's doors already fit (EB odd-even, variability R1 and R2).

**(6) Best reading: pulsator / rotation.** A hot δ Sct emission-line star with a coherent 4.31-d sinusoid. The aperiodic score is a weak 4-d dip plus one outlier bin.
- **What would settle it:** prewhiten the 4.31-d and δ Sct frequencies, then re-score.

## KIC 7190849 — cs1:1576 (S 95.13, P 119.24)

**(1) Top event**
- At 540.163 (Q6), width 4.0 d, 0.72 d after Q6 starts and after a gap (538.16–539.47).
- Depth 0.60%; FWHM 2.96 d. Slow ingress (1.83 d), faster egress (1.13 d).
- 7 flagged cadences. Detector anomaly at −0.71 d; desaturation at +0.94 d.
- SAP 0.84% ≈ PDCSAP 0.82%. Row centroid −7.0σ.

**(2) Fold** (61.30 d)
- Spread out: largest share 0.225 (970.44), then 0.212 and 0.142. n_eff 6.4.
- Odd 0.057% vs even 0.100% (per-side error about 0.003%): the epochs are unequal.
- Phase 0.5: −0.008%.
- Lomb–Scargle top periods are 24.6 and 19.4 d, not 61.3 d. The fold collects unequal dips; it is not one coherent eclipse.

**(3) Co-timing:** ±0.25 d N 4, p 0.077 (does not fire); ±2 d N 20 on 11 modules, p 6.8×10⁻⁴.

**(5) Catalogues:** **Murphy 2019 δ Sct member.** DR25 TCE at 364.9 d (a Kepler year). Star: Teff 6675, R 1.72.

**(6) Best reading: instrument on a δ Sct pulsator.** The top event is a quarter-start ramp. The ledger's doors already fit (EB odd-even, instrumental I2 and I3).
- **What would settle it:** the Q6 first-days TPF; the fold after δ Sct prewhitening.

## KIC 9838483 — cs1:1722 (S 146.11, P 100.59)

**(1) Top event**
- At 1093.751 (Q11, 4.6 d before the quarter ends), width 0.25 d.
- Depth 1.4%; FWHM 0.42 d. Sharp ingress (0.08 d), slow egress (0.33 d).
- **A zero-crossing flag 0.002 d from the event; 105 zero-crossing flags within ±2 d.**
- 19 of 24 SAP cadences in the window are flagged.
- SAP 0.99% vs PDCSAP 0.81%; no centroid shift.
- Second event at 1096.49.

**(2) Fold** (92.81 d): 1093.83 carries 0.984; n_eff 1.03. A single-event fold.

**(3) Co-timing: fires.**
- ±0.25 d: N 43 on 17 other modules, p < 10⁻¹⁶, K and Q.
- ±2 d: N 48.

**(5) Catalogues:** DR25 TCEs at 322.5, 463.3 and 373.4 d. SIMBAD "*" (TYC 3556-3268-1). Star: giant, Teff 4947, R 3.50.

**(6) Best reading: instrument** — a reaction-wheel zero crossing seen on 43 stars across 17 modules. The ledger's instrumental door fits (I1, I2).
- **What would settle it:** nothing more is needed.

## KIC 4731138 — cs1:1896 (S 175.46, P 125.06)

**(1) Top event**
- At 802.220, **0.14 d before Q8 ends**, followed by a gap (802.34–808.54). Width 4.0 d.
- Depth 0.57%; the right side is lost in the gap.
- SAP 0.88% ≈ PDCSAP 0.93%. Centroid 7.9σ / 8.8σ.
- Second event at 441.46: Q4's end, 360.8 d earlier — **the same season**, so the star sits on the same CCD.

**(2) Fold** (90.08 d)
- 441.38 carries 0.465 and 801.69 carries 0.447. Both are within 0.83 d of a quarter edge.
- n_eff 2.4. Odd 0.19% vs even 0.007%: only those two epochs carry the dip.
- Lomb–Scargle peaks at 18.0 and 18.9 d have weak power.

**(3) Co-timing: fires.** ±0.25 d: N 11 on 9 other modules, p 3.4×10⁻⁸, K and Q.

**(5) Catalogues:** SIMBAD **RG\*** (TYC 3124-860-1). Star: Teff 4971, log g 3.27, R 3.66. No catalogue rows.

**(6) Best reading: instrument.** The fold is the ends of two quarters in the same season, and the event is co-timed. The ledger's instrumental door fits (I3, I5).
- **What would settle it:** nothing more is needed.

## KIC 7105691 — cs1:2191 (S 3801.92, P 1755.63)

**(1) Top event**
- At 1508.920 (Q16, mid-quarter; 36.8 d from the start, 49.1 d to the end); no gaps.
- **Depth 33.9%; mean 32.1%; FWHM 0.375 d; symmetric** (ratio 0.80). Ingress 0.17 d, egress 0.21 d. Flat-bottom share 0.5.
- **SAP and PDCSAP both 33.9% at the minimum** (22.5% mean ±0.25 d).
- Column centroid +0.0026 px (7.1σ); row −0.5σ.
- **Second event at 1538.284 (Q16, 29.36 d later), 21.8% deep.** SAP = PDCSAP (17.9% mean ±0.25 d). Same small column centroid shift (+0.0018 px, 7.1σ).

**(2) Fold** (86.11 d): 1508.89 carries 0.999. A single-event fold.

**(3) Co-timing:** none (±0.25 d N 1, p 0.80; ±2 d p 0.75). No CT1 flag within ±1 d; a coarse point at +1.12 d.

**(5) Catalogues:**
- DR25 TCEs at 621.3, 617.7 and 701.8 d (model SNR −1 for two). Their epochs (262.6, 277.8, 138.5) do not land on the Q16 events.
- No eclipse appears at the ten times the Q16 pair predicts at the three DR25 TCE periods (for 621.3 d: 266.38, 295.74, 887.65, 917.01). The prepared flux covers each of them, and the deepest cadence within ±1 d is 0.03–0.06% (extra_checks.txt).
- No Kirk or KOI row. SIMBAD "*". Star: Kp 13.93, Teff 6276, R 1.11 → **occulter 0.64 R☉** (about 6.3 R_J).

**(6) Best reading: eclipsing binary.** Two flat-ish, symmetric, achromatic-in-SAP/PDCSAP eclipses, 34% and 22% deep, 29.4 d apart. A stellar-size occulter, with no co-timing.
- It is not in Kirk 2016. No period fits both eclipses and the other 16 quarters at the DR25 TCE periods.
- **What would settle it:** a period search with the coverage mask; the TPF for the small centroid shift, to check whether the eclipses are on a neighbour.

## KIC 11968505 — sv4:175 (S 462.39, P 357.16)

**(1) Top event**
- At 481.094 (Q5, mid-quarter; 37.6 d from the start); no gaps.
- **Depth 19.1%; mean 15.3%; FWHM 0.67 d.** Nearly symmetric (0.29 d down to the minimum, 0.38 d back up).
- **SAP 12.3% ≈ PDCSAP 12.3%** mean (20.5% vs 20.7% at the minimum). **No centroid shift** (−0.8σ / +0.6σ).
- A desaturation plus no-fine-point flag at −0.27 d; 2 flagged cadences.

**Second events: a cluster of dips over 5 days.**
- 478.36: width 1.0 d, z 427, 10.0% deep. SAP 11.2% ≈ PDCSAP 11.3%; centroid ±1.1σ.
- Further dips at 481.60, 476.78, 480.36 and 480.01.

**(2) Fold** (81.33 d)
- 478.39 carries 0.95 (the top event itself is not an epoch); n_eff 1.11. Other epochs: median depth 0.002%; only 1129.05 (0.4%) has any.

**(3) Co-timing:** none. ±0.25 d N 0, p 1.0; ±2 d N 2 on 2 modules, p 1.0.

**(5) Catalogues:**
- No row in Kirk, KOI, TCE, McQuillan, Murphy, flares or Benko. SIMBAD "*" (2MASS J19372623+5018473, 0.06″); no VSX row; Gaia refused (HTTP 429, 12-02).
- Star: subgiant, Teff 5215, log g 3.64, R 2.50, Kp 13.80 → occulter about 1.09 R☉ if not grazing.

**(6) Best reading: unexplained.**
- At least five 10–20% dips within about 5 d in one quarter, identical in SAP and PDCSAP. No centroid shift, no co-timing, no catalogue row; nothing like it in the other 16 quarters.
- **What would settle it:** the Q5 TPF frames 476–482 (difference images for each dip); the neighbours within 30″ (Gaia, held); any 1% dip cluster in another quarter.

## KIC 5262664 — sv4:534 (S 805.41, P 735.03)

**(1) Top event**
- At 201.706 (Q2, mid-quarter).
- The prepared flux goes **below zero** (depth 161%), with a 0.17-d FWHM.
- In the raw file, **SAP rises to 2.56× its baseline while PDCSAP falls 95.6%** (mean ±0.25 d): the two fluxes move in **opposite directions**.
- Centroid 1.5σ.
- Second event at 1324.94 (Q14), 48.7% deep in the prepared flux. There too SAP rises (1.96× its baseline) and PDCSAP falls 46.5%.

**(2) Fold** (93.59 d): 202.11 carries 0.578 and 1325.17 carries 0.416; n_eff 1.97.
- **Q2 and Q14 are the same season, so the star sits on the same CCD.**

**(3) Co-timing:** ±0.25 d N 3, p 0.32; ±2 d N 26 on 12 modules, p 0.012 (11 zero-crossing flags). Does not fire.

**(5) Catalogues:**
- **Eight DR25 TCEs, periods 240–386 d. Several are at a Kepler year:** 372.64 d with 77% depth, 364.1 d with 10%, 371.8 d with 6.9%.
- SIMBAD "*". Star: K dwarf, Kp 15.43, R 0.65.

**(6) Best reading: instrument.** SAP brightening while PDCSAP dims is a processing artefact, not light lost from the star. It happened twice, in the same season, and DR25 found year-period TCEs.
- **What would settle it:** the Q2 and Q14 TPF frames around 201.7 and 1324.9 (a bright neighbour or ghost in one season).

## KIC 9481260 — sv3:106 (S 95.29, P 65.09)

**(1) Top event**
- At 229.389 (Q2), width 4.0 d.
- Depth 2.8%; mean 2.2%; FWHM 4.96 d.
- **Slow ingress (3.6 d from half-depth to the minimum) and a fast return (1.3 d)**, but a gap (230.29–231.39) begins 0.9 d after the event.
- SAP 2.6% vs PDCSAP 3.9%. No centroid shift (1.5σ / 1.3σ).
- Second event at 181.27, 0.95% deep.

**(2) Fold** (96.56 d): 229.76 carries 0.957; n_eff 1.09. A single-event fold.

**(3) Co-timing:** none. ±0.25 d N 4 on 4 modules, p 0.14; ±2 d p 0.25. Only a desaturation flag within ±1 d; a detector anomaly at +1.99 d.

**(5) Catalogues:**
- None in Kirk, KOI, TCE, McQuillan or Murphy.
- SIMBAD: the nearest source is 2MASS J19502536+4601411 at 1.99″. Another source, 2MASS J19502523+4601359, is at 3.92″ (bulk identity 12-02). **Two sources within 4″ share the aperture.**
- Star: Kp 13.78, Teff 5780, R 1.00 → occulter 0.17 R☉.

**(6) Best reading: unexplained, leaning instrument or blend.** A slow, asymmetric 3% dimming whose recovery falls next to a gap. PDC deepens it by half. A second star sits 3.9″ away. The blend door could not run.
- **What would settle it:** the Q2 TPF difference image at 226–230 (which source dims); the blend door once neighbours are available.

## KIC 12012052 — cs1:3068 (S 1000.61, P 658.98) — the day-13 tripwire (addendum)

**(1) Top event**
- At 261.265 (Q3), width 2.0 d.
- **The data begin 1.05 d into Q3**, after a gap (258.47–260.27). The dip is already at its deepest at the first cadences, 260.33: **33.4% deep** in the prepared flux.
- It recovers over about 2.4 d (egress 90→10%: 2.42 d). Ingress and a flat bottom cannot be measured; the start lies in the gap.
- **SAP 22.2% mean / 29.2% minimum; PDCSAP 25.7% / 34.8%**: the dip is present in both.
- **Row centroid −1.00 px (−15.3σ; out-of-event scatter 0.066 px); column +0.0006 px (15.1σ).** The baseline lies 2.0–3.75 d after the event, since there are no cadences before it.
- Flags within ±2 d: rolling band in the aperture ×9 (nearest −0.02 d); desaturation and no-fine-point at +0.21 d; impulsive outlier at −0.37 d; 7 flagged cadences in the window.

**Any second event in all quarters**
- **273.79 (Q3), width 0.25 d, 21.4% deep** in the prepared flux. SAP 9.2% vs PDCSAP 5.9% mean; centroid −0.37 px (−0.7σ).
- Also 263.27, 274.06, 1371.25 (a Q14 end) and 948.0.

**(2) Fold** (92.52 d): 260.75 carries 0.899 and 1370.99 carries 0.094. Both are within 0.6 d of a quarter edge. n_eff 1.22: a single-event fold.

**(3) Co-timing:** ±0.25 d N 2, p 0.56; ±2 d N 20 on 15 modules, p 0.015. Does not fire.

**(5) Catalogues:** no Kirk, KOI, TCE, McQuillan or Murphy row; no DR25 TCE. SIMBAD "*" (2MASS J19235488+5024015); no VSX row. Star: Kp 15.10, Teff 5429, log g 4.58, R 0.79 → occulter 0.46 R☉ (4.5 R_J) if not grazing.

**(6) Best reading: unexplained, leaning contamination or instrument.**
- The dip starts in the gap and is deepest at the first cadences after Q3's roll.
- A whole-pixel shift in the row centroid means the light in the aperture was redistributed. That fits a neighbour or a moving source in the aperture, or a pointing or settling problem, better than an eclipse of the target.
- A second, unrelated 21% dip comes 12.5 d later in the same quarter.
- **What would settle it:** the Q3 TPF frames 260.2–263.5 and 273.5–274.2 (difference images); Gaia neighbours within 30″ (held under §GAIA-2MASS-GO).

---
For all 13: nothing was closed, moved or filed. Matt rules them by name.
