# REPORT — NEXT_BRIEF item 48: ONE BOARD

Written by Code, 2026-11-14 PST. Times and pids come from `date`, file mtimes, `launchctl list`,
`ps` and `lsof`.

## Result

**One process, com.dipper.serve (pid 37689, started 19:41:30), now serves both boards:**
- the full desk on 127.0.0.1:8787;
- the read-only phone route on 127.0.0.1:8788.

`lsof` shows both LISTEN sockets on pid 37689. com.dipper.serve-phone has been retired: booted out at
19:42:03, with its plist moved out of ~/Library/LaunchAgents. `tailscale serve status` still shows
`/ proxy http://127.0.0.1:8788`, so the phone URL is unchanged.

**Memory: 1,602 MB → 780 MB phys_footprint, a saving of 822 MB.**

| | process | footprint | measured at |
|---|---|---|---|
| before | com.dipper.serve pid 32920 | 809 MB | 18:34:02, up 23 min |
| before | com.dipper.serve-phone pid 32722 | 793 MB | 18:34:02, up 23 min |
| before | **total** | **1,602 MB** | |
| after | merged pid 37689 | **780 MB** (peak 1,464 MB) | 19:44:45 and 19:46:09 |

- Both "after" readings were taken with the process up 3–5 min, after it had computed /status on both
  listeners.
- **The two are not perfectly comparable.** The "before" processes had run for 23 minutes. The
  "after" reading is a young process, and its peak (1,464 MB) comes from computing two cold /status
  bodies.
- The item 47 sampler (pid 33200, batch_memory_samples.jsonl) keeps sampling every 10 minutes. It
  now finds only the one serve, so the v29 batch from 00:00 gives the steady-state number under load.

## Design

All changes are in serve.py and cli.py. Neither is fingerprinted, and nothing fingerprinted was
touched.

- **Read-only is a property of the LISTENER.**
  - `Handler` gained the class attributes `read_only` and `allowed_origins` (None means use the
    module globals), plus `_ro()` and `_origins()`.
  - The phone listener uses a subclass with both set (`_read_only_handler`). Its Origin allowlist is
    its own port, as serve-phone's was.
  - Every former `READ_ONLY` read inside the handler now goes through `_ro()`: star_page readonly,
    the `/` build skip, the data-readonly mark and the "-ro" ETag, and /status's read_only.
    `_maybe_rebuild(read_only=...)` never spawns a build for a phone request.
  - `dipper serve --read-only` keeps working exactly as before. The global guards are byte-identical,
    which test_serve_read_only's mutation needles depend on.
- **The phone listener refuses every POST with 409 BEFORE the Origin check**, so the answer is 409
  whatever the Origin. Nothing is invalidated, because nothing ran.
- **The second listener** is bound in a daemon thread after the desk binds.
  - If 8788 is busy it retries every 5 s and says so once in the log. This is non-fatal by design:
    the old serve-phone held 8788 during the cutover, and the desk had to stay up.
  - Its state is reported live in /status as `phone_listener` (port, bound, since, last_error,
    attempts).
  - Both listeners shut down on SIGTERM.
- **The port is configured in dipper.toml, not the plist.** New section:
  `[serve] read_only_port = "8788"`, `read_only_note = "phone view (tailnet), read-only"`.
  - com.dipper.serve's plist is unchanged, so `launchctl stop`/`start` was the only restart needed.
  - Only the desk on DEFAULT_PORT reads this section. A serve on any other port (test harnesses,
    scratch runs) opens no second listener unless given `--phone-port N`; otherwise every test server
    would sit retrying 8788.
  - `--phone-port 0` disables the listener. A `--read-only` serve never opens one.

| file | before (sha256[:12]) | after |
|---|---|---|
| dipper/serve.py | c3e0a1d7bd98 | 5700001ca871 |
| dipper/cli.py | 5b30ba9959f0 | 486ded1e4724 |
| dipper.toml | (backup in pre_swap/) | 750a0bfc2d03 (mtime 18:34:10) |

The originals are in scratchpad/item48/pre_swap/. The retired plist is at
scratchpad/item48/retired/com.dipper.serve-phone.plist, which is enough to restore it.

## Tests — tests/test_item48_one_board.py (new)

The test uses real sockets against a real `serve.run_server` subprocess. `_spawn_build` is replaced
by a recorder, so the board under test builds and writes nothing. /status is asked once, on the
phone listener: like any live poll it refreshes star_index.sqlite and integrity_counts.json.

- **T1.** Both ports answer GET / with 200, only the phone page carries `data-readonly="1"`, and one
  pid listens on both ports.
