# BRIEF — ITEM 71: move the Exoplanet Archive queries from the legacy API to TAP (Code, 12-08; BRIEF ONLY, no code until the analyst has read it)

**Why.** RN 95: on 2026-12-08 at about 15:40 PST the legacy `nph-nstedAPI` endpoint began appending a `<date> <time> <tz> nstedapi END` line to every reply. The (a) fix, `dipper/archivefix.py`, removes that line; it is a patch on a library parser. The archive's own docs have pointed users at TAP for years, so the legacy endpoint is the thing most likely to change again. TAP (`https://exoplanetarchive.ipac.caltech.edu/TAP/sync`) already serves `dipper/archcheck.py` stage 3 and was unaffected today.

## 1. The queries (25 legacy-API call sites; the "27" quoted in RN 95 also counted 2 MAST `Catalogs.query_criteria` TIC calls, which use a different service and are out of scope)

| # | site | table | select | where |
|---|---|---|---|---|
| 1 | targets.py:692 | q1_q17_dr25_stellar | kepid,teff,logg,radius,mass,kepmag,dist,ra,dec | teff between A and B and logg>L and radius<R and kepmag<K |
| 2 | targets.py:709 | cumulative | kepoi_name,kepid,koi_disposition | — |
| 3 | targets.py:715 | pscomppars | hostname,ra,dec | — |
| 4 | targets.py:1032 | cumulative | kepid,kepoi_name,koi_disposition,koi_fpflag_{nt,ss,co,ec},koi_period,koi_time0bk,koi_depth,koi_duration | — |
| 5 | targets.py:1072 | q1_q17_dr25_stellar | as #1 | as #1 |
| 6 | targets.py:1200 | cumulative | kepid,kepler_name,koi_disposition,koi_period,koi_time0bk,koi_duration,koi_depth,koi_prad,koi_srad,koi_smass,koi_steff,koi_slogg,koi_kepmag,ra,dec | (see source; three `is not null` clauses) |
| 7 | targets.py:1431 | pscomppars | tic_id | — |
| 8 | targets.py:1437 | toi | tid | — |
| 9 | targets.py:1627 | k2targets | epic_number,k2_teff,k2_logg,k2_rad,k2_mass,k2_kepmag,k2_dist,k2_campaign_str,ra,dec | k2_teff between … and k2_logg>… … |
| 10 | targets.py:1639 | k2pandc | epic_hostname,ra,dec,disposition | — |
| 11 | targets.py:1657 | pscomppars | ra,dec | — |
| 12 | deepcheck.py:336 | cumulative | kepid,kepoi_name,koi_disposition,koi_period,koi_time0bk,koi_duration,koi_depth | kepid=N |
| 13 | pools.py:114 | q1_q17_dr25_stellar | kepid,kepmag,ra,dec | pool `where` |
| 14 | pools.py:132 | cumulative | kepid,koi_disposition | — |
| 15 | pools.py:139 | pscomppars | ra,dec | — |
| 16 | pools.py:176 | k2targets | epic_number,k2_kepmag,k2_campaign_str,ra,dec | pool `where` |
| 17 | pools.py:188 | k2pandc | epic_hostname,ra,dec,disposition | — |
| 18 | pools.py:204 | pscomppars | ra,dec | — |
| 19 | pools.py:247 | q1_q17_dr25_stellar | kepid,kepmag,ra,dec | pool `where` |
| 20 | pools.py:257 | cumulative | kepid,koi_disposition | — |
| 21 | pools.py:264 | pscomppars | ra,dec | — |
| 22 | survey.py:2840 | pscomppars | pl_name,hostname,tic_id,pl_orbper | tic_id in (…) |
| 23 | survey.py:2847 | toi | toi,tid,tfopwg_disp,pl_orbper | tid in (…) |
| 24 | survey.py:2860 | cumulative | kepoi_name,kepid,koi_disposition,koi_period | kepid in (…) |
| 25 | survey.py:2869 | pscomppars | pl_name,hostname,ra,dec,pl_orbper | — |

Distinct (table, select, where) shapes: 7 tables, about 15 distinct queries; several are copies (pools.py vs targets.py ask the same things).

## 2. The TAP equivalent

Every one is a plain `SELECT <select> FROM <table> [WHERE <where>]`, so the ADQL is the same text. The proposal is ONE helper, e.g. `targets.archive_table(table, select, where=None)`, as the single home, which:
- posts the ADQL to `/TAP/sync` with `format=csv` via `curl --fail` (the archcheck precedent: HTTP errors can never parse as empty), or via astroquery's own `NasaExoplanetArchive.query_criteria`-less TAP path (`.query_tap` / pyvo, already installed). Choice to be measured, not assumed.
- checks the header row is exactly the requested columns, so a server error page can never read as zero rows (the archcheck `_csv_rows` rule);
- returns an astropy Table with the same column names and dtypes as today's.

All 25 sites then call the helper. Known TAP differences to settle before writing code:
- `toi` and `cumulative` have no spatial index on TAP (archcheck notes `ORA-00904: 'HTM20'` for CONTAINS), which doesn't matter here because none of these 25 uses a cone.
- Long `in (…)` lists (survey.py 22–24) may need batching under TAP's URL/size limits. Measure the largest list a ranking has produced.
- Units and masked values: the legacy IPAC reply carries units (`mag`, `solar`, `K`) that astroquery turns into Quantity columns, and code may rely on them (e.g. `float(row["kepmag"])` works either way, but arithmetic on a Quantity does not). Every site must be read for unit use.
- Row order: neither service promises one; every site that depends on order sorts first (targets.py:700 sorts by kepmag). Check the rest.
- survey.py is a FINGERPRINTED module, so moving its four sites changes the gate key. That needs a truth-gate run, and per RN 83 the new key is reported.

## 3. How to prove identical results (before any switch)

1. **Side-by-side harness, read-only.** For each of the ~15 distinct queries, fetch once via the legacy API (with the archivefix in place) and once via the new helper, on the same evening. Compare:
   - row count;
   - the set of primary keys (kepid / epic_number / tic_id / tid / pl_name);
   - every column value per key, with exact equality for ints and strings, and floats equal to the precision the IPAC reply prints;
   - column names and units.

   Pass = 0 differences on all of them. Any difference is listed per query, never averaged.
2. **Pool regression.** `pools.py` derives the published denominators (e.g. DR25 = 11,446 → kepler-duotransit 10,448). Re-derive every campaign's pool through TAP and require the identical counts and identical member sets to `results/pools.json`.
3. **Batch regression.** Run `dipper next --campaign kepler-duotransit` in a scratch copy of the ledger both ways. The generated target CSV must be byte-identical. Selection is deterministic given the catalog rows, so a byte compare is a fair test.
4. **Ranking cross-match.** Re-run `summarize_survey --report-only` on two finished batches that had candidates. `known_match` and `toi_check` stamps must be identical.
5. **Suite + gate.** Full suite 0 failed; `dipper checkpoint --truth` passes (new key expected because survey.py moves); report the key.
6. Only then remove `archivefix.py`, or keep it as a no-op guard. That is a separate decision, and I would keep it until the legacy API is retired.

**Cost estimate.** Harness about 1 h; code about 2–3 h (one helper plus 25 small edits); proofs about 1 h of queries, run between batches. ~40 archive queries total, one at a time.

**Questions for the analyst.**
- (i) Is the scope all 25 at once, or start with the 9 pools/targets sites that drive batch generation and leave survey.py (fingerprinted) for a second step?
- (ii) Should archivefix stay after the move?
