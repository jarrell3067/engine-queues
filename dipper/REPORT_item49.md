# REPORT — NEXT_BRIEF item 49: F355, the survey loop can skip a STOP set during a lock wait

Written by Code, 2026-11-14. Every time below comes from `date`, a file mtime or a log line.

## Process miss, stated first (L0522, superseded by L0523)

Item 49 says "FIX F355 FIRST (before resuming FH items 2-8)". I did FH items 2–7 and the FH swap
before I had read that line. The FH swap set STOP_SURVEY while the loop was waiting, which is
exactly the F355 hazard. It did not bite: SURVEY_LOOP_STOPPED was written at 15:56:16 (loop
pid 2047) and no child was launched. Item 49 was done before anything resumed the loop.

## Cause (from disk)

- kepler_survey_v29's `dipper next` log starts at 13:38:31.
- STOP was touched at 13:44:43, during `dipper next`.
- v29 launched at 13:45:43.

Between `run_next` returning and `popen`, nothing re-checked the stops. `machine_wait()` checks
{stop-file, stop-survey-file, deploy, disk} only after each POLL_S sleep, and it returns the
moment the lock frees. So a STOP set inside the last poll interval, or during `dipper next`, was
never seen before launch. The gate was not part of machine_wait's subset at all.

## Fix — dipper/surveyloop.py (NOT fingerprinted)

There is one helper. `launch_stops(where)` runs `preflight()`, keeps the brief's five stops
(`LAUNCH_STOPS = stop-file, stop-survey-file, deploy, disk, gate`), labels each reason
"(caught <where>)", and raises `_Stop`. run()'s existing `_Stop` handler unregisters the waiter
and writes the reason via write_stopped, then exits 0. The helper is called at every
wait→launch boundary:

| # | path | check placed |
|---|---|---|
| 1 | `run()`: machine_wait → acquire | after machine_wait returns, before `_acquire` |
| 2 | `run()`: acquire → one_batch | after acquiring, inside the try, so the `finally` releases the lock |
| 3 | `one_batch()`: `dipper next` (minutes) → launch | after the results-dir holder wait, before records_snapshot and the launch event. **This is the F355 window.** |
| 4 | `_drive()`: every popen (first launch, resume after yield, retry) | immediately before popen. On a stop it records a `launch-aborted` daily event, rewrites the daily md, and re-raises. |
| 5 | yield-resume wait (was ~line 1086, an inline machine_wait/acquire loop) | replaced by `_wait_then_acquire`: checks after the wait and again after acquiring. On a stop after acquiring, it releases the lock, sets self.lock to None, and re-raises. |
| 6 | retry wait (was ~line 1146, the same inline loop) | replaced by the same `_wait_then_acquire` |
| 7 | retry `_drive` | wrapped so a `_Stop` there records the retry's end (`retry_stops`) before propagating |

The results-dir-holder waits inside one_batch and _drive need no check of their own. Check 4
covers them, because popen is always the next launch step after them.

Unchanged: preflight's set of stops, every threshold, the lock primitives, and yield semantics.

## Tests — tests/test_f355_stop_during_wait.py

This test is hermetic. It uses a fake Machine that stays busy for N polls and then frees the
lock; `on_free` fires at the freeing poll and `on_acquire` fires inside acquire. It patches the
gate, free_bytes, module_drift, next_batch, launch meta and the results-lock holder. Nothing
real is launched, and neither the real lock nor the queue files are touched.

Each of the five stops is tested in each of these scenarios:

1. The stop appears AT the poll where the lock frees → no launch.
2. The stop appears INSIDE `dipper next` (the measured case) → no launch.
3. The stop appears INSIDE acquire (the lock was just taken) → no launch, and the lock is released.
4. The in-batch helper (yield resume / RN 66 retry) → no launch.
5. The stop is present at `_drive` → popen is never called.
6. Clear throughout → exactly one launch, and the helper acquires once (control).

Results:

- **Shadow (fixed): 63/63 PASS** (scratchpad/item49/test_shadow.log).
- **Control on the unfixed live dipper/: FAILS.** popen ran with STOP present in scenarios 1–3,
  then the test errored with AttributeError on the helper that does not exist yet
  (scratchpad/item49/test_prefix_control.log). The test discriminates.

## Deploy

- **Pause.** STOP_SURVEY was touched for the FH swap. SURVEY_LOOP_STOPPED was written at 15:56:16,
  by loop pid 2047, with no child launched. The loop stayed stopped across both deploys.
- **Swap at 16:54:26.** dipper/surveyloop.py went from 60d33841d91b to fb15cd89e2cb. The live sha
  was re-checked immediately before the copy. The original is kept in
  scratchpad/item49/pre_swap/surveyloop.py.
- **Post-deploy targeted runs** (sequential, 16:54:33–17:09:54, logs in scratchpad/item49/post/):

| test | result |
|---|---|
| test_f355_stop_during_wait (run against the LIVE dipper/surveyloop.py) | PASS, 63 checks |
| test_fi_turns | 37 checks, 0 FAIL |
| test_rn66_retry | 29 checks, 0 FAIL |
| test_ev_surveyloop | 69 checks, 0 FAIL |
| test_rn58_cap | 0 failures |
| test_fk_disk_line | PASS |
| test_fb_machine_log | PASS |

- **Full sequential suite** (17:10:11–18:09:17, scratchpad/suite/2026-11-14i49): **175 files,
  175 passed, 0 failed**, test_f355 included. All 60 dipper/ files are CLEAN.

## After the suite

- **Gate.** PASSED for 3ce6607f2da3 (0 differences over 192). surveyloop.py is not fingerprinted.
- **Boards.**
  - com.dipper.serve: stop 18:10:27, start 18:10:58, pid 785 → 32920.
  - com.dipper.serve-phone: pid 3131 → 32722 (18:10:30).
  - Both answered 200 by 18:13:39 with stale_modules [].
  - 8788 still answers a POST with 409.
- **Loop.** STOP_SURVEY was removed at 18:13:56, then kickstarted with no -k. The new pid is 33008,
  started 18:13:56.
  - **Paused 15:56:16 → resumed 18:13:56** (2 h 17 m, covering both the FH and item 49 deploys).
  - It now waits on the daily cap until 00:00 instead of resuming v29: **RN 69**, L0527, not changed.
- **Lessons.**
  - L0522 → L0523: the ordering miss.
  - L0527: a restart blocks a same-day yield resume.
  - F355 itself is recorded by this report and the test. There was no separate disagreement to
    log beyond the ordering miss.
