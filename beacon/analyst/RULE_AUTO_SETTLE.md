# Standing rule §AUTO-SETTLE — IN FORCE from 2026-12-29 14:33 PST. Approved by Matt, verbatim: "approv3ed as drafted" (chat 14:33 PST 12-29). Text unchanged from the draft of 14:26.
Matt, 14:24 12-29: "...this is a great automation example. i dont need to pop in and say, if there's more we can do, do it, the engine can queue the pixel-level look and know fr sure if what it thinks is true, and learn from it"

1. WHEN: a star is HELD (tripwire) and its workup names a check that would settle the reading.
2. WHAT Code may queue by itself, without asking:
   a. cached-data checks (any number): SAP vs PDCSAP, flags, co-timing, same-channel neighbours from files already on disk;
   b. pixel files (TPF) for the held star: only the quarter(s) holding its top events, at most 3 files per star;
   c. one Gaia DR3 cone (≤ 30") per star under the Gaia account rules (credentials by path, one job, logout);
   d. catalogue lookups already in Beacon's tool set (VSX, SIMBAD via cache/mirror rules).
3. CAPS: at most 5 held stars a day and 15 new downloads a day under this rule; one request in flight through the existing MAST slot (or the AWS route once it is granted); never during a MAST pause; outside MASTF's windows; memory guards respected. Anything larger (other stars' pixel files, more quarters, new hosts, new tools) still needs a ruling.
4. NOTICE: Code appends a line to its status naming star, files and start time; the analyst posts the 30-min MAST/Gaia notice at the next wakeup if not already covered. A standing notice line stays in BEACON_OUTBOX: "auto-settle checks: ≤ 15 downloads a day, one in flight".
5. OUTPUT: an addendum in REPORT_TW_SCRUTINY.md per star: what the workup predicted, what the check found, CONFIRMED / CONTRADICTED / UNCLEAR, with the measured witnesses. Each goes into the answer key as a PENDING row (prediction, check, outcome) and into AP1's shadow-mode score for the door that made the prediction.
6. WHAT DOES NOT CHANGE: the star stays HELD. No verdict, book entry or closure moves. Matt rules every held star by name; the analyst brings him the result with a recommendation. A CONTRADICTED result is flagged loudly, first line.
7. STOP: any 403/429 or a MAST alarm stops the rule for the day. The analyst may suspend it at any time; Matt can reverse it.
