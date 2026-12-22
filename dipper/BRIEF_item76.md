# BRIEF item 76 — page growth, ahead of the budget

Code, 08:4x PST 12-22. Brief only; nothing is built. Every number below is a read-only measurement of the live `results/status.html` after k2_survey_v41 (07:43 12-22), unless it says "estimate".

## 1. The one finding that changes the picture

**d-sky is no longer what grows.** RN 109 (b), deployed 12-20, dictionary-encoded the sky-map rows. Since then d-sky has grown only about 6 KB per batch (2,044,551 B on 12-20 to 2,100,137 B now, over about 9 batches).

**What grows now is Report card › Record health (`d-gaps`), the evidence-gaps drawer.**
- 12-16: 1,356,643 B
- 12-19: 2,002,790 B
- now: 2,888,536 B

It is the largest section on the page. It grows because SIMBAD (archcheck stage 1) has been down since at least 12-17. Every non-null star gets one or more "could not run" rows, and each row costs about 2.7 KB.

**A second, nearer cliff.** The candidates drawer (`d-candidates`) is 1,175,099 B. `tests/test_fh_board.py:297` fails it at 1,200,000 B, which leaves 24,901 B. It grows about 6 KB per batch (+7,782 after survey_v33, +5,570 after k2_survey_v41), so it hits that budget in **about 4 batches**, before the page hits 10,500,000 B (about 8 batches).

Like the page test, this test renders the LIVE ledger. Once the drawer passes 1.2 MB, **every RN 83 deploy rolls back**, including the one already queued (branches item69e-data-credit and item112-rotation). Two choices, both for the analyst:
- ship that deploy within about 4 batches; or
- ship option D below with it.

## 2. What grows per batch

The page grew +86,455 B after survey_v33 and +81,564 B after k2_survey_v41.

| Section | Size now (B) | Growth per batch | How it was measured |
|---|---|---|---|
| d-gaps (Record health) | 2,888,536 | **~63–65 KB** | 24 new gap rows from survey_v33, 23 from k2_survey_v41, at 2,720 B each (2,888,536 / 1,062 rows) |
| d-candidates | 1,175,099 | ~6 KB | measured deltas, above |
| d-sky | 2,100,137 | ~6 KB | 12-20 → now, over about 9 batches |
| d-quiet | 498,078 | ~1.5 KB | 12-19 → now |
| everything else | 3,127,422 | ~3–5 KB | the remainder |

So **about 75% of page growth is Record health.** The other sections, for reference: d-campaigns 696,333; d-known 724,953; d-validation 133,908; d-findings 94,911; d-overview 78,741; d-fp 50,415; d-ebs 36,833; d-variable 16,516; the smaller drawers under 7 KB each; non-drawer markup and script 1,279,914.

### Inside Record health

- **1,062 rows: 1,056 open, 6 accepted.** By stage:
  - stage 1 simbad-identity failed: 619
  - stage 3 catalog-sweep failed: 240
  - stage 2 gaia-close-pair failed: 101
  - stage 5 archival-spectroscopy failed: 75
  - stage 4 cross-mission-photometry: 17 blocked, 10 failed
- By campaign: k2_survey 522, survey (tess-mdwarf) 296, kepler_survey 239, other 5.
- **Each row is a list entry (~266 B) plus a detail panel that is always in the page** (`cabinet._gap_detail`, average 2,453 B, range 1,968–2,942). Of each panel:
  - about **1,700 B is fixed template**: the same "why" sentence per kind, the "Try another product…" note, the "what is this check?" text (only 5 distinct values), and three buttons plus two copy boxes;
  - the **status string appears twice**: once in the `<pre>`, once inside the "Send to Code" brief. There are 1,062 strings totalling 277,905 B, but only 638 are distinct, and **201** once the timing figures are stripped.
- Record health is **private-only**: `results/public/index.html` has no `d-gaps`. No option below touches the public build.

### Inside the candidates drawer

- **Script data: 717,399 B**, one `{"fields", "rows"}` blob of 2,046 rows at about 373 B each. Twelve columns have 60 or fewer distinct values: mission, campaign, shelf, shelf_key, step, signal, depth_text, floor, strength_src, named, changed, changed_what. Shelf alone is 65 KB across 5 values; changed_what is 55 KB with 1 value.
- **HTML: 457,690 B.** The two large pieces are the "Auto-resolved — activity (1517)" details at 269,438 B and a candidate-row list at 151,632 B.

## 3. Options

Every option follows RN 109's rules:
- lossless: the same information reaches the reader;
- a test proves equality;
- deployed under RN 83, with the full suite and the truth check;
- gate key stays 36d8c5365648, else STOP.

### A. Load Record health when it is opened, using the existing lazy-section mechanism (recommended)

**What already exists:** brief FH item 5 added `cabinet.LAZY_SECTIONS`. Work ledger and Method are empty shells in the page. Their bodies come from `GET /api/ledger` and `/api/method`, built by the same function that used to embed them (`lazy_section_html`). `showDrawer` already calls `lazyLoad(key)` for every drawer (`ledger.py:8358`).

