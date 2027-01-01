# REPORT_TW_SCRUTINY — TW-SCRUTINY-1/2/3 (Code, 2026-12-21 14:20 PST)

All three stars stay **HELD**. Nothing is closed, graded or written to findings/. Every reading below is Code's lean, for the analyst and Matt.

**Artifacts** (scripts and outputs: no commit yet; HEAD d330530b):
- Fetch: scratchpad/briefTWSCRUTINY/fetch_scrutiny.py (e24251db9562), fetch.json (51700d921200), requests.jsonl (3c6c7f358b4b).
- Analysis: analyze_scrutiny.py (a15326369df1), scrutiny.json (771e2c596bda), and 11 PNG difference images beside them.

**Network:**
- **MAST:** after the 13:39 notice (from 14:09), each pixel file (TPF) took one search and one download. That is **2 MAST calls per TPF, 6 in all**, where the brief says "ONE MAST request". All six went through the shared slot (`mast_slot`, cap 1), with no slot wait. The six files are 1.69, 3.18 and 2.76 MB, saved in data/mastDownload.
- **VSX:** one cone at HEASARC (200 OK).
- **Gaia:** under the 13:41 notice, a logged-in job by credentials path. The synchronous submission at 14:12 was **rejected** before it ran (503, synchronous queue full). ONE asynchronous retry at 14:45 completed (86 s). Code logged out after each.
- **The KIC 7105691 Gaia cone was NOT run.** The brief gives that cone "its own notice", and Code found none. It is held until a notice exists; the on-target result below makes it less pressing.

Windows: in = |t − c| ≤ w/2. The per-pixel table uses out = w/2 + 0.1 … w/2 + 0.7 d on both sides, narrow so that the next dip in a tight cluster stays out. Only quality-0 cadences count.

---

## TW-SCRUTINY-1 — KIC 7105691 (Q16, stamp 4×6, aperture 6 pixels)

**The dimming is on the target.**

| eclipse | difference-image centroid offset | aperture depth | ring 1–2 px outside | per-pixel depth range (6 aperture pixels) | depth with any one column removed |
|---|---|---|---|---|---|
| 1508.92 | 0.06 px = 0.2″ | 27.0% | 25.5% | 26.3–27.2% | 26.6–27.1% |
| 1538.28 | 0.02 px = 0.1″ | 20.0% (19.7% narrow out) | 19.95% | 19.1–20.1% | 19.6–19.8% |

Measured over the 2 eclipses at no commit yet, scrutiny.json.
- Every pixel dims by the same fraction, and the ring outside the aperture dims as much as the aperture. That is what a star's whole PSF does when the star itself dims. A neighbour more than a pixel away would dim one side of the stamp.
- The 0.0008 px column centroid shift (14σ / 24σ) is tiny in absolute terms. It matches the +0.0026 px seen in the light-curve file before. It is not an offset source.
- **Limit:** a companion within about 1 px (≈ 4″) of the target cannot be told apart at Kepler's pixel scale.

**Period search** over all 17 quarters (PDCSAP, quality 0, 59,131 cadences, BKJD 131.51–1591.00):
- **Method:** 60,000 trial periods, 0.5–2,000 d. A period is ruled out when any predicted time (the two events excluded) has ≥ 3 good cadences within ±0.12 d and none of them is 5% or more below the median.
- **If 1508.92 repeats:** periods below 502.2 d are all ruled out. What survives is 48 narrow windows from 502 to 1,378 d, then everything from 1,377.6 d up (679 d of period space in total).
- **If both eclipses repeat at one period:** everything below 774.6 d is ruled out. Ten windows survive, then ≥ 1,406.8 d.
- **The DR25 TCE periods:** 617.7 d and 621.3 d are ruled out; 701.8 d survives (primary-only reading). The 29.36-d separation and its double are ruled out as periods.
- **Reading (lean):** a long-period eclipsing pair on (or within ~4″ of) the target. The pair is two flat-ish eclipses (27% and 20% in the TPF), 29.36 d apart, in one quarter, and the data forbid every period under ~500 d. Nothing here argues for an instrument or a blend from an offset star.

## TW-SCRUTINY-2 — KIC 10979733 (Q2, stamp 6×7, aperture 14 pixels)

**The dimming does not sit on the target. Light moves between pixels.**

| cluster | difference-image centroid offset | aperture depth | ring outside | per-pixel depths |
|---|---|---|---|---|
| 170.8–172.8 (centre 170.77, w 2.0) | 1.97 px = 7.8″, PA 65° | 1.4% (0.8% narrow) | −0.3% (brighter) | −39.7% to +3.0% |
| 184.22 top event (w 1.0) | 1.64 px = 6.5″, PA 79° | 4.8% (2.3% narrow) | −0.6% | −15.2% to +8.9% |
| 231.64 (w 0.5) | 1.51 px = 6.0″, PA 76° | 4.6% (1.8% narrow) | −0.4% | −5.8% to +15.0% |

Measured over the 3 Q2 clusters at no commit yet, scrutiny.json.
- In every cluster, some aperture pixels lose light while others **gain** it, and the ring outside gains. That is the star's image moving across the pixels, not the star dimming.
- **Flux vs centroid:** across Q2, the aperture flux tracks the column centroid at r = −0.982 (3,500 cadences). Within each cluster it tracks the row centroid at r = −0.986, −0.993 and −0.995 (164, 175 and 117 cadences).
- **The co-timed stars' SAP at 184.22** (cached Q2 files only, no new download; the 20 named in the earlier workup's co-timing list, which counted N 34):
  - SAP depth ±0.25 d against 1.5–3 d either side ranges from −2.3% to +2.4%. Both signs, 20 of 20 files read.
  - Their PDCSAP depth is 0.02–0.15%.
  - So at this time SAP moves by percents across the field, in both directions, while PDCSAP is flat.
  - The event sits 0.5 d after the safe-mode gap (181.51–183.72).
- **Reading (lean): instrument.** This is a pointing or focus change after safe mode, moving the PSF inside a large aperture. Each cluster's "dip" comes with a centroid move of the same shape, and the whole field's SAP moved at the same time. This strengthens the earlier "instrument (quarter 2 only); not certain".

## TW-SCRUTINY-3 — KIC 11968505 (Q5, stamp 6×6, aperture 7 pixels)

**The dips are not in the target's pixels. They are in a bleed column.**

**Per-pixel depths at the dips** (narrow windows), measured over the 6 listed dips at no commit yet, scrutiny.json per_pixel:

| dip | aperture depth | target's own pixels (3,2) (3,3) (4,2) (4,3) (3,4), largest change | column x=2 pixels (2,2) / (2,3) | aperture without column x=2 |
|---|---|---|---|---|
| 481.09 | 9.7% | 0.00–0.03% | 29.1% / 13.5% | 0.02% |
| 478.36 | 7.5% | 0.00–0.05% | 35.6% / 8.0% | 0.01% |
| 481.60 | 4.5% | ≤ 0.14% | 13.5% / 4.6% | 0.04% |
| 476.78 | 3.1% | \|·\| ≤ 0.45% | 22.9% / 2.1% | 0.10% |
| 480.36 | −2.4% (brighter) | 0.00% | −8.7% / −2.4% | 0.01% |
| 480.01 | −1.9% (brighter) | ≤ 0.07% | −5.8% / −3.3% | −0.03% |

