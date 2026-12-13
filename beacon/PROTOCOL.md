NIGHT LOOP PROTOCOL — Beacon's scratchpad/queue/ (adapted by brief B, 2026-10-27, from dipper-engine/scratchpad/queue/PROTOCOL.md, ruled by Matt 2026-10-14; Beacon's loop ruled 2026-10-27, ruling 5: same analyst↔Code disk loop in Beacon's own repo and queue)

Three parties, one folder. Matt is the circuit breaker, not the courier.

FILES
  NEXT_BRIEF.md     written by THE ANALYST. The next brief to execute. Its first line names the letter.
  CODE_STATUS.md    written by CODE. One of: "idle — waiting for NEXT_BRIEF.md (since <time>)", "running <letter> since <time>; last step: <...>", "done <letter> at <time>; report at scratchpad/brief<letter>/REPORT_brief<letter>.md", "STOPPED <letter>: <reason>".
  done/<letter>.md  CODE moves the executed brief here when its report is written.
  RULING_NEEDED.md  written by either party when a decision is Matt's. The loop skips that brief; Matt answers in the morning.
  STOP              touched by MATT (or either party on a rule break). Both stop at their next step and wait.
  ANALYST_STATUS.md written by THE ANALYST at each wakeup: what was verified, what was logged, what is queued next, next wakeup time.

CODE'S LOOP (one instruction, given once by Matt)
  1. If STOP exists: write CODE_STATUS.md "STOPPED by STOP file" and wait (poll every 5 min) until it is gone.
  2. If NEXT_BRIEF.md exists: read all of it; write CODE_STATUS.md "running <letter>"; execute exactly as a pasted brief (same rules: git as in CLAUDE.md's git rule (read-only checks any time; add/commit/push only at a CS1 day close or after the full suite passes for code, named paths only, fast-forward push to origin; NEVER force-push, rebase, reset --hard, amend a pushed commit, delete branches or tags, init, or change remotes); never delete *.lock; NEVER write under dipper-engine; sequential; STOP conditions stop the brief). Write the report where the brief says. Then: if NEXT_BRIEF.md holds ONE brief, mv it to done/<letter>.md; if it holds a NUMBERED LIST, re-read it from disk after every item (the analyst appends to it between wakeups), prefix the finished item's line with "DONE ", and never mv the file — the analyst retires it. Write CODE_STATUS.md "done <letter>" after each item.
  3. Otherwise write CODE_STATUS.md "idle" (once) and poll every 5 min (a shell sleep loop is fine).
  4. A brief needing a decision Matt has not ruled: write RULING_NEEDED.md with the question and the recommendation, STOP that brief with its partial report, move the brief to done/<letter>_HELD.md, write CODE_STATUS.md "done <letter> (HELD)", resume polling.
  5. If you break a rule: say so in the report and in CODE_STATUS.md, and touch STOP.

THE ANALYST'S LOOP (scheduled wakeup every ~2 h)
  1. If STOP exists: write ANALYST_STATUS.md and do nothing else.
  2. Read CODE_STATUS.md. If "done <letter>": verify the report on disk claim by claim (test output; beacon/ diff by numstat; the separation manifest still equal; counts re-derived from the artifacts the report names), log F-numbers and any ANALYST ERROR in scratchpad/OBSERVED.md, then write the next brief to NEXT_BRIEF.md (or RULING_NEEDED.md). If "running": verify nothing, note the time, sleep again. If "STOPPED": read why, log it, wait for Matt.
  3. Write ANALYST_STATUS.md. Schedule the next wakeup.

NIGHT LIMITS (every brief in the queue carries them)
  Separation: never touch /Users/mattjarrell-ss/Developer/dipper-engine or com.dipper.serve — no writes, no imports, no execution (Matt, 2026-10-28 09:43). Reading Dipper source for a provenance line only where a brief names the files.
  Records: only dry-run-then-apply to NAMED records. Nothing moves an outcome unless the brief names the records and Matt ruled it.
  Serve: serve v0 (brief Z) — read-only board http://127.0.0.1:8797/, launchd label com.beacon.serve, served ONLY via
  launchctl. After a beacon/serve.py change: launchctl kickstart -k gui/$(id -u)/com.beacon.serve
  Network: live MAST/archive queries only where the brief names them, through Beacon's own loader with BEACON_MAX_MAST_DOWNLOADS=1 (default 1); none otherwise.
  No survey batch. No threshold change. Commits only under CLAUDE.md's git rule. Tests sequential.
  Numbers: "measured over <population> at <commit or 'no commit yet'>, <artifact path>: N".

QUEUE: set by the analyst from BRIEF_A v2 §M (C identifier resolution + sidecar search → membership table → RULING_NEEDED; D clip-policy measurement; E signal-free draw; F family-2 statistic + three doors; G Beacon's gate). Thresholds, roster freeze and truth-set definitions wait for Matt.
MORNING: Matt reads ANALYST_STATUS.md and OBSERVED.md's new entries, reads the commit hashes Code lists in CODE_STATUS.md, and rules on RULING_NEEDED.md.

CONTROL PHRASES (inherited from Dipper, 2026-10-14 17:58 PDT)
  "turn on the loop"  -> the analyst removes STOP if present, writes/refreshes NEXT_BRIEF.md, schedules the wakeups, and gives Matt the one-line instruction for Code if Code's watcher is not running.
  "turn off the loop" -> the analyst touches STOP, cancels the pending wakeup, writes ANALYST_STATUS.md; Code idles at its next poll. Nothing in flight is reverted; the in-flight brief finishes or stops at its own STOP conditions.

STANDING RULE (Matt, 2026-10-27 16:45, inherited): before any brief introduces a new label, disposition, state or door, it states how the field already does it (VSX types; SIMBAD otype; TFOP SG1 EB/NEB/BEB/NPC/SV/IS; TFOPWG PC/APC/CP/KP/FP/FA; NASA Exoplanet Archive identity) and adopts that vocabulary via Beacon's findings_registry.json unless there is a measured reason not to. Blind and assisted results stay labeled apart. Beacon's roster and gate are its own and stay.
