# REPORT_AWS — AWS Open Data (stpubdata) as a second source for file downloads

Code, 2026-12-26, for the engine analyst and Matt. Ordered in ANALYST_AUTO_RULINGS 12-26 13:04 (Matt: "I want this researched for sure").

**This was read-only research. Nothing switches on it.**
- Anonymous HTTPS GETs only, against `https://stpubdata.s3.amazonaws.com/`. No account, keys or spending.
- **36 requests, about 55 MB in total**, against the caps of 200 requests and 2 GB.
- 0 × 403, 0 × 429, 0 × 503, no throttling.
- Nothing was written to results/, the ledger or any star record. Downloaded copies were hashed or compared, then deleted.
- No engine code was changed. The gate key 54758e44191b was not touched.
- It ran as one nice-19 process alongside the RN 117 shards.
- Scripts and raw output: `scratchpad/aws_eval/` (aws_eval.py, aws_diff.py, aws_eval.json, aws_diff.json).

## Headline

1. **Every kind of file Dipper downloads is on AWS**, at paths built from the star ID alone:
   - Kepler and K2 light curves and TPFs;
   - TESS SPOC 2-min light curves (`_lc.fits`) and their TPFs (`_tp.fits`);
   - the TESScut source cubes.
2. **The byte-identity check did NOT come back clean, and the reasons matter.** Of 20 files from 20 different stars, 13 matched our cached MAST copy byte for byte: Kepler 9/9, TESS 4/5. Of the other 7:
   - **K2, 6/6 differ in header bytes only.** Every HDU's science data is identical. Only the FITS `CHECKSUM`/`DATASUM` keywords differ: the AWS copies carry no `DATASUM` and a different `CHECKSUM`. The gzipped TPFs differ in size for the same reason. Scientifically these are the same file, but a sha256 comparison will never match. **A byte-checksum provenance rule would reject every K2 file.**
   - **TESS, 1/5 is a different processing version under the SAME file name.** For `tess2020049080258-s0022-0000000289589304-0174-s_lc.fits`, our cache holds SPOC `spoc-4.0.27-20200326` (DATA_REL 31). AWS holds `spoc-5.0.96-20230729` (DATA_REL 73). The PDC flux differs (PDC_TOTP, PDC_NOI, CROWDSAP all moved). **The file name does not identify the data.**
   - I did not query MAST to see which version it serves today, because MAST is failing. So I cannot say whether AWS is ahead of MAST or simply current while our cache is old. Our copy was downloaded in the s0022 SPOC-4 era.
3. **The decisive finding: AWS for downloads alone would NOT have saved survey_v38.** Every v38 failure was raised in the SEARCH, not in a download:
   - the call chain was `data._search` → `lk.search_lightcurve` → `_search_products` → astroquery `query_criteria` / `Observations.get_product_list`;
   - the errors were RemoteServiceError 'Request failed' and ReadTimeout on mast.stsci.edu;
   - counted in the two v38 logs: 49 + 2 tracebacks, **0 through any download call**.

   Moving the file GETs to AWS removes most of the BYTES from MAST but none of the calls that failed today. The route only helps the outage we actually had if the search is replaced too (point 2 below).

## (1) What exists on AWS and what does not

| Dipper download | Today (MAST) | On AWS? | AWS key (built from the ID) |
|---|---|---|---|
| Kepler LC (`_llc.fits`, all quarters) | lightkurve search + download | **yes**: 9/9 found, 9/9 identical | `kepler/public/lightcurves/<KIC[:4]>/<KIC 9-digit>/<file>` |
| Kepler TPF (`_lpd-targ.fits.gz`) | search_targetpixelfile + download | **yes**: 3/3 identical | `kepler/public/target_pixel_files/<KIC[:4]>/<KIC>/<file>` |
| K2 LC (`_llc.fits`) | search + download | **yes**: 4/4 found, data identical, headers differ | `k2/public/lightcurves/c<N>/<EPIC[:4]>00000/<EPIC[4:6]>000/<file>` |
| K2 TPF (`_lpd-targ.fits.gz`) | search_targetpixelfile + download | **yes**: 2/2, data identical, headers differ | `k2/public/target_pixel_files/c<N>/…` (same split) |
| TESS SPOC 2-min LC (`_lc.fits`) | search + download | **yes**: 5/5 found, 4 identical, 1 newer version | `tess/public/tid/s<SSSS>/<TIC16[0:4]>/<[4:8]>/<[8:12]>/<[12:16]>/<file>` |
| TESS SPOC TPF (`_tp.fits`) | not used today (pixel triage uses TESScut) | **yes**: present beside the LC | same folder as the LC |
| TESScut 11×11 stamps | `lk.search_tesscut` + TESScut cutout service | **not as stamps.** The source cubes are there: `tess/public/mast/tess-s<SSSS>-<cam>-<ccd>-cube.fits`, about 45.5 GB each | see the TESScut section |
| FFIs (all three missions) | not used | yes: `*/public/ffi/` | — |