- **The bleed column.** Stamp column x=1 (CCD column ~401) reads about 220,000 e⁻/s in every row all quarter. That is a saturation bleed column from a bright star outside the stamp.
- **Charge creeping in.** From BKJD 472 extra charge enters column x=2 from the stamp's bottom edge. Over the first-10-day baseline, its excess at row 0 is:
  - +12,600 e⁻/s on day 472;
  - +74,000 on day 478;
  - +116,000 on days 482–486;
  - back to +46,000 on day 492.

  Rows 1–3 follow at lower levels (scrutiny.json bleed_q5).
- **Two aperture pixels sit in that column:** (2,2) and (2,3). The "dips" are that charge flickering, so the aperture's raw flux rises by up to ~53% over days 473–491 and dips 3–10% on top. The star's own pixels are flat to within 0.45%.
- **The G 11.43 neighbour** (Gaia DR3 2135202347937198080, 20.86″):
  - **VSX (one HEASARC cone, 30″):** **KID 11968514, type EA (Algol-type eclipsing binary), P 1.036602 d**, at 0.2″ from the Gaia position. The VSX ID is as returned; it is not from memory.
  - **Not the source of these dips.** Through the TPF WCS it sits at stamp (7.98, 1.41), 4.0 px from the nearest aperture pixel, outside the 6×6 stamp, and on the side away from where the dimming is. The difference-image centroids sit 1.6–2.6 px from the target, at PA 260–273°, toward column x=2. The dip times do not follow its 1.0366-d period.
  - **Gaia variability:** the 14:12 synchronous job was rejected (503, queue full) before it ran. The ONE asynchronous retry, at 14:45 (job 31712c47-fd90-11f1-85cb-bc97e148b76b-O, logged in by credentials path, logged out), completed in 86 s and returned 1 row:
    - phot_variable_flag **NOT_AVAILABLE**;
    - **no vari_summary row** (every in_vari_* flag is empty, so Gaia ran no variability analysis on it);
    - no vari_classifier_result row;
    - RUWE 0.81, BP−RP 1.16, G 11.428.
    - Gaia is therefore silent on this star, and VSX's EA listing is the only variability witness. Measured over 1 source at no commit yet, scratchpad/briefTWSCRUTINY/fetch.json gaia_11968505_neighbour_retry.
  - **The other in-aperture Gaia sources** (G 18.73 at 4.84″ and G 20.41 at 5.07″) are far too faint for a 10% aperture dip. Each is at most ~1% of the target's flux.
- **Not identified:** which bright star makes the saturated column. A catalogue look along CCD column ~401 would need its own notice.
- **Reading (lean): instrument — saturation bleed** from a bright star in the next CCD column, wandering into two aperture pixels during BKJD 472–492. This would explain:
  - why it happens once (Q5 only);
  - why SAP equals PDCSAP;
  - why no other star is co-timed;
  - why the light-curve centroid did not move much (the bleed pixels hold a modest share of the flux-weighted centroid).

  It supersedes the TW12 reading "unexplained". It is still a lean until Matt rules.

## What would settle each (not run)

- **7105691:** a companion within 4″ can only be ruled out at higher resolution (no Kepler data can). The Gaia cone (held: no notice) would list any resolved source within 30″, and its RUWE.
- **10979733:** the TPFs of 2–3 co-timed stars on the same module in Q2 (more MAST requests, each needing a ruling). Code does not think this is needed.
- **11968505:** the identity of the bleeding star: one catalogue cone along CCD column ~401, with a notice. The Q1/Q9/Q13 TPFs (the same season) would show whether the bleed comes back each year (more MAST requests, each needing a ruling).

---

## Addendum 2026-12-22 08:34 PST — TW-SCRUTINY-1 Gaia DR3 30″ cone, KIC 7105691 (notice 08:01 12-22)

**The job:** one logged-in async job (credentials by path), job 4888bc81-fe25-11f1-b5bd-bc97e148b76b-O, submitted 08:32 and fetched 08:33:37, logged out. It returned 17 sources. Measured over the 17 sources within 30″ at 4fac19bc, scratchpad/briefTWSCRUTINY/fetch.json gaia_7105691.

**The target:**
- Gaia DR3 2102583239554845184, G 13.871 at 0.07″, BP−RP 0.79.
- **RUWE 0.95**, so its astrometry is consistent with a single source. That does not rule out a close companion.

**Every source:** phot_variable_flag NOT_AVAILABLE, and no vari_classifier_result row. Gaia has no variability record for any of them.

**Sources that could matter, placed through the Q16 TPF's WCS** (stamp 4×6, aperture 6 px):

| Gaia DR3 | G | separation | stamp x, y | distance to nearest aperture pixel | flux vs target |
|---|---|---|---|---|---|
| 2102583995464974208 | 19.50 | 4.76″ | 4.31, 1.34 | 0.47 px (inside the aperture) | 0.56% |
| 2102583235255857920 | 15.15 | 14.77″ | 2.23, −2.07 (off the stamp) | 3.08 px | 31% |
| 2102583995469088512 | 15.30 | 22.09″ | 8.55, 2.76 (off the stamp) | 4.61 px | 27% |
| (the other 13) | 17.9–20.8 | 16–29″ | off the stamp | ≥ 2.95 px | ≤ 2.5% each |

**Reading:**
- The only resolved source inside the aperture holds 0.56% of the target's light. A total eclipse of it could not make a 27% or 20% dip.
- The two G ≈ 15.2 neighbours sit 3–4.6 px outside the aperture. A dip in either would dim one side of the stamp. Instead, every aperture pixel and the ring around them dim by the same fraction (26.3–27.2% / 19.1–20.1%), and the difference-image centroid is 0.06 px from the target.
- So no resolved neighbour can be the source.
- The lean stands: the eclipses are on the target, or on a companion within about 1 px (4″) that Gaia does not resolve. That reads as a long-period eclipsing pair. Every period under ~502 d is ruled out (under ~775 d if both eclipses repeat at one period).
- Still HELD.

## Addendum 2026-12-24 08:49 PST — TW-SCRUTINY-4, KIC 9481260 (Q2, stamp 4×5, aperture 4 pixels). Matt 08:03 12-24: HOLD + checks. Still HELD; nothing closes.

Requests (scratchpad/briefTWSCRUTINY/requests.jsonl), all after the 08:03 notice:
- **MAST:** ONE TPF search plus ONE download (08:34:27–28, the shared slot, wait 0.0 s): kplr009481260-2009259160929_lpd-targ.fits.gz, 1,709,242 B.
- **Gaia:** ONE logged-in async Gaia DR3 job (submitted 08:45:39, COMPLETED at 90 s, result fetched once, then logout). A 10″ cone around the KIC position
  (RA 297.605380, Dec 46.027737, q1_q17_dr25_stellar). It returned 3 rows. g.source_id comes back as SOURCE_ID because s.* adds vari_summary's own null source_id.
