# REPORT — NEXT_BRIEF item 60 (4): KIC 9839821 TTV mask-width check (read-only)

Written by the Dipper code session, 20:39 PST 11-17 (`date`). Nothing was written to any record.

## Question

On kepler_ttv_v5 the engine closed (activity, auto-disposition) a signal at P = 547.816 d. That is 3:1 of the masked CONFIRMED planet K02012.02 (P = 180.9217 d), 0.93% off 3P. Item 59 (d)/(e) flagged it as a possible mask leak: transit wings of K02012.02 escaping the TTV-aware mask and being re-detected.

## Inputs

| input | value |
|---|---|
| Record | `results/kepler_ttv_v5/kic9839821.json` |
| Closed signal | P = 547.8164 d, t0 = BKJD 414.2244, duration 0.345 d, depth 0.553%, **n_epochs = 1** |
| Dip times (BKJD) | 1509.837, 1550.010, 1550.337, 1550.521, 1563.108 |
| Residual dips | the last four |
| Verdict | duration 42.09 h = 3.3x the 12.87 h ceiling; pixels on-target |
| Mask registry | `kepler_ttv_targets_v5.csv.json` (`KIC 9839821`): K02012.01 P = 34.85369 d, t0 164.04668, dur 0.22221 d; K02012.02 P = 180.921729 d, t0 234.3344, dur 0.37458 d |
| Mask widths | `dipper/ttv.py` `ttv_aware_mask`: half-width = (0.5 + `DEFAULT_MEASURED_PAD`/2) x duration = (0.5 + 4.0) x 0.37458 = **1.69 d** around a measured transit; x `DEFAULT_FALLBACK_PAD_MULT` 2.5 = **4.21 d** around a fallback (unmeasured) epoch; cap 0.4 P = 72 d (not binding) |

## Measurement

Offsets from each event to K02012.02's nearest linear-ephemeris transit:

| event | nearest K02012.02 transit | offset |
|---|---|---|
| the closed signal's only in-data event, BKJD 1509.837 | k = 7 at 1500.787 | **+9.05 d** |
| the closed signal's predicted epoch 414.22 (no dip in data) | 415.256 | −1.03 d |
| the closed signal's predicted epoch 962.04 (no dip in data) | 958.021 | +4.02 d |
| the residual dips at 1550.0–1563.1 | — | +49 to +62 d |

- **To K02012.01** the offsets are −13.5 d at 1509.8, and 4.9 to 8.2 d for the residuals. None lies inside its 0.50 d / 1.25 d windows.

## Answer: not a mask leak

- The one real event the closed signal rests on is 9.05 d from K02012.02's predicted transit. That is 5.4x the measured-epoch half-window and 2.1x the widest fallback half-window. A leak puts residual flux INSIDE or at the edge of a masked window; this event is nowhere near one.
- A 9-day timing variation for a 181-day planet is not physical. Kepler TTVs are minutes to hours. So no plausible TTV moves K02012.02's transit onto the event.
- The 3:1 period ratio is an alias coincidence. With n_epochs = 1 the BLS period is arbitrary (the standing one-transit rule), and its two other predicted epochs fall where the data shows no dip.
- What the engine closed is a single 42-hour dimming — 3.3x the stellar-density ceiling, on-target. That is the activity verdict's own evidence, unrelated to K02012.02.

## Consequence

- **No engine-improvement item results.** The TTV mask width is adequate here.
- KIC 9839821 stays where item 59 put it: excluded from bulk-closing, as a planet host (guard (d)) and as a human-ruled row.
- Item 59 (e)'s bucket-2 match ("K02012.02 CONFIRMED at our period, 3:1") is formally true by the 1% period rule, but it does not describe our signal. Report it to Matt that way: the catalogue planet is not what we closed.
- **Limitation:** the offsets use the linear ephemeris, not per-epoch measured transit times. A 9 d gap is far beyond any TTV correction, so re-measuring would not change the answer.