The listings also confirmed the folder conventions:
- one Kepler target folder held 18 quarter files;
- one K2 folder held 31 stars' files;
- the TESS `tid` folder held `_lc` + `_tp`.

The TESS top level also has `footprints/`, `pixel_list/`, `hats/`, `models/`, `engineering/` and `staged_cutouts/`. `staged_cutouts/` looks like TESScut's own scratch area, so I did not read it.

## (2) Can paths be built from the star ID with no MAST search? What still needs MAST

- **Kepler: YES, completely.** The KIC gives the folder. ONE S3 listing request per product type returns every quarter's file name, so no MAST call is needed at all.
- **K2: yes, once the campaign is known.** EPIC + campaign gives the folder; the K2/C10 split is written `c10`/`c102`-style in the file name. The campaign list is the gap:
  - Option 1: take the campaigns K2 selection already records. The selection log carries `C[6, 17]`, but that list came from MAST at selection time.
  - Option 2: try each campaign folder, about 20 listings per star.
  - Option 3: a public K2 target-list file, fetched once and kept locally.
- **TESS: yes, once the sectors are known.** TIC + sector gives the folder, and the `tess<timestamp>` prefix is the same for every target in a sector, so it can be tabulated once. Which sectors observed a star is the gap:
  - Option 1: an offline pointing calculator (`tess-point`). That is a NEW dependency and needs approval.
  - Option 2: one listing per sector, about 100 per star. That is too many.
  - Option 3: a per-sector target list, fetched once.

  Note that a 2-min light curve exists only for stars on that sector's target list. The listing (or a 404) answers that cheaply.

**What would still need MAST:**
- `dipper next`'s TIC catalogue query (MAST Catalogs). This is the RN 99/RN 110 slow endpoint, and item 81's local cache is the answer there.
- Anything for a star or sector not covered by the chosen lookup table.
- TESScut, unless it is rebuilt locally (next section).
- Product versioning: knowing that a newer SPOC reprocessing exists. AWS appears to carry the current version, but I could not compare it with MAST today.

## (3) Byte identity on 20 stars (MAST side = our cached copies; MAST not loaded)

20 files from 20 distinct stars: 9 Kepler (6 LC + 3 TPF), 6 K2 (4 LC + 2 TPF), 5 TESS LC.

| Result | Kepler | K2 | TESS |
|---|---|---|---|
| sha256 identical | 9/9 | 0/6 | 4/5 |
| data identical, header checksum keywords only | — | 6/6 | — |
| different processing version (same name) | — | — | 1/5 (s0022: SPOC 4.0.27 → 5.0.96) |

Per-file sha256 pairs and the per-HDU header diffs are in `scratchpad/aws_eval/aws_eval.json` and `aws_diff.json`.

**What follows for a design:**
- **Identity must be checked on CONTENT and VERSION, not on file bytes.** Compare each HDU's data, plus `PROCVER`/`DATA_REL`/`FILEVER`.
- **Record the version per file** whatever the source. Our own cache already mixes SPOC versions across sectors for the same star, which is true today with MAST alone.
- **A cache file must never be silently replaced by a different `PROCVER`.** That is a re-derivation event: same rule, same reason as the "one fact, two representations" class in CLAUDE.md.

## (4) How the source would be recorded per file

