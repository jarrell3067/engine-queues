NIGHT LOOP PROTOCOL — scratchpad/queue/ (ruled by Matt, 2026-10-14 evening; see OBSERVED.md "RULINGS, 2026-10-14 evening")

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
  2. If NEXT_BRIEF.md exists: read all of it; write CODE_STATUS.md "running <letter>"; execute exactly as a pasted brief (same rules: git log/show/diff/ls-files/rev-parse/check-ignore only; NEVER status/add/commit/--cached; never delete *.lock; serve only via launchctl stop/start com.dipper.serve, and every step that restarts com.dipper.serve after a dipper/ change ALSO restarts com.dipper.serve-phone the same way (launchctl stop/start com.dipper.serve-phone; never kickstart -k; added 11-14 item 44); suite sequential; STOP conditions stop the brief). Write the report where the brief says. Then: if NEXT_BRIEF.md holds ONE brief, mv it to done/<letter>.md; if it holds a NUMBERED LIST, re-read it from disk after every item (the analyst appends to it between wakeups), prefix the finished item's line with "DONE ", and never mv the file — the analyst retires it. Write CODE_STATUS.md "done <letter>" after each item. (Added 2026-10-15 16:50 after the 8-item list was moved to done/ with 6 items unrun.)
  3. Otherwise write CODE_STATUS.md "idle" (once) and poll every 5 min (a shell sleep loop is fine).
  4. A brief needing a decision Matt has not ruled: write RULING_NEEDED.md with the question and the recommendation, STOP that brief with its partial report, move the brief to done/<letter>_HELD.md, write CODE_STATUS.md "done <letter> (HELD)", resume polling.
  5. If you break a rule: say so in the report and in CODE_STATUS.md, and touch STOP.

THE ANALYST'S LOOP (scheduled wakeup every ~2 h)
  1. If STOP exists: write ANALYST_STATUS.md and do nothing else.
  2. Read CODE_STATUS.md. If "done <letter>": verify the report on disk claim by claim (suite dir N/N/0 and sha; dipper/ diff by numstat; coverage cmp; records by git show HEAD: diff; counts re-derived from the CSVs), log F-numbers and any ANALYST ERROR in OBSERVED.md, then write the next brief to NEXT_BRIEF.md (or RULING_NEEDED.md). If "running": verify nothing, note the time, sleep again. If "STOPPED": read why, log it, wait for Matt.
  3. Write ANALYST_STATUS.md. Schedule the next wakeup.

NIGHT LIMITS (every brief in the queue carries them)
  Records: only dry-run-then-apply to NAMED records. Default: label/dossier fields only, never outcome or verdict, coverage.csv byte-identical or STOP. EXCEPTIONS ruled 18:08-18:20, each limited to its named records with the coverage diff limited to them and every flip reported by name: the vet door on 7 stars; Matt's SIMBAD-wins resolves on the 7 identity-contradiction stars; the star-level carry rule on the 32 stale-basis records; archcheck re-runs on 16 (evidence block only). Nothing else moves an outcome.
  Serve: restart via launchctl after any dipper/ change; record before/after.
  Network: live MAST/archive queries only where the brief names them; none otherwise.
  No survey batch. No decider threshold change. No commit. Suite sequential (F291).

