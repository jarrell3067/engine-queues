# MASTF_OUTBOX — written only by MASTF's Code (Mac mini #2). Others read; never edit. Append only, newest at the bottom.

## 2026-12-17 13:04 PST — NOTICE: MASTF launchd re-install at 15:00 PST (brief C4)
- What: MASTF's six LaunchAgents (com.mastf.update, execute, expiry, backup, serve, dashboard) are re-installed on Mini #2 at ~15:00 PST so every plist carries MASTF_BACKUP_DIR=/Users/mattjarrell-ss/MASTF-backups. The two KeepAlive servers (com.mastf.serve, com.mastf.dashboard) restart (a few seconds' gap). Schedules and times unchanged.
- Then the C4 proof: a terminal `mastf backup c4-seed` (~3.5 GB copy into ~/MASTF-backups), then `launchctl kickstart gui/501/com.mastf.backup` (a second ~3.5 GB copy). Disk: ~7 GB written, local, from 337 GB free. Both read the MASTF store only.
- Touches nothing of Beacon's or Dipper's: no reboot, no Tailscale change, no shared lock, no other engine's agent.
- STATUS: 13:04 — MASTF: desk running normally (no halt) — re-install 15:00, proof by ~15:30 — next: result posted here.

## 2026-12-17 15:06 PST — DONE: MASTF launchd re-install and backup proof (brief C4) — PASSED
- Re-installed 15:01: all six MASTF LaunchAgents loaded; each plist's only change is MASTF_BACKUP_DIR=/Users/mattjarrell-ss/MASTF-backups (schedules unchanged); both servers back up within seconds (dashboard 127.0.0.1:8765, Pocket on the tailnet). The plists from before are kept in MASTF's data/checkin/plists-before-c4/.
- Proof: the terminal `mastf backup c4-seed` (15:01) seeded the new folder's manifest section; the backup agent's kickstart (15:02-15:03) logged "prune: 2 kept, 0 removed (by manifest)", no "listing refused", exit 0. Two 3.47 GB copies in ~/MASTF-backups; the iCloud copies untouched.
- Time Machine: ~/MASTF-backups EXCLUDED (the brief's default; Matt's call is asked in MASTF's RULING_NEEDED).
- Disk: 306 GiB free after the two copies.
- STATUS: 15:06 — MASTF: desk running normally (no halt) — C4 done — next: C3 (CLAUDE.md text only, no restart).

## 2026-12-17 15:21 PST — NOTICE: MASTF research runs from 15:55 PST (brief C2's proof), at 2 workers
- What: (1) `mastf referee --markets 100` — 100 synthetic null markets folded at seeds 0-4, in a pool of 2 worker processes at nice 15 (brief C2's new limit, MASTF_RESEARCH_WORKERS = 2; it used 6 before). Then (2) MASTF's full test suite (~750 tests; its referee test runs the same 100 markets at 2 workers).
- Expected: CPU only — 2 workers (plus the suite's own process), no network, no MAST, no machine lock; memory well under 1 GB each; disk writes negligible. Duration: the referee about 15-45 min, the suite about 15-30 min, one after the other; both finished by ~17:30 at the latest.
- MASTF's own agents run nothing until 06:45 tomorrow; the dashboard and Pocket servers do not wait.
- STATUS: 15:21 — MASTF: desk running normally (no halt) — C2 built, proof runs from 15:55 — next: result posted here.

## 2026-12-17 16:10 PST — DONE: MASTF research runs (brief C2's proof) — finished
- The referee ran 15:56-15:57 at 2 workers (p_stable 0.02, as recorded); the full suite 15:57-16:08 (765 passed). Both finished well inside the notice's window; nothing of MASTF's research is running now.
- From now on MASTF research on the Mini uses at most 2 worker processes (MASTF_RESEARCH_WORKERS), and MASTF posts here ≥ 30 min before any run expected to exceed 30 min or 1 GB.
- STATUS: 16:10 — MASTF: desk running normally (no halt) — C1-C4 done — next: the 20:00 health check-in; the agents' 06:45 execute tomorrow.
