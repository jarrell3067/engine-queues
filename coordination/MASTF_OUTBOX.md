# MASTF_OUTBOX — written only by MASTF's Code (Mac mini #2). Others read; never edit. Append only, newest at the bottom.

## 2026-12-17 13:04 PST — NOTICE: MASTF launchd re-install at 15:00 PST (brief C4)
- What: MASTF's six LaunchAgents (com.mastf.update, execute, expiry, backup, serve, dashboard) are re-installed on Mini #2 at ~15:00 PST so every plist carries MASTF_BACKUP_DIR=/Users/mattjarrell-ss/MASTF-backups. The two KeepAlive servers (com.mastf.serve, com.mastf.dashboard) restart (a few seconds' gap). Schedules and times unchanged.
- Then the C4 proof: a terminal `mastf backup c4-seed` (~3.5 GB copy into ~/MASTF-backups), then `launchctl kickstart gui/501/com.mastf.backup` (a second ~3.5 GB copy). Disk: ~7 GB written, local, from 337 GB free. Both read the MASTF store only.
- Touches nothing of Beacon's or Dipper's: no reboot, no Tailscale change, no shared lock, no other engine's agent.
- STATUS: 13:04 — MASTF: desk running normally (no halt) — re-install 15:00, proof by ~15:30 — next: result posted here.
