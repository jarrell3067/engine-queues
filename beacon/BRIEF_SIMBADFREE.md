# BRIEF SIMBAD-FREE-DRAW (Code, 2026-12-22 08:19 PST) — PREPARED, NOT APPLIED; for the analyst to bring to Matt

**Why:** SIMBAD has answered none of Beacon's requests since the evening of 12-20.
- Day 19's draw was refused with 125 of 300 picked (HTTP 503).
- Day 20's draw was refused with 0 picked (240 timeouts).
- Day 21's SIMBAD-WAIT draw: measured over scratchpad/briefCS1/days/2026-12-22/simbad_probes.jsonl at 4fac19bc, 16 probes from 00:25 to 08:10, none answered.

While SIMBAD stays down, CS1 cannot draw at all, because a star SIMBAD has not checked is never drawn.

**The proposal** (pre-registration: scratchpad/briefSIMBADFREE/PREREGISTRATION_SIMBADFREE.md, sha256 2663ad6517c2…):
- On a day when SIMBAD-WAIT reaches 12:00 with no probe answered, the draw goes ahead without SIMBAD.
- It uses the same seed, order and exclusions as a normal day, with VSX only for identity.
- Every star drawn this way is marked "simbad-unchecked".
- When SIMBAD returns, a back-check looks each of those stars up. Any that SIMBAD calls non-stellar are marked after the fact. Their ledger rows stay; they are counted out of the stellar population from then on.

**Cost:** measured over 5,396 candidates in 18 CS1 draws (12-02 to 12-19) at 4fac19bc, scratchpad/briefCS1/days/*/draw.json, the SIMBAD veto removed 34 (0.63%), mostly galaxies. That is about 2 non-stellar stars per 300-star day until the back-check catches them.

**Failure lines:**
- more than 3% non-stellar on back-check;
- any SIMBAD request during a SIMBAD-free draw;
- a SIMBAD-free day drawn on a day a probe answered.

**Matt's choices:**
- (i) Adopt it: Code writes it with a fail-first test, then suite, commit and push at a close, before its first use.
- (ii) Keep today's rule: no CS1 day while SIMBAD is down, with AC1 filling the days as on 12-20 to 12-22.
- (iii) A different witness for the galaxy veto (for example a galaxy catalogue at HEASARC, which still answers). This needs its own check of which table exists, so it is not proposed blind here.

Code recommends (i) only if SIMBAD is still down at the 12:00 refusal of the NEXT draw (day 21's retry, 12-23). A one-day gap is cheap; a lasting outage is not.
