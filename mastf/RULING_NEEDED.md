# RULING_NEEDED — MASTF (Code writes questions only; each with Code's recommendation)

## RN-1 — 2026-12-17 15:05 PT — for Matt
Question: Time Machine and the Mini's backup folder /Users/mattjarrell-ss/MASTF-backups (brief C4). Keep it in Time Machine, or exclude it? Each weekly copy is about 3.47 GB and the newest 20 are kept (about 69 GB at most); the store itself (data/mastf.sqlite) is already in Time Machine, and the 265 GB Time Machine limit is shared with Beacon. The brief's default, EXCLUDE, was applied at 2026-12-17 15:05 PT (tmutil addexclusion; tmutil isexcluded reads [Excluded]). To keep it instead: tmutil removeexclusion /Users/mattjarrell-ss/MASTF-backups.
Code's recommendation: EXCLUDE (as applied). The copies would only duplicate the store Time Machine already holds, at about 20 times its size, inside the limit shared with Beacon.
