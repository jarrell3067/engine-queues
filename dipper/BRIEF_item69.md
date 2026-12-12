# BRIEF item 69 — Gaia DR4 upgrade (for Matt's approval; NOTHING IS BUILT)

Written by Code on Mac mini #1, 2026-12-08 11:00 PST. Item 69 asks for this brief first. Nothing here runs until Matt approves it.

## What exists today (measured, read-only)

- **DR4 is live on the ESA TAP server.** One metadata query (12-08 10:50, HTTP 200, 3.5 s) lists 120 `gaiadr4.*` tables. The ones that matter here:

  | table | rows |
  |---|---|
  | gaia_source | 2,000,033,276 |
  | nss_two_body_orbit | 5,901,111 |
  | nss_acceleration_astro | 3,365,947 |
  | nss_masses | 4,323,300 |
  | nss_resolved_pair | 22,829,105 |
  | vari_eclipsing_binary | 2,392,500 |
  | vari_planetary_transit | 1,007 |
  | dr3_neighbourhood | 2,448,832,159 (the DR3 to DR4 source_id cross-match) |

- **Where Dipper queries Gaia today. It is DR3 everywhere:**
  - `vetting.blend_scan` (astroquery `Gaia.launch_job`, cone `BLEND_RADIUS` = 22" Kepler / 31" K2 / 105" TESS).
  - `archcheck.gaia_close_pair` (stage 2: plain HTTP to the TAP sync endpoint, 10" cone).
  - `packaging.fig_difference_image` (labels only).
- **What is already on disk to build from:**
  - 2,879 star records carry an archcheck stage 2 result. Each holds the target's **DR3 source_id**, so DR4 lookups can go by id through `dr3_neighbourhood` rather than by cone.
  - 2,649 star records carry a stored blend scan (`feasible_blends`).

## a. Companion cross-match — the headline, read-only report first

- **Which stars:** every open candidate (429 on /status at 12-08 09:07) plus every graded planet-candidate or duotransit star (the count is taken at run time from the ledger, stated in the report).
- **How:**
  1. Map each star's stored DR3 source_id to DR4 with `dr3_neighbourhood`.
  2. Take the best match by angular distance and magnitude difference. Report any star with more than one plausible DR4 match instead of picking one.
  3. Stars with no stored DR3 id get a 2" DR4 cone around the catalogue position, flagged "matched by position".
- **What is looked up:** `nss_two_body_orbit` (period, eccentricity, solution_type, mass_function) and `nss_acceleration_astro` (presence plus significance).
- **Match rule** (stated, so it can be argued with):
  - The orbit's period P_G matches our period P if |P_G/P − r| ≤ 0.01·r, or within 3 σ of P_G's quoted error if that is wider, for r in {1, 1/2, 2}.
  - For a duotransit star, r also covers the implied set dt/k, k = 1–4.
  - An acceleration solution has no period. It is reported as "unresolved companion present", never as a period match.
- **Output:** `scratchpad/item69/companions.md`, one row per star: our period, the DR4 solution, the match class, and Code's one-line read.
- **How it is used:**
  - A matching astrometric or spectroscopic orbit is independent evidence of a binary at our period.
  - A non-matching orbit is a caution: the host is a binary, so dilution or a third body are possible.
  - **No verdict moves.** Anything that would argue for moving a graded star goes to Matt by name.

## b. New vetting check — `vari_eclipsing_binary` as an identity source

- It sits beside Kirk+2016, under the existing concurrence rules: a catalogue tag never closes a star alone. It feeds archcheck stage 3 (catalog-sweep) as one more catalogue, by DR4 source_id.
- It matters most for TESS and K2, where Kirk+2016 is silent.
- **Compared fields:** frequency (as a period), derived primary/secondary eclipse depth and phase, `model_type`, `global_ranking`.
- **Agreement rule:** our period within 1% of 1/frequency or its ×2 / ×½ alias.
- **Deliverable before any wiring:** a dry run over every fp-resolved and open star with a DR3 id. It reports how many gain a Gaia-EB identity and how many of those agree with, or contradict, our recorded mechanism. Wiring it into stage 3 is a dipper/ change, so it is fingerprinted and needs the gate.

## c. `vari_planetary_transit` cross-match

- The table has 1,007 rows in total, small enough to pull whole in one query (7 columns; ~100 KB).
- Join it locally against every ledger star by DR4 source_id, falling back to a 2" position match.
- **Report** any overlap with our candidates or fp-resolved stars: their period/depth/duration beside ours.
- An fp-resolved star that Gaia lists as a planetary transit goes to Matt by name. That is the monotonicity-adjacent case.

## d. Blend check DR3 → DR4 (dry run before any switch)

- Re-run the blend arithmetic for every one of the 2,649 stored scans against a DR4 cone of the same radius, as a dry run. Write `scratchpad/item69/blend_dr3_dr4.csv`: star, flag DR3 → DR4, neighbours gained/lost, worst-case fake depth before → after.
- **No star record is written.**
- **Why it moves results:** DR4 positions and motions are ~2.6x better and DR4 resolves more close pairs (`nss_resolved_pair`, 22.8 M). Some flags will move.
- **The switch itself** is a change to `vetting.blend_scan` and `archcheck`, and both are fingerprinted. So it needs:
  - a NEW gate key with the DR4 cone results snapshotted into `results/gate/catalogue/` (item 62's lesson: the gate must never read a live catalogue);
  - a full truth-gate run;
  - Matt by name for any graded outcome that would move.

## e. Licence and acknowledgement

- **Not yet fetched, so not quoted.** ESA's Gaia terms page (cosmos.esa.int, "Gaia archive license / credit" pages) has to be read and quoted verbatim. I will not paraphrase it from memory.
- That is one web fetch, done when Matt approves this brief. The quote goes into METHODS.md's data-credit section.
- Research use only. Nothing from Gaia goes into Dipper Sky without a separate check (Sky gets {ra, dec} only today, so nothing changes there).

## f. Cost

- **Queries:**
  - (a): ~3 dr3_neighbourhood batch queries of ≤ 1,000 ids, then 2 tables × ~3 batches.
  - (b): ~6 batches.
  - (c): 1 query.
  - Total about **20 queries**, ~2–5 s each (measured 1.75 s and 3.5 s today), so under 5 minutes.
- **(d) is the expensive part:** 2,649 cone queries, one in flight, ~1.5–3 s each, about **1.5–2.5 h**. It runs in a daily-cap window, so it costs no survey time.
- **Disk:** under 50 MB of query results in scratchpad/item69/. No bulk download; per-star or per-batch TAP only.
- **Login:**
  - Logged-in TAP via Matt's credentials file, by path only, under the 12-03 rules. Anonymous is the fallback, stated in each report.
  - The Gaia data server is not needed. It still returned HTTP 500 at 09:38 12-08.
  - The truth gate stays offline.
- **Load:** Gaia is not MAST, so the survey's MAST load is untouched. A 30-minute notice goes to Beacon through the analyst before (d), per item 69 (f).

## Approval asked

1. Run (a), (c) and the (b) dry run now (≈ 20 TAP queries, read-only, reports only)?
2. Run the (d) dry run in a cap window?
3. The licence fetch (one web page)?

The switch of `blend_scan`/`archcheck` to DR4, and wiring (b), come back as a separate brief with the dry-run numbers. Each needs the gate and a new key.
