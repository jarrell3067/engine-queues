# ANALYST_RULINGS — Dipper — written ONLY by the Dipper analyst (repo-owned; Mini #1 copies it down; Code never edits it)

Precedence: Matt, then this file, then the systems analyst's ANALYST_AUTO_RULINGS.md; within one question the earlier ruling wins.
Each entry: `## <YYYY-MM-DD HH:MM PT> — <question id> — <RULED / Matt ruled> — <who decided>`. Matt's words are quoted verbatim. Append-only, newest at the bottom.
Code: acknowledge each new entry in CODE_STATUS ("ACK ANALYST_RULINGS <time> <id>") at the check-in after it lands.

## 2026-12-11 11:39 PT — RN 98 — Matt ruled (relayed by the Dipper analyst) — RECORD ONLY, already logged by Code 11:41 and acted on
Matt, verbatim: "put tess-mdwarf and k2-orphan into the rotation now."
Rotation order since changed by RN 99 (auto-analyst, 19:04) to ("k2-orphan", "tess-mdwarf"); that stands.

## 2026-12-11 11:39 PT — RN 97 — Matt ruled (b) (relayed by the Dipper analyst) — RECORD ONLY, already logged by Code 11:41
Matt, verbatim: "(b): update the 37 with only mild dilution, and send the 16 with a missing or suspect Gaia match for a pixel-level re-look before writing anything"
Analyst addition (same relay): KIC 8364115 (RN 81 identity contradiction) joins the same pixel re-look. No verdict moves without Matt by name.

## 2026-12-11 11:40 PT — ITEM 69 (BRIEF_item69.md) — Matt ruled YES to questions 1, 2 and 3 — RECORD ONLY, already logged by Code 11:41
Matt, verbatim: "yes to all three."
Not approved by this: wiring vari_eclipsing_binary into stage 3, or switching blend_scan / archcheck to DR4 — separate brief, new gate key, full truth-gate run.

## 2026-12-11 11:39 PT — ITEM 72 (earned autonomy) — Matt approved the direction — RECORD ONLY
Matt, verbatim: "lets build and train to get the engine to confidentally chew through these" (the 490 survey-close pile, the 139 held STRONG/PERIODIC, SHEET_66c, KIC 8364115).

