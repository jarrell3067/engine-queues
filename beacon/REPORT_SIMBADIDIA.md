# SIMBAD-IDIA — report (Code, 2026-12-23 19:54 PST; SIMBAD-IDIA-COST added below 2026-12-24). STOPPED at step (3): differences found. IDIA is NOT used. No code was changed.

Ruling: Matt 11:22 12-23 (verbatim in ANALYST_RULINGS), brief SIMBAD-IDIA (NEXT_BRIEF 11:27), auto-analyst 19:22 (one fresh pair).
Every request is in scratchpad/briefSIMBADIDIA/requests.jsonl: 14 IDIA requests today, none answered 403 or 429.

## (1) Probes — GREEN (second pair)
- **11:47:49:** the TLS handshake timed out after 71.5 s. That failed the first pair, and Code stopped (§SIMBAD-IDIA-PROBE1).
- **19:47:07 (probe A):** HTTP 200, 1,644 B, 1.28 s, a VOTable.
- **19:52:15 (probe B):** HTTP 200, 1,644 B, 0.80 s, 1 row: KIC 6952060 → main_id "UCAC4 663-077220", otype "*". This is the same
  answer harvard gave the same query at 10:37:40, as written to data/catalogues/identity_cs1_2026-12-23.csv.

## (2) Data epoch — the copies differ in age
- **IDIA**, from its home page https://simbad.idia.ac.za/simbad/ (raw/idia_home.html, 19:52:46): "Release: SIMBAD4 1.8 - 2026-04",
  "Simbad contains on 2026.04.02 20,519,704 objects 70,197,242 identifiers".
- **Harvard**, per Matt's 11:22 note: data ingested to 2026-10-14.
- So the IDIA copy is about six months OLDER than harvard's.

## (3) Comparison — 6 of 10 the same, 4 DIFFERENT → STOP
Measured over 10 stars at d88f23e8. The harvard answers are the cached rows in Beacon's identity snapshots (no new harvard request). The IDIA
answers come from the same identifiers query that beacon.identity_live.lookup sends. Source: scratchpad/briefSIMBADIDIA/comparison.json (b0b429b43096).

| star | kind | harvard (cached) main_id / otype | IDIA main_id / otype | rows h/i | same? |
|---|---|---|---|---|---|
| KIC 4261028 | plain dwarf | UCAC4 647-068301 / * | UCAC4 647-068301 / * | 1/1 | yes |
| KIC 6346713 | plain dwarf | UCAC4 659-068856 / * | UCAC4 659-068856 / * | 1/1 | yes |
| KIC 6957093 | plain dwarf | UCAC4 663-078562 / * | UCAC4 663-078562 / * | 1/1 | yes |
| KIC 6782175 | plain dwarf | KIC 6782175 / * | KIC 6782175 / **V*** | 1/1 | **otype differs** |
| KIC 10723143 | EB (Kirk) | ATO J288.5184+48.0846 / EB* | same / EB* | 1/1 | yes |
| KIC 5371109 | EB (Kirk) | 2MASS J19370306+4035548 / EB* | same / EB* | 1/1 | yes |
| KIC 8430964 | KOI host | Kepler-1900 / * | Kepler-1900 / **Ro*** | 1/1 | **otype differs** |
| KIC 9941136 | KOI host | KOI-5737 / * | KOI-5737 / **Ro*** | 1/1 | **otype differs** |
| KIC 8462852 | Boyajian's star | TYC 3162-665-1 / * | **GSC 03162-00665** / **Er*** | 1/1 | **main_id and otype differ** |
| KIC 2719928 | otype not '*' | 2MASS J19314580+3757142 / dS* | same / dS* | 1/1 | yes |

## Reading (for the analyst and Matt; no ruling taken)
- **The pattern:** all four differences go the same way. Harvard returns the plain "*" where IDIA returns a more specific class (V*, Ro*, Er*), and
  for KIC 8462852 IDIA also names a different main identifier. Every star still resolves to one object with the same identifier match.
- **Possible cause:** this is not what an older copy would be expected to show, because the older copy has the more specific classes. It may be how harvard
  serves otype (for example a different otype column or level), not the data. Code has not checked this: it would take new harvard requests.
- **Why it matters:** the draw's pick rule reads the SIMBAD otype. A switch of mirror could change which stars are picked or vetoed. Example: Er* is
  an eruptive variable, the KIC 8462852 case. So the mirrors are NOT interchangeable as they stand.
