# REPORT — RN 69: a paused batch may resume the same day past the daily cap

Written by Code, 2026-11-15 PST. Times and pids come from `date`, file mtimes, log lines and `launchctl list`.

## Ruling

Matt answered "YES" in the code session's chat at about 09:29 PST 11-15. Code applied it as the
recommendation, **(c)**, and recorded it under RN 69 in RULING_NEEDED.md at 09:31.

## Rule

`surveyloop.cap_exempt_resume(day, run)` decides whether a batch may resume past the cap. With the
daily cap reached, the loop lets the pending batch resume only if:
1. that run was launched **today**; and
2. its last event says it was **paused**, not that it failed. Paused means one of:
   - a **yield** that was never resumed;
   - an **end** recorded as interrupted ONLY by a deliberate stop (a mid-batch deploy), with no RN 66 retry;
   - a **launch-aborted** whose stops were all deliberate;
   - a **launch or resume still running** when the loop stopped, followed by a "stop" event whose
     stops were all deliberate.

The deliberate stops (`RESUME_STOPS`) are STOP_SURVEY, STOP, deploy and SIGTERM. A machine-lock-dead,
disk, gate, bad-batch or next-failed stop is not on the list, and neither is an error or a failure.
Anything else waits for midnight, as before. That includes an end older than this rule, which carries
no marker; this is the conservative reading.

## Changes (dipper/surveyloop.py only; not fingerprinted)

**sha:** fb15cd89e2cb → **dd0a47b31c54**. Swapped at 10:25:50; the original is in
scratchpad/rn69/pre_swap/.

- **`pacing()`.** When the cap is reached, it asks `ledger.next_batch(generate=False)` which run is
  pending. It does this through `_pending_run()`, which does not advance the campaign rotation.
  - If that run is exempt, the loop does not wait. It writes ONE `cap-exempt` event per day and run,
    and a `CAP-EXEMPT` line in the day's md.
  - If next_batch fails, the cap stands.
  - Quiet hours are still checked first.
- **`one_batch()` guard.** If the cap is reached and `dipper next` hands back a run that was NOT
  launched today, the loop does not launch it. one_batch returns `{"skipped": "daily-cap"}`, and the
  loop goes back to waiting for midnight. This makes a third distinct batch in a day impossible even
  if `dipper next` returns something unexpected.
- **New recorded fields** (the rule reads them):
  - the `end` event carries `interrupted_by`: the stop kinds of a mid-batch deploy or a stopped retry;
  - `launch-aborted` carries `stops`.
- RN 58's count (`launches_on`), every threshold, the lock primitives and yield behaviour are unchanged.

## Tests — tests/test_rn69_cap_resume.py (new, hermetic)

**What it covers:**
- **Synthetic days:** 19 cases plus 2 edge cases (no run; launched yesterday).
- **Five frozen cuts of real day files** (tests/fixtures/rn69/):
  - v29 at 18:15 on 11-14 is exempt (RN 69's own case);
  - v28 finished is not;
  - v20's 11-08 deploy end is not, because it predates the marker;
  - v23 yielded and stopped on 11-11 is exempt;
  - v23's bad end is not.
- **pacing():** one event for two calls; the md line; the rotation is not advanced; a new batch waits;
  a bad end waits; under the cap next_batch is never asked; next_batch raising keeps the cap.
- **The guard:** a NEW batch past the cap gets no popen and no launch event; the resume of today's
  batch is launched and counted as a resume.
- **The new fields** are written.

**Results:**

| run | result |
|---|---|
| shadow | **49/49 PASS** (scratchpad/rn69/out/test_shadow.log) |
| control on the unchanged live code | **FAIL** (the helper does not exist) |
| test_f355 on the shadow | PASS |
| live, after the swap | PASS |
| full sequential suite, 10:26:06–11:21:05 (scratchpad/suite/2026-11-15rn69) | **177 files, 177 passed, 0 failed**; all 60 dipper/ files CLEAN; dipper/ unchanged during the run |

The suite run also serves as **NEXT_BRIEF item 45(2)** ("suite once after v29"): v29 ended 50/50 at
06:00:09. The runner's "results/ touched" list is `git diff HEAD -- results`, i.e. pre-existing
uncommitted changes.

**Gate:** PASSED 3ce6607f2da3, 0 differences over 192 (checked 11:21). Nothing fingerprinted was
touched.

## Deploy, and the fix's first live use

- **STOP_SURVEY** touched at 09:30:57.
- **kepler_survey_v30** (launched 08:18:01) yielded to Beacon sv4 at 10:20:15, with 10/50 rows on disk.
- **The loop** (pid 37864) stopped on STOP_SURVEY at 10:25:15. That is exactly RN 69's situation:
  under the old code it would have waited until 00:00.
- **Swap** at 10:25:50.
- **STOP_SURVEY** removed at 11:21:23, then `launchctl kickstart gui/$(id -u)/com.dipper.surveyloop`
  (no -k), rc 0. New pid **64408**.
- **The loop's first lines:**
  - "daily batch cap 2 reached, but kepler_survey_v30 yielded at 2026-11-15T10:20:15 and was not
    resumed: RN 69 lets it resume";
  - then "waiting: machine lock held by beacon since 2026-11-15T10:20:24 (beacon survey sv4)".
- **daily_2026-11-15.jsonl** has the `cap-exempt` event (11:21:26), and the md has the CAP-EXEMPT line.
- **Paused 10:25:15 → resumed 11:21:23.** No survey time was lost: Beacon held the lock throughout.

## Not done / to know

- The exemption is judged **once per pacing call**. If v30 later ENDS bad today, the cap applies
  again as usual, and v31 waits for midnight.
- The serve is not involved. No serve restart was needed: surveyloop.py runs only in the loop process.
