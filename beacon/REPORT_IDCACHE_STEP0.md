# REPORT IDCACHE-STEP0: what a local SIMBAD identity cache would need (measured from logs and code only)

Code, 2026-12-26, for the Beacon analyst and Matt (NEXT_BRIEF 12:58 12-26; Matt's request verbatim in ANALYST_RULINGS 12:58).
Only Step 0 of scratchpad/queue/analyst/BRIEF_IDCACHE_DRAFT.md was run. **No requests were made, and nothing was applied.**

The measuring script is scratchpad/briefIDCACHE/step0.py (sha 4a278882817d), at 76c03c03 plus the working tree. It writes scratchpad/briefIDCACHE/step0.json (sha 7f31bdd0c7e7).

## Headline: the candidate order is not fixed in advance

The draw cannot know which stars a future day will examine until the day before has been drawn.

The draw (scratchpad/briefCS1/draw_cs1.py) seeds its random order with the draw date (`default_rng(int(YYYYMMDD))`). But it permutes the eligible set as it stands at draw time. That set is recomputed each night from:
- the book index;
- every CS1 day list and CS1 ledger;
- the EXTRA lists.

So each day's picks change the set, and the next day's permutation of it is entirely different.

**Consequence:** the analyst's 14-day rolling buffer is not possible under the current draw. A cache that rescues a day without a live mirror has two options:

- **(a) Cover the whole pool.** Expensive; see below.
- **(b) Change the draw so its order is fixed ahead of time.** For example, one master permutation, with each day taking the next unexamined candidates. This changes the draw's procedure, not its pick rule, but it is Matt's decision. A pre-registration and a test would show it is still a uniform random draw.

## 1. Pool size

These figures are measured over the draw's own eligibility rule, recomputed now (step0.py copies draw_cs1.py's logic read-only).

- **Mission:** Kepler only. draw_cs1.py draws Kepler survey stars, so there is **no K2 CS1 pool**. K2 stars appear only in AC1's labelled batches, which do not use the draw.
- **Parent:** 199,959 q1_q17_dr25_stellar rows with a kepmag.
- **Eligible now:** **143,874** stars. The filters are:
  - kepmag inside 8.105–17.29;
  - not in the six veto catalogues;
  - not already used;
  - with a position.
- **Already drawn** (in a CS1 day list): **5,559** stars.

## 2. Answers already stored

Measured over every data/catalogues/identity_*.csv with the raw-answer shape, 39 files. identity_bulk_2026-12-02.csv has another shape and was skipped.

- **7,341** KIC stars have a stored SIMBAD identifier answer.
- Only **286** of them are still in the eligible pool; the rest have been drawn or excluded.
- **282** of those 286 are usable answers: the identifier query found a counterpart, or the cone answered.
  - 281 came from harvard. Every SIMBAD request before 12-25 went to simbad.harvard.edu (beacon/identity_live.py HOSTS since b1f3a834).
  - 1 came from IDIA.
  - They are mostly stars examined on refused-draw days (12-20, 12-21, 12-23, 12-26) and never drawn.
- **Today's draw does not reuse these.** It reads back only its own day's snapshot, so a star examined on a refused day is asked again later.

## 3. Requests per candidate and pace

Measured over the 18 clean 300-star draws (12-03…12-19 and 12-25), from their draw.json files:
- 5,537 candidates examined, 307.6 per day.
- 5,572 SIMBAD identifier queries and 997 cones.
- **1.186 SIMBAD requests per candidate.** The draft's 1.17 is confirmed.

The draw does not pace itself: requests go one at a time, back to back. SIMBAD request rates during past draws, measured over each day's draw_requests.jsonl:

| Day | Mirror | SIMBAD requests per hour |
|---|---|---|
| 12-17 | harvard | 1,445 |
| 12-19 | harvard (slow) | 783 |
| 12-25 | IDIA | 1,037 |
| 12-26 | harvard (failing) | 219 |

The hour estimates below use **~1,000 per hour**.

## 4. Cost to fill

| What is cached | Candidates | SIMBAD requests | Hours at ~1,000/h | Notes |
|---|---|---|---|---|
| next 14 days | ~4,307 | ~5,109 | ~5.1 (3.5–6.5) | only if the order is fixed in advance (option b) |
| next 60 days | ~18,457 | ~21,897 | ~22 (15–28) | only if the order is fixed in advance (option b) |
| whole pool | 143,592 not yet stored | ~170,358 | ~170 | about **85 days** at the draft's 2,000/day cap |

A partial cache filled at random rescues no day. With a share f of the pool cached, a day still needs (1 − f) × 365 live requests:
- f = 0.1 → ~328 live requests;
- f = 0.5 → ~182 live requests.

So partial random coverage reduces the load but does not remove the dependence on a live mirror.

## 5. Code's recommendation, for the analyst to weigh

- **Option (b) plus the rolling buffer is the cheap fix.** Fix the candidate order ahead of time, then fill the next 14 days (~5,100 requests, ~5 h of one good mirror day) whenever a mirror answers. The cache then covers two weeks of outages. This needs Matt's ruling on the order change, because it changes which stars are drawn.
- **A smaller step needs no order change: re-use stored answers.** Let the draw read every earlier snapshot, not only its own day's. Today that would save the 282 in-pool answers. Over time it saves every star examined on a refused or interrupted day.
- **A one-day lookahead also needs no order change.** Tomorrow's eligible set is known once today's draw has finished, apart from book changes at the close. So tomorrow's ~310 candidates could be fetched in the afternoon while a mirror is up. That rescues the next day only, not a multi-day outage.
- **A whole-pool cache works with no rule change, but is slow.** It needs ~170,000 requests, about 85 days at 2,000/day.

The SIMBAD identity step stays the only part of the draw that needs SIMBAD. The VSX cones go to HEASARC, which answered every day; they could be cached the same way if wanted.