- **T2.** The phone listener returns 409 for 4 routes × 6 Origins (none, its own, the desk's,
  localhost, foreign, "null").
- **T3.** The desk returns 403 for a foreign Origin, for "null", and for the phone's own origins. Its
  own Origin and a missing Origin pass the check (404 on an unknown route).
- **T4.** Phone GETs spawn 0 builds.
- **T5.** /status on the phone listener carries the note and reports `phone_listener.bound`.
- **T6.** With the phone port held by another socket, the desk still answers and the log says the
  port is not bindable yet. Once the port frees, the listener binds itself and refuses POST with 409.
- **T7.** `phone_config` covers: a non-default port, read-only, `--phone-port 0`, an explicit port,
  and the desk reading dipper.toml.

Results:

| run | when | result | log |
|---|---|---|---|
| shadow, first | 18:21:43–18:25:15 | 50 PASS, 1 FAIL (T6 log line, see below) | |
| shadow, after the fix | 18:25:26–18:26:29 | **51/51 PASS** | scratchpad/item48/out/test_shadow.log |
| control on the unchanged live code | 18:26:33–18:33:36 | **FAILS**: no phone_port, so nothing answers. The test discriminates. | test_control_live.log |
| full sequential suite after the swap | 18:39:29–19:41:12 | **176 files, 176 passed, 0 failed**; all 60 dipper/ files CLEAN; test_item48 and test_serve_read_only pass | scratchpad/suite/2026-11-14i48 |

**L0529 explains the first-run FAIL.** The listener behaved correctly. The driver ran without `-u`,
so the "not bindable yet" line reached the log only at exit. Fixed in two places: the driver now
runs with `-u`, and serve flushes both listener messages, so launchd's log shows them live too.

The suite's "results/ touched" list is `git diff HEAD -- results`, i.e. pre-existing uncommitted
changes, not this run's writes.

**Gate:** PASSED 3ce6607f2da3 (0 differences over 192), checked right after the swap.

## Live verification (19:41–19:44)

**Desk restart.**
- `launchctl stop com.dipper.serve` at 19:41:26, `start` at 19:41:30. Never `kickstart -k`.
- The new pid 37689 answered GET / with 200 at 19:41:54.
- Its log: `phone listener: 127.0.0.1:8788 not bindable yet ([Errno 48] Address already in use);
  retrying every 5s`. serve-phone pid 32722 still held the port, as planned.

**Desk POST checks (before the bootout).**

| Origin | result |
|---|---|
| http://evil.example | 403 |
| null | 403 |
| http://127.0.0.1:8788 | 403 |
| its own | 404 (passes the check) |

**Retiring serve-phone.**
- `launchctl bootout gui/$(id -u)/com.dipper.serve-phone` at 19:42:03 (rc 0). pid 32722 is gone.
- 8788 answered 200 at 19:42:05; the listener reports `since 2026-11-14T19:42:04` after 5 attempts.

**Phone listener checks.**
- POST /engine/rebuild returns **409** for Origin none, 127.0.0.1:8788, 127.0.0.1:8787,
  evil.example and null.
- The page's read-only mark is present on 8788 and absent on 8787.
- /status (19:42:16–19:44:33, two cold bodies):
  - 8788: read_only 'phone view (tailnet), read-only', phone_listener bound.
  - 8787: read_only None.
  - Both: stale_modules [].

**Plist.** Moved out at 19:44:45. ~/Library/LaunchAgents now holds only com.dipper.serve and
com.dipper.surveyloop, and `launchctl print` no longer finds com.dipper.serve-phone.

## Loop

- STOP_SURVEY touched at 18:34:17. SURVEY_LOOP_STOPPED at 18:39:03 (pid 33008).
- Swap at 18:39:15.
- STOP_SURVEY removed at 19:44:53, then `launchctl kickstart gui/$(id -u)/com.dipper.surveyloop`
  with no -k (rc 0). New pid 37864, started 19:44:53.
- **Paused 18:39:03 → resumed 19:44:53.** No survey time was lost: before and after the pause the
  loop was waiting on the daily cap until 2026-11-15T00:00:00 (RN 69, unchanged).

## Not done / to know

- **Stale description in the restart path.** `serve.launcher_kind()` and RESTART_COMMANDS are
  unchanged. The phone listener now reports com.dipper.serve's launcher kind, not serve-phone's.
  Nothing on a read-only board offers a restart, so this is cosmetic.
- **The phone listener never builds.** If nobody opens the desk, the phone board shows the last
  build, exactly as it did with the separate process.
- **The steady-state memory under a running batch is not yet measured.** It comes from the item 47
  sampler during v29, from 00:00.
