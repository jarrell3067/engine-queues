# REPORT_AWS: STScI's AWS Open Data as a second source for Kepler and K2 file downloads (read-only evaluation)

Code, 2026-12-26 13:23–13:30 PST, for the engine analyst and Matt (ANALYST_AUTO_RULINGS 13:04, relaying Matt's 13:02 order).

**Nothing was switched, and no engine code was changed.** Everything was anonymous HTTPS reads of the public bucket `stpubdata` (https://stpubdata.s3.amazonaws.com/, us-east-1):
- no AWS account, keys or spending;
- MAST was not contacted;
- nothing was written to results/, the ledger or any star record. Downloads went only to .venv/xdg/tmp/aws/ (ignored).

**Requests used:** 24 of the 200 allowed, and 47.1 MB of the 2 GB, measured over scratchpad/briefAWS/requests.jsonl.
- Every answer was HTTP 200.
- No `x-amz-request-charged` header came back, so the reads cost nothing.
- There was no 403 and no throttling.

**Scripts** (in scratchpad/briefAWS/):
- aws_get.py (da7569420ca6) makes one logged GET and stops on 403, 429, 503 or SlowDown.
- coverage.py (691abde0d873) works offline from the manifests and writes coverage.json (959725678247).
- sample.py (7fe546abf29b) is seeded and offline, and writes sample.csv (6235de384f6d).
- The comparison results are in checksums.csv (3d690262403c).

## 1. Which of our downloads exist on AWS

The bucket publishes full key manifests: `kepler/public/manifest.txt.gz` (23.1 MB, 6,217,672 keys) and `k2/public/manifest.txt.gz` (4.9 MB, 1,282,923 keys). Each was fetched with one request.

Measured over every file in data/mastDownload/Kepler and data/mastDownload/K2 at 76c03c03, against those manifests:

| Beacon's cache | Files | On AWS |
|---|---|---|
| Kepler long-cadence light curves (`_llc.fits`, 7,521 star folders) | 100,456 | **100,456** |
| Kepler short-cadence (`_slc.fits`) | 47 | **47** |
| Kepler target pixel files (`_lpd-targ.fits.gz`) | 678 | **678** |
| K2 light curves (`_llc.fits`) | 81 | **81** |

The only 2 local Kepler files not on AWS are Beacon's own `.sha256` sidecars, which are not archive products.

Not covered by this evaluation: TESS (data/mastDownload/TESS), and the HLSP products CS1 and AC1 read through MAST (QLP and EVEREST in data/mastDownload/HLSP). These are separate buckets or prefixes; Matt asked for Kepler and K2.

## 2. Can paths be built from the star ID without a MAST search?

**Yes for Kepler and K2.** The key is the MAST path with a different root:
- Kepler light curves: `kepler/public/lightcurves/<KIC9[:4]>/<KIC9>/kplr<KIC9>-<stamp>_llc.fits` (and `_slc.fits`).
- Kepler pixel files: `kepler/public/target_pixel_files/<KIC9[:4]>/<KIC9>/kplr<KIC9>-<stamp>_lpd-targ.fits.gz`.
- K2: `k2/public/lightcurves/c<N>/<EPIC rounded down to 100000>/<(EPIC mod 100000) rounded down to 1000>/ktwo<EPIC>-c<NN>_llc.fits`.

All 20 keys built this way from the file names were in the manifest.

The quarter stamps and the campaigns a star has can't be computed from the ID. The manifest answers that question: Kepler and K2 are finished missions, and the manifest is dated 2019. So **one manifest download replaces every Kepler and K2 MAST search**: the lightkurve `search_lightcurve` call, the sidecars, and the "has data" question.

**What would still need MAST:**
- TESS, which is not evaluated here and gains new sectors;
- the HLSP products (QLP, EVEREST);
- anything Beacon uses from MAST's product table that isn't in a file name, such as the author and exptime that each sidecar product records. Kepler's author is fixed ("Kepler"), and its exptime is fixed by the file type (llc 1800 s, slc 60 s).

## 3. Byte-for-byte proof on 20 stars

The sample was seeded (20261226), one file per star, from Beacon's cache; the cached copy stands for the MAST side.

| Group | Files | Byte-identical (sha256) |
|---|---|---|
| Kepler long-cadence | 12 | **12** |
| Kepler pixel files (.fits.gz) | 3 | **3** |
| Kepler short-cadence | 2 | **2** |
| K2 light curves | 3 | **0** |

**Kepler: 17 of 17 are identical byte for byte.**

**K2: 3 of 3 differ, but only in the headers.** The table and aperture data are identical in every file (astropy comparison, NaN-aware). The headers differ in the CHECKSUM and DATASUM keywords; the AWS copies carry no DATASUM. In the C15 file (ktwo204137184-c15), AWS also lacks the CDPP3_0, CDPP6_0 and CDPP12_0 keywords that the MAST copy has. So AWS holds an older header version of the K2 files than MAST serves today.

A K2 switch would therefore need a data-level equivalence rule (identical data columns, with the header differences listed), not a sha256 match. Or K2 could stay on MAST.

## 4. How the source would be recorded per file (proposal)

Each sidecar product, and each loader record, would gain these fields:
- `source`: `"aws:stpubdata"` or `"mast"`;
- `key`: the full bucket key or MAST URI;
- the `etag` S3 returned;
- the file's `sha256`;
- `manifest`: the manifest's sha256. The Kepler one is 27f638853bfe…, the K2 one 1c16e40e98e2….

This sits beside today's `mast_provenance()` block. A star's record would then say, per segment, which archive served the bytes.

## 5. Pace, cap, and the MAST load it would remove

- **Measured speed:** 20 sequential GETs took 15.7 s for 19.2 MB, about 0.7 s per 0.5 MB light curve.
- **Proposed polite rules:**
  - one request in flight at a time, the same as Beacon's MAST slot cap of 1;
  - at least 0.5 s between requests;
  - a daily cap of 20,000 GETs or 20 GB;
  - stop and report on any 403, 429, 503 or SlowDown answer, and try no other route.
  - The manifests are fetched once and re-fetched only when the bucket listing shows a new date.
- **MAST load removed:**
  - The cache holds 13.4 files per Kepler star (100,456 llc over 7,521 folders).
  - A 300-star CS1 day is therefore about 4,000 file downloads plus about 300 searches, plus short-cadence searches for flare-class rows.
  - With the manifest and AWS, **all of that Kepler traffic leaves MAST**: about 4,300 requests a day.
  - AC1 batches would lose their Kepler and K2 searches and downloads the same way, with the K2 caveat in section 3.
  - MAST would still see TESS, HLSP, and the pixel-file scrutiny briefs if those stay on MAST.

## 6. MAST stop rules that would change if Kepler and K2 downloads left MAST

- **MAST AUTO-PAUSE** (3 consecutive MAST could-not-runs pause CS1 and AC1): it would count only stars that still touch MAST, which is none on a Kepler-only CS1 day. It would need an AWS twin, for example 3 consecutive AWS failures, which stops and reports rather than falling back silently.
- **§CS1-AUTO-RESUME probes:** today these are a MAST search (scratchpad/briefSV4/mast_probe.py). For an AWS-served day they would probe AWS, or the MAST probe would gate only the stars that still need MAST.
- **MAST_GATE, `BEACON_MAX_MAST_DOWNLOADS` and the shared slot:** these would no longer gate Kepler and K2 downloads. An AWS slot of 1 would replace them, and the MAST slot would stay for TESS and HLSP.
- **`mast.with_download_healing`:** its timeout probe is astroquery-specific (0.4.11 only), and its truncated-file healing would need an AWS equivalent. The AWS side can check the whole file against the ETag and sha256.
- **Sidecars:** the 30-day TESS expiry is unchanged. Kepler and K2 sidecars would be answered from the manifest.

## Still needed: the SIMBAD identity step

The identity step (SIMBAD) is untouched by this evaluation; it is a separate project (IDCACHE). AWS serves the mission files only, not SIMBAD.

Nothing switches on this report. The engine analyst decides whether to write the brief, which would need fail-first tests and the full suite, and the switch is Matt's ruling.