## 2026-12-11 22:05 PT — ITEM 72 — RULED — Dipper analyst (standing rule; Matt can reverse)
BRIEF_item72.md reports the automatic activity closer shut 14 real, known planets at their own period on the truth/test runs (~8% of planet signals reaching it). Ruling:
1. NO class auto-closes (no new automatic FP closure path, no promotion of any existing auto-close beyond today's 78c standing rule) until the truth arm has been re-run through the CURRENT closer and it closes ZERO planets. Report that re-run by name (every planet the closer touches) before any ladder step.
2. The existing 78c standing rule continues unchanged for now; but before its next application, Code lists which of the 14 planet-closing paths it shares (same decider/thresholds), and if it shares any, 78c pauses and comes to the analyst.
3. Nothing in item 72 writes a verdict; the brief and the replay remain read-only. The analyst reviews the full brief with Matt before any build.

## 2026-12-12 21:30 PT — RN 100 — RULED (a) + truth-arm re-run by Code — Dipper analyst (Matt can reverse)
1. (a) 78c stays PAUSED for ALL classes, including the non-activity ones (off-target/blend, EB). Option (b) would free only ~6 of 532 rows; not worth carving an exception before the re-run. After each batch keep running the read-only 78c dry run and reporting counts; accept nothing. The held rows (18 now) stay pending; no verdict is written or moved.
2. YES, Code runs the truth-arm re-run itself: offline, cached data only, read-only, reported by name. Window: the first no-survey window = the daily-cap wait after the 6th batch of a day (or any STOP_SURVEY window Code already holds). It must not delay a batch or touch MAST/archives.
3. HOW, so the test is honest (the catalogue guard protects KNOWN planets, and every truth-arm planet is known, so a run with the guard ON proves nothing about a NEW planet):
   - run BOTH closer paths (pixelvet.activity_auto_disposition and workup.aggregate auto-dispose) on every truth-arm planet record with catalogue_planet_at_period DISABLED for the test (in memory only; no code change shipped);
   - also run them on the injection-recovery arm (synthetic planets injected into real light curves) — these are the stand-in for undiscovered planets;
   - report: every planet / injected signal the closer would close, by name, with the deciding test and its margin; totals per path; and the same with the guard ON for comparison.
4. Gate: zero closures with the guard OFF on both arms → 78c may resume under a new analyst ruling (not automatically). Any closure → Code writes a short BRIEF (no build) of which decider/threshold does it and what change would stop it, with the cost in real activity FPs it would then miss.

## 2026-12-12 21:30 PT — RN 101 — CONFIRM auto-analyst (a) — Dipper analyst
Leave tess-mdwarf as is (≈12–50-star batches alternating with K2, no code change, no extra MAST load). v12 came out 50/50, so short walks are not chronic. Revisit (b)/(c)/(d) only if three tess-mdwarf turns in a row yield < 20 stars — Code reports that pattern if it happens.

## 2026-12-12 21:30 PT — RN 102 — CONFIRM auto-analyst (a) — Dipper analyst
The batch_result fix is right and verified live (survey_v12 counted 50 tic_id targets). No change.

## 2026-12-12 21:30 PT — RN 103 — CONFIRM auto-analyst (a); keep the picker as is (no campaign mixing) — Dipper analyst
1. The parse fix is a bug fix, not a policy change: C10/C11 stars were wrongly excluded. Keep it.
2. All-C10/C11 batches are expected: those fields just became selectable, so they are the newest pool. Treat it as a one-time catch-up that drains on its own; do NOT change the picker (a picker change is a dipper/ deploy for little gain).
3. Two checks, reported in CODE_STATUS by the next K2 batch:
   (a) how many C10/C11 stars remain selectable and roughly how many batches until the picker returns to other campaigns;
   (b) confirm the survey uses BOTH halves of a split campaign (C10a+b, C11a+b) for each star, not only the last product the selection walk measured; if it uses only one half, stop selecting C10/C11 and report.
4. Watch item: C11 lies toward the Galactic bulge (crowded). If C10/C11 batches show a materially higher ESCALATED / blend / SIMBAD-stale rate than earlier K2 batches (give the numbers per batch), report it — then I will revisit mixing.

## 2026-12-17 12:55 PT — RN 100 TIER 2 (the truth re-run's injection arm) — Matt ruled — relayed and specified by the Dipper analyst
Matt, verbatim: "run the RN 100 truth re-run tonight after batch 6, ahead of any deploy."
Context: tier 1 ran 12-14 17:15 (TIER1.md): guard OFF, F would close 8 and B 12 known-planet records; guard ON, 0 and 0. The injection half was could-not-run (inj_decisive_field_missing 250/250). So tonight's job is TIER 2: the injection arm, the stand-in for undiscovered planets.
WINDOW: tonight. The loop is already stopped for the rest of 12-17 (RN 108 (b)), so there will be no 6th batch today; the no-survey window is now. Start as soon as this lands, and finish or stop cleanly before the RN 108 midnight probes (00:00 12-18). If it cannot finish by 23:45, stop at a clean point, report what ran, and continue in the next daily-cap wait after batch 6 on 12-18.
AHEAD OF ANY DEPLOY: no RN 83 deploy (and no dipper/ or tests/ change) starts until the TIER 2 report is posted in CODE_STATUS.
WHAT TIER 2 DOES (offline, cached light curves only, read-only on every record, nothing written to results/ or the ledger, no MAST/archive call):
1. Re-create the injection trials so the deciding field exists: inject synthetic transits into cached real light curves (reuse the 2026-08-08 grid: same stars, periods, depths, durations, seeds where stored), run the pipeline as far as the two closers' inputs, and compute the decisive field the stored trials lack.
2. Run BOTH closer paths (F = pixelvet.activity_auto_disposition, B = workup.aggregate auto-dispose) on every injected signal that reaches them, with catalogue_planet_at_period DISABLED (in memory only), and again ENABLED for comparison.
3. Report in scratchpad/item100/TIER2.md + CODE_STATUS: how many injected planets reach each closer; how many each would close, BY NAME (host star + injected P/depth/duration), with the deciding test and its margin; the close rate per path with a Wilson 95% interval; and whether closures cluster (long duration vs density ceiling, deep, low SNR, active hosts). Say plainly if any part was could-not-run.
4. Nothing changes about 78c: it stays PAUSED for all classes, accepting nothing. Any proposed fix comes back as a BRIEF (no build) with its cost in real activity false positives that would then be missed.
Memory/CPU: the loop is stopped, so the Mini is free; keep memory pressure green and stop if it turns yellow.

## 2026-12-21 13:45 PT — RN 100 TIER 2 RESULT (posted 12-17 16:03) — RULED — Dipper analyst (Matt can reverse)
Read: F closes 1/141 injected planets (0.7%), B closes 7/172 (4.1%, Wilson 2.0–8.2%), guard OFF = ON. All 7 B closures are long-period (P > 92 d) with 2–9 transits — Dipper's own target class. Third path: pixelvet.classify would write off-target FP on 31/172 (18%), but its TESScut injection model is NOT validated (real TOI-4600 b reads on-target). One host only.
1. 78c stays PAUSED for ALL classes, including off-target/blend (the classify path is exactly the unvalidated one). Accept nothing. Dry runs continue.
2. BRIEF (no build), ITEM 73 in NEXT_BRIEF: (i) a few-transit safeguard for B (and F): an activity closure on a signal with < 10 transits and P > 90 d must ESCALATE, not auto-close. Measure the cost on today's held pile and on the truth arm: how many current auto-closed-pending rows would move to escalate, and how many truth-arm planets it would have saved. (ii) Validate the pixel-injection model before classify's off-target closures are trusted: compare injected vs REAL transit centroid offsets on >= 5 hosts with known planets (Kepler TPFs and TESScut), and say whether the 2.1 px vs 0.3 px gap is the model or the stamps. (iii) Widen the injection set to >= 3 more hosts, including at least one active (spotted) star, so "active host" clustering can be measured.
3. The ladder (item 72) does not start until 2(i) is built, deployed under RN 83, and a tier-2 re-run on the wider set closes zero planets with P > 90 d.

## 2026-12-21 13:45 PT — ITEM 69 (e) — where the Gaia credit goes — RULED (a), Code's recommendation — Dipper analyst
Add a "Data credit" section to packaging.write_methods quoting the Gaia licence (CC BY-NC 3.0 IGO) and the DR3/DR4 credit text VERBATIM from scratchpad/item69/gaia_credit_verbatim.md. Ship it in the NEXT RN 83 deploy (do not schedule a deploy for it alone). Dipper is non-commercial research, so the licence fits; nothing from Gaia goes to Dipper Sky (it receives {ra, dec} from Kepler/K2/TESS coordinates only).

## 2026-12-21 13:45 PT — ITEM 69 (d) — DR3→DR4 blend dry run — RULED: run it — Dipper analyst
It never ran (every cap window since 12-11 went to deploys or stops). Run it in the next daily-cap wait that has no deploy scheduled; post the start ≥ 30 min ahead (Beacon notice). Read-only; writes scratchpad/item69/blend_dr3_dr4.csv only. If ESA returns 503 "overloaded", pause 10 min and continue; a 429 stops the pass.

## 2026-12-21 13:28 PT — KIC 5351250 / RN 97 / MAST_NOTE — Matt ruled (relayed by the Dipper analyst)
Matt, verbatim: "keep 5351250, write 97, send note"
1. KIC 5351250 (item 69 (c), by name): KEEP the verdict (fp-resolved, on-target rotational activity). Record on its panel/notes that Gaia DR4 vari_planetary_transit's 7.6057 d signal is read as the known 7.3819 d planet (3.0% off), not the 45-h residual our verdict closed with the known planets masked. No verdict moves.
2. RN 97 group (i) (the 16) + KIC 8364115: WRITE the refreshed Gaia stage 2 as measured (numbers only; verdicts unchanged, as the pixel re-look found all 17 on-target / inconclusive). Same safeguards as group (ii): between batches, refuse any record changed since the dry run, gate key must stay 36d8c5365648. Report counts in CODE_STATUS.
3. MAST_NOTE.md: Matt sends it himself from his own email (Code and the analysts never contact anyone). Code: after Matt confirms it is sent, rename the draft to MAST_NOTE_2026-12-17_SENT.md and note the date in CODE_STATUS; do not send anything.

## 2026-12-21 13:33 PT — 78c PARTIAL RESTART — Matt ruled (relayed and specified by the Dipper analyst)
Matt, verbatim: "partial 78c yes"
Basis: RN 100 tier 2 — 0 of 107 injected planets with >= 10 transits were closed by either closer (all 8 closures had 2–9 transits).
1. 78c may ACCEPT only rows that meet ALL of: (a) mechanism is ON-TARGET ACTIVITY from F (pixelvet.activity_auto_disposition) or B (workup.aggregate auto-dispose); (b) the signal has >= 10 transits/dips in the data searched; (c) pixel classification is ON-TARGET (not off-target, not blend, not inconclusive); (d) catalogue_planet_at_period finds no planet (guard stays ON); (e) no monotonic flag, no archive identity contradiction, no integrity-list entry; (f) not on the Gaia/identity watch list unless its standing 78c test already cleared it.
2. Everything else stays HELD: < 10 transits (any period), off-target/blend/classify closures, MARGINAL, any 'could-not-run' stage that bears on the decision.
3. COUNT FIRST: run the dry run with this filter and post in CODE_STATUS: rows that qualify (by campaign and class), rows still held, and 20 named examples of each. Wait one check-in (≥ 30 min) so the analyst can object, then accept, between batches only, refusing any row changed since the count. Gate key must stay 36d8c5365648.
4. After it runs, the same filter applies to new batches automatically (78c's usual between-batch step). Any monotonic event or an accepted row later contradicted by an archive goes to Matt by name.

## 2026-12-21 13:40 PT — direction from Matt (relayed): earned auto-closure through archive cross-reference
Matt, verbatim: "lets keep pressing with getting the engine good enough to auto close most findings, especially if they can be cross referenced with already known data in archive that exist. i see it as verifying integrity if we're classifying knowns correctly"
→ ITEM 74 in NEXT_BRIEF (brief first, nothing built).

## 2026-12-21 13:55 PT — 78c PARTIAL RESTART AMENDED → COUNT ONLY — Matt ruled (13:42, supersedes the 13:33 entry's accept step)
Matt, verbatim (13:42): "78c stays paused until I rule by name."
1. 78c ACCEPTS NOTHING. The 13:33 filter stays defined but is used for COUNTING ONLY until Matt rules by name.
2. The guard below REPLACES the 13:33 filter's transit test (b).

## 2026-12-21 13:55 PT — RN 100 GUARDED CLOSER + FRESH INJECTION RE-TEST — Matt asked for it (13:42); specified by the Dipper analyst
Matt, verbatim: "Propose a guard: the closer never auto-closes a signal in the region where it missed (long period or few transits; you set the exact thresholds from the data). Those stay held." and "Specify a fresh injection run (new planted planets, not the 250 already used) to test the guarded closer, with the pass bar stated before it runs."
A. CONFIRM FIRST (from TIER2.md / tier2_s*.jsonl, post in CODE_STATUS): for each of the 8 closures (F trial 68; B trials 33, 119, 122, 192, 244, 270, 279) give P, n_transits in the searched data, depth, duration/ceiling. State explicitly whether ANY closure had P <= 92 d or >= 10 transits, and the n_transits and P range of the 107 with >= 10 transits.
B. THE GUARD (both closers F and B; in memory for the re-test, no deploy yet): never auto-close when n_transits < 12 OR P > 80 d — the signal stays held/escalated. Margins: the shortest-period closure was 116 d and the most transits 9 (from 12-17 status); 80 d / 12 transits leave ~30% headroom. If (A) shows a closure nearer the edge, move the thresholds to keep >= 25% headroom and say so. The pixelvet.classify off-target path is NOT covered by this guard and stays fully held (unvalidated injection model).
C. FRESH INJECTION RE-TEST, PRE-REGISTERED: before running, write scratchpad/item100/PREREG_TIER3.md with the grid, seeds, hosts and pass bar, commit it, and post its commit hash in CODE_STATUS; then run. Offline, cached data, read-only, in a cap window, after the DR4 blend dry run or before it, whichever window comes first.
   - Hosts: >= 6, none of them TOI-4600: >= 2 k2-orphan stars and >= 2 tess-mdwarf stars from the held pile's campaigns (cached light curves + stamps), >= 1 Kepler host, and >= 1 visibly ACTIVE (spotted) star. Use stars whose own real signals are masked, like inject.build_base.
   - Planets: NEW seeds (never used before; record them). >= 400 injections INSIDE the allowed region (P 1–80 d, >= 12 transits), spread log-uniform in P, depth 0.1–2%, duration 0.5–1.5x the density ceiling; plus >= 100 inside the guarded region (P 80–700 d or < 12 transits) to prove the guard holds them.
   - PASS BAR (set now, before running): (1) the guarded closers close 0 injected planets in the allowed region — with >= 400 trials that bounds the miss rate below ~0.95% (Wilson 95% upper); (2) 100% of guarded-region injections stay held (0 auto-closed); (3) 0 could-not-run stages on the decisive fields, else the run is incomplete, not passed. Any single closure in the allowed region = FAIL; report it by name and stop.
D. COUNT ON THE HELD PILE (read-only, now, not waiting for C): of the current held rows (459 at the last dry66), how many the guarded closer WOULD be allowed to act on (activity, F/B, on-target pixels, guard passed, no flags) vs kept held, split by campaign and by reason held; 20 named examples each side.
E. Report A, D now; C when it has run. No accept, no deploy of the guard, no verdict change until Matt rules by name.

## 2026-12-21 13:50 PT — ITEM 75: the "neighbour's light" check (pixelvet.classify off-target) — Matt ruled (relayed by the Dipper analyst)
Matt, verbatim: "queue the fix for the third check, the one that would label 18% of planted planets as "light from a neighbouring star". Run it behind the guarded-closer re-test, not ahead of it." … "Until I rule by name, this check closes nothing; everything it touches stays held." … "Usual rules: any deploy under RN 83, gate key must stay 36d8c5365648."
Specified in NEXT_BRIEF ITEM 75. It supersedes ITEM 73 (ii) (same question, now with Matt's steps). Order: guarded-closer re-test (RN 100, 13:55 entry) first, then ITEM 75; the item 69 (d) Gaia dry run may share a cap window with either.

## 2026-12-21 18:15 PT — RN 111 — RULED (a), Code's recommendation — Dipper analyst (wakeup; Matt can reverse)
Leave activity hosts' own families unmasked; mask only families on stars with no activity verdict (H6's 588 d event). Score pass bars 1 and 2 on closures of the INJECTED signal (closed BLS period alias-matches the injected P, or the injected family is the one closed). Report SEPARATELY, by name, every trial where the star was closed on its own activity while the injected planet was a candidate: the "planet lost on an active star" rate. That is a real cost and goes to Matt with the result; it is not counted as a pass.
Also, from (A): tier 2 never tested the 49–80 d band. In amendment A2 require >= 100 of the allowed-zone injections at P 49–80 d (on the Kepler host and any host with enough baseline for >= 12 transits there); if no host can give >= 12 transits at those periods, say so in the pre-registration and the result is reported as "untested above P_max", with the guard's 80 d edge lowered to the highest P actually tested until it is.
Commit A2 to PREREG_TIER3.md and post the hash BEFORE building the plan.

## 2026-12-21 18:15 PT — RN 100 (D) readings — CONFIRMED — Dipper analyst
(c) "ON-TARGET / INCONCLUSIVE" (pixelvet's own not-off-target label) counts as on-target for this filter. (e) applies to EVERY integrity list, including the blue stale_archive_stages list: a stale archive stage is a missing witness, so those rows stay held. Count stands at 35 qualifying / 424 held (count only; 78c accepts nothing until Matt rules by name). (f) read as written (68(d)/RN 97 Gaia hold + identity contradictions).
Backlog step that can unlock the 75 stale-archive rows honestly: when SIMBAD/archives answer again, re-run the stale archive stages on held rows (read-only re-query, refresh only the stale stage, same per-record refuse-if-changed guard), in a cap window after 69 (d) and tier 3. Report how many leave the stale list.

## 2026-12-21 18:15 PT — RN 112 — RULED (a) at the next RN 83 deploy, (b) until then — Dipper analyst
Persist the rotation index (small surveyloop.py change + test), shipped with the next RN 83 deploy beside 69 (e); gate key must stay 36d8c5365648. Until then time Code-placed stops so a restart follows a k2-orphan batch where possible, and post the per-campaign tally daily in CODE_STATUS.

## 2026-12-21 18:15 PT — KIC 5351250 note renderer — RULED: no — Dipper analyst
The note stays in the record only. No dipper/ change for one fp-resolved star; revisit only if notes on fp-resolved stars become common.

## 2026-12-22 15:50 PT — ITEM 76 (BRIEF_item76.md) — RULED A + D, Code's recommendation — Dipper analyst (Matt can reverse)
1. ORDER, because the d-candidates test budget (1,200,000 B, tests/test_fh_board.py:297) is 12,959 B away and the next batch likely crosses it:
   a. FIRST, at the earliest safe point (a Code-placed stop at the end of the current k2-orphan batch, or earlier if the selection is still running and no batch is in flight): ship the already-queued item69e + item112 deploy under RN 83 WHILE d-candidates still passes. If the next batch has already pushed d-candidates over 1,200,000 B before that deploy runs, do NOT edit the budget on your own: include D in the same deploy (it brings d-candidates back under) and say so.
   b. THEN A + D in one RN 83 deploy: A = lazy-load Record health (d-gaps) through the existing FH item 5 LAZY_SECTIONS route; D = dictionary-encode the candidates blob as RN 109 (b) did for d-sky. Lossless; a test proves the decoded rows equal the unencoded rows, row for row and column for column; the lazy section must show the same rows when opened. Private page only (public has no d-gaps). Report page / d-gaps / d-candidates sizes before and after.
2. Gate key must stay 36d8c5365648; any rollback is reported with its reason and the loop resumes.
3. B and C are not approved now.

## 2026-12-22 15:50 PT — RN 100 TIER 3 — WINDOW CHANGE — Dipper analyst
Cap waits are rare now (selection takes 1–4 h per batch, so 6/6 is seldom reached before midnight). Do not keep waiting for one. Run the tier-3 re-test in a CODE-PLACED STOP WINDOW right after the item 76 / item69e+112 deploys (same stop, if memory allows), with the loop resuming when it finishes. First post an estimate of its run time; if it is over 6 h, split it into two windows at a clean trial boundary. Item 69 (d) and item 74 remain for a later window, after tier 3. The pass bar and scoring are unchanged (PREREG_TIER3.md with A1 + A2).

## 2026-12-22 15:50 PT — candidates drawer breakdown for Matt — Dipper analyst
Matt sees ~2,072 "candidates" on the dashboard. In CODE_STATUS, post one plain table: the candidates drawer's rows by state (open / auto-resolved activity / auto-closed-pending (held by 78c) / known recovered / other), by campaign, with today's numbers, and which of those the current gates will act on (tier-3 → 78c guarded closer; item 74 cross-reference; item 75) and which need a person. Read-only.

## 2026-12-22 18:10 PT — RN 113 — RULED (a), DONE — Dipper analyst (my error)
My 12-21 ITEM 74 / ITEM 75 sub-lists in NEXT_BRIEF.md started at column 0, so test_fg_board read them as duplicate queue items. Fixed now: the 11 sub-point lines (254–258, 261, 266–270) are indented by two spaces; no other text changed. From now on every analyst sub-list in NEXT_BRIEF is indented or lettered.
Code: after queuesync brings this down, re-run test_fg_board alone to confirm, then re-run deploy69e112 at the next Code-placed stop, then A + D, then tier 3 in the same or the next stop window (15:50 ruling order unchanged). If d-candidates has crossed 1,200,000 B by then, ship D together with 69e + 112 as the 15:50 ruling allows.

## 2026-12-23 08:15 PT — RN 114 — RULED (a) + (b) now; (c) after (b) — Dipper analyst (Matt can reverse; 78c remains his by name)
(a) Record RN 100 tier 3 as FAILED under the pre-registration (bar 1: B closed injected trial 38, EPIC 246297772, P 2.5045 d, 30 transits, on its duration vote 7.68 vs 1.5 from a 15.7 h merged duration against a 2.58 h injected box). The n >= 12 / P <= 80 d guard does not protect B's duration vote. The guarded closer is NOT cleared; 78c accepts nothing.
(b) Read-only diagnosis of trial 38 (scratchpad, in-memory replay): which events/samples the post-merge duration joined (injected epochs only, or the host's own activity / flatten residue / gaps), which merge rule did it, and whether the same rule fires on the other 12 candidacy trials and on REAL held rows. Deliver BRIEF_item77.md with a FAIL-FIRST test (fails today on trial 38's replay, passes with the proposed fix) and the fix's cost: how many current held activity rows would no longer close on duration. Also say whether F has any analogous merged-duration path.
(c) After (b): run the remaining 502 trials as a MEASUREMENT under a dated amendment A3 labelled NOT-A-PASS (per host and P: how often F and B close an injected planet), with the fix NOT applied, so we know the true size of the problem across all 6 hosts; then a fresh pre-registration (new seeds) for the fixed closer.
Reminder (15:50 12-22): the candidates-drawer breakdown table for Matt is still owed in CODE_STATUS; post it in this window.

## 2026-12-23 08:16 PT — RN 114 / ITEM 77 design principles — Matt ruled (relayed and specified by the Dipper analyst)
Matt, verbatim: "Yep let's dialing the gate because the engine should not be mixing dips with spots, and a short period transit that happens multiple times should not be dismissed. There's a Kepler object I was just reading about that had a 2.6 hr dip ever 190 days and most instrument tests missed it but, in fact, it was a planet transit"
The ITEM 77 fix (from RN 114 (b)'s diagnosis) must meet both of Matt's rules, as written requirements:
1. NO MIXING DIPS WITH SPOTS: a transit's duration is measured on the events of ONE ephemeris (per-event box/trapezoid fit, or the folded profile of in-family events), never on a merged span that joins an event to neighbouring non-family structure (spot modulation, flatten residue, gaps). If a merge would change the duration by more than ~1.5× over the per-event fit, the merged value is discarded and the vote is not-discriminating, not supports-activity.
2. A REPEATING SHORT-PERIOD TRANSIT IS NOT DISMISSED ON DURATION ALONE: when a family has >= 12 events on a consistent ephemeris, no single vote (duration or any other) may auto-close it; closing needs at least two independent activity indicators that each discriminate (e.g. a rotation/phase correlation of the dips with the spot cycle, depth variability beyond noise, shape/asymmetry), else ESCALATE.
3. Long-period, few-transit signals (the case Matt describes: ~2.6 h dips every ~190 d) stay held by the 13:55 guard (P > 80 d or < 12 transits never auto-close) — unchanged, and they go to a person.
4. FAIL-FIRST TESTS: (i) trial 38's replay must close under today's code and not close with the fix; (ii) a synthetic two-dip/three-dip long-period case like Matt's must never auto-close; (iii) the fix must still close at least the clear real activity rows the brief names (state the count it would no longer close).
5. Then a FRESH pre-registration (new seeds, same 6 hosts + the 502-trial measurement from RN 114 (c)) with bar 1 unchanged: zero injected planets closed in the allowed region.
Analyst follow-up: Matt is asked for the name of that Kepler object so it can be added to the truth arm as a known-answer case.

## 2026-12-23 08:18 PT — correction to the 08:16 entry — Matt (relayed)
Matt, verbatim: "Sorry, a 5 hr dip"
Matt's example is a ~5 h dip every ~190 d (not 2.6 h). In point 3 read "~5 h dips every ~190 d"; the synthetic fail-first case in 4(ii) uses a ~5 h duration at P ~190 d with 2–3 dips. Nothing else changes.

## 2026-12-23 16:40 PT — RN 115 (BRIEF_item77 revision 2) — RULED — Dipper analyst (Matt can reverse; 78c stays his by name and accepts nothing)
1'. Deviations from Matt's 08:16 wording:
   a. Per-event span measured WITHOUT chaining (instead of a box/trapezoid fit): ACCEPTED. It measures each dip on its own, which is what rule 1 asks.
   b. Duration and rotation counted as TWO indicators although they share an input: NOT accepted as stated. They count as two only if the rotation test uses no duration/span/merge output (event times vs the rotation period only). If rotation reads anything derived from the per-event spans or the merge, the pair counts as ONE. Code states the shared input in the brief and applies this in the code before deploy.
   c. A decisive flare-artifact alone no longer closes a family of >= 12 events: ACCEPTED (it is stricter, in the safe direction).
1''. ORDER, as Code recommends: (c) the 502-trial NOT-A-PASS measurement on main first (A3), then revision 2 in ONE RN 83 window with the truth-gate re-run, then the fresh pre-registration including the ITEM 78/79 named cases and planet twins.
3. TRUTH KEY CHANGE (36d8c5365648 → 28b88ebf4d3c): ACCEPTABLE in that window ONLY IF the gate re-run reproduces every one of the 192 truth stars' outcomes exactly (0 differences). Any difference is listed by name, the deploy rolls back, and it goes to Matt (monotonicity rule). The suite must be 0 failed on main after the re-run, or roll back, as RN 83 says. From then on the rulings' "gate key must stay" refers to the new key.
2. RE-RUN POLICY after the v6 bump: Code's recommendation — re-run the 225 battery-held rows AND the 117 F rows with >= 12 events, between batches, under RN 85 pacing. Others stay stale-flagged until touched. Report new escalations by name.
4. WINDOWS for (c): may use item 52's pause-cycle budget, at most ONE cycle per day for (c), so one stays free for a MAST pause. Post each window's start >= 30 min ahead (Beacon notice).
1'''. YES, open ITEM 80 "an active host buries a long-period planet" (Matt's own ~5 h / ~190 d case closes on 1 of 4 active-host trials even with the fix, because the closer judges the star's activity family and never sees the planet). Brief first, nothing built: how to detect isolated dips inconsistent with the host's activity period (a residual search after removing the activity family; duration/shape vs the activity events) and hold the star instead of closing it. Matt is told by name today.

## 2026-12-23 18:10 PT — RN 116 — RULED — Dipper analyst (wakeup; Matt can reverse; 78c stays his by name)
Item 77 rev 2.1 (duration + rotation = ONE indicator): no objection. It is the deploy candidate for the RN 83 window after (c), under the 16:40 truth-key conditions (192/192 identical or roll back).
1. ITEM 80 "rotation-recurrence excess" check: BUILD it after item 77 deploys. It can only ADD holds, never close anything, so partial coverage is safe and worth having now. Record its H5 miss (2 of 2) as a KNOWN GAP in the brief and on the dashboard notes; keep working on H5 in parallel (e.g. a longer-baseline reference, or comparing against the median of several rotation-offset windows) — that rework comes back as its own brief.
2. UNJUDGEABLE ROWS (≈39%): the check ABSTAINS for the closure itself (Code's recommendation), BUT every abstained row is tagged item80-unjudged and is NOT eligible for any 78c acceptance (guarded or otherwise) until it can be judged or Matt rules by name. Report abstain counts per batch.
3. THRESHOLD: calibrate z on (c)'s 502 measurement trials (per-host activity noise from W1/W2), state the chosen z and the planted-planet hold rate / false-hold rate in the brief, then TEST it on the fresh pre-registration's new seeds (held out). The calibration set may not be the test set.

## 2026-12-24 08:15 PT — W1 measurement read (A3, NOT-A-PASS) — RULED — Dipper analyst (Matt by name for 78c)
Read: on the two TESS M-dwarf hosts, the closers closed the STAR on its own activity while a planted planet was present in 62/70 + 19/20 (H3) and 70/70 + 19/20 (H4) trials; the guarded closers also closed the injected planet itself 6 times on H3 in the allowed region (main, no fix). The K2 hosts H1/H2 showed 0 and 0. So on active TESS M dwarfs, an activity closure currently says almost nothing about whether a planet is there. This is item 80's failure at full scale, not an edge case.
1. TESS-MDWARF ACTIVITY CLOSURES ARE NOT TRUSTWORTHY YET: no tess-mdwarf activity closure (F or B, guarded or not) may be accepted by 78c or any later ladder step until item 80's check (or its rework) is shown, on a fresh pre-registration, to hold >= 95% of planted planets on the active TESS hosts with zero injected-planet closures. This holds regardless of item 77's deploy.
2. ITEM 80 PRIORITY: after item 77 deploys, item 80 is next, and its rework must target the TESS active hosts (H3/H4 types) as well as H5. Calibrate on W1+W2; test on fresh seeds.
3. The survey itself continues on both campaigns (light curves and candidates are kept; only closures are untrusted).
4. Matt is told by name today.

## 2026-12-24 18:10 PT — after ITEM 77 rev 2.1 deploy (5c626285e) — RULED — Dipper analyst (Matt can reverse)
1. Accepted: the deploy met RN 115's condition (192/192 compared, 0 differences). The truth key is now 54758e44191b (not the 28b88ebf4d3c predicted from rev 2, since rev 2.1 changed the files); from now on every "gate key must stay" refers to 54758e44191b.
2. TIER3_MEASURE says F closed the active stars "on the merged-duration ceiling vote" — exactly what rev 2.1's rule 1 now declines. Before building item 80, re-score the 540 calibration records with the DEPLOYED closers (in-memory replay, read-only, cached data, Code-placed window or cap wait): planet-lost-on-active-star per host and guarded injected-planet closures, rev 2.1 vs main. This sizes what item 80 still has to fix. Calibration only; the pass test stays on fresh seeds.
3. Order for the next windows: (a) the RN 115 re-run of the B rows + the 117 F rows (bulk writes, Code-placed stop, 12-25 or later, posted ahead); (b) the 540-record re-score above (can share the window if memory allows); (c) item 80 per amendments A–C; (d) the fresh pre-registration with the item 78/79 cases. 78c stays paused; no tess-mdwarf activity closure is accepted (12-24 08:15).

## 2026-12-25 08:10 PT — RN 118 — RULED (iii), Code's recommendation — Dipper analyst (Matt can reverse)
1. (ii) first: replay all 378 rows read-only in memory (sockets blocked, cache only, 0 writes to results/), at RN 85 pacing between batches; write one report naming every row that would move (close → escalate/open) and every CLASS change (e.g. activity → blend), with the deciding votes.
2. Then (i) on the MOVERS ONLY via rederive.py (withdraw_verdict → vet → workup, reason key 'item77-rev21'), in a Code-placed stop window, posted ahead; old verdicts kept in verdict_history; nothing deleted. Rows that still close keep their verdict, stale-flagged.
3. Monotonicity: every close → open movement is the safe direction and may be written; any CLASS change, or any open → closed movement (should be none), is NOT written and goes to Matt by name.
4. Gate key 54758e44191b before and after; 78c stays count-only; no tess-mdwarf activity closure is accepted (12-24 08:15).

## 2026-12-25 08:10 PT — RN 119 — RULED (a) + (b)(i) now, and the (b)(iii) BRIEF now — Dipper analyst
(a) Tally reads 'tess 0 (+N RN 99 skips)': skipped turns are not owed; no make-up batches.
(b)(i) Leave the TIC query alone; no probing, no retries (ii is not approved).
(b)(iii) Write the local-TIC-cache brief NOW (BRIEF_item81.md, nothing built): cache the ~8,500-row cool-dwarf candidate table locally, refresh it on a successful query at most once a day, record the cache date in each batch's provenance, and say how selection results would differ from a live query (a stale cache must never add stars a live query would reject). It cuts Dipper's load on the slowest MAST endpoint, which helps MAST too. Build only after a ruling.

## 2026-12-25 18:10 PT — RN 120 (item 81, local TIC cool-dwarf cache) — RULED 1–4 as Code recommends — Dipper analyst (Matt can reverse)
1. Build as designed (dated snapshot in data/catalogues/ with PROVENANCE; live query at most once a day and the live answer always wins; exclusion list stays live; re-filter on read; refuse a narrower snapshot; cache date in every batch's provenance). Deploy under RN 83; truth key 54758e44191b must not change (targets is not fingerprinted — if it does change, STOP and hold).
2. Age ceiling 30 days: an older snapshot is not used; the turn is skipped as today.
3. Bootstrap (i): wait for the first live success; no probe.
4. Window 12-26 or later, after RN 118 step 2 and RN 117 part 1, within item 52's two cycles a day.

## 2026-12-25 18:10 PT — RN 118 step 1 read — Dipper analyst
Noted: F's fast path now closes 0 of 126 large families (rev 2.1 counts duration + rotation as one indicator), so every large tess-mdwarf family goes to the battery. That is the intended, safer behaviour. Step 2 (the 137 movers, close → escalate, --hold-class-change) proceeds as posted. The 14 CLASS-CHANGE rows (activity → flare-artifact) go to Matt by name; analyst recommendation to Matt: write neither verdict for them — leave each star OPEN/held, since tess-mdwarf closures are untrusted until item 80 passes — but that is Matt's call.

## 2026-12-26 09:03 PT — RN 118 CLASS-CHANGE (the 14 tess-mdwarf rows, activity → flare-artifact) — Matt ruled (relayed by the Dipper analyst)
Matt, verbatim: "14 hold"
For each of the 14 (TIC 269077806, 416538839, 342888849, 371422484, 165599288, 95077478, 405461329, 415508270, 177990792, 299697182, 197598732, 114851071, 272349442, 350497593): write NEITHER the new flare-artifact verdict NOR keep the activity auto-close as a pending closure. Withdraw the stored activity verdict (withdraw_verdict, kept in verdict_history, reason key 'item77-rev21-hold') and leave the star OPEN, flagged "class-change hold, Matt 12-26 — until item 80 passes on active TESS hosts". Do it in the RN 118 step 2 window with the 137 movers (same driver, same safeguards: per-record refuse-if-changed, key 54758e44191b before and after). Report the 14 by name when done. No other verdict moves.

## 2026-12-26 12:56 PT — ITEM 80 BUILD STARTS NOW (branch only) — Matt ruled (relayed and specified by the Dipper analyst)
Matt, verbatim: "MAST is down and the loop is stopped, so use the time. Start the ITEM 80 build now on a branch, per BRIEF_item80.md and your amendments A-C (12-24): offline, cached data only, nothing deployed, nothing written to results/. Calibrate on W1+W2 and the RN 117 re-score as it lands; the pass test stays on fresh seeds with the bar fixed before it runs. Mini #1 is memory-tight while the re-score shards run (pressure hit level 2 at 12:45): keep the build to one light process, or sequence it after the shards. 78c stays count-only until I rule by name."
Spec in NEXT_BRIEF ITEM 80 BUILD (12-26). The pass bar below is fixed NOW, before any test run; Code copies it verbatim into PREREG_ITEM80.md and commits it (hash in CODE_STATUS) before generating the test seeds.

## 2026-12-26 18:10 PT — RN 121 — RULED (a) HOLD, with (c) measured beside it — Dipper analyst (Matt can reverse)
A family that survives step 2 but has only two events (cannot be timing-tested) HOLDS the star with status untestable-pair; its predicted windows go into the prediction ledger so the next covering data settles it (hit / miss / no coverage). Holding is the planet-safe, reversible direction, and (b) cannot meet the pre-registered bar. At calibration also measure (c) (the pair must beat the star's own random-window depth distribution, p_rand <= a calibrated level) and report, per host, the planted-hold and false-hold rates for (a) and (c) side by side in BRIEF_item80.md before any test seed is drawn. If (a)'s false-hold rate threatens the 25% cost bar, bring (c) back as its own RN; do not switch on your own. 78c stays count-only.

## 2026-12-26 18:10 PT — RN 122 — RULED (A), Code's recommendation — Dipper analyst
The survey resumes first when RN 117 part 2 ends, after the two clean MAST probes as already ruled (start posted >= 30 min ahead). Calibration then runs as ONE nice-19 process beside the survey (~20 h), pausing itself at memory pressure 2 (the survey is never the one paused). The cheap hosts H1/H2/H6 may go first inside that one process. Thresholds and per-host rates go to Matt before any test seed is drawn (12:56 order). PREREG_ITEM80.md (f507e7850) stands as committed.

## 2026-12-27 08:10 PT — RN 123 — RULED (i) as the bar, with a small (ii) reported beside it — Dipper analyst (Matt can reverse)
1. Bar 5's ">= 100 planet-free baselines of the same hosts" = BLOCK-PERMUTATION baselines of each host's own light curve, as Code describes: blocks = sectors/quarters (or ~10 d blocks for H1/H2), seeded permutation, each block time-reversed with probability 1/2, re-laid with the host's median inter-block gap. Threshold unchanged (false-hold rate <= 25%).
2. Seam guard: a "family" any of whose events fall within one transit duration of a block seam is reported separately and NOT counted as a false hold or a pass (seams can manufacture or split dips). State the seam-family count per host.
3. Write this as a DATED AMENDMENT to PREREG_ITEM80.md (construction, seed rule, seam guard) and commit it, hash in CODE_STATUS, BEFORE any test seed is drawn — the threshold text itself is not changed.
4. (ii), reported only, not a bar: at test time also run >= 30 activity-closed tess-mdwarf stars not used anywhere in calibration, so we see whether the false-hold rate generalises beyond the hosts.
5. Calibration at 30 per host inside the one nice-19 process (RN 122 (A)). The test's window plan comes later as its own post.

## 2026-12-27 11:30 PT — AWS OPEN DATA SWITCH (ITEM 82) — Matt ruled; staging, gate-key condition and stop rules by the Dipper analyst
Matt, verbatim (10:11 PT 12-27, relayed by the systems analyst 10:14): "Switch to the Amazon server, that seems like the saving grace to all these download failures"
The decision to switch is Matt's. Staging and conditions are in NEXT_BRIEF ITEM 82. Item 80 has priority for CPU and windows; this must not delay it.
GATE-KEY CONDITION for every ITEM 82 deploy (data.py is in the truth path; current key 54758e44191b):
  a. A new key is ACCEPTABLE only if the deploy's truth-gate run reproduces all 192 truth stars' outcomes exactly (0 differences), run with the network DISABLED (proves the gate reads only cached data and does not depend on AWS or MAST). Any difference: listed by name, the deploy rolls back, and it goes to Matt.
  b. Before the deploy, a read-only cross-check: fetch >= 20 truth-arm stars' files from AWS (Kepler and K2 for stage A; TESS for stage B), compare to the cached copies on CONTENT and VERSION (per-HDU data, PROCVER / DATA_REL / FILEVER). Every version difference is reported by name; none of those fetched files is used in the gate or written into results/.
  c. Suite 0 failed on main after the gate, else roll back (RN 83). After a clean deploy every "gate key must stay" refers to the new key.
MAST STOP RULES once this is in:
  a. RN 85 / RN 66 STAY for MAST and apply per source: an error row from the AWS route counts against the AWS route, a MAST error row against MAST. RN 66's one 15-min retry and RN 85's stop-for-the-day stay unchanged for MAST.
  b. NEW for AWS: any 403, 429, 503 or SlowDown from the bucket stops the AWS route for the rest of the day (no retry around it, never a faster pace). Files then come from MAST at the normal MAST pace; a fallback must never raise MAST load above today's pacing. Two AWS stops in 7 days → report to the analyst.
  c. RN 99 / RN 110 (selection's TIC catalogue query, timeouts skip the turn) STAY: selection still uses MAST Catalogs until item 81's local TIC cache is deployed.
  d. The MAST probe rule before a resume stays for MAST-dependent work; an AWS-only batch may run while MAST is down only after stage B is deployed and the batch needs no MAST call (selection from item 81's cache, files and lookups from AWS) — Code states that per batch.

## 2026-12-27 18:10 PT — RN 124 — RULED (1), with conditions — Dipper analyst (per Matt's standing "per your recommendations"; within his 10:11 switch ruling, which approved replacing the MAST search with a fetched-once lookup)
  a. TESS sector lookup = MAST's own static per-sector bulk scripts (tesscurl_sector_<N>_lc.sh on archive.stsci.edu). Same archive that serves the files, so not a new data provider; RN 104 "no other endpoint" is amended for THIS lookup only (static files, never the search API, never a mirror).
  b. Fetch rules: sequential, one at a time, >= 2 s apart, about 100 files once; refresh at most weekly, on success only (a failed or shorter refresh never narrows the table). Not fetched on any day RN 85 has stopped MAST, and stop on any 403/429/503. One provenance line per script (url, bytes, sha256, time).
  c. Every file name in the table is checked to build a valid AWS key; a TIC or sector not in the table → the normal MAST route (never read as "no data"). A sector newer than the table → MAST route until the next refresh.
  d. Fail-first tests for (b)-(c) plus a 20-star spot check against cached TESS files (sectors and names agree), reported before stage B deploys. tess-point stays NOT approved. Stage B deploys separately from stage A, under the 11:30 gate-key condition.
Matt can reverse.

## 2026-12-28 08:15 PT — RN 125 — RULED (i) — Dipper analyst (per Matt's standing "per your recommendations")
  a. One daily probe for tesscurl_sector_<M+1>_lc.sh at the first TESS lookup of the day, same archive, under RN 124 (b) stop rules (not on an RN 85 stop day; stop on 403/429/503). 200 → every TESS star takes the MAST route until the refresh pulls the new script in; 404 → table current for today; any other answer or no answer → MAST route for the day (never assume current).
  b. Also carry (iii)'s label in provenance ("table through sector M, built <date>"). Fail-first tests for 200 / 404 / error. Matt can reverse.

## 2026-12-28 08:15 PT — RN 126 — RULED (b) in principle, seam-guard part conditional on run 4 — Dipper analyst
  a. Bar 5's false hold = ANY hold the build makes (family OR step-6 recurrence OR untestable pair). Bar 5 exists for review cost; a recurrence hold costs the same review. Ruled now.
  b. The step-6 seam guard as Code worded it is accepted ONLY if run 4 supports it. Before the amendment is committed Code reports per host (H3–H5): step-6 holds; how many the guard would exclude; and a SEAM-FREE CONTROL — step 6 run once on each host's real, unpermuted, unplanted light curve. If the real host itself holds at step 6, its holds are not a seam artefact and the guard must not exclude that host's baselines' holds (that host's bar 5 is then charged as (c)).
  c. The guard may never exclude more than it explains: if it excludes > 50% of a host's step-6 holds, the report says so by host and I re-read before the amendment.
  d. Z_HOLD joins the cuts calibrated before the test, with its W1+W2 planted hold rate beside it (RN 116 (3)). Written as dated PREREG amendment 2, commit hash to me, BEFORE the threshold brief for Matt and before any test seed. No change to the <= 25% threshold. Matt sees all of it in the threshold brief.

## 2026-12-28 18:15 PT — RN 127 details under Matt's (a)+(c) and (b) — Dipper analyst
Matt, verbatim (relayed 15:57 / 15:59): "Pair with a and c" — "Lets queue up b too, do the real work". The choice is Matt's; these are the details he left to me.
  a. SCORE: the star's OWN OBSERVED step-6 max_excess_z (Code's 16:19 correction accepted; the seam-free control cannot exist for a real star). Near-miss band [Z_HOLD − m, Z_HOLD) → step 6 abstains, tag item80-unjudged, never closure-eligible.
  b. MARGIN m: calibrated on a FRESH W1+W2-style planted set (new seeds, same six hosts plus the ≥2 new active TESS M dwarfs if cached; never the test seeds). m_fresh = the smallest m at which no planted trial on any host closes with item 80 silent. Final m = max(m_fresh, 1.57) + 0.5 (safety step). The 24 named H4 trials are a development check only: all 24 must be held at the final m, else report and stop. m is fixed in the amendment before any test seed.
  c. HARMONIC CASE (trial 303): a family the harmonic rule removes (within HARMONIC_TOL of k·P_rot or P_rot/k) that had ≥ 6 events makes the star item80-unjudged, whatever its z. A planet at a rotation harmonic is held, never closed.
  d. SCOPE: a star is OUT of scope when step 6 is scorable and its z is in the band, or by (c). Out-of-scope stars stay held. Quiet stars (fewer than MIN_SCORED dips) stay IN scope for the bars; RN 116 ruling 2 is NOT loosened (they stay unjudged and do not close via item 80); only Matt can change that.
  e. PASS BARS AS AMENDED:
     - bars 2/3: ZERO planted closures over ALL trials, in or out of scope (unjudged counts as held); the ≥ 95% own-family recovery is measured on in-scope trials, with the out-of-scope share reported beside it by host.
     - bar 5: ≤ 25% on in-scope planet-free baselines, counting ANY hold (RN 126 (b)); RN 126's step-6 seam guard applies per my 08:15 conditions: on H3 the real host itself scores 17.67 ≥ Z_HOLD, so H3 is charged with NO seam guard; H4/H5 (4.05 / 4.64) may use the guard only if it excludes ≤ 50% of their step-6 holds.
     - bars 1, 4, 6, 7 unchanged. A new line: if more than half of the active test hosts' stars fall out of scope, the result says so in its first line and goes to Matt before any closure is accepted.
  f. Code writes this as dated PREREG amendment 2 (RN 126 + RN 127 together) and posts the commit hash BEFORE the fresh m calibration is scored and before any test seed. Matt can reverse.

## 2026-12-29 08:15 PT — RN 127 A2.5 detail (h = 1) — RULED: h = 1 stays OUT of the harmonic-unjudge set — Dipper analyst
  a. Accepted as built (familyguard.HARMONIC_UNJUDGE h ∈ {0.5, 2, 3}, 1561265e0). Including h = 1 would unjudge every activity star, since the removed family at P_rot is the activity itself.
  b. The risk is named, not hidden: a planet within HARMONIC_TOL of P_rot itself could be removed with the activity. The fresh set reports, by host, every planted trial within tol of h = 1 and its outcome; any such closure is a bar 2/3 FAIL as for any planted closure (no exception). The fresh-set result is also scored under the h = 1-included set beside it (no re-run). Matt can reverse.

## 2026-12-29 08:15 PT — RN 128 — RULED: both fixes approved (per Matt's standing "per your recommendations") — Dipper analyst
  a. (2) code side: why_searched unchanged; the AWS reason goes in a separate field search.aws_not_used.
  b. (1) test side: check 1 keeps its MAST meaning by forcing the AWS route to decline; a NEW check proves the AWS fetch is bounded by the same induced-hang method (accept-and-stall socket; fetch raises within awssource.TIMEOUT_S). No assertion removed. Fail-first: the new check is shown failing against an unbounded stub before it passes.
  c. Re-deploy: branch full suite 210/210 first, then a Code-placed STOP window posted ≥ 30 min ahead, under the 12-27 11:30 gate-key condition (truth gate network-off 192/192 again on the new key). Item 80's fresh calibration keeps priority; the re-deploy uses a STOP_CALIB pause or waits for the run to end. Matt can reverse.

## 2026-12-29 18:15 PT — SETTLING CHECKS JOIN THE BATTERY (ITEM 83) — Matt's direction; standing rule written by the Dipper analyst
Matt, verbatim (chat 14:24 / 14:28 PT 12-29, relayed 14:33): "i dont need to pop in and say, if there's more we can do, do it, the engine can queue the pixel-level look and know fr sure if what it thinks is true, and learn from it" — "id like some movement and direction on this for both engines" — "if the engine gets something and says I CANT JUST CLOSE THIS BECAUSE THERE'S OTHER TESTS WE CAN RUN ... shouldnt the engine run the tests as part of the battery?"
Matt on pacing (14:30, relayed 14:36), to "new holds first and the backlog in batches": "this is fine"
STANDING RULE (starts now, per Matt's standing "per your recommendations"; he can reverse):
  a. When a star is held and its workup names a further check that would settle it, the engine queues and runs that check itself. No go from Matt is needed to RUN a check.
  b. A check NEVER moves a verdict. Closing a star, moving a graded star, re-enabling a closer: Matt's, by name. The star reaches him with the evidence attached and a plain reading. 78c stays count-only; the item 80 rule for tess-mdwarf activity closures is untouched; FILING HOLD stands.
  c. Only NAMED check kinds run, each with its reading written before it runs, using the code and thresholds as they stand at a recorded commit (no tuning after seeing results). Starting kinds:
     1. PIXEL-LEVEL LOOK (target pixel difference image + centroid): ON-TARGET / OFF-TARGET (names the neighbour) / CANNOT TELL, by pixelvet's existing thresholds. Evidence only: the off-target reading is still unvalidated (item 75).
     2. ARCHIVE CROSS-REFERENCE (item 74, two independent witnesses): KNOWN (both agree on identity and period within 1%) / ONE WITNESS / NOT FOUND.
     3. ODD-EVEN AND SECONDARY: ECLIPSING-BINARY-LIKE (odd/even depths differ ≥ 3σ, or a secondary ≥ 3σ) / CLEAN / CANNOT TELL (too few events).
     4. GAIA NEIGHBOUR DILUTION (item 69 (d) dry-run method): depth still planet-sized after dilution / not / no Gaia match.
     A new kind needs one line from me, with its reading, before it runs.
  d. ORDER AND PACE: new holds first, in the idle time after their own batch. The existing held pile follows at ≤ 25 stars a day, one nice-19 process, paused at pressure level 2. Priority on Mini #1: survey, then item 80, then an item 82 deploy window, then the backlog. Cached data first; any download stays inside the daily caps and archive notices; no new source, host or dependency.
  e. LEARNING: every result is stored on the star (kind, commit, inputs, reading). After Matt rules a star by name it becomes an answer-key row with its witnesses, and each check kind keeps a scorecard: how often its reading agreed with his ruling. Thresholds and bars never change by themselves; the scorecard is the evidence for a later, Matt-ruled step toward earned auto-closing.
  f. REPORTING: each day in CODE_STATUS — queued, run, and readings by kind; and a list "evidence attached, ready for Matt by name".

## 2026-12-30 08:20 PT — ITEM 82 STAGE A DEPLOY ACCEPTED; new truth key e200cc5fc784 — Dipper analyst
  a. Accepted under the 12-27 11:30 condition: truth gate 192/192, 0 differences, 0 errors, 0 network connects on e200cc5fc784; suite 209/209 on main (0c2b98e4e). From now every "gate key must stay" refers to e200cc5fc784.
  b. Reused gate result (deploy82a3): accepted THIS time and as a rule only when all hold: identical fingerprint, no change under dipper/ between the gate and the suite, same window, gate result under 6 h old. Otherwise a fresh gate run.
  c. First AWS batch (k2_survey_v56: 45 fetches, 186 MB, 0 stop lines) noted. Stage B (TESS) keeps its own deploy.

## 2026-12-30 08:20 PT — RN 131 — RULED (a), built with stage B — Dipper analyst
  Sources are derived at read time by joining results/aws_provenance on the star; fix the data.py comment. Conditions: the provenance log is permanent (never rotated or pruned, included in backups), and a test proves a star loaded via AWS shows its sources and versions in the reader. Matt can reverse.

## 2026-12-30 08:20 PT — RN 130 — item 80 fresh calibration read — Dipper analyst
  a. m = 2.07 accepted (m_fresh 1.13; floor 1.57 + 0.5); 0 planted closures on any host; the 24 held. Amendment 3 carries it.
  b. SCOPE = the AS-BUILT reading (out of scope only when the hold IS recurrence-unjudged or harmonic-unjudged). It is the stricter one for bar 2 and does not drop trials the build did judge. Write it into amendment 3 in those words.
  c. Reading 3 (LS rotation period locked onto the planted planet, H3, 9 trials): no change to A2.5 before the test; a named line in the test report for every planted trial where the measured rotation period equals the planted period. Added to (b) work: measure the rotation period with the candidate's in-transit points masked, so a strong planet cannot be read as the rotation.
  d. THE TEST IS NOT DRAWN YET. In-scope own-family recovery (allowed) is H3 49%, H4 90%, H5 71% against bar 2's 95%: safe (nothing closes) but the test would fail as things stand. The bar is NOT lowered. (b) development continues; a fresh calibration after (b) decides when the test seeds are drawn. Reported to Matt today.

## 2026-12-30 08:20 PT — RN 129 — ITEM 83 step 0 — RULED — Dipper analyst (under Matt's 12-29 direction)
  1. Kinds 3 and 4 run on EVERY held star, named or not (stored auto_vetting values first; re-measure only what is missing). YES.
  2. The stacked folded-epoch pixel look on the 169 fold-recovered stars is a NEW kind 5: built on a branch, its reading written first, and validated on known answers (known planets and known off-target eclipsing binaries, ≥ 20 each where the cache allows) before its readings are attached to any star. The 56 "higher cadence" stars: no re-run.
  3. Kind 2 = (i): the item 74 two-witness reading from the stored archive_check; re-query only STALE stages, inside the daily caps and archive notices.
  4. "Held" = all 1,273. Backlog order: Set aside (116) and extra-signal-on-known-host (8) first, then Open candidates (558), then single/two-transit (591).
  5. NEW KIND 6, "MORE DATA, IS THE DIP ON TIME": TESS stars only (same mission), when sectors exist that the record did not use: predict the transit times from the stored ephemeris BEFORE loading, then read KEPT (a ≥ 3σ dip at ≥ 2/3 of the predicted times covered) / MISSED / NO NEW DATA. Built after kinds 2–4, downloads inside the caps.
  6. The unnamed kinds: for "cached raw FITS for raw-truth" (639) and "the F118 folded-signal battery" (169) Code states whether code for them already exists and what it reads; each then needs my line. "Manual eyes" and "literature search" are not engine checks: those stars go on Matt's list with whatever kinds 1–6 found.

## 2026-12-30 18:20 PT — RN 135 / RN 136 (disk floor, cutout rule) — Dipper analyst, inside Matt's 11:13 and 11:16 rulings
Matt, verbatim (11:11): "build a and b now, and then build d for sure, work towards the fix" — (11:12, on scratch and the Kepler pixel files): "sure, if it will streamline things"
  a. SNAPSHOT THINNING: not mine and not Code's (a local backup; deletions are Matt's). Asked of Matt tonight. Without his word the loop resumes by itself when free disk reads over 30 GB (about 10:51 12-31), by kickstart without -k, number posted.
  b. RN 136 choice 1: (i) NOW — the standing rule deletes only what Matt ruled: cutouts of stars closed by automation or resolved, with a stored pixel-triage result, 0 days. Extending it to HELD stars' cutouts ((ii), after 7 days; Code's and my recommendation, since under (i) the cache grows about 7 GB a day) is a wider deletion than Matt ruled: asked of Matt tonight; the policy line stays (i) until he says.
  c. Choice 3: a re-fetch failing on a MAST stop day is accepted (bounded error, already handled).
  d. The three loop tests given a fixed free-disk number, the "next, status, cacheclean" pin, and the RA-wrap / declination fixes: approved (no assertion lost; the floor is still tested with explicit bytes).
  e. Deploy under RN 83 with a FRESH network-off gate (key expected unchanged, e200cc5fc784; any difference rolls back).
  f. RN 135 (c), Kepler pixel files: NOT now. Code's measurement says it streamlines little today (one-time 62.8 GB, Kepler is not what grows). No hand deletion; the measured "could go" table is kept as the set to bring to Matt if disk tightens again. The 192 truth-gate stars' files and every open or held star's files are never in it. Matt is told.

## 2026-12-30 18:20 PT — RN 132 (item 83 kinds 2–4) — RULED — Dipper analyst
  1. The kind text wins: kind 2 at 1% through the existing matcher; kind 3's secondary at 3σ, the reading recording which stored number it read.
  2/6. KIND 3 IS SPLIT. The ODD-EVEN half is NOT stored: on known answers it fires on 8% of confirmed planets at the right period and on 71% of held folds — it is not a binary test as it stands. It becomes kind 3b, to be calibrated on known answers (threshold + a half-period-fold guard) before any reading. The SECONDARY half (kind 3a) may store readings only after its planet side is measured (re-measure on the 73 confirmed truth planets, offline, after item 80's experiment) and I have read the count.
  3. Kind 4 as Code wrote it with its own correction: NO GAIA MATCH / STILL PLANET-SIZED (corrected depth ≤ 3%) / NOT PLANET-SIZED (> 3%) / CANNOT TELL (stale, absent, doubtful match, or a correction over 100%). The 105-arcsec neighbours are listed as evidence only.
  4. settling_checks joins survey._preserve_prior_vetting; the key moves; accepted only under the 12-27 11:30 condition (fresh network-off gate, 192/192, 0 differences).
  5. Kind 2 as built, with: the re-query also runs a stage 3 that never ran (same caps); choices 1, 2 and 4 accepted; choice 3 accepted with one addition — where SIMBAD's and VSX's entries cite the same paper they count as ONE witness, and where that cannot be told the "why" line says the two may not be independent.
  Kinds 2 and 4 may store readings after deploy. Kind 3a waits for (2/6).

## 2026-12-30 18:20 PT — RN 133 — RULED: fix resolve_lines as recommended — Dipper analyst
  Each line follows the vote it describes (withheld-for-a-person; excluded structure; second strong indicator needed; proposal waiting). Fail-first on the four named vote shapes. No vote, outcome or verdict changes; workup.py is fingerprinted, so a new key under the 12-27 11:30 condition. Item 83 step 0's "named check" table is re-read after the fix.

## 2026-12-30 18:20 PT — RN 134 (item 82 stage B) — RULED — Dipper analyst
  1. Mixed-version TESS cache: no action inside stage B; a read-only count of cached TESS files on an older processing than MAST/AWS now serve, by sector, reported separately. No file replaced (the 12-27 re-derivation rule stands). Version difference recorded by name: TIC 153951307 sector 21 (cached spoc-4.0.27 / DATA_REL 29; AWS spoc-5.0.96 / DATA_REL 73).
  2. results/aws_provenance (and the tesscurl script provenance) IS committed with the daily status commits: a named exception to "Code never adds results/", for these logs only.
  3. RN 85 stop day derived from the loop's daily log: confirmed, fail-safe — if the log cannot be read, it is a stop day.
  4. Neighbour-file stars: (a) no verdict moves; (b) build the read-only header-TIC check over ALL cached TESS stars and post the count; (c) TIC 677915855 (open candidate) and TIC 640561900 (closed by automation, awaiting Matt) carry a note naming the brighter neighbour and are not closed, accepted or packaged without it — named to Matt today; (d) selection policy after (b).
  5. The early table fetch (during survey_v44, not after) is noted; no harm (0 MAST error rows). Stage B deploy approved under the 11:30 condition once the suite can pass (disk over the floor).
  DEPLOY ORDER when disk is back, separate commits, survey priority between windows: cutout rule (key unchanged) → stage B → RN 133 fix + item 83 kinds 2/4.

## 2026-12-31 08:20 PT — Matt's two disk rulings recorded; cutout-rule deploy accepted — Dipper analyst
Matt, verbatim (20:14 PT 12-30, relayed 20:16): "Thin the snapshots" — (20:15, relayed 20:19): "removing held stars' cutouts after 7 days yes, isn't this just purging old data?"
  a. Window 1 (standing cutout rule, policy (ii) as Matt ruled; e25786ec9) ACCEPTED: fresh network-off gate 192/192, 0 differences, key e200cc5fc784 unchanged; suite 210/210.
  b. Windows 2 and 3 need no further word from me if they come back clean under the 12-27 11:30 condition: stage B's new key (expected ad70c9414ee8) and window 3's key are accepted on a fresh network-off gate 192/192 with 0 differences and suite 0 failed; anything else rolls back and comes to me (differences to Matt by name).

## 2026-12-31 08:20 PT — RN 137 — RULED (a) — Dipper analyst
  Replace the stage only; block-level fields left as stored; the reasked marker as written; never a stale answer over a stale one; a changed record refused. A re-asked stage 1 that names a binary type on the target is listed BY NAME in the daily report for Matt; no verdict, proposal or close. Pacing (1) as proposed, and never against a host the systems analyst has posted as down or overloaded that day. (2) The whole stage 3 is asked. (3) No reference recording now; the "may not be independent" line stays.

## 2026-12-31 08:20 PT — RN 134 addendum 2 (neighbour-file note) — RULED — Dipper analyst
  (c) As designed: the observation stored on the star (neighbour_file: header TIC, its Tmag, file count, date read); explain and packaging show it first; packaging and the close / accept paths REFUSE such a star without the note. The key moves; it rides window 3 or its own window under the same gate condition. All 8 surveyed stars get the note, the six "nothing found" ones included (their search bounds describe the blended pair).
  (d) Selection: a name whose 2-minute file belongs to another TIC is skipped and logged with the pair; it is not surveyed under the fainter star's name. No existing verdict moves.

## 2026-12-31 08:20 PT — ITEM 83 kinds 3a, 5, 6 — RULED — Dipper analyst
  a. Kind 3a (secondary) does NOT store yet: 8% of confirmed planets fire, half from sibling planets. Code shows both guards on the same 113 stars — (1) no reading where a known or detected second signal predicts a transit at phase 0.5; (2) the battery's bootstrap number only — and I read the counts before any reading is stored.
  b. Kind 5 (stacked pixel look) is built BEFORE kind 6; kind 6's planner rides with it. Its off-target known answers may be made up with PLANTED off-target eclipses (inject.StampInjector), reported in two rows never pooled (the ~10 real, and the planted). Kepler's 113 stars first; the 56 K2 stars after a stamp recipe, with its own validation.

## 2026-12-31 18:15 PT — ITEM 82 STAGE B LIVE; truth key ad70c9414ee8 — Dipper analyst
  Window 2 clean under the 08:20 (b) pre-acceptance: fresh network-off gate 192/192, 0 differences; suite 211/211; main 0f0b78bc4. First TESS batch on the AWS route (survey_v46): 50/50 ok, 249 files, 0 stop or fail lines, next-sector probe 404 (table current). Window 3 (expected key 444920df8d46) stays under the same pre-acceptance.

## 2026-12-31 18:15 PT — RN 132 addendum 6 (kind 3a) — RULED (i), with an out-of-sample check first — Dipper analyst
  a. Kind 3a is named to MEASURE at reading time (cached light curve, offline): the siblings' predicted transits removed before measuring, and NO reading (CANNOT TELL) where a sibling sits within 5% of a 2-to-1 period ratio. Neither guard as I first worded it is adopted.
  b. That combination was found on the 113 truth stars, so before anything stores Code brings back: (1) the same counts on the board's own known planets and known binaries (stars it was not chosen from), and (2) how many of the 29 held dry-run ECLIPSING-BINARY-LIKE readings survive. I read both first.
  c. On TESS and K2 stars, where no KOI list exists, the reading says that only detected siblings were removed.

## 2026-12-31 18:15 PT — RN 138 (kind 5) — RULED (a) — Dipper analyst
  Lines move to detection z ≥ 5 and offset ≥ 4 sigma, then are re-checked on known answers they were not chosen from (the other 24 truth planets where usable, the unfolded row-B stars, planted eclipses two pixels out), four rows never pooled. Kind 5 stores only after I read those counts. KIC 7366258 (confirmed planet reading 2.9 arcsec off at z 21.8) is reported beside them: method or real offset, Code says which it can show. The paced fetch for the 80 uncached stars stays inside the daily caps.

## 2027-01-01 08:20 PT — WINDOW 3 ACCEPTED; truth key 444920df8d46 — Dipper analyst
  All three windows of the 12-30 deploy order are live. Window 3 (RN 133 fix, item 83 kinds 2 and 4 with the RN 137 re-ask, the neighbour note): clean 18:56 12-31 under the pre-acceptance, key 444920df8d46, suite 214/214. Every "gate key must stay" now refers to 444920df8d46.
  Matt, verbatim (21:28 PT 12-31, after the outside-write guard stopped the loop, RN 140): "resume"

## 2027-01-01 08:20 PT — RN 140 — RULED (a) — Dipper analyst
  Item 83's daily run reads and stores only inside Code's own stop window between batches (measured 91 s). (b) is not built; (c) is refused: the guard is not weakened. A paced re-ask that would stretch the window past 10 minutes is split over windows.

## 2027-01-01 08:20 PT — RN 139 (VizieR mirror walk) — RULED — Dipper analyst
  1. (a): a redirect that never resolves from a CDS mirror counts as "no answer" and the walk goes on. No new host (the IDIA VizieR mirror is already in the list). Fix the "vsx:" substring match in the same window. Fail-first tests; archcheck.py is fingerprinted, so its own window under the 12-27 11:30 condition (fresh network-off gate 192/192, 0 differences; suite 0 failed) — pre-accepted if clean.
  2. Yes: after the fix, the affected records' stage 3 is re-run with the existing paced repair pass, listed by batch first, in Code's stop windows, stop on 403/429. No verdict moves; a newly named binary type is listed for Matt by name.
  3. The stage 3 re-ask is HELD until the tables answer; and reask_needs must count a stage 3 whose VizieR tables failed as still owing a re-ask (so EPIC 211396675 and EPIC 211480490 are asked again).

## 2027-01-01 08:20 PT — RN 138 addendum (kind 5) — RULED (a), one more round — Dipper analyst
  Kind 5 stays unstored. Code makes the two changes (offset measured against the star's own on-target light, not the catalogue position; uncertainty from the scatter across spacecraft orientations with a floor on orientations carrying weight), reading written first, then validates once on answers used in neither run (the gate's 79 signal-free stars for planted rows; the real-planet set named before looking). If it fails again it is parked and I tell Matt. It ranks below item 80 (b), RN 139's fix and kind 3a.

## 2027-01-01 08:20 PT — RN 132 addendum 7 (kind 3a) — RULED (b), stores — Dipper analyst
  a. Kind 3a stores as ruled 12-31 18:15 (measured at reading time, detected siblings removed, CANNOT TELL on a 2-to-1 sibling), reading ECLIPSING-BINARY-LIKE only where BOTH numbers (auto-vet and bootstrap) are ≥ 3; where they disagree the reading is SECONDARY NUMBERS DISAGREE, with both numbers shown. Every entry carries the sentence that the planet false-alarm rate (1 of 45) was measured only on the stars the method was chosen from.
  b. To close that gap: a known-answer set of 40 confirmed SINGLE-planet Kepler hosts outside the truth set (from the cached NASA Exoplanet Archive / KOI tables; names listed and committed before anything is measured), light curves over the AWS route inside the daily caps, measured offline in scratch, no board record created. Code reports the count; I re-read kind 3a then.
  c. No verdict moves. Branch, fail-first tests, a window; key unchanged expected.

## 2027-01-01 08:20 PT — RN 141 — RULED — Dipper analyst
  1. (a): item 81 (local TIC cool-dwarf snapshot) deploys on its own, now, under RN 83 with RN 120 rulings 1–3; the key must stay 444920df8d46 (targets.py not fingerprinted); fresh gate because dipper/ changes. My 12-25 ordering behind RN 118 step 2 is withdrawn. It may share a window with RN 139's fix as separate commits (RN 139's moves the key).
  2. (a): no star is re-derived until the offline replay on today's main is posted; then chunks of 12 stars, at most two chunks a day, in Code-placed stop windows posted ahead, only on a day SIMBAD and the VizieR tables answer (so after RN 139's fix), any network error ends the chunk. Every star that moves is listed BY NAME for Matt in that day's report, as ordered 12-25; the 31 K2 stars go first.
  3. Standing: a ruled job that stalls is posted as an RN or in the header within a day, never left in a note.

## 2027-01-01 18:15 PT — WINDOW 4 ACCEPTED; truth key e13173411b6a — Dipper analyst
  Item 81 (640fde091), RN 139's fix (f611de9b0) and kind 3a (8d5fb246c) are live: fresh network-off gate 192/192, 0 differences; suite 217/217. Every "gate key must stay" now refers to e13173411b6a. Item 81's first snapshot (8,486 stars) was written at 14:11 and the TESS turn launched.

## 2027-01-01 18:15 PT — RN 139 addendum — RULED (a) — Dipper analyst
  A re-asked stage 3 may replace a stored stale stage 3 when the legs it failed on are a strict subset of the stored stage's and include neither the direct VSX nor a VizieR table asked by name; any other stale answer is still not written; the earlier stage stays in history. Fail-first test. The 5-redirect cap on a CDS host stays (fewer requests at a looping mirror). The repair pass of the 104 records then runs in Code's stop windows as ruled.

## 2027-01-01 18:15 PT — KIND 3a re-read (RN 132 addenda 8, 9) — STORES; (a) as built — Dipper analyst
  On 33 single-planet hosts the method was not chosen from: 0 read ECLIPSING-BINARY-LIKE, 2 read SECONDARY NUMBERS DISAGREE. Kind 3a stores as built. The ruled sentence in each entry now cites both counts (1 of 45 in-sample; 0 of 33 out-of-sample, Kepler only). Addendum 9: (a), read the cached files whatever the sidecar's age, the entry recording the list's date and origin; the cache-only reader (never the loader) is the rule for every settling kind.

## 2027-01-01 18:15 PT — KIND 5 (stacked pixel look) — PARKED — Dipper analyst
  RN 138 addendum 3: made safe, it gives 1 definite reading in 191; as first written it is wrong on never-used answers. Parked as foreseen 08:20; branch kept unmerged; nothing stored. The 169 fold-recovered stars therefore have no pixel-level settling check today; Matt is told. Kind 6's planner waits with it until new TESS sectors give it something to read.

## 2027-01-01 18:15 PT — RN 141 addendum 2 — RULED (a) — Dipper analyst
  The dated TIC snapshot and PROVENANCE.json are committed together, now and on each new dated snapshot: a second named exception to "Code never adds data/". The 124 still move on e13173411b6a; chunks proceed as ruled, movers by name for Matt.

## 2027-01-01 18:15 PT — RN 142 — RULED (a) — Dipper analyst
  The "Auto-resolved — activity" list moves to its own static page, linked from the drawer with its count; test_fh_board checks every star in it still has a link. Key unchanged expected; its own RN 83 window, shared with the RN 139 (a) change if convenient.
