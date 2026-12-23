# After a power cut or reboot — both Minis, all from the MacBook

Wait until the Xfinity gateway is back (Wi-Fi works on the MacBook). Then, for each Mini
(Mini #1 = 10.0.0.98 Dipper, Mini #2 = 10.0.0.193 Beacon):

1. Is it back?            cd ~ && ping -c 3 10.0.0.98
2. Unlock the disk:       cd ~ && ssh mattjarrell-ss@10.0.0.98
                          (type your Mini password; the connection closes by itself as the Mini boots)
3. Wait ~2 minutes, then log in:  cd ~ && open vnc://10.0.0.98
                          (Screen Sharing → log in at the normal login screen → you can close Screen Sharing)
4. Nothing else to type. The engines start at login; about a minute later Terminal opens by itself
   and starts Claude ("Dipper — Mini 1" / "Beacon — Mini 2") with its loop.
   Check: the session shows up in the Claude app within ~3 minutes.

If the session doesn't appear: Screen Share in and look at the Terminal window, or read
~/Developer/mac-mini-migration/autostart/autostart.log on that Mini.
Manual fallback: cd /Users/mattjarrell-ss/Developer/dipper-engine && claude --remote-control "Dipper — Mini 1"
                 (Beacon: cd /Users/mattjarrell-ss/Developer/Beacon && claude --remote-control "Beacon — Mini 2")

## Added 2026-12-11 — queue sync to GitHub (both Minis)
- LaunchAgent `com.matt.queuesync` starts by itself at login (RunAtLoad) and runs every 5 min. Nothing to start by hand.
- Check after a restart: the last line of `~/Developer/mac-mini-migration/queuesync/queuesync.log` on each Mini reads OK and is under 15 min old.
- If it reads `SKIP (previous run still busy)` for more than 15 min after a power cut, a run was interrupted: remove the empty folder `queuesync/queuesync.busy` on that Mini (Matt).
- Not yet proven by a real reboot.

## Added 2026-12-17 — MASTF (Mini #2; wording from the MASTF analyst's cutover plan, section E)
- MASTF (Mini #2): after login its agents resume by themselves; do NOT run any mastf command by hand except "mastf status". If it is a ticket-expiry day and the Mini was down at 12:15 PT, submit Do-Not-Exercise in the broker app yourself. Missed runs are delays, not losses; the next scheduled run catches up.
- NEVER run by hand late: `mastf execute ... --execute` outside 06:30-13:00 PT; `mastf update --then-propose` twice for the same day; `mastf expiry-guard --early`; `mastf resume` without reading why it halted.
- A second Terminal window opens about 90 s after login and starts Claude as "MASTF — Mini 2" (LaunchAgent com.matt.claudeautostart.mastf; log ~/Developer/mac-mini-migration/autostart/autostart-mastf.log). Beacon's session starts as before. Not yet proven by a real reboot.
- Manual fallback: cd /Users/mattjarrell-ss/Developer/MASTF && claude --model claude-opus-5-5 --effort high --rc --name "MASTF — Mini 2"