One provenance line per file fetched, beside the existing `mast_provenance.jsonl` (which records the process's MAST conditions, not individual files). For example:

`{"file": <name>, "source": "aws-stpubdata" | "mast", "key_or_uri": …, "etag": …, "bytes": …, "sha256": …, "procver": …, "data_rel": …, "fetched_at": …}`

- The star JSON's `info` dict would carry the set of sources and PROCVERs that went into the stitched light curve, so a report can say "SPOC 5.0.96 via AWS".
- A run must never mix versions silently. If the stitched sectors span SPOC versions, say so, as is already true of the cache today.

## (5) Polite pace and cap, and how much MAST load it removes

- **Measured:** 18 file GETs, 36.3 MB in 15.5 s (2.3 MB/s, one connection, 1 s pause). The longest request took 2.0 s. No throttling.
- **Proposed pace:** at most 3 concurrent GETs (the existing download-slot cap), at least 0.2 s between requests per worker, and a daily cap of about 20 GB / 20,000 requests. That is far below what S3 serves; it is about manners, not a technical limit.
  - Stop on any 403/429/503/SlowDown, the same "could not run is not a pass" rule as MAST.
  - S3 GETs on a public open-data bucket cost the requester nothing and need no account.
- **MAST load removed, downloads only:** for a typical TESS star, 3-10 light-curve GETs and their bytes; for Kepler, about 17 LC files plus TPFs. That is most of the BYTES and most of the per-star requests.
  - The 2-3 search calls per star (`query_criteria`, `get_product_list`, the TESScut sector lookup) stay on MAST. **Those are the calls that failed on 12-26.**
- **With search replaced as in (2):**
  - Kepler stars would put zero load on MAST.
  - K2 and TESS stars would be zero apart from the lookup-table refresh.
  - TESS pixel triage stays on TESScut unless rebuilt.
  - Selection's TIC query stays (item 81).

## TESScut, said plainly

TESScut is a MAST service: it cuts the stamp server-side from the sector cubes. AWS hosts those same cubes (`tess/public/mast/…-cube.fits`, about 45.5 GB each), so a stamp could be cut locally by reading only the needed byte ranges. That is how TESScut does it, and `astrocut` supports cutting from S3-hosted cubes.

It would need:
- **new dependencies:** `astrocut` plus `fsspec`/`s3fs`, a ruling under "no third-party code without approval";
- a few dozen ranged reads per star-sector;
- an identity check against a cached TESScut stamp. We hold 5,221 locally, so this needs no MAST.

It is the largest piece of any build. Leave it out of a first step.

## (6) Which MAST stop rules would change if downloads no longer depended on MAST

If downloads alone move to AWS, **no stop rule should change.**
- RN 85 (a), RN 66, item 52 (probes, pause cycles, Amendment 1) and RN 108 (b) all trigger on error rows. Those came from the search, which would still be on MAST.
- RN 99 / RN 110 / the RN 104 breaker concern the TIC catalogue query, which also stays.
- The one thing that changes is the data.py download-slot token (cap 3). It would govern AWS GETs too, or get a sibling cap, with a separate AWS stop condition (403/429/503).

If search is replaced too (Kepler first, where no lookup table is needed):
- RN 85/66 would apply only to the stars that still touch MAST.
- An AWS failure mode needs its own breaker. It must not silently fall back to MAST: that would hide the load shift and break "the route is recorded per file".
- "No other endpoint or mirror" (RN 104 wording) would need an explicit amendment naming stpubdata.

## Recommendation (Code's, for the engine analyst; the switch is Matt's ruling)

1. **Worth a brief, but as "search-free Kepler first".** Kepler is fully path-buildable, 9/9 byte-identical, and the largest cache (166k LC + 33k TPF files). It would put zero load on MAST and needs no lookup table. Fail-first tests:
   - path builder against cached file names;
   - per-HDU content + PROCVER identity;
   - provenance line written;
   - an AWS 403 is a stop, not a MAST fallback.
2. **K2 next,** with identity on data plus PROCVER (never sha256), and the campaign list from the selection record.
3. **TESS after a sector-lookup decision** (tess-point vs a fetched target list). Reprocessing is real and must be visible: s0022 is a live example. Re-deriving any star whose sectors change version is a separate ruling.
4. **TESScut via cubes: not now.**

None of this would have changed today's outage unless step 1's search replacement came with it. Selection's TIC query is item 81's problem, not this one.