- **Analysis:** scratchpad/briefTWSCRUTINY/analyze_scrutiny4.py (24c990eebfd6), which reuses analyze_scrutiny.py's functions unchanged, writes
  scrutiny4.json (6d0118126fba) and two PNGs.

**Gaia DR3 sources within 10″** (positions placed on the TPF through its WCS; pixel scale 3.96″):

| source_id | G | BP−RP | from KIC position | RUWE | phot_variable_flag | vari_summary / classifier | where on the stamp |
|---|---|---|---|---|---|---|---|
| 2079499164727942784 | 19.71 | — | 1.48″ (0.37 px) | 0.99 | NOT_AVAILABLE | no row / none | inside the aperture |
| 2079499160433504640 | 18.21 | 1.17 | 1.89″ (0.48 px) | 1.15 | NOT_AVAILABLE | no row / none | inside the aperture |
| 2079499164733020544 | 13.81 | 0.86 | 3.64″ (0.92 px) | 0.98 | NOT_AVAILABLE | no row / none | just OUTSIDE the aperture, in the stamp's brightest pixel (1,1) |

- The G 13.81 source matches the star's Kp 13.78: it is the bright star itself. The two "sources within 4″" from the 12-02 bulk identity
  are the faint G 18.2 and 19.7 stars, which are 5.5 and 7 mag fainter.
- **Variability:** NOT_AVAILABLE means Gaia did not publish a variability assessment. It does not mean "constant". None of the three has a vari_* row.
- **The aperture is placed oddly:** Kepler's 4-pixel aperture is centred on the KIC position, which lies 0.9 px from the bright star's Gaia position. The bright
  star's peak pixel (1,1), about 19,000 e⁻/s out of eclipse, is NOT in the aperture. The aperture collects the edge of its image.

**Top event, BKJD 229.389, w 4.0 d** (in 138 cadences; out 732; the gap 230.29–231.39 lies inside the in-window):
- The aperture loses 115.8 e⁻/s (1.40 %), but the pixels OUTSIDE the aperture GAIN 96.8 e⁻/s. The whole stamp loses only 19.0 e⁻/s (0.05 %).
- In the difference image (out − in, e⁻/s, rows bottom-up), (2,1) loses 86 and (1,2) loses 30, while (1,0), directly below the bright star's
  peak, gains 124. **The light moved**: the bright star's image shifted toward row 0, out of the aperture. It did not dim.
- The difference-image centroid sits 0.38 px (1.5″) from the KIC position, 0.43 px from the G 19.7 source and 0.75 px from the bright star.
  All three sources lie within 1 px of one another, so the images cannot say which star "dims". The stamp total says no star dims by more than about 0.05 %.
- Per-pixel depths (narrow out-bands): 2.4–6.9 % across the four aperture pixels. The aperture depth is 3.2 % in narrow bands (1.4 % in the wide bands).
  The halo ring BRIGHTENS (−0.24 %). Aperture centroid shift: column +0.0009 px (14.5σ), row −0.0012 px (−2.0σ).