- **What happens next:** the brief says any difference stops the work. The 12-24 draw after 00:05 therefore stays on harvard under SIMBAD-WAIT. Step (4) (the
  BEACON_SIMBAD_MIRROR setting) was not written. SIMBAD-FREE-DRAW stays prepared and not applied.

---

# SIMBAD-IDIA-COST — report (Code, 2026-12-24 08:50 PST). Matt 08:06 12-24 (verbatim in ANALYST_RULINGS); analyst 08:01 (a). Nothing applied; draws stay on harvard.

Requests today, all to simbad.idia.ac.za and all HTTP 200: 2 for part (2) (scratchpad/briefSIMBADIDIA/requests.jsonl) and 232 for part (1) (cost_requests.jsonl: 211
identifier queries, 21 cones, 0 retries, under the draw's caps of 420 / 120 / 30). No 403, no 429. **Harvard: no request.** It is still not answering: the 12-24 draw's 16
probes, 00:16–07:59, got none, so the optional harvard side of (a) was not tried.

## (2) The 4 differing stars, read on IDIA (08:37; requests 1 and 2 of ≤ 8)

| star | IDIA main_id / otype | basic.update_date | full otypes list (origin) | harvard cached (taken) |
|---|---|---|---|---|
| KIC 6782175 | KIC 6782175 / V* | 2024-03-04 | * (from id KIC 6782175); **V*** (bibcode 2019MNRAS.485.2380M) | KIC 6782175 / * (CS1 draw 2026-12-02 11:15:54) |
| KIC 8430964 | Kepler-1900 / Ro* | 2026-01-29 | * (from id KOI-3078; 2009yCat.5133....0K); NIR (2MASS); **Ro*** (2015ApJ...801....3M) | Kepler-1900 / * (AC1 2026-12-14 20:30:29) |
| KIC 9941136 | KOI-5737 / Ro* | 2025-07-31 | * (from id; 2015ApJS..217...31M); * (2022AJ....163..152S); NIR (2MASS); **Ro*** (2015ApJ...801....3M) | KOI-5737 / * (AC1 2026-12-14 21:15:17) |
| KIC 8462852 | GSC 03162-00665 / Er* | 2026-03-30 | * (from id TYC 3162-665-1); **Er*** (2019ApJS..241...29Y); MIR (WISE); NIR (2MASS); **V*** (2019MNRAS.485.2380M) | TYC 3162-665-1 / * (AC1 2026-12-16 20:17:56) |

**Answer to (a), from the IDIA side:**
- Each specific type (V*, Ro*, Er*) comes from a paper of 2015–2019, and each object was last updated on IDIA between 2024-03-04 and 2026-03-30.
  All of that is BEFORE harvard's 2026-10-14 ingest, and before IDIA's own 2026-04-02 copy.
- So harvard's copy should carry these types. Its plain "*" is therefore most likely a SERVING difference on harvard (which otype harvard
  returns as basic.otype), not a version difference: a newer catalogue cannot have taken them away.
- Code cannot rule out that SIMBAD itself changed these objects between 2026-04 and 2026-10. Only a harvard (or CDS) read of the same 4 stars would.
- The main_id of KIC 8462852 also differs (harvard TYC 3162-665-1, IDIA GSC 03162-00665). On IDIA, "TYC 3162-665-1" appears only as an origin.
- **Beyond IDIA (analyst 08:01):** of 4,859 cached harvard SIMBAD rows (every identity_cs1_* and identity_ac1_* snapshot; every SIMBAD answer Beacon has
  cached came from simbad.harvard.edu), **4,119 are bare "*"** and **1 is "V*"** (scratchpad/briefSIMBADIDIA/screen.json, 3afbfead5652). The count only;
  nothing was re-scored.

## (1) COST RUN — the 12-20 harvard snapshot, asked again on IDIA (08:38–08:45)

Measured over the 211 stars (329 rows) of data/catalogues/identity_cs1_2026-12-20.csv at e5c5bc36 + uncommitted, scratchpad/briefSIMBADIDIA/cost.json
(0756dc7bcf92). Script cost_idia.py (bb13220c61d5): identity_live.lookup's SIMBAD part verbatim with the host set to IDIA. The VSX cone was not re-sent (HEASARC, independent of the
mirror; the pick rule does not read it). The pick rule is draw_cs1.py lines 133–143, unchanged.

