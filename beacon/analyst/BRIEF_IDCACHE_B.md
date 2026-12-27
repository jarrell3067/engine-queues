# BRIEF IDCACHE-B — fixed draw order + local SIMBAD identity cache (analyst, 2026-12-27 10:55 PST)
Decision: Matt 10:52 12-27, "relay that we re building option b asap so we can stop this stall" (ANALYST_AUTO_RULINGS 10:54). This brief sets the details; the pre-registration is beacon/analyst/PREREG_CS1_MASTER_ORDER.md and must be committed (sha stamped in CODE_STATUS) BEFORE the permutation is computed.

## 1. Fixed draw order (draw_cs1.py)
- PARENT LIST: the 199,959 q1_q17_dr25_stellar rows with a kepmag, sorted by KIC ascending. Write it once as data/catalogues/cs1_parent.csv (KIC only) and record its sha256 in the prereg's "first use" line.
- MASTER PERMUTATION: numpy default_rng(SEED).permutation(N) over that sorted list, SEED as fixed in the prereg. Store data/catalogues/cs1_master_order.csv (rank, KIC) + sha256. Never recomputed; never re-seeded.
- CURSOR: data/catalogues/cs1_master_cursor.json = rank of the next unexamined entry. Each draw walks forward from the cursor, applies the UNCHANGED eligibility rule at draw time (kepmag 8.105–17.29, six veto catalogues, not already used, has a position) and the UNCHANGED SIMBAD pick rule, until 300 are picked. Ineligible entries are skipped and logged with the reason (they are never revisited unless the eligibility rule itself changes, which is a new prereg). The cursor advances to the last examined rank only when the day's list is committed; a refused or interrupted draw does NOT advance it.
- The book, day lists, ledgers and EXTRA lists stay the eligibility inputs, as now.

## 2. Identity cache
- data/catalogues/simbad_cache.csv, tracked, append-only. One row per (KIC, query kind: ident | cone): raw answer (main_id, otype, ra, dec, all idents returned; for cones every object returned), "no object" stored as an ANSWER distinct from "no answer", mirror (harvard | idia), mirror data epoch (harvard 2026-10-14, IDIA 2026-04-02), fetched_at, http status, query sha.
- SEED IT with every usable stored answer (Step 0: 282 in-pool rows, and all 7,341 stored), each keeping its original mirror and fetch date.
- The draw reads the cache first; a miss goes to the live mirror through SIMBAD-WAIT (harvard, then IDIA). A miss NEVER means "picked". A day runs with no live mirror only if every entry it examines is a cache hit.

## 3. Filling the buffer (caps set by the analyst)
- When: whenever the SIMBAD-WAIT probe (or a fill probe, one every 30 min while the buffer is short) gets an answer, and never while the night's draw is running.
- What: the next entries after the cursor, in master order, until 14 days are buffered (14 × 330 examined ≈ 4,620 entries, ≈ 5,480 requests at 1.186/entry), then extend toward 60 days.
- Pace: ONE request in flight, ≥ 1.0 s between requests (≤ 3,600/h). Cap: 3,000 fill requests per calendar day across both mirrors (the night's draw is extra and unchanged). 14 days ≈ 2 good mirror days.
- Stop: any 403 or 429 from either mirror → stop ALL SIMBAD use, write CODE_STATUS, try no other host. Timeouts → back to the 30-min probe.
- Each fill run logs a line in CODE_STATUS: requests by mirror, rows added, buffered days, first day that can run from the buffer.

## 4. Stale rows
- Flag stale: fetched > 180 days ago, or mirror = idia while harvard (or CDS) is answering. Stale rows still serve the draw. Refresh order in the fill queue: buffer first, then stale rows inside the buffer, then extension.
- When harvard or CDS answers 2 days running (keep-tabs), IDIA rows are refreshed first. A refreshed answer that would change the identity verdict of a star already run is a monotonicity event: listed, nothing moves, Matt rules by name.

## 5. Tests (fail-first, then full suite before and after)
- T1 determinism: same seed + parent → same order (sha), any run.
- T2 uniformity (prereg §3): see the pre-registration.
- T3 skip rule: a star made ineligible (veto, used) after the order was made is skipped and logged, never picked; the cursor never moves backward.
- T4 refused day: the cursor does not advance.
- T5 cache = live: replay the 12-20 (harvard) and 12-25 (IDIA) draws' candidates through the pick rule fed from the cache vs from the stored live answers: identical pick/veto decisions per star.
- T6 miss ≠ pick; "no answer" ≠ "no object".
- T7 403/429 stub stops all SIMBAD use.
- Apply at a close with nothing running (as SIMBAD-IDIA-FALLBACK). Report shas.

## 6. Unchanged
Eligibility rule, pick rule, caps of the night draw, SIMBAD-WAIT, IDIA fallback, keep-tabs. SIMBAD-FREE-DRAW stays prepared and NOT applied. Not a monotonicity event: no verdict, ledger row or tripwire moves.