**Second event, BKJD 181.27, w 2.0 d** (Code's choice; the brief gives no width; in 41 cadences; the gap 181.51–183.72 begins inside the in-window):
- The aperture loses 86.7 e⁻/s (1.13 %), and outside it gains 53.1 e⁻/s. The stamp loses 33.6 e⁻/s (0.09 %).
- The pattern is again light moving: (1,1) gains 227 while row 0 loses 10–110.

**Flux against centroid, over all of Q2** (3,779 good cadences): r = −0.81 with the aperture centroid column and +0.84 with the row. The aperture
flux follows where the image sits all quarter long. Within ±4 d of 229.39, r = +0.35 / +0.70; within ±2 d of 181.27, +0.74 / −0.57.

**Reading (Code's; not a verdict):**
- Both events have the signature of image motion, the same as KIC 10979733's (closed today as instrument).
- The aperture sits on the edge of a bright star's image. When the image moves (Q2 has gaps at 181.51, 230.29, 250.76 and 255.38), light leaves the aperture.
- Across the whole stamp, at most about 0.05–0.09 % of the light goes missing. That bounds any real dimming of the bright star or of a faint neighbour
  that would show in these pixels.
- Against the analyst's stated test:
  - "neither close source is variable": Gaia has no variability assessment for any of the three; that is not evidence of constancy;
  - "the pixels show no offset": the centroid offset is under 1 px, but the light is moving, not disappearing.
- Still HELD; nothing closes. Matt rules.

## Addendum 2026-12-24 15:37 PST — TW-SCRUTINY-5, KIC 12012052 (Q3, stamp 5×5, optimal aperture 8 pixels). Matt 14:59 12-24: "keep it held and run both checks". Still HELD; nothing closes.

Every number below is measured over the Q3 long-cadence TPF `kplr012012052-2009350155506_lpd-targ.fits.gz` (one search, one download, 15:30–15:33, 2,082,471 B), quality-0 cadences, at no commit yet (HEAD e5c5bc36), unless it says otherwise. Artifacts: `scratchpad/briefTWSCRUTINY/scrutiny5.json` (cf43ef85011b), from `analyze_scrutiny5.py` (7af4408818ac).

**What the pixels show.**
- **The star's own column is a saturation bleed.**
  - The star sits at pixel (2.13, 1.80). The optimal aperture's bits leave out column x=2 entirely; the 8 aperture pixels sit on either side of it.
  - For the first 18 days of Q3 (260.22–278.19 BKJD), column 2 carries 1.8–2.1×10⁵ e⁻/s per pixel. That is a bleed entering the stamp from below: pixel y=0 is above 5×10⁴ e⁻/s whenever any pixel is.
  - Its length in the stamp grows from 1 pixel at the first cadences to all 5 by 263, holds at 5 to about 273, then shrinks to 0 by 278.2.
  - Bleed-length counts over Q3: 2,798 cadences at 0 pixels, then 56 / 42 / 145 / 44 / 424 at 1–5.
  - Over the Q3 median the column reads 175 / 1,004 / 7,164 / 841 / 55 e⁻/s (bottom up), so it is the star alone for most of the quarter.
- **The aperture flux follows the bleed, not the star.**
  - Aperture median: 3,690 e⁻/s with no bleed (278–349.5, n 2,807); 5,589 e⁻/s on the full-bleed plateau (263–273, n 397).
  - Pearson r of aperture flux vs the column-2 total is 0.978 over Q3, 0.988 in 260.27–263.5 and 0.997 in 273.5–274.2.
- **The two "dips" are the ends of that plateau, not lost light.**
  - W1 (260.27–261.27): aperture median 4,034, minimum 3,828 at 260.388 with the bleed 2 pixels long. That is 31.5% below the plateau and 3.7% above the no-bleed level.
  - W2 (273.665–273.915): median 4,300, minimum 4,156 at 273.833 with the bleed 3 pixels long. That is 25.6% below the plateau and 12.6% above the no-bleed level.
  - In both windows the flux falls to roughly where the star is without bleed, never below it.
- **Difference images** (out − in, so positive is light the in-window lacks):
  - the light the in-window lacks is almost all in column 2: W1 lacks 449,403 e⁻/s over the stamp, of which 1,105 is inside the aperture; W2 lacks 45,562, of which 114 is inside;
  - the difference centroid is 3.3″ (W1) and 5.1″ (W2) from the KIC position, along the column.
  - These totals use the brief's baselines, and those sit on the bleed plateau, so they measure the bleed, not the star.
- **The row-centroid shift** (in − out) is −61σ in column and +58σ in row for W1, and under 1σ for W2. Flux vs centroid r is −0.27 (column) and −0.73 (row) over Q3, and +0.83 / −0.72 in 260.27–263.5. The shift is the bleed's spill moving the light-weighted centre along the column. It is not image motion and not a neighbour.
- **Frame by frame** (157 W1 frames, 34 W2): the most-lost and most-gained pixels stay on column 2 and its neighbours, (2,2)–(3,4). They step along the column as the bleed tip moves. Nothing crosses the stamp.

**Gaia DR3** (ONE logged-in async job, 30″ cone, 15:33–15:34, job 6a284dc3…, 2 rows, logged out; fetch.json 82483739e8b9):
- Gaia DR3 2130142532863829248: G 15.06, BP−RP 1.05, 0.06″, RUWE 1.07, NOT_AVAILABLE, no vari rows. This is the star, on pixel (2.13, 1.80), outside the aperture.
- Gaia DR3 2130142532860633856: G 20.66, BP−RP 0.85, 7.35″, RUWE 1.09, NOT_AVAILABLE, no vari rows. It falls in aperture pixel (3,0). At 5.6 mag fainter it is about 0.6% of the star's flux and cannot make a 25–31% change.
- **The bleed's source is not identified.** No source within 30″ is bright enough to saturate, so the saturated star lies further out along the CCD column (module 10, output 1). Naming it would take another catalogue query, which the brief does not include and Code did not send.

**What this does and does not test.**
- It fits "instrument: saturation bleed from an off-stamp star in the target's column, spilling into the aperture for 260.2–278.2 of Q3". KIC 11968505's Q5 bleed is a similar case. It does not fit a dimming of KIC 12012052, a variable neighbour, or a moving source.
- Not checked: other quarters, the bleed source's identity, and why the bleed length changes (it starts at the beginning of Q3 and fades over 18 days).
- Still HELD; nothing closes. Matt rules.

## Addendum 2026-12-29 14:58 PST — TW-SCRUTINY-6, KIC 5390438 (Q4, stamp 8×8, optimal aperture 3 pixels). Matt 14:24 12-29: "keep it held and order the pixel-level look". Still HELD; nothing closes.

**Result: CONFIRMED.** The workup predicted "the top event at 353.40 BKJD is a start-of-Quarter-4 settling ramp: instrument". The pixels show the star's image shifting inside its stamp, with no light lost; 55% of the other stars on its channel show the same ramp. The readings and the verdict rule were written in OBSERVED at 14:49, before either check ran.

Pixel numbers are measured over the Q4 long-cadence pixel file `kplr005390438-2010078095331_lpd-targ.fits.gz` (one search, one download, 14:57:12–14:57:42, 4,890,462 B; 4,116 cadences, 3,747 with quality 0), at no commit yet (HEAD ee3b8f70). Artifacts: `scratchpad/briefTWSCRUTINY/scrutiny6.json` (0d3e6187d745) from `analyze_scrutiny6.py` (ca5f638a268c); `scrutiny6_neighbours.json` (e2418f2b1224) from `neighbours6.py` (665317f70b07); pictures `KIC_5390438_W1.png`, `KIC_5390438_W2.png`. Downloads used: 1 of the cap of 6.

**Check P — the star's own pixels, top event** (in 352.4–353.9, 57 cadences; baseline 356.0–360.0, 165 cadences):
- **The whole stamp loses nothing:** −12.6 e⁻/s of about 823,000, which is −0.002%. The star did not dim.
- **The 3-pixel aperture loses 5,782 e⁻/s (1.22%), and the ring of pixels around it gains 5,853 e⁻/s (+2.07%).** The light left the aperture and landed next to it.
- **One pixel loses and one gains:** pixel (4,3), inside the aperture, loses 6,933 e⁻/s (4.0%); pixel (4,1), just below the aperture, gains 8,060 e⁻/s. The same two pixels are the largest loser and gainer in every one of the 175 frames from 352.3 to 356.0. Nothing walks across the stamp, so there is no crossing source.
- **The image moved:** the aperture centroid shifts +0.0013 px in column and −0.0104 px in row (89σ and −27σ). Aperture flux against centroid over 352.3–360 has r = −0.98 (column) and +0.94 (row).
- **No charge enters or leaves:** the 43 background pixels change by 1.4 e⁻/s per pixel on a level of 564, against 1,927 e⁻/s per pixel in the aperture. There is no column or row stripe beyond the star's own pixels.
- **Why this star keeps the dip after correction:** its optimal aperture is only 3 pixels on a star whose aperture pixels carry 98,000–203,000 e⁻/s each, so a hundredth of a pixel of image motion moves about 1% of the flux across the aperture edge. Over the whole quarter the aperture flux follows the centroid (r = 0.96 and −0.94, 3,747 cadences).
- By the 14:49 rule this reads "the image moves or defocuses" (the halo gains; the centroid moves more than 3σ with |r| > 0.5). It does not read "the star dims".

**Check N — the same days on the other stars already on disk** (no download; 5,889 Kepler stars with a Q4 file):
- **57 of the 104 other channel-75 stars (55%) show the ramp in raw flux (SAP)**, more than 3× their own scatter over 352.4–353.9. All 57 dim; none brightens. Median depth 0.28%; the target's is 1.27%, and 14 of the 104 are as deep or deeper.
- **100 of the 104 move the same way** in both centroid axes (median −0.011 px and −0.014 px; the target −0.011 and −0.029).
- **It is the whole focal plane's:** 152 of 268 (57%) on module 22's other channels and 2,475 of 5,516 (45%) on every other module. Channel 75 ranks 22nd of the 80 channels with 20 or more stars.
- **The standard correction removes it for the others:** in PDCSAP 6 of 104 (6%) still show it. For the target PDCSAP keeps 0.96%.
- By the rule this SUPPORTS the prediction (at least 5 stars on disk, and at least 50% show it), so no neighbour was downloaded.

**The second event (371.25 BKJD, width 4 d) — measured, not part of the verdict** (no reading was set for it in advance):
- In the pixels the aperture is 0.10% BRIGHTER over 369–374 than in the baseline (364–368 and 375–379), the stamp total changes by +0.013%, and no pixel changes by more than 350 e⁻/s. Nothing dims.
- 0 of the 104 other channel-75 stars show anything in SAP in that window; the target's own SAP depth there is −0.004%. Its PDCSAP depth is 0.27%.
- So the second event is not in the raw data. It appears only after correction.

**What this does and does not settle.**
- It settles the mechanism of the top event: image motion at the start of the quarter, on a star with a very small aperture. No light was lost.
- It does not close the star. KIC 5390438 stays HELD; Matt rules it by name.
- Code's recommendation: instrument. Witnesses for an answer-key row: stamp total −0.002% while the aperture loses 1.22% and the halo gains 2.07%; the fixed loser/gainer pixel pair in 175 of 175 frames; centroid −27σ with r −0.98; 57 of 104 same-channel stars with the same ramp and 100 of 104 with the same centroid move; one fold epoch carrying 91%; 0 catalogue rows.

## Addendum 2026-12-30 03:19 PST — AUTO-SETTLE Check N7, KIC 7033135 (Q2, channel 21). Queued by Code under §AUTO-SETTLE (Matt 14:33 12-29). Still HELD; nothing closes.

**Result: CONFIRMED.** The workup predicted "instrument / processing: the top event at 183.97 BKJD is the recovery after the Quarter-2 safe mode, present only in the corrected flux". Three in four of the other stars on disk are disturbed in the same half day, and the target's own raw flux does not dim. The readings and the verdict rule were written in OBSERVED at 03:18 12-30, before the check ran.

Measured over the 6,235 Kepler stars on disk with a Quarter-2 long-cadence file (0 unreadable), at c7d71ade; cached files only, no download and no request, so no auto-settle download cap is used. Artifacts: `scratchpad/briefTWSCRUTINY/scrutiny7_neighbours.json` (4e96034f902e) from `neighbours7.py` (bb97c7ed576d; neighbours6.py with only the quarter, target and windows changed), 03:18:31–03:19:01.

**Windows:** A = 183.72–184.22 BKJD (the first half day after the safe-mode gap) against 184.72–186.47. B = the same windows 30 d later (213.72–214.22 against 214.72–216.47), an ordinary half day, as the control. A star "is disturbed" when |depth| > 3 × its own scatter.

**The other 6,234 stars:**
- **Raw flux (SAP), window A: 4,756 are disturbed (76%).** In the control window B: 318 (5%). That is 15 times the control.
- By place: channel 21 (the target's), 85 of 97 (88%), 83 of them dimming; module 8's other channels, 205 of 297 (69%); every other module, 4,466 of 5,840 (76%). It is the whole focal plane's.
- Centroid moves more than 3σ in window A on 6,058 of 6,234 (97%).
- **Corrected flux (PDCSAP), window A: 352 are disturbed (5.6%);** in B: 145 (2.3%). The standard correction removes the disturbance for 94% of stars.

**The target:**
- SAP, window A: 1.7% HIGH (z −2.4): no dip in the raw flux.
- PDCSAP, window A: 17.1% LOW (z 7.8). In the control window its PDCSAP depth is −0.7%.
- So for this star the correction puts a dip where the raw flux has none. It is a Mira with a 289.5-d period and large amplitude, which the correction's trend model is not built for.

**By the 03:18 rule:** the share disturbed in A (76%) is at least 20% and at least 3 × the control (5%), and the target's SAP depth is below 3 × its scatter and opposite in sign to its PDCSAP depth. This SUPPORTS the prediction, so the verdict is CONFIRMED.

**What this does and does not settle.**
- It settles the top event: a spacecraft-wide disturbance after the Quarter-2 safe mode, turned into a dip by the correction on this one star. The star did not dim.
- The fold was not part of this check. The workup measured it: 4 quarter-edge epochs carry 96% of the 92.75-d fold (REPORT_TW_NEW addendum).
- It does not close the star. KIC 7033135 stays HELD; Matt rules it by name.
- For the door tally: the two doors that fit, eb-door-v1 (secondary, odd-even) and eb-door-v2 (secondary), read this star as an eclipsing binary. Neither has standing here and the tripwire rule held the star, so nothing closed; but had they closed it, the label would have been wrong. The pending row is entered as "workup-only", not under a door.
- Code's recommendation: instrument. Witnesses for an answer-key row: safe-mode flag 0.39 d before the event at the end of a 2.2-d gap; SAP 1.7% high while PDCSAP is 17.1% low; 76% of 6,234 other stars disturbed in SAP in the same half day against 5% in the control; 52 co-timed survey stars on 16 other modules; 4 quarter-edge epochs carrying 96% of the fold.

## Addendum 2026-12-30 04:00 PST — AUTO-SETTLE Checks N8 + P8, KIC 3938173 (Q4, channel 72). Queued by Code under §AUTO-SETTLE (Matt 14:33 12-29). Still HELD; nothing closes.

**Result: UNCLEAR.** The two checks disagree under the rule written before they ran (OBSERVED 03:56 12-30). The pixel check reads "the image moves" (instrument). The neighbour check does not support the prediction: 13% of the channel's other stars are disturbed, under the 20% line. The rule gives UNCLEAR for that pair, and that is the outcome entered. The workup predicted "instrument: the top event at 384.56 BKJD is the recovery after the Quarter-4 Earth-point gap".

### Check N8: the other stars on disk (cached, no request)

Measured over the 6,032 Kepler stars on disk with a Quarter-4 long-cadence file (0 unreadable), at c7d71ade. Artifact: `scratchpad/briefTWSCRUTINY/scrutiny8_neighbours.json` (09be55a109ef) from `neighbours8.py` (96f60ab1e2de), 03:56:40–03:57:05.

Window A = 384.31–384.81 BKJD (the first half day after the gap) against 382.06–383.39 and 385.31–387.06. A star "is disturbed" when |depth| > 3 × its own scatter.

- **The target:** raw flux 1.05% low (5.1 × its scatter); corrected flux 1.08% low (4.4 ×).
- **Channel 72, the other 52 stars:** 7 disturbed in raw flux (13%). All 7 brighten; none dims. None dims as much as the target.
- **Module 20's other channels:** 21 of 176 (12%), all brightening.
- **Every other module:** 2,130 of 5,803 (37%): 1,032 dim and 1,098 brighten.
- **Corrected flux:** 2 of 52, 4 of 176, 113 of 5,803 (2%).
- **By the 03:56 rule:** the channel's share is 13%, under 20%. This CONTRADICTS "shared with the channel".

**The control window failed, and the fault is mine.** I set window B 15 d later (399.31–399.81) without checking the quarter for gaps; it falls in the data gap 396.84–400.84, so it has no cadences. The verdict does not depend on it (the 20% line alone decides).

**Added after the result, for information only:** the same windows 15 d earlier (369.31–369.81), `scrutiny8b_neighbours.json` (b02a37b0198d), 03:58:58–03:59:28. Disturbed in raw flux: 0 of 52, 2 of 176, 28 of 5,804 (0.5%). So an ordinary half day shows almost nothing, and the half day after the Earth point shows 37% of the focal plane. The disturbance is real and spacecraft-wide, but on this channel it is weak and brightens.

### Check P8: the star's own pixel file (one search, one download)

Measured over KIC 3938173's Quarter-4 long-cadence pixel file (4,116 cadences, 6 × 6 pixels; 2,683,282 bytes; fetched 03:57:34–03:57:47 through the MAST slot), at c7d71ade. Artifact: `scratchpad/briefTWSCRUTINY/scrutiny8.json` (102928577421) from `analyze_scrutiny8.py` (0f1b37dcd610), 03:58:03–03:58:07; picture `KIC_3938173_W1.png`.

Window W1: in 384.31–385.06 (37 cadences), out 379.0–383.3 and 386.5–390.5 (369 cadences).

- **A much brighter star sits on the stamp's right edge.** Columns 4 and 5 hold 559,000 and 581,000 e⁻/s; the target's 8-pixel aperture (columns 2–3) holds 115,000 e⁻/s.
- **The bright star's light slides sideways:** in the window, column 4 loses 8,273 e⁻/s and column 5 gains 7,308 e⁻/s.
- **Aperture:** loses 1.18% (1,363 e⁻/s). Its 8 pixels do not dim together: they range from 2.3% brighter to 5.7% dimmer; 3 of 8 gain.
- **Halo ring:** loses 0.53%, less than half the aperture's fraction. Whole stamp: 0.18%.
- **Centroid:** the aperture's column centroid shifts +0.0019 px, 13.8 × its out-of-window scatter (row −1.0 ×). The workup's −1.6σ used a nearer baseline that includes the ramp.
- **Flux follows position:** aperture flux against column centroid, r = −0.999 over 384.3–390.5 (286 cadences) and −0.999 over the whole quarter (3,853).
- **Frame by frame:** aperture flux 0.989 at 384.31, 0.986 at 384.50, 0.992 at 385.05, 0.997 at 385.60, 1.000 at 386.36. One smooth recovery over 2 d.
- **By the 14:49 12-29 rule:** "the image moves or defocuses" is met on both of its clauses; "the star dims" is not met. This CONFIRMS instrument.
- The control window W2 (15 d later) is undefined, for the same reason as N8's.

### Verdict and what it means

- **By the 03:56 rule: UNCLEAR** (P confirms, N contradicts).
- **Code's reading, after the fact and labelled as such:** the pixels explain why N8 came out as it did. The dip is the bright neighbour's light shifting by two thousandths of a pixel as the telescope settles after the Earth point; most stars have no such neighbour and barely respond. The N8 threshold I wrote assumed a response the whole channel would share. That is an interpretation made after seeing the result, so it does not change the outcome.
- **The second event** (1246.00 BKJD, Quarter 13, channel 12) also starts where an Earth-point gap ends; there the corrected flux is 0.85% low and the raw flux is not low (cached look, 04:00; REPORT_TW_NEW addendum).
- **KIC 3938173 stays HELD;** Matt rules it by name. Code's recommendation: instrument.
- **Not done:** a Gaia DR3 cone to name the bright neighbour (the rule allows one; it was not in the checks written at 03:56).
- **Witnesses for an answer-key row:** top event begins at the end of the Earth-point gap 383.39–384.31; column 4 loses 8,273 e⁻/s while column 5 gains 7,308 e⁻/s; aperture pixels −2.3% to +5.7%; flux against column centroid r −0.999; halo loses 0.53% against the aperture's 1.18%; 37% of 5,803 stars on other modules disturbed in the same half day against 0.5% in an ordinary one; second event also after an Earth-point gap.

## Addendum 2026-12-30 08:19 PST — KIC 3938173: the Gaia DR3 cone names the bright star on the stamp's edge. Still HELD; the outcome stays UNCLEAR (analyst 08:01, not retroactive).

**Result: the cone NAMES THE NEIGHBOUR.** Gaia DR3 2100064189696086656, G 9.61, lies 7.3" from the target and falls at stamp column 4.89, row 3.05: on the saturated columns the pixel check saw. It is 3.04 mag brighter than the target in G, about 16 times the light. The reading was written in OBSERVED at 08:13, before the job was submitted.

Measured over the 5 Gaia DR3 sources within 30" of the position in the star's Kepler file header (RA 286.19595, Dec 39.05576), at c7d71ade. One logged-in async job (089f1eaf-046c-11f2-97d3-bc97e148b76b-O; submitted 08:14:05, completed 08:15:06, fetched once, logged out 08:15:09). Artifacts: `scratchpad/briefTWSCRUTINY/fetch.json` (key gaia_3938173) and `scrutiny8_gaia.json` (9e0a5c28b8f5) from `fetch8_gaia.py` (0b304f606a8e) and `place8_gaia.py` (29ed35a8f436).

| Gaia DR3 source | G | Separation | Stamp column, row | Note |
|---|---|---|---|---|
| 2100064189696084864 | 12.65 | 0.4" | 3.37, 2.04 | the target; RUWE 2.66 |
| 2100064189696086656 | 9.61 | 7.3" | 4.89, 3.05 | **the bright neighbour**; RUWE 0.84 |
| 2100064189696083584 | 16.37 | 25.0" | off the stamp | |
| 2100064189697089024 | 20.12 | 25.6" | off the stamp | |
| 2100064017897397888 | 17.88 | 29.8" | off the stamp | |

- By the 08:13 rule: a source at least 2 mag brighter than the target at stamp column ≥ 4 → NAMES THE NEIGHBOUR.
- None of the 5 has a Gaia variability flag or class.
- The target's RUWE of 2.66 is high (a single well-behaved star sits near 1.0). Context only; nothing rests on it.
- **What this adds:** the mechanism in the pixel check now has a named cause. A G 9.6 star 7" away saturates columns 4–5 of a 6-column stamp, and its light moves between those columns as the pointing settles after the Earth point.
- **What it does not change:** KIC 3938173's outcome stays UNCLEAR in the tally (the analyst's new P/N rule is not retroactive), and the star stays HELD. Under the new rule (ii) this case would read CONFIRMED, since P shows the mechanism that makes N inapplicable. Code's recommendation is unchanged: instrument.

## Addendum 2026-12-31 02:46 PST — AUTO-SETTLE Check C9, KIC 7274171 (the Mira HN Lyr). Queued by Code under §AUTO-SETTLE (Matt 14:33 12-29). Still HELD; nothing closes.

**Result: UNCLEAR.** The workup predicted "the star's own brightness, misread where a data stretch starts while it rises steeply; no dip". Two of the three conditions hold: the raw flux has no dip, and the events sit at the starts of data stretches. The third fails: the star is not rising at every one of those starts. The readings and the verdict rule were written in OBSERVED before the check ran.

Measured over the star's 18 cached light-curve files (65,894 finite cadences) at 309e2755; cached files only, no download and no request, so no auto-settle download cap is used. Artifacts: `scratchpad/briefTWSCRUTINY/scrutiny9_own.json` (b6195f503457) from `check9_own_flux.py` (6897a42f40f1), 02:45:12–02:45:13.

**Why no pixel file and no neighbour check:** those ask where a dip in the raw flux comes from. This star's raw flux has none, so the P/N rule of 08:01 12-30 does not apply.

**The three conditions:**

| | Condition | Measured | |
|---|---|---|---|
| a | No 0.25-d bin of raw flux more than 1% below a smooth curve, 169.75–178.25 BKJD | lowest bin −0.16%; scatter 0.12% | holds |
| b1 | At least 80% of the top 10 events' summed z within 3 d after a data stretch starts | 86.1% (9 of 10 events) | holds |
| b2 | Raw flux rising at least 1% a day at every such start | 3 of 6 starts | **fails** |

**Condition b2 by stretch start:**

| Stretch start (BKJD) | Raw slope, % a day | Top-10 events there |
|---|---|---|
| 169.52 (Quarter 2) | +3.60 | 170.87 |
| 443.49 (Quarter 5) | +1.15 | 443.66, 443.92 |
| 476.29 | +2.62 | 476.41, 476.68 |
| 1064.12 | −1.72 | 1064.39 |
| 1182.74 (Quarter 13) | −0.11 | 1183.25, 1183.76 |
| 256.34 (2.1-d stretch at the end of Quarter 2) | −1.23 | 258.38 |

**Control (not part of the verdict):** of the 52 stretch starts, some steep rises carry no top-10 event (937.80: +4.14% a day; 539.47: +2.60; 1245.84: +2.81). A steep rise at a stretch start does not by itself make an event. That part of my reading was wrong.

**After the verdict, not part of it** (`scrutiny9_after.json`, b69b5583be0c): the first day of seven stretches, raw and corrected flux against a straight line through days 1–3.
- At 443.49, 476.29 and 1064.12 (each after a monthly gap, each carrying 0.25-d events) the raw flux stays within 0.2% of the line. The corrected flux (PDCSAP) is 4.1–5.4% low in the first quarter day and recovers over a day.
- At the three steep starts with no event the corrected flux is 0.2–2.1% high.
- So those events are dips that exist only in the corrected flux, the same thing found on KIC 7033135 (the Mira HQ Lyr, closed by Matt on 12-30). The Quarter-2 event is different: raw and corrected agree there, and the "dip" is the steep rise seen against a later, brighter baseline.

**What this does and does not settle.**
- It settles that the star does not dim at any of its ten largest events: the raw flux is smooth to 0.2% at each.
- It settles that nine of the ten sit in the first 2.1 d of a data stretch, and that the 92-d fold is the quarter length.
- It does not give one cause for all ten. Two mechanisms are in play (the correction after a gap; the preparation at a steep quarter start), and my pre-set rule named only one.
- The star stays HELD. Matt rules by name.

## Addendum 2026-12-31 21:20 PST — TW-VERIFY-7274171 (Matt 21:07 12-31, conditional; analyst's check). **NOT VERIFIED. One look-further check of Code's was CONTRADICTED, one CONFIRMED.** KIC 7274171 stays HELD; nothing closes.

**Matt, 21:07, verbatim:** "KIC 7274171 if we can verify it's an instrument effect close, if there's no verifiable and accepted data saying as such look further".

**Order of events.** The readings and Code's working definitions were written in OBSERVED at 21:14 (line 5960) before anything ran. C1–C3 ran at 21:15 (cached). The look-further readings for the failed event were written at 21:16, before the pixel file was fetched. One search and one download at 21:17 (Quarter 2 pixel file, 8,207,728 B). C4 and C5 ran at 21:17; the neighbour check's readings were written before it ran at 21:19.

**The analyst's prediction:** "no event of KIC 7274171 is a dimming of the star; each is either (A) a dip present only in corrected flux (PDCSAP) in the first days after a data-stretch start, or (B) a steep real rise/fall of the Mira read against a shifted baseline".

**The pre-set check, events ranked 11–40** (`verify_7274171.json` 94d4ab9b52bc; `verify_7274171_pixels.json` db686820e157):

| | Condition | Measured | |
|---|---|---|---|
| C1 | No event more than 1% low in raw flux, none below −5× the local scatter | 29 of 30 within −0.05% to +0.44%; **rank 25 (184.24 BKJD) −1.08%, 22× scatter** | **fails** |
| C2 | At most 3 of 30 events in neither class A nor B | A 6, B 15, **NEITHER 9** | **fails** |
| C3 | Control: 30 seeded non-event times | 0 more than 1% low; 1 below −5× scatter (−0.12%) | informational |
| C4 | Stamp total at 170.87 not below −0.2% of a straight line; no aperture pixel dims more than 1% while the total rises | total −0.109% (holds); **2 of 28 aperture pixels dim −2.91% and −2.43%** while the total rises +3.00% | **fails** |

Pre-set verdict: CONFIRMED only if C1, C2 and C4 all pass. **NOT VERIFIED.**

**The nine NEITHER events.** None shows a raw dip (raw flux within 0.09% of its curve). They miss the pre-set lines:
- Ranks 15, 21, 27, 34 (stretch start 906.84): corrected flux 0.16–0.72% low, under the 1% line for A; raw slope +0.3 to +0.4% a day, under the 1% line for B.
- Ranks 16, 23, 29, 37 (stretch start 1182.74): corrected flux between −0.08% and +0.26%; raw slope −0.1% a day.
- Rank 36 (444.72): corrected flux +1.98% high, on the recovery side of the 443.49 dip.

**C4's two pixels.** Both are edge pixels of the aperture (0.40% and 0.05% of its flux). The star is saturated in Quarter 2: the four brightest pixels of column 5 sit near 185,000 e⁻/s and barely change while pixels at the ends of that column grow by +8% to +896%. The rule was "no aperture pixel may dim by more than 1%", read literally; it fails.

**Looking further at rank 25 (184.24 BKJD, 0.52 d after the gap that ends at 183.72).**

| Check | Code's prediction, written first | Measured | Outcome |
|---|---|---|---|
| C5, the star's own pixels | the light left the optimal aperture | aperture −1.080% (matches the light curve); **whole stamp −0.839%**; outside the aperture +2.81% but only 6.2% of the light | **CONTRADICTED** |
| N10, the other stars on disk (`verify_7274171_neighbours.json` 7789b1a4be57) | a settling of the detector, common to its stars | channel 38: **72 of 82 stars low (88%)**, median −0.553%, 5 of 82 at or below −1.08%; control 15 d later: 0 of 82. All channels: 52.8% off their curve against 0.03% at the control | **CONFIRMED** |

So the one raw low is not light moving out of the aperture (my C5 reading was wrong); it is a low shared by nearly every star on the same channel at that moment. The star's own −1.08% is about twice the channel median and inside the channel's range.

**What this does and does not settle.**
- It does not verify the star as an instrument effect by the rule set beforehand. The close (TW-CLOSE-24) is not applied.
- Across the 40 largest events now measured, the raw flux shows no low beyond 0.06% except rank 25, and rank 25 is common to the channel.
- The pre-set lines for C2 and C4 were not met. Lines redrawn now would be drawn after seeing the data. Only events ranked 41–50 remain unexamined.
- Not run: the Gaia cone (a neighbour list does not bear on these failures); it stays available under the rule.
- Downloads: 1 (auto-settle use today: 1 held star of 5, 1 download of 15). No 403/429, no MAST alarm.
- The star stays HELD. Back to the analyst for Matt.

## Addendum 2027-01-01 08:28 PST — TW-VERIFY-7274171-B (analyst 08:01 01-01): KIC 7274171 scored on its RAW flux. **By the rule set beforehand: VERIFIED-AS-NOT-THE-STAR. On raw flux it is no longer a tripwire, but the periodic score still crosses.** It closes nothing: the star stays HELD; the verdict is Matt's by name.

Cached only: no download, no request, no ledger write. The facts of step (4) and the readings were written in OBSERVED at 08:14, before the scorer ran on raw flux. Scripts and outputs: `scratchpad/briefTWSCRUTINY/verify_7274171_b_pre.py` → `verify_7274171_b_pre.json` (45783fc8e8da); `verify_7274171_b.py` (c91a039623d0) → `verify_7274171_b.json` (6c7a075bab1c).

### Step (4), stated first: saturation and event sizes

- **Saturation is seen directly only in Quarter 2**, the one pixel file on disk. Measured over its 4,087 cadences: the brightest pixel stays between 186,218 and 193,123 e⁻/s (3.7% spread) while the aperture total moves between 1.84 and 3.46 million e⁻/s (88% spread); 11 pixels sit within 10% of that ceiling, in column 5.
- **Other quarters are inferred, not seen** (no pixel file): from the raw flux level and the pipeline aperture in each light-curve file.

| Channel | Quarters | Median raw flux (million e⁻/s) | Aperture column run (pixels) | Saturated? |
|---|---|---|---|---|
| 38 | 2, 6, 10, 14 | 2.42–3.26 | 10–19 | yes (seen in Q2; inferred in Q6, 10, 14) |
| 62 | 3, 7, 11, 15 | 1.16–1.66 (maximum 2.47–3.28) | 8–11 | at least when bright (inferred) |
| 22 | 0, 1, 5 | 0.80–1.11 | 4–5 | probably (inferred) |
| 22 | 9, 13, 17 | 0.22–0.43 | 5 | uncertain |
| 46 | 4, 8, 12, 16 | 0.29–0.34 | 4 | probably not |

- **Event sizes already measured** (the original run's events ranked 11–40): one raw low of −1.08% (184.24 BKJD), the other 29 between −0.051% and +0.437%; raw scatter 0.004% to 0.132%. So the −1% line sits 8 to 250 times above this star's raw scatter.

### (1) The same scorer on raw flux

Same loader, same preparation, same thresholds; only the flux column differs. Measured over the star's 18 long-cadence quarters (66,864 cadences read, 49,692 kept by the preparation in both runs), `verify_7274171_b.json`:

| | Corrected flux (the ledger row) | Raw flux (this run) | Threshold |
|---|---|---|---|
| Aperiodic score S | 75.09 | **28.68** | 34.62 |
| Periodic score P | 191.16 | **77.09** | 60.80 |
| Fold period | 92.05 d, 15 epochs | 86.63 d, 16 epochs | |
| Crosses | both (tripwire) | periodic only | |

- On raw flux the aperiodic score falls below its threshold, so the star is not a tripwire there (a tripwire needs both).
- **The periodic score still crosses on raw flux** (77.09 against 60.80). The brief's verdict rule does not use it; it is reported because the question was whether the star still trips.

### (2) The raw run's 20 largest events

| Where | Events | Days after the stretch start | Raw depth | Raw slope there |
|---|---|---|---|---|
| Quarter 2, channel 38, 170.12–173.76 BKJD | 8 (ranks 1, 2, 3, 4, 5, 8, 13, 16) | 0.60–4.23 | −0.237% to +0.090% | rising 3.6–4.0% a day |
| Quarter 6, channel 38, 539.60–542.68 BKJD | 11 (ranks 6, 7, 9–12, 14, 15, 17–19) | 0.12–3.21 | −0.070% to +0.184% | rising 2.6% a day |
| Quarter 15, channel 62, 1470.98 BKJD | 1 (rank 20) | 34.74 (0.16 d before the stretch ends) | +0.004% | falling 1.6% a day |

- **No event is below −1%.** The lowest is −0.237% (rank 8, 172.67 BKJD); the range is −0.237% to +0.184%. All 20 were measured.
- **Star-only dimmings: 0 of 20.** Unmeasured: 0.
- **Channel share** (other stars on the same channel low by more than 3× their scatter): rank 1 is shared by 55 of 86 stars (64%); rank 2 by 16 of 86 (19%); the other 18 by 0 to 5 stars of 80–86 (0–6%). Because no event is below −1%, the share never had to decide anything.
- **Control 15 d away:** 0 to 2 of 80–81 stars low, for the 12 events in Quarters 6 and 15. **No control exists for the 8 Quarter 2 events:** that stretch is 12 d long (169.52–181.52), so neither +15 d nor −15 d falls inside it.
- 19 of the 20 sit in the first 4.3 days of a stretch on channel 38, the quarters where the star is saturated and its raw flux is climbing by 2.6–4.0% a day.

### (3) Informational: the original run's events ranked 41–50

Raw depth −0.035% to +0.080%; none below −1%; all measured. One (rank 50, 908.34 BKJD, −0.035%) is below −5× its own scatter (0.006%); under C1's second clause that would count, at a size 30 times smaller than the −1% line. In corrected flux the same ten run −0.102% to +0.598%.

### Verdict by the pre-set reading

**VERIFIED-AS-NOT-THE-STAR:** zero of the 20 are star-only dimmings (none is below −1% in raw flux), and none went unmeasured.

### What this does not show

- It does not explain the periodic crossing on raw flux (P 77.09, fold 86.63 d). Nothing here tested that fold.
- The 12-31 result stands beside it unchanged: NOT VERIFIED by its own rule, with the one −1.08% raw low at 184.24 BKJD shared by 72 of 82 stars on the channel.
- Saturation outside Quarter 2 is inferred.

### Run record

- First run 08:16:05–08:19:04: computed everything, then failed writing its JSON (a numpy array); it printed and wrote nothing, so no result was seen. Fix: a JSON helper only (MINE, logged).
- Second run 08:20:55–08:23:55: the numbers above. Its JSON carried a 66,864-entry per-cadence list.
- Third run 08:24:59–08:28:00: the same script writing that list as counts. Every number equals the second run's; the only differences are the time stamps and the count of quarter files scanned (one more per quarter: the CS1 run had added a star to disk, not on these channels).
