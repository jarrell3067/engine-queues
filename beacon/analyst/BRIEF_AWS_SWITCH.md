# BRIEF AWS-SWITCH — Kepler/K2 files from STScI's AWS Open Data first, MAST as fallback (analyst, 2026-12-27 10:55 PST)
Decision: Matt 10:11 12-27, "Switch to the Amazon server, that seems like the saving grace to all these download failures" (ANALYST_AUTO_RULINGS 10:14). Design conditions there (1)–(5) apply; this brief sets order and details. Build AFTER IDCACHE-B is applied (the stall is SIMBAD), unless IDCACHE-B is blocked; then this goes first.

## Order of work
1. MANIFESTS: fetch kepler/public/manifest.txt.gz and k2/public/manifest.txt.gz once (sha recorded: Kepler 27f638853bfe…, K2 1c16e40e98e2…); a local lookup (KIC/EPIC → keys, quarters/campaigns) replaces every Kepler/K2 MAST search. Re-fetch only if the bucket listing shows a newer manifest date.
2. FETCH: build keys from the manifest; anonymous HTTPS GET from stpubdata (us-east-1). No account, keys or spending; if any response carries x-amz-request-charged or asks for credentials, stop and report.
3. IDENTITY CHECK on content + version (condition 1): every HDU's data equal (NaN-aware) and PROCVER / DATA_REL / FILEVER equal to the cached MAST copy where one exists; header-only checksum differences are listed, not failures.
4. NEVER REPLACE: a cached file is never overwritten by a different processing version; a mismatch is a re-derivation event, reported; if it would move any star's verdict it goes to Matt by name (condition 2).
5. PROVENANCE: one line per fetched file (source aws:stpubdata | mast, key/URI, etag, bytes, sha256, PROCVER/DATA_REL/FILEVER, time, manifest sha), carried into the star record per segment (condition 3).

## Pace and stop rules (settles 1 vs 3 in flight)
- Start with ONE GET in flight, ≥ 0.5 s between requests, cap 20,000 GETs / 20 GB per day (REPORT_AWS §5). After 7 clean days the analyst may raise it to at most 3 in flight (the auto-analyst's ceiling) by ruling.
- 403 / 429 / 503 / SlowDown: stop ALL AWS use for the day, report; stars fall back to MAST under the existing MAST rules. 404 / key missing: that file falls back to MAST.
- AWS AUTO-PAUSE (twin of the MAST one): 3 consecutive AWS failures other than 404 → pause AWS, MAST fallback, report; resume after 3 passing AWS probes ≥ 30 min apart (§CS1-AUTO-RESUME shape). "Could not run" is never a pass.
- MAST rules (one request in flight, auto-pause, MAST_GATE, 30-min notice) stay for everything still on MAST (TESS, QLP, EVEREST, fallbacks, pixel-file briefs). A day that touches MAST only by fallback still obeys them.

## Scope
KEPLER ONLY (Matt 10:55 12-27: "AWS: build the Kepler switch"): Kepler llc/slc/lpd-targ. K2, TESS and HLSP (QLP, EVEREST) stay on MAST for now; K2 needs a data-level equivalence rule first and comes back as its own ruling. AC1 batches use the same route for their Kepler files.

## Tests (fail-first; full suite before and after; apply at a close with nothing running)
- manifest lookup = MAST search on 50 cached stars (same file list); key builder round-trips; content+version check passes on the 20 REPORT_AWS stars and FAILS on a doctored copy; never-replace test; 403/429/503/SlowDown stub stops AWS and falls back; 404 stub falls back for that file only; provenance line present on every fetch; one-in-flight enforced.

## Notice
Post a 30-min notice in BEACON_OUTBOX (analyst) before the first AWS-served day; Dipper is told the Kepler route leaves MAST.
