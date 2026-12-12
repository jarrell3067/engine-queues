# DRAFT — NOT SENT. Matt sends this if he wants (item 52 (e)). Drafted by the Dipper code session, 2026-11-25. (The 11-21 draft is kept as MAST_NOTE_2026-11-21.md.)

To: archive@stsci.edu
Subject: Bursts of "Request failed" from Observations.query_criteria (Kepler light-curve searches), 2026-11-25

Hello,

I run a small, single-user light-curve survey using astroquery (0.4.11) via lightkurve. Twice this morning, most of a batch's searches failed within a few minutes, while searches shortly before and after worked normally.

What fails: lightkurve.search_lightcurve("KIC <n>", mission="Kepler", author="Kepler", exptime=1800), which calls astroquery Observations.query_criteria on the Portal API.

How it fails: the call returns quickly with
  astroquery.exceptions.RemoteServiceError: Request failed.  If this problem persists, please notify archive[at]stsci.edu.
No download is attempted.

When (US Pacific, 2026-11-25):
  - 01:57:16 to 01:57:26: 49 of 50 searches failed. The same 49 searches all succeeded when re-run at 02:13 to 04:17.
  - 05:47:59 to 05:51:25: 47 of 50 searches failed. Two single test searches at 05:22 and 05:28 had answered normally (18 rows, 21 s and 3 s).

Our pacing: one survey process, one star at a time, at most 3 concurrent downloads, a 30 s connect / 300 s read timeout, and at most 3 attempts per request with back-off. Each failing star is retried at most three times in total, at least 15 minutes apart.

Is there a known problem with the Portal search endpoint at those times, or something we should do differently?

Thank you,
<name>