| | harvard (cached 12-20) | IDIA (today) |
|---|---|---|
| stars answered | 125 | **211** |
| picked | 125 | 211 |
| vetoed nonstellar | 0 | 0 |
| simbad-unreachable (not drawn) | 86 | 0 |

- **Pick decisions that differ where BOTH answered: 0 of 125.**
- Decisions that differ at all: 86. Every one is harvard "simbad-unreachable" → IDIA "picked", caused by harvard's failures on 12-20, not by data. IDIA otypes for those 86:
  \* 63, V* 6, RG* 4, none 4, Ro* 3, HB* 3, AB? 1, HS* 1, Er* 1. None is nonstellar.
- **otype pairs (harvard → IDIA) over the 125 answered by both, using the counterpart the pick rule reads:**
  - the same in 115: \* → \* 91; none → none 13 (the cone ran and found nothing); RG* → RG* 7; HB* → HB* 2; PM* → PM* 1; Er* → Er* 1;
  - different in 10: **\* → V* 7**; **\* → Ro* 2**; \*\* → \* 1.
- **main_id changes: 7 of 125.** Harvard gives a UCAC4 name where IDIA gives KIC 6868567, 9761459, 8180544, 11308437, 9834190, 8693619 or 2MASS J19345608+4143578 (KIC 6370146).
  This fits harvard's newer release renaming main ids.
- **Identity-door nature changes: 2 of 125.** KIC 9822569 and KIC 12119996 become "rotational-spots" on IDIA (Ro*); on harvard both are "uninformative". The pick rule
  never reads these, but the identity door does.

## (3) From existing logs only (no requests)

**What SIMBAD screens out.** Measured over the 18 completed CS1 draws (scratchpad/briefCS1/days/*/draw.json, 2026-12-02..12-19), screen.json:
- 5,396 candidates were examined.
- **34 were vetoed as nonstellar (0.63 %):** G 25, GiC 7, GiG 1, AGN 1. Every one is a galaxy or AGN. 23 were found by the cone and 11 by the identifier.
  Per day 0–6, on 300 drawn.
- **103 were not drawn as "simbad-unreachable" (1.91 %),** all on 12-18 (58) and 12-19 (45), when harvard was failing.
- So on a normal day SIMBAD removes about 2 stars in 300 (0.6 %), and they are galaxies.

**Back-fill.**
- **Is there anything to back-fill?** No day has yet been drawn SIMBAD-free or on IDIA, so there is nothing to back-fill today.
- **What a back-fill would re-query:** for a SIMBAD-free day, that day's data/catalogues/identity_cs1_<date>.csv stars. Each gets the identifiers query, plus the cone where it
  finds nothing.
  - Measured over the 15 clean draws (12-03..12-17), that is a mean of 302 identifier queries and 47.7 cones per day (cones 36–54), so about 350 requests per day.
  - For an IDIA day re-checked on harvard or CDS, the same count.
- **Could a verdict move?** Yes, in two ways. Either is a monotonicity event, and it goes to Matt by name:
  - (i) about 2 stars a day that SIMBAD would have vetoed as galaxies would already have been run. Their results stand, but they fall outside the drawn population.
  - (ii) the identity door reads SIMBAD's otype as a nature (EB*, Ro*, Er*, ...).
    - A back-filled SIMBAD-free day can ADD a nature tag to a crossing star.
    - An IDIA day re-checked on harvard can REMOVE one: in this run 2 of 125 stars carry Ro* on IDIA and "*" on harvard.
    - Either way an identity verdict could change.

## Code's reading for the analyst → Matt (not a ruling)
- The pick rule reads only the nonstellar set (galaxies, clusters, nebulae). On that rule IDIA and harvard agree on 125 of 125 stars both answered.
  IDIA also answers the stars harvard drops.
- The otype differences are real but stellar-only. Harvard gives "*" where IDIA gives V*/Ro*. They touch the identity door: 2 of 125 here.
  They also suggest harvard's identity answers have been carrying fewer catalogue labels all along: 4,119 of 4,859 cached rows are bare "*".
- If Matt approves IDIA as the fallback mirror, two things go with it:
  - each day's files should record which mirror answered (snapshot rows and draw.json);
  - IDIA days should be flagged for the back-fill re-check when CDS or harvard returns. That re-check can move identity verdicts.
- SIMBAD-FREE-DRAW stays prepared and NOT applied. Its cost: about 0.6 % galaxies let in, and no SIMBAD identity labels until a back-fill.
