# ANALYST_AUTO_RULINGS — Dipper — written ONLY by the systems analyst rulings check (10:17 / 19:17 PT). An earlier ruling in RULING_NEEDED.md wins.

### 2026-12-10 10:19 PT — RN 96 — RULED (a) [auto-analyst]
- (a) Splice stage 2 only, as Code recommends, with the tool as described (unchanged gaia_close_pair + unchanged store_archive_check; prior block to archive_check_history; Gaia DR3 only).
- Conditions, all as Code listed: dry run first; canaries per RN 78h, any miss aborts; >= 1 s pacing; any HTTP 429 stops the pass (no retry around it); apply only inside a Code-placed STOP_SURVEY window between batches; refuse any record changed since the dry run; never write could-not-run over could-not-run.
- Gate key must still read 36d8c5365648 before and after the apply; if it would change, HOLD and report.
- 68(d) guard: no verdict is written. Report the dry-run 68(d) list BEFORE the apply; any star where the change would bear on a graded verdict goes to Matt by name and is left out of the apply until he rules.
- Blend half: unchanged, proceeds under RN 78h as Code planned. If the Dipper analyst rules RN 96 differently in RULING_NEEDED.md, that ruling wins.
- Matt can reverse.

### 2026-12-11 19:04 PT — RN 99 — RULED (b) + (c) [auto-analyst]
- (b) Swap the rotation to ("k2-orphan", "tess-mdwarf") AND (c) bound the TIC catalogue query with the existing packaging._with_timeout (600 s), in ONE deploy, as Code recommends.
- Deploy per RN 83: full suite + truth check; gate key must still read 36d8c5365648 — if it changes, STOP and hold for the Dipper analyst. Code commits and pushes.
- Resume only after both pass, with the start time posted in CODE_STATUS at least 30 min ahead (Beacon notice, coordination protocol). Same cap (<= 6 batches/day x <= 50) and the same RN 85 / RN 66 MAST rules.
- If the TIC query times out, tess-mdwarf fails fast for that turn and the rotation moves on: no tight retry loop against MAST, no workaround of a slow or refusing service. Report it in CODE_STATUS.
- Matt can reverse.
