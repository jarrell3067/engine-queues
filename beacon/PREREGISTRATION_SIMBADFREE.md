# PREREGISTRATION — SIMBAD-FREE-DRAW (Code, 2026-12-22; PREPARED, NOT APPLIED)

Ruled: analyst 2026-12-22 08:01 PST (§CS1-DAY21-SIMBAD-STILL-DOWN (b)): "Code PREPARES it as brief SIMBAD-FREE-DRAW with a pre-registration
(sha before any use), NOT applied; analyst brings it to Matt if SIMBAD is still down at the next refusal (it changes the pick criteria, so Matt
decides)." Nothing here runs until Matt rules it by name. Its sha256 is logged in scratchpad/OBSERVED.md before any use; the draw calls
beacon.prereg.require(<this file>, <logged sha>) where its run starts.

## 1. What it changes (and only this)
The CS1 draw's SD1 veto (draw_cs1.py): today a candidate is drawn only if SIMBAD answers and does not call it non-stellar; a candidate whose
SIMBAD did not answer is NOT drawn ("simbad-unreachable"). Under SIMBAD-FREE-DRAW, on a day where SIMBAD-WAIT reached WAIT_UNTIL (12:00) with
no probe answered:
- the same parent, vetoes, exclusions, seed (int(YYYYMMDD)) and order as a normal day;
- each candidate gets the VSX cone only (HEASARC aavsovsx, as today); no SIMBAD request is made;
- a candidate is drawn unless VSX names it non-stellar (VSX types in the existing map; a galaxy is rarely in VSX, so in practice almost no veto);
- every star drawn this way carries note "simbad-unchecked" in cs1.csv and draw.json; the day's draw.json records "simbad_free": true and the
  probe log that justified it;
- caps: VSX <= 1.2 N, retries <= max(10, 0.1 N) as today; the SIMBAD caps are not used.

## 2. The back-check (monotonic truth: nothing is deleted)
When SIMBAD answers a probe again, before the next draw, Code runs the normal lookup (SIMBAD by identifier; cone only if nothing found) on every
"simbad-unchecked" star of every SIMBAD-free day, one star at a time, logged. A star whose otype is in beacon.survey.NONSTELLAR_SIMBAD is MARKED
"nonstellar-after-the-fact" in a side file (scratchpad/briefSIMBADFREE/backcheck_<date>.csv) and reported; its ledger row stays; it is counted
out of the day's stellar population in every report from then on. Its identity snapshot gains the answered lookup (a new dated row, never an edit).

## 3. What it costs (measured before any use)
Measured over the 18 CS1 draws 2026-12-02 … 2026-12-19 at 4fac19bc, scratchpad/briefCS1/days/*/draw.json:
- candidates examined 5,396; picked 5,259; SIMBAD-unreachable not drawn 103;
- non-stellar vetoes 34 (0.63 % of examined): otype G 25, GiC 7, AGN 1, GiG 1; found by SIMBAD cone 23, by identifier 11.
Expected: about 2 non-stellar stars per 300-star SIMBAD-free day enter the survey until the back-check marks them.

## 4. What would count as failure (stop and report)
- the back-check finds more than 3 % non-stellar among a SIMBAD-free day's stars (5× the measured 0.63 %);
- any SIMBAD request made during a SIMBAD-free draw;
- a SIMBAD-free day drawn while a probe had answered that day.

## 5. Not decided here
Whether CS1 should run SIMBAD-free at all is Matt's (it changes the pick criteria). The code is written only after his ruling, with a fail-first
test (a stub SIMBAD that never answers: today's draw refuses; the SIMBAD-free draw picks N with "simbad-unchecked" and makes 0 SIMBAD requests).
