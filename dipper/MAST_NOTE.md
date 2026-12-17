# DRAFT — NOT SENT. Matt sends this if he wants (item 52 (e)). Drafted by the Dipper code session, 2026-12-17 09:1x PST. (Earlier drafts are kept as MAST_NOTE_2026-11-21.md and MAST_NOTE_2026-11-25.md.)

To: archive@stsci.edu
Subject: Intermittent "Request failed" from Observations.query_criteria (TESS and K2 light-curve searches), 2026-12-17

Hello,

I run a small, single-user light-curve survey using astroquery (0.4.11) via lightkurve (2.6.0). This morning a few of our searches failed outright, while searches seconds before and after them worked normally.

What fails: lightkurve.search_lightcurve(<target>, ...) for TESS ("TIC <n>") and K2 ("EPIC <n>") targets, which calls astroquery Observations.query_criteria on the Portal API.

How it fails: the call returns within about 1 to 8 seconds with
  astroquery.exceptions.RemoteServiceError: Request failed.  If this problem persists, please notify archive[at]stsci.edu.
There is no timeout, and no download is attempted.

When (US Pacific, 2026-12-17):
  - 06:14:03 to 06:14:10: TIC 257798328 failed. The other 49 searches in that batch, 03:17 to 06:14, all succeeded.
  - 06:31:49 to 06:31:50: the same target, retried once 15 minutes later, failed again.
  - 08:39:59 to 08:41:40: 5 of the 8 searches in that window failed (EPIC 233538522, 212774215, 212156520, 211980856, 212140385). Searches at 08:40:08 to 08:40:11 and later succeeded, and 45 of that batch's 50 searches succeeded overall.
  - A single small test search (Observations.query_criteria(target_name='kplr008462852', obs_collection='Kepler')) answered in about 1 s at 07:38 and at 07:43.

Our pacing: one survey process, one star at a time, at most 3 concurrent downloads, a 30 s connect / 300 s read timeout, and at most 3 attempts per request with back-off. Each failing star is retried at most three times in total, at least 15 minutes apart. After an error like this we pause for at least an hour.

Is there a known problem with the Portal search endpoint at those times, or something we should do differently?

Thank you,
<name>