**The change:**
- Add `"gaps"` to `LAZY_SECTIONS` and an `/api/gaps` route in serve.
- The shell keeps the header count ("1056 open · 6 accepted"). `tests/test_eq_board.py:214` reads that count, and the Report card shows it.
- The full body comes from the current `gaps_drawer(gaps, errored)`, unchanged.

**Saving:** about 2.89 MB now, and about 63 KB of the ~82 KB growth per batch. Estimate: page about 6.9 MB after deploy, growing about 20 KB per batch, so years at 6 batches a day.

**Equality test:** the `/api/gaps` body is byte-equal to what `gaps_drawer()` embeds today, for the live ledger and for the empty and errored-shelf fixtures in `test_fj_error_shelf.py`. A browser check (the `J(pg, …)` harness that `test_fh_board.py` already uses) then confirms three things: `/gaps` and `/report-card/record-health` open the drawer, `openGap(i)` shows the panel, and accept/reopen still POST the same target, run and stage.

**Costs:**
- (1) Record health cannot be read from a `file://` copy of `status.html`. It says so, exactly as Work ledger and Method already do.
- (2) One more JSON route that recomputes the gaps on request, which takes the same work as the page build.
- (3) The page no longer contains every byte. RN 109 called this "not self-contained". However, FH item 5 already made that trade for two drawers, and this is the same mechanism, not a new design.

**Code size:** small, about 30–50 lines plus tests.

### B. Keep Record health in the page, but build each panel from a compact row when it is opened

- Send one shared template per kind and one compact row per gap: target, run, stage, name, kind, state, blocked_on, since, status-id, would_have-id, marker.
- The status strings and the 5 would_have texts are dictionary-encoded.
- `openGap(i)` builds the panel in JS.

**Estimate:** about 2,450 → 200–250 B per row. That saves about 2.4 MB now, and the drawer then grows about 6–8 KB per batch.

**Equality test:** in the headless browser, the JS-built panel for every row is equal to the Python `_gap_detail(i, r)` output. Node is NOT installed on the Mini, but the browser harness is.

**Pros:** the page stays fully self-contained and `file://` works.
**Costs:** a JS port of `_gap_detail` that must stay in step with the Python, which is the "two representations" shape CLAUDE.md warns about. The browser equality test is what forces them to agree. This is a larger change than A.

### C. Group the outage rows

- Fold rows that share stage, kind and status signature (ignoring timings) into one entry, with the stars listed compactly inside.
- 619 SIMBAD rows become a handful of entries.

**Costs:** this changes how Record health works. Per-star Retry, Record as unobtainable and Reopen must survive as compact per-star controls. Because "accepted" is per star, the grouping must never let one click accept a group. It needs a design pass, and the saving is close to B's. **Not recommended now;** it is a better tool after SIMBAD returns and the stale backlog is re-run, if the outage rows are still there.

### D. Dictionary-encode the candidates data (needed for the nearer cliff)

- The RN 109 (b) pattern, applied to the candidates blob: the 12 low-cardinality columns are sent once as lookup tables, with small integers per row.
- **Estimate:** saves about 339 KB, taking d-candidates from 1,175,099 B to about 836 KB. That is under the RN 105 1,000,000 B flag and clears the 1.2 MB test budget by about 360 KB. Growth falls to about 4.5 KB per batch.

**Equality test:** decoding in the page reproduces today's row objects exactly, and `ctRender` output is unchanged for the live data. The same kind of test as RN 109 (b).

**Cost:** small; it reuses the RN 109 encoder.

## 4. Recommendation

**A + D in one RN 83 deploy, beside or after the queued item69e and item112 deploy, before the candidates drawer reaches 1.2 MB (about 4 batches).**
- A removes the cause of about 75% of growth with a mechanism already in the codebase.
- D clears the cliff that comes first and puts the drawer back under the RN 105 flag.
- Estimated page after both: about 6.6 MB, growing about 20 KB per batch.

**If the analyst prefers a fully self-contained page,** B + D is the alternative: more code, and a JS template kept in step by a browser test.

**If neither can ship within about 4 batches,** the queued item69e and item112 deploy should go first, while d-candidates still passes. Otherwise it is blocked until D lands.

The 10,000,000 B page flag is not a stop reason; Code reports it and keeps surveying. At 10,500,000 B the RN 107 rule applies as written.

Code builds nothing until this is ruled.


**Update 15:26 PST 12-22 (Code), after survey_v34:** the candidates drawer grew +11,942 B in one batch (a tess-mdwarf batch with 21 auto-closures), taking it to 1,187,041 B, **12,959 B under the 1.2 MB test budget. The next batch will likely cross it, not about 4 batches as estimated above.** The page is 9,900,547 B (+111,275) and d-gaps 2,976,100 B (+87,564). Either the queued item69e + item112 RN 83 deploy goes before the next batch finishes, or it waits for D (or a budget ruling).