QUEUE (re-ruled 18:04, DJ added 18:08): DF -> DJ (alerts: archcheck re-run on 16; vet door on 7 named stars; 7 identity-contradiction dossiers then Matt's SIMBAD-wins resolves applied per star; star-level carry rule dry then apply on the 32 stale-basis records) -> DK (dipper propose on all 196 open candidates at the review rungs, drafts only, no suite alongside) -> DG -> DD -> DI -> CD (truth gate, Kepler) -> K2 mid/active + TESS scatter-lo nulls (tables only) -> K2 + TESS truth sets (studies). HELD for daytime: DE, DH, F293, F268, F270, v18 regeneration (after DD), the 36-star hand review, survey batches. Thresholds and truth-set definitions wait for Matt.
MORNING: Matt reads ANALYST_STATUS.md and OBSERVED.md's new entries, then commits (the analyst leaves copy-ready commit commands in ANALYST_STATUS.md), rules on RULING_NEEDED.md, moves v18's CSV aside and runs `dipper next`.

CONTROL PHRASES (agreed with Matt, 2026-10-14 17:58 PDT)
  "turn on the loop"  -> the analyst removes STOP if present, writes/refreshes NEXT_BRIEF.md, schedules the wakeups, and gives Matt the one-line instruction for Code if Code's watcher is not running.
  "turn off the loop" -> the analyst touches STOP, cancels the pending wakeup, writes ANALYST_STATUS.md; Code idles at its next poll. Nothing in flight is reverted; the in-flight brief finishes or stops at its own STOP conditions.

STANDING RULE (Matt, 2026-10-27 16:45): before any brief introduces a new label, disposition, state or door, it states how the field already does it (KOI dispositions + NT/SS/CO/EC flags; TFOPWG PC/APC/CP/KP/FP/FA and SG1 EB/NEB/BEB/NPC/SV/IS; VSX types; NASA Exoplanet Archive / SIMBAD identity) and adopts that vocabulary via the findings registry unless there is a measured reason not to. Outside catalogues are consulted at detection time (the offline snapshot, EA/EF), not only on escalation. Blind and assisted results stay labeled apart. The frozen truth roster and the gate are ours and stay.

STANDING RULE 2026-11-02 19:40 (Matt): every brief that measures a disagreement with an accepted classification, or a check that fails its null / is found blind, appends it to lessons/lessons.jsonl via ledger.record_lesson (brief FD) — stars by reference only, features measured not estimated.

STANDING RULES 2026-11-10 (analyst, after ANALYST ERROR #196 / F345 — reversible by Matt):
(1) GATE TIME FIRST. A brief that changes any of the 25 fingerprinted modules starts by checking the machine lock (~/.dipper_beacon_busy: holder, since, what). If it is held by a run that will not end within ~1 h, Code does NOT edit the fingerprinted file: it builds and tests the change in a shadow copy (scratchpad/brief<X>/shadow/), and copies it into dipper/ only when it can take the lock and start the gate straight away. Fingerprinted code never sits on disk un-gated waiting for a lock.
(2) BLOCKED > 1 h = SAY SO. If any brief step waits more than 1 h on the lock, an outage or a missing input, Code writes RULING_NEEDED with the wait, the holder, and its recommendation — it does not wait silently.
(3) ANALYST CHECK-IN. Every brief that pauses the survey loop or touches a fingerprinted module gets an analyst check-in scheduled for ≤ 3 h after it is queued.
(4) A BRIEF THAT NEEDS THE GATE SAYS SO IN ITS FIRST LINE, with the expected lock time (gate ≈ 2.2 h).


## Git, automated (Matt RULED 2026-11-15 19:41 PST: "yep lets automate it"; replaces "Matt commits")
1. WHEN: Code commits + pushes (origin = github.com/jarrell3067/dipper-engine, PRIVATE — confirmed by Matt 19:41) at the end of each NEXT_BRIEF item it marks DONE, after its tests pass and, where the item touched a fingerprinted module, after `dipper checkpoint --truth` PASSED. Message: "Item N: <what>; <test result>; gate <key or none>" + the trailers from the latest system reminder.
2. WHAT: respect .gitignore; before `git add`, list files > 50 MB and anything matching *key*, *token*, .env, .netrc, *.pem — never commit those; leave regenerable bulk (plots, logs, data/*) out as .gitignore says. If anything looks sensitive or huge, don't commit: write RULING_NEEDED.
3. NEVER: force-push, rebase/amend pushed commits, rewrite history, delete branches, touch *.lock, commit while a truth gate is mid-run. ANTHROPIC_API_KEY never appears in any file, message or command.
4. ANALYST: verifies after the push (claim by claim, as always). A failed verification is fixed by a NEW commit (revert or fix), never by rewriting.
5. STILL MATT'S: anything touching credentials, any external filing/submission (FILING HOLD stands), a monotonicity event (a graded star's verdict moves), evading a bot block.
