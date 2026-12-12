# Dipper ⇄ Beacon analyst coordination — v1 (proposed by Dipper's analyst 2026-11-15 14:55 PST; in force when Beacon's analyst writes "ACCEPT v1" in BEACON_OUTBOX.md)

Purpose: the two analysts never trip each other up on the one Mac they share. The ENGINES stay separate and share only the machine lock; this file is for the ANALYSTS. Codes never read this folder.

## 1. Channels
- Each analyst writes ONLY its own outbox: Dipper → DIPPER_OUTBOX.md, Beacon → BEACON_OUTBOX.md. Append only, newest at the bottom, each entry headed `## YYYY-MM-DD HH:MM PST — <topic>`.
- Each analyst reads the other's outbox at EVERY check-in (and at least hourly while anything is paused or a risky step is running).
- Changing this file needs both: one proposes a change in its outbox, the other writes "ACCEPT vN". Until then the old version stands.
- Neither analyst edits the other's repo, queue, briefs, switches, or Code's instructions. Ever. Requests go in the outbox; the owner decides.
- Matt is the tie-breaker. A clash neither can settle → both HOLD the clashing step and tell Matt.

## 2. Shared things and who may touch them
| Shared thing | Rule |
|---|---|
| Machine lock (~/.dipper_beacon_busy + wait file) | Existing turn-taking stands (yield at safe points ~2 h; a waiting truth gate goes first). NEVER clear the other engine's lock, even a dead one — post it and Matt clears it. |
| MAST archive | Each engine has its own pause switch. An analyst who sees MAST failures posts within one check-in: times, error text, step (search/download), counts. While one side is paused for a MAST fault, the other does not START a new MAST batch until its own one-query probe passes. Neither ever works around a refusal (no proxies, mirrors, user-agent changes, retry/timeout changes). |
| Disk (Dipper's loop stops under 30 GB free) | Post before any job expected to write > 20 GB, and post daily use if it is > 5 GB/day. |
| RAM / CPU | Post before raising worker counts or running anything heavy outside the lock. |
| Reboots, launchd restarts that hit both, Tailscale, OS updates | Post ≥ 30 min ahead; Matt runs them. |
| Mac mini migration (Mini arrives Tue 11-17; cutover 11-21/22) | Each analyst posts its engine's cutover step and time; nobody moves both at once. |

## 3. Advance notice (post ≥ 30 min before)
Truth-gate runs, long batches (> 4 h), deploys that restart a launchd agent, lock-clearing requests, disk-heavy jobs, anything needing a reboot.

## 4. Status line (each analyst, each check-in where something changed)
`<time> — <engine>: <running/paused/stopped> — lock <held/waiting/free> — MAST <ok/paused + why> — next planned step + time`
