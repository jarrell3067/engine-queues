# BRIEF ID-CACHE — local SIMBAD identity cache for the CS1 draw (DRAFT for Matt; analyst 2026-12-26 12:58 PST)
Matt 12:57 12-26 (verbatim in ANALYST_RULINGS). Status: DRAFT. Step 0 may run now (logs only); steps 1–6 wait for Matt's go.

## Why
7 of the last 8 days lost to SIMBAD: CDS down (cyber incident), harvard overloaded, IDIA answered 12-25 and timed out 12-26. Today the draw asks SIMBAD live, star by star. A local cache lets the draw run from stored answers; mirrors are needed only to fill and refresh it.

## What the draw asks today (from REPORT_SIMBADIDIA, 15 clean draws 12-03..12-17)
Per candidate: one identifier query (basic + ident by "KIC n"); if it finds nothing, one cone around the position. Mean ≈ 302 identifier queries + 48 cones ≈ 350 requests per 300-star day. The pick rule reads only the non-stellar set (G, GiC, GiG, AGN …): ≈ 0.6 % vetoed, all galaxies.

## Step 0 — MEASURE (logs and code only; no requests) — may run now
- Size of the CS1 candidate pool (Kepler and K2 separately), how many are already drawn, and how many have a stored SIMBAD answer in any snapshot (harvard or IDIA).
- Is each day's candidate order fixed in advance (seeded / pre-registered), so the next N days' candidates are known today? If yes, a rolling buffer is enough (see recommendation).
- Requests needed to fill (a) the next 14 days, (b) the next 60 days, (c) the whole pool, at 1.17 requests per candidate; hours each at the draw's normal pace.

## Step 1 — the cache (code)
- data/catalogues/simbad_cache.csv, append-only, tracked. One row per (KIC/EPIC id, query kind): raw answer (main_id, otype, ra, dec, every ident returned), cone answer if any, mirror (harvard|idia|cds), fetched_at, mirror data epoch (harvard 2026-10-14, IDIA 2026-04-02), http status. "No object found" is stored as an answer, distinct from "no answer".
- Optional extra column: the full otypes list (bears on the bare-'*' question; not used by the pick rule).

## Step 2 — fill it politely
- Only when a mirror answers the existing SIMBAD-WAIT probe. Normal draw pace, one request at a time, a daily cap (proposed 2,000 fill requests/day, Matt to confirm), never during the night's draw itself (the draw has priority).
- Order: the next days' candidates first, then the rest of the pool.
- Stop all SIMBAD use on any 403 or 429, report, try nothing else. Timeouts back off to the 30-min probe.
- Every row records its mirror; a daily line in CODE_STATUS: rows added, by mirror.

## Step 3 — proof the pick rule is unchanged
- Replay the 12-20 (harvard) and 12-25 (IDIA) draws with answers served from the cache: the same picked list (same cs1.csv sha) and the same veto list as the live day. Fail-first tests: (a) cache-served = live-served for both days; (b) a star missing from the cache falls back to the live mirror, never to "picked"; (c) "no answer" is never read as "no object". Full suite green before anything is applied.

## Step 4 — stale rows
- Rows older than 180 days, or from IDIA while harvard/CDS answer, are flagged stale. Stale rows still serve the draw (the non-stellar veto changes rarely); refresh them in the fill queue after the next days' candidates.
- When CDS or harvard returns (keep-tabs, 2 days running), IDIA rows are re-checked first. A refresh that would change an already-run star's identity verdict is a monotonicity event: listed, nothing moves, Matt rules by name.

## Step 5 — SIMBAD-FREE-DRAW
- Stays prepared, not applied. With the cache it becomes the last resort only for a day whose candidates are neither in the cache nor answerable live. Matt decides then.

## Analyst recommendation
- Go with a ROLLING BUFFER first: keep the next 14 days of candidates (≈ 4,900 requests if the order is fixed in advance) always cached, filled whenever a mirror answers; widen to the whole pool later at a low daily cap. It fixes the outage problem within one good mirror day and costs the mirrors little.
- If Step 0 shows the order is NOT fixed in advance, the cache must cover the pool (or a large random share of it) and filling takes longer; the analyst will bring the numbers.
