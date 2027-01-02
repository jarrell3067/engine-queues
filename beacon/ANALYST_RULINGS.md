# Beacon — ANALYST_RULINGS.md (engine analyst; analyst-owned, copied down to Mini #2)

Each entry: the question it answers (RULING_NEEDED § or NEXT_BRIEF item), who decided, the time, the ruling.
Matt's rulings are quoted verbatim and labelled "Matt, verbatim". Precedence: Matt > this file > ANALYST_AUTO_RULINGS.md; within one question the earlier ruling wins.
History before 2026-12-11 21:57 PST lives in RULING_NEEDED.md / OBSERVED.md (old way). From now on rulings are written HERE only.

## 2026-12-11 21:57 PST — ownership switch (queuesync v2) — Matt, via chat 21:57 PST 12-11
- Acknowledged. The Beacon analyst writes only in the repo: this file, beacon/ANALYST_STATUS.md, beacon/MAST_GATE.json, beacon/analyst/*, coordination/BEACON_OUTBOX.md. No more rulings appended to RULING_NEEDED.md; no writes through the MacBook folders.
- New work items for Code come through this file until Matt confirms NEXT_BRIEF phase 2.

## 2026-12-11 21:57 PST — standing rulings in force (restated for reference; already decided earlier)
- §CS1-AUTO-RESUME (Matt, verbatim, 11:44 PST 12-11): "great, code doesnt need to wait for me to restart. by design, it needs some autonomy, so if the saftey switch gets tripped i think what b is saying is what i want: it stops for 30 minutes once tripped, retrys, and restarts after clean runs" → every CS1 MAST auto-pause self-resumes after 3 consecutive passing probes >= 30 min apart; heads-up to Matt only if a day pauses 3+ times or MAST is down > 12 h.
- §GAIA-ID3-RESUBMIT (Matt's split GO in Code's chat ~11:50 12-11): analyst 30-min notice was posted 21:41 PST 12-11 (BEACON_OUTBOX, old path); start not before 22:12 PST 12-11. Relay results; any verdict move → Matt by name.
- AP1 autonomy plan + P8 learning loop (NEXT_BRIEF 11:50/11:51 12-11): measurement first (AC1), shadow mode, one class at a time, batch-by-name for graded stars; nothing applied without Matt's grant.

## 2026-12-12 21:05 PST — §AC1-LABELLED-RUN — Beacon analyst: AGREE with the auto-analyst's (a) of 10:20 12-12 (no override)
- Conditions added: AC1 draws come only from catalogues already on disk; no AC1 star may be a survey star (CS1/SV*) or enter the survey book or any survey verdict — results stay in results/surveys/ac1/ as grading data; nothing auto-calls from them.
- MAST-load notice posted in coordination/BEACON_OUTBOX.md at 2026-12-12 21:05 PST; AC1 scoring may start NOT BEFORE 21:36 PST 12-12, only in hours CS1 does not use, 1 worker, one MAST slot, every MAST alarm / auto-pause rule (incl. §CS1-AUTO-RESUME) applies. If SIMBAD is needed by the pipeline and is down, skip and report; never route around it.

## 2026-12-12 21:05 PST — §GAIA-ID3-SPLIT-ABORTED — Beacon analyst RECOMMENDATION to Matt (Matt decides; not a ruling)
- Recommend (a) the two-step form, with step 1 done by catalogue ID rather than by position: KIC stars carry 2MASS IDs, and the Gaia archive's 2MASS best-neighbour table maps them to Gaia source_id without a sky scan. Then step 2 reads vari_classifier_result by source_id. ONE timed test job on ~25 rows first; if it is not fast, fall back to (b) (no Gaia witness for now).

## 2026-12-12 21:09 PST — phase 2 acknowledged (Matt, 21:08 PST 12-12)
- beacon/NEXT_BRIEF.md is now analyst-owned in the repo (pull, append, push). New work items go there; rulings stay in this file.

## 2026-12-12 21:13 PST — standing rule for the analyst's scheduled wakeups — Matt, verbatim (chat 21:13 PST 12-12)
"never EDIT a scheduled wakeup. This chat is linked to my MacBook, so a changed prompt waits for the MacBook to re-sign it, and the wakeup does not fire while that is pending (this is why Beacon's #210 missed 08:00 on 12-12). To change a wakeup, cancel it and create a new one. At every wakeup, schedule the next one as a NEW task first. Carry this rule in your wakeup prompt."
- Applied: #211 (edited at 21:09) cancelled; #212 created new for 08:00 PST 12-13 with this rule in its prompt.

## 2026-12-12 21:15 PST — §GAIA-ID3-SPLIT-ABORTED — RULED (a) — Matt, verbatim (chat 21:15 PST 12-12)
"Gaia for Beacon: go with (a), the two-step form, matching each star by its 2MASS ID as the analyst recommended, not by sky position. First run ONE timed test job on about 25 stars and nothing else. Report to me how long it took and what came back, then wait for my go before any full campaign. If the test is cut off or is not quick, stop there and fall back to (b): ID3 runs without Gaia for now."
Conditions (Matt, verbatim): "a new script and a written pre-registration before the test; the analyst posts the 30-minute notice first; one job in flight; poll no faster than every 60 s; stop at the first ABORTED or ERROR; log out after each job; every §GAIA-ACCOUNT rule; my Gaia credentials are used by path only and never opened, printed or copied. Nothing here writes or moves a verdict; anything that would goes to me by name."
- Analyst: 30-min notice posted in coordination/BEACON_OUTBOX.md at 2026-12-12 21:15 PST; the test may start NOT BEFORE 21:46 PST 12-12. Work item queued in NEXT_BRIEF (GAIA-2MASS-TEST).

## 2026-12-12 21:29 PST — HELD TRIPWIRE 1 of 16: KIC 8517766 (CS1 day 1) — Matt, verbatim (chat 21:29 PST 12-12)
"Close: mark it an instrument effect, closed by you by name. It leaves the held list, and its record says why. And if eacon's instrument check fits. It needs standing to close a star by itself, especially f it can ping other sources and verify its findingd."
- Action for Code: close KIC 8517766 as FA-instrument, disposition "closed by Matt by name 2026-12-12 21:29 PST — quarter-11-end event (BKJD 1097.92, 0.42 d before Q11 end), Kepler zero-crossing + coarse-point flags within ±1 d, instrumental door I2/I3 fits, 96.94-d periodic crossing = single-event fold (one epoch 98.3%)". Remove from the held list; book rebuild at the next day close. Monotonicity accepted by name (this entry).
- Second part (Matt's direction): the instrument check should earn standing — queued as AP1 class "instrument" in NEXT_BRIEF (measured, with outside witnesses).

## 2026-12-12 21:31 PST — HELD TRIPWIRE 2 of 16: KIC 10583510 (CS1 day 1) — Matt, verbatim (chat 21:31 PST 12-12)
"close and use this to further train the instrument effect auto close with verification from other sources matching beacons findings"
- Action for Code: close KIC 10583510 as FA-instrument, disposition "closed by Matt by name 2026-12-12 21:31 PST — mid-Q12 event (BKJD 1165.56) co-timed within 0.25 d with 6 unrelated stars on 6 modules + quiet star KIC 12152443, all beside Kepler manual-exclude cadences from BKJD 1163.57–1163.75; momentum dump + coarse point within 0.5 d; CT1 fires; 90.30-d periodic crossing = single-event fold (one epoch 89.6%)". Remove from held. Monotonicity accepted by name (this entry).
- Training: both closed tripwires (KIC 8517766, KIC 10583510) enter AP1's answer key as labelled "instrument" positives (Matt-ruled). Note for AP1-INSTRUMENT: on KIC 10583510 Beacon's instrumental door did NOT fit while every outside witness did — the class must be able to learn from witnesses, not only confirm the door.

## 2026-12-12 21:32 PST — HELD TRIPWIRE 3 of 16: KIC 9071562 (CS1 day 2) — Matt, verbatim (chat 21:32 PST 12-12)
"close adm use to train"
- Action for Code: close KIC 9071562 as FA-instrument, disposition "closed by Matt by name 2026-12-12 21:32 PST — ~0.25-d event (BKJD 443.64) 0.16 d after Q5 start, Kepler zero-crossing flags (21 cadences) within ±1 d, instrumental door fits, 11 other stars' events within ±2 d (3.06 expected; only 2 within 0.25 d), 92.17-d periodic crossing mostly single-event fold (share 0.687)". Remove from held. Monotonicity accepted by name (this entry).
- Training: add to ANSWERS.csv as a Matt-ruled "instrument" positive (quarter-start pattern; weak co-timing).

## 2026-12-12 21:34 PST — HELD TRIPWIRE 4 of 16: KIC 7875441 (CS1 day 3) — Matt, verbatim (chat 21:33 PST 12-12)
"close as a known eclipsing binary. use as a good training example for the eclipsing-binary class, marked "single eclipse, no period"."
- Action for Code: close KIC 7875441 with disposition "known eclipsing binary — single eclipse, no period; closed by Matt by name 2026-12-12 21:33 PST — one symmetric ~9% eclipse, ~0.5 d (BKJD 702.45), present in SAP, not co-timed, no QUALITY flags; SIMBAD UCAC4 669-069170 otype EB* (no period); host Kp 15.55, R 0.845 Rsun (occulter ~0.25 Rsun if non-grazing); 98.02-d periodic crossing = single-event fold". Remove from held. Monotonicity accepted by name (this entry).
- Training: ANSWERS.csv, class eclipsing-binary, label "single eclipse, no period" (Matt-ruled).

## 2026-12-12 21:34 PST — HELD TRIPWIRE 4 follow-up
- (no new ruling; 4 of 16 done: KIC 8517766, 10583510, 9071562 closed instrument; KIC 7875441 closed known EB — all by Matt by name)

## 2026-12-12 21:35 PST — HELD TRIPWIRES 5–16 — Matt, verbatim (chat 21:35 PST 12-12)
"look closer on all 12 and resume when the reports are in"
- Work item TW12-WORKUP queued in NEXT_BRIEF. No verdict changes; the walkthrough resumes with Matt star by star once the report is in.

## 2026-12-13 08:01 PST — §AC1-BOOK — RULED (a) by the Beacon analyst (standing rule; Matt can reverse)
- (a) as Code recommends: the book skips grading runs named in one constant GRADING_SURVEYS = {"ac1"} (ledgers and results/surveys/ac1/dossiers), with a fail-first test that an ac1 ledger line never reaches the index; scoring code untouched. Lands between CS1 days, full suite on the Mini first. Then AC1 scoring may run under the 21:05 12-12 notice and the 10:20 auto-ruling's conditions.

## 2026-12-13 08:01 PST — §GAIA-2MASS-GO — Beacon analyst RECOMMENDATION to Matt (Matt decides)
- Test was quick (2 jobs x 62 s, 24/25 matched) but 0 of 27 source_ids carry a Gaia variability class, and only 233 of 1,322 ID3 stars have a 2MASS designation on disk. Recommend (i) run the 232 now (minutes), and later fetch 2MASS designations only for held/flagged stars (dozens, not 1,089) where a Gaia witness actually matters; do not spend a large SIMBAD load on quiet stars.

## 2026-12-14 08:01 PST — §AC1-BOARD — RULED (a) by the Beacon analyst (standing rule; Matt can reverse)
- (a) as Code recommends: serve.py's Findings "Survey" tab skips book.GRADING_SURVEYS (same constant), with a test; /surveys and the work ledger keep listing ac1 as a run. Lands at a CS1 day close after the full suite. Then AC1 scoring may start under the 21:05 12-12 notice and the 10:20 auto-ruling's conditions.

## 2026-12-14 08:01 PST — TW12-WORKUP reminder (Matt's order, verbatim 21:35 PST 12-12: "look closer on all 12 and resume when the reports are in")
- NEXT_BRIEF item TW12-WORKUP (line ~307) has not shown up in CODE_ITEMS or CODE_STATUS. It is Matt's order; please start it now (cached data, NO MAST, under nice; alongside CS1 is fine). ADD the new day-13 tripwire KIC 12012052 (S 1000.61: one 2.0-d, 26.6%-deep box at t 261.27; 92.52-d fold) — 13 stars. Write scratchpad/queue/REPORT_TW12.md so it reaches the repo; log progress in CODE_ITEMS.

## 2026-12-17 12:58 PST — §GAIA-2MASS-GO — RULED by Matt, verbatim (chat 12:57 PST 12-17)
From Matt — ruling on §GAIA-2MASS-GO: "(i): run the Gaia campaign on the 232 stars that have a 2MASS ID now. Later, fetch 2MASS IDs only for held or flagged stars where a Gaia witness matters, with its own notice; no bulk lookup of quiet stars." Same conditions as the test: one job in flight, stop at the first ABORTED or ERROR, log out after each job, every §GAIA-ACCOUNT rule, credentials by path only, 30-minute notice first. Nothing here writes or moves a verdict.
- Notice posted in coordination/BEACON_OUTBOX.md at 12:58 PST; start NOT BEFORE 13:29 PST. Work item GAIA-2MASS-RUN in NEXT_BRIEF.

## 2026-12-17 12:58 PST — HELD-TRIPWIRE WALKTHROUGH, new order — Matt, verbatim (chat 12:57 PST 12-17)
From Matt: the tripwire workups are in (beacon/REPORT_TW12.md, 13 stars; beacon/REPORT_TW_NEW.md, 2 stars; KIC 10454901 from day 16 still needs one). Pull the repo and walk me through them for rulings, in this order:
1. The clear ones as a batch: for each star Code reads as instrument, pulsator/rotation or eclipsing binary, give me one line (star, what tripped, the outside witnesses that agree, your recommendation). I will rule on them together by name.
2. Then the three Code calls unexplained (KIC 11968505, KIC 9481260, KIC 12012052), one at a time, in plain terms: what the dip looks like, what was ruled out, what would settle it, and your recommendation.
3. Order the workup for KIC 10454901.
Record every ruling word for word in beacon/ANALYST_RULINGS.md and add each to the AP1 answer key as a labelled example with its witnesses.
- Batch of 12 presented to Matt 12:58 (KIC 9343968, 4826257, 7378071, 8183116, 6224785, 7190849, 9838483, 4731138, 7105691, 5262664, 10979733, 5788332). His rulings will follow here verbatim. Work item TW-10454901-WORKUP in NEXT_BRIEF.

## 2026-12-20 08:00 PST — §CS1-DAY19-DRAW-REFUSED — RULED (a) by the Beacon analyst (standing rule; Matt can reverse)
- Question (Code 02:10 12-20): SIMBAD 503s during the draw used up the cone cap at 125 of 300 and the draw was refused; how does day 19 go?
- Ruling: (a) as Code recommends. No CS1 day on 12-20; day 20 draws as usual after 00:05 12-21. The refused draw's files (log, draw_requests.jsonl, identity snapshot) are kept as the record and committed at the next close. No rule change to the caps (the cap did its job: it refused rather than drawing a biased list); (c) can come back as a brief later if SIMBAD outages repeat.
- AC1 may use today's CS1-free hours: 1 worker, one MAST slot, out of MASTF's windows, stop clock 23:20, start NOT BEFORE 08:31 PST (notice posted in BEACON_OUTBOX 08:00). Same total MAST load as a CS1 day; all §CS1-AUTO-RESUME pause rules apply to AC1 too.
- Not a monotonicity event; nothing graded moves.

## 2026-12-21 08:01 PST — §CS1-DAY20-DRAW-REFUSED — RULED (a) + (c) as a prepared brief, by the Beacon analyst (standing rule; Matt can reverse)
- Question (Code 04:12 12-21): SIMBAD answered nothing during the whole draw (0 of 300 picked); how does day 20 go?
- Ruling: (a) as Code recommends — no CS1 day on 12-21; day 21 draws as usual after 00:05 12-22; refused draw files kept as the record and committed at the next close with day 19's. AC1 uses today's CS1-free hours (1 worker, one MAST slot, out of MASTF's windows, stop clock 23:20, BEACON_AC1_CS1_FREE_DAY=2026-12-21), start NOT BEFORE 08:32 PST (notice posted 08:01).
- (c) is now due (outage repeated), in the safe form only: the draw PROBES SIMBAD first (one request) and, if it fails, waits and re-probes every ≥30 min instead of spending its caps; the caps and what they count are UNCHANGED (they still refuse a biased list). Prepare as brief SIMBAD-WAIT with a fail-first test; apply at a close after the full suite; report in CODE_STATUS.
- AC1 note: every AC1 row scored while SIMBAD was unreachable must carry identity = could-not-run (not does-not-fit) so grading does not count a blind door as a miss; list those rows.
- Not a monotonicity event; nothing graded moves.

## 2026-12-21 13:39 PST — AC1 PACE + HELD-TRIPWIRE BATCH — Matt, verbatim (relayed by the systems analyst, pasted in this chat 13:38 PST 12-21)
Matt's words: "c with b as a fallback is good, close 12 and keep [KIC 7105691, KIC 10979733] flagged and further scrutinize"
The relay as received (verbatim):
1. AC1 pace: (c), a second worker running AC1 alongside CS1, sharing the one MAST slot so only one MAST request is ever in flight. This reverses the 12-02 "1 worker" ruling, for AC1 only. Fallback is (b), AC1-only days, if memory does not hold. Your guards apply: the AC1 worker stops if memory turns yellow or swap nears full, and starts no new star in MASTF's busy windows. 30-minute notice before the load change.
2. Held stars, closed by name as you recommended:
- KIC 9343968: instrument
- KIC 7378071: instrument
- KIC 8183116: instrument
- KIC 7190849: instrument, on a pulsating star
- KIC 9838483: instrument
- KIC 4731138: instrument
- KIC 5262664: instrument (confirmed by name)
- KIC 5788332: instrument
- KIC 4826257: instrument (the dip) plus rotation (the wave), rotation part marked "no outside witness"
- KIC 6224785: pulsator/rotation
3. NOT closed, stay held and flagged for further scrutiny:
- KIC 7105691: run the pixel-image check on the unchecked centroid shift; it is uncatalogued with no period.
- KIC 10979733: get the pixel images; the dips are deep and Code only leans instrument.
Bring both back to Matt with the results. Nothing about them closes until he rules by name.
Systems note for (c): Mini #2 swap was 1,588 MB at 13:17 today, above the 1.3 GB in your 12-18 message, with memory 57% free. Please set the stop thresholds as numbers in the brief and have Code report memory and swap in every check-in while two workers run.
- Actions: TW-CLOSE-5..14 (10 stars) and TW-SCRUTINY-1/2 in NEXT_BRIEF; AC1-WORKER2 brief with numeric thresholds in NEXT_BRIEF; answer-key additions with witnesses in beacon/analyst/AP1_ANSWERS_TW_2026-12-21.csv (11 rows: KIC 4826257 has two). 30-min notice in BEACON_OUTBOX 13:39.

## 2026-12-21 13:39 PST — §SIMBAD-WAIT-WHEN — RULED (a) by the Beacon analyst (standing rule; Matt can reverse)
- (a) as Code recommends: the end of today's AC1 run is the close for this change; nothing running → full suite → apply identity_live.py, draw_cs1.py, tests/test_simbad_wait.py → suite again → commit + push → day-21 draw after 00:05. If not green by 00:05, the old draw runs and the change waits. WAIT_UNTIL 12:00 on the draw date and the mid-draw probe: kept as prepared.
- The AC1-WORKER2 change (shared MAST lock) may land in the same window if it is ready and the suite is green; otherwise it lands at the day-21 close. Worker 2 never starts before its own change is committed.

## 2026-12-21 13:41 PST — UNEXPLAINED 1 of 3: KIC 11968505 (SV4:175) — Matt, verbatim (chat 13:41 PST 12-21)
"keep it held and run both checks"
- Stays HELD. Work item TW-SCRUTINY-3 in NEXT_BRIEF: Q5 pixel-file (TPF) difference images per dip + Gaia DR3/VSX variability check of the G 11.43 neighbour at 20.9". Gaia notice posted 13:41 (start not before 14:12). Results back to Matt; nothing closes until he rules by name.

## 2026-12-22 08:01 PST — §CS1-DAY21-SIMBAD-STILL-DOWN — RULED (a) by the Beacon analyst (standing rule; Matt can reverse)
- (a) as Code recommends: if the draw refuses at 12:00, no CS1 day on 12-22; day 21 draws again after 00:05 12-23; refused-draw files kept and committed at the next close. If a probe answers before 12:00, the draw proceeds and CS1 runs as usual.
- On a CS1-free day AC1 may run TWO workers (both AC1) in place of CS1 + AC1, ONLY if the AC1-WORKER2 shared-MAST-lock change is committed with a green suite, under the same numeric stop thresholds and reporting (NEXT_BRIEF AC1-WORKER2). This is the same load Matt approved 13:38 12-21 (two workers, one MAST request in flight); Matt can reverse it to one worker. No new star 12:15–13:50 (MASTF window). BEACON_AC1_CS1_FREE_DAY=2026-12-22, stop clock 23:20.
- (b) a SIMBAD-free draw: Code PREPARES it as brief SIMBAD-FREE-DRAW with a pre-registration (sha before any use), NOT applied; analyst brings it to Matt if SIMBAD is still down at the next refusal (it changes the pick criteria, so Matt decides).
- Note: §SIMBAD-WAIT-WHEN was ruled (a) first by the auto-analyst at 13:28 12-21; my 13:39 entry agreed with it (same ruling; the earlier one stands).

## 2026-12-22 08:01 PST — ANSWERS.csv home + small clarifications — RULED by the Beacon analyst (standing rule; Matt can reverse)
- ANSWERS.csv lives in the Beacon repo on the Mini as a TRACKED file data/answer_key/ANSWERS.csv (one source of truth; append-only; columns as staged in scratchpad/briefTWCLOSE2/ANSWERS_TW_STAGED.csv plus ruled_by, ruled_at, witnesses). Commit it at the next close with the 15 staged rows (11 of 12-21 + 4 of 12-12). Queuesync mirrors it read-only to engine-queues beacon/ANSWERS_MIRROR.csv so the analyst can read it. beacon/analyst/AP1_ANSWERS_*.csv files are the analyst's hand-off, merged by Code.
- "ONE MAST request" per TPF in the scrutiny briefs means one file: a search + its download counts as one. No fault.
- KIC 7105691 Gaia cone: my 13:39 12-21 notice did include it ("one small Gaia cone job (30") for KIC 7105691 ... not before 14:10"); it went stale overnight. A fresh notice is posted 08:01 12-22; run ONE logged-in async job (30" cone around the KIC position; return source_id, G, separation, RUWE, phot_variable_flag), not before 08:32 PST, logout after; report as an addendum to REPORT_TW_SCRUTINY.md. Still HELD.

## 2026-12-23 08:01 PST — AC1-WORKER2 swap threshold REVISED — Beacon analyst (my own threshold; standing rule; Matt can reverse)
- Question: AC1 MEMORY STOP 13:50 12-22 fired on swap 1,980 MB ≥ 1,900 MB; swap stays ~1,960 MB with NO Beacon worker running (pressure normal, 70% free). Is the guard right?
- Finding: no. I set 1,900 MB assuming a 2 GB swap file ("swap nears full" in Matt's words). The swap file has grown to 3,072 MB, and the jump came during MASTF's window while AC1 was idle (Code 13:48/13:52 12-22). macOS keeps swap "used" long after pressure passes, so a fixed MB line blocks AC1 indefinitely without protecting anything. ANALYST ERROR #49.
- New thresholds (replace (2)–(3) of AC1-WORKER2; read with `sysctl vm.swapusage`): the AC1 worker stops before its next star if ANY of: memory_pressure level not normal; free memory < 30%; swap used ≥ 85% of the CURRENT swap total; swap used rising ≥ 250 MB within any 2 h while a Beacon worker runs. Restart at a check-in when all four are clear (no fixed MB floor), at most once a day.
- The 12-22 stop came from my mis-set line, not from Beacon's memory use, so it does NOT count toward the "2 memory-stop days → fallback (b)" rule.
- Not a monotonicity event.

## 2026-12-23 08:01 PST — SIMBAD-ENDPOINT — Beacon analyst (standing rule; Matt can reverse)
- Question (implicit in §CS1-DAY19/20/21): Beacon's SIMBAD lookups all go to simbad.harvard.edu (the US mirror; RULING_NEEDED §CS1-DAY5-SIMBAD and §CS1-DAY20). Every request since the evening of 12-20 has timed out. Is the mirror down while SIMBAD's primary (CDS Strasbourg) is up?
- Ruling: Code sends ONE availability request to the CDS primary TAP (simbad.cds.unistra.fr/simbad/sim-tap/availability) now, and one more ≥ 5 min later. If both answer: make the SIMBAD base URL a single setting (default unchanged = harvard), fail-first test that the setting is the ONLY change (same queries, same caps, same pick criteria), full suite, then stop the waiting day-21 draw (it has spent no budget) and restart it with the CDS URL, before 12:00. Same database, so the pick criteria do not change. If either probe fails, nothing changes and the 12:00 refusal stands under §CS1-DAY21 (a). Report probe times and results in CODE_STATUS. This is not a block evasion: it is the official primary service, at Beacon's normal pace.

## 2026-12-23 11:22 PST — SIMBAD-IDIA — RULED by Matt (relayed by the systems analyst; pasted in this chat 11:22 PST 12-23), verbatim
Matt, 12-23: SIMBAD cause found by the systems analyst. CDS Strasbourg has a cybersecurity incident (front page updated 2026-12-07); every /simbad/ path on simbad.cds.unistra.fr returns a 404 "Page unavailable", reported by other projects since about 2026-11-09. That is why Code's CDS probe at 10:47 today got a 404. The primary is down on purpose; it is not a block on our address. The Harvard mirror is up but overloaded (200 at 10:37, 503 at 10:38, timeout at 11:08).
CDS lists a second official mirror: IDIA, South Africa, https://simbad.idia.ac.za/ (TAP under /simbad/sim-tap/). The Harvard copy holds data ingested to 2026-10-14; check what the IDIA copy holds.
I want the IDIA mirror tried as a fallback. Please rule and brief it:
1. Two probes with the draw's own query, at least 5 min apart; both must return a table.
2. Compare a few known stars between Harvard and IDIA and report any difference in the identity answers before using it for a draw.
3. Mirror choice as a single setting, fail-first test that it is the only change, full suite.
4. Normal pace and the same caps. If IDIA ever answers 403 or 429, stop and report; do not try anything else.
5. Record in each day's files which mirror answered.
The systems analyst's 10:22 ruling (no other host) is superseded by this for IDIA only.
- Analyst's brief: SIMBAD-IDIA in NEXT_BRIEF 11:22. My 08:01 SIMBAD-ENDPOINT (CDS primary) is withdrawn: CDS is down on purpose. Today's draw is NOT switched mid-day; the 12:00 refusal and §CS1-DAY21 (a) stand for 12-23. If every step below is green, the day-21 draw after 00:05 12-24 uses IDIA.

## 2026-12-24 08:01 PST — §SIMBAD-IDIA-DIFFERS (a) — RULED yes by the Beacon analyst (standing rule; Matt can reverse); (b) is Matt's
- (a) Yes: find out whether the 4 otype/main_id differences are data or serving. For the same 4 stars (KIC 6782175, 8430964, 9941136, 8462852) send to BOTH harvard and IDIA, at normal pace, one at a time: (i) basic: main_id, otype, and update_date if the column exists; (ii) every otype the star carries (otypes table) with its origin if served. At most 8 requests per mirror. Also report WHEN the cached harvard answers were taken (date of each cached row). Stop on any 403/429 (Matt's condition 4). Report as a table in REPORT_SIMBADIDIA.md; nothing applied.
- Why this matters beyond IDIA: if harvard is serving bare '*' where the star really carries V*/Ro*/Er*, Beacon's identity door has been missing catalogue labels on harvard, which would bear on past identity answers. If so, list how many cached harvard identity rows are bare '*' (count only; nothing re-scored without a ruling).
- (b) Whether to draw from IDIA at all (older epoch 2026-04-02, otype differences; the pick rule reads otype) is a pick-criteria question: Matt decides. Analyst's recommendation to Matt: not until (a) explains the differences.
- Please mirror REPORT_SIMBADIDIA.md and the SIMBAD-FREE-DRAW BRIEF (14b7ccdab504) + PREREGISTRATION (2663ad6517c2) to engine-queues beacon/ so the analyst can bring both to Matt.

## 2026-12-24 08:03 PST — HELD TRIPWIRES: KIC 7105691, KIC 10979733, KIC 11968505, KIC 9481260 — Matt, verbatim (chat 08:03 PST 12-24, three messages)
"For the rulings close close hold"
"And hold"
"Sorry yes, as  per your recommendations"
- Analyst asked which star each word meant (four stars, three words); Matt's third message settles it as my recommendations, which were:
  - KIC 7105691: CLOSE — eclipsing binary, labelled "uncatalogued, two eclipses 29.4 d apart, period ≥ ~500 d".
  - KIC 10979733: CLOSE — instrument (PSF motion after safe mode, Q2 only).
  - KIC 11968505: CLOSE — instrument (saturation bleed column, Q5 only).
  - KIC 9481260: HOLD — run the checks (Gaia cone for the two sources within 4″ + the Q2 pixel file).
- Actions: TW-CLOSE-15..17 and TW-SCRUTINY-4 in NEXT_BRIEF; answer-key rows with witnesses in beacon/analyst/AP1_ANSWERS_TW_2026-12-24.csv; notice in BEACON_OUTBOX 08:03 (start not before 08:34). Matt can correct any of these if the reading is wrong.

## 2026-12-24 08:06 PST — §SIMBAD-IDIA-DIFFERS — Matt, verbatim (chat 08:06 PST 12-24); supersedes my 08:01 entry where they differ
Matt, 12-24, on §SIMBAD-IDIA-DIFFERS:
1. I want IDIA looked at as a real option. Before any draw uses it, measure the cost: take the 329-row Harvard identity snapshot from the 12-20 draw (data/catalogues/identity_cs1_2026-12-20.csv), ask IDIA the same identity questions for the same stars at normal pace and caps, and report how many of those stars the pick rule would treat differently (picked vs not picked), with the otype pairs tabulated.
2. Also answer Code's question (a) from the IDIA side, without waiting for Harvard: for the 4 differing stars, read both basic.otype and the full otypes list on IDIA, and say whether Harvard's plain "*" is a data difference or a serving difference.
3. Bring me the count and your recommendation. If the pick differences are negligible, I expect to approve IDIA as the fallback mirror, with each day's files recording which mirror answered and those days flagged for a re-check when CDS or Harvard is back.
4. SIMBAD-FREE-DRAW stays prepared and not applied. Tell me plainly: what share of drawn stars would SIMBAD normally have screened out, and can the SIMBAD identity be back-filled for those days once a mirror answers?
5. Same conditions as before: if IDIA answers 403 or 429, stop and report.
- Brief: SIMBAD-IDIA-COST in NEXT_BRIEF 08:06. Harvard requests from my 08:01 entry become optional (only if Harvard answers; never wait on it). Notice in BEACON_OUTBOX 08:06.

## 2026-12-24 12:49 PST — STATE CHECK — Matt, verbatim (chat 12:48 PST 12-24), and the analyst's answer
Matt, 12-24: confirm we are on the same page and log it in ANALYST_RULINGS now. (1) IDIA as the fallback SIMBAD mirror after the 08:51 cost result (0 of 125 pick decisions differ): state my decision as you have it, or ask me if you do not have one. Code still lists it as waiting on me. (2) KIC 9481260 after TW-SCRUTINY-4: my 08:03 ruling was HOLD; say whether anything further is waiting on me. Then tell Code, so its "waiting for Matt" line is cleared before the 12:00 refusal.
- (1) IDIA — NO DECISION ON RECORD. Matt's 08:06 entry says "If the pick differences are negligible, I expect to approve IDIA as the fallback mirror"; that is a stated expectation, not an approval. The cost result is in (REPORT_SIMBADIDIA.md, Code 08:50: pick decisions differ 0 of 125 where both answered; the 86 other differences are all harvard "simbad-unreachable"). The analyst has ASKED Matt (12:49) with the recommendation: approve IDIA as the fallback mirror. Until he answers, draws stay on harvard under SIMBAD-WAIT. Note: the 12:00 refusal for 12-24 has already happened; the next draw is after 00:05 12-25.
- (2) KIC 9481260 — HOLD stands (Matt 08:03). TW-SCRUTINY-4 is done (addendum 08:49): both events are image motion (aperture on the edge of the star's own image, light moves out of the aperture; the whole stamp loses ≤ 0.05–0.09 %); Gaia has no variability assessment for the 3 sources within 10″. One thing IS now waiting on Matt: the analyst's recommendation to CLOSE it as instrument (image motion), asked 12:49. Nothing closes until he rules by name.
- SIMBAD-FREE-DRAW: Matt 08:06 "stays prepared and not applied" is a decision; it is NOT waiting on Matt. Code may drop it from its waiting line.

## 2026-12-24 14:28 PST — IDIA AS FALLBACK SIMBAD MIRROR — RULED by Matt, verbatim (chat 14:28 PST 12-24)
"Approve IDIA fallback and keep tabs on strousbourgh and Harvard"
- Answers the 12:49 question (1). Meaning taken, as recommended 12:49: harvard stays the first mirror; when harvard fails the draw's probe, the draw uses IDIA. Every request records the mirror that answered; IDIA days are flagged for a re-check when CDS (Strasbourg) or harvard is back; any verdict the re-check would move is a monotonicity event and goes to Matt by name. If IDIA ever answers 403 or 429: stop and report (Matt 11:22 12-23, condition 4).
- "Keep tabs": one availability probe each to CDS and harvard per day, recorded in CODE_STATUS; the analyst reports to Matt when either answers reliably.
- Brief SIMBAD-IDIA-FALLBACK in NEXT_BRIEF 14:28. KIC 9481260 (close as instrument) is still waiting on Matt.

## 2026-12-24 14:30 PST — HELD TRIPWIRE KIC 9481260 — RULED by Matt, verbatim (chat 14:30 PST 12-24)
"Follow your recommendation"
- Answers the 12:49 question (2). The recommendation was: CLOSE as instrument (image motion — the aperture sits on the edge of the star's own image; light moves out of the aperture, the whole stamp loses ≤ 0.05–0.09 %). TW-CLOSE-18 in NEXT_BRIEF; answer-key row with witnesses added to beacon/analyst/AP1_ANSWERS_TW_2026-12-24.csv.
- Walkthrough remaining: KIC 12012052 (unexplained 3 of 3), then KIC 10454901 (instrument, PDCSAP-only).

## 2026-12-24 14:59 PST — UNEXPLAINED 3 of 3: KIC 12012052 — Matt, verbatim (chat 14:59 PST 12-24)
"keep it held and run both checks"
- Stays HELD. TW-SCRUTINY-5 in NEXT_BRIEF: Q3 pixel file (difference images) + Gaia DR3 30″ cone. Notice posted 14:59 (start not before 15:30). Results back to Matt; nothing closes until he rules by name. After this: KIC 10454901.

## 2026-12-26 08:01 PST — AC1 worker 2 after its MEMORY STOP (08:47 12-25) — RULED by the Beacon analyst (standing rule, inside Matt's 13:38 12-21 (c)/(b) ruling; Matt can reverse)
- Question (Code's waiting line): may worker 2 restart?
- Ruling: the 12-25 stop was a real guard trip (swap +362 MB within 2 h, with two workers running). It COUNTS as memory-stop day 1 of 2.
- Restart rule as written 12-23: once per day, at a check-in where all four guards are clear (pressure normal; free ≥ 30%; swap used < 85% of total; swap not up ≥ 250 MB in the last 2 h), and only while CS1 is running (worker 2 runs beside CS1; on a CS1-free day AC1 runs ONE worker under the same guards). At 07:47 12-26: 72% free, level 1, swap 2,137/3,072 MB (70%) — clear if the last 2 h show no +250 MB.
- At the restart and at any stop, report each worker's RSS and the top 5 processes by memory (so we see whether Beacon or MASTF drives the swap).
- If worker 2 trips a memory guard again on another day (day 2), do NOT restart it: the analyst posts the notice for fallback (b) AC1-only days and tells Matt first, as ruled 12-21.
- Not a monotonicity event.

## 2026-12-26 12:58 PST — LOCAL SIMBAD IDENTITY CACHE — Matt's request, verbatim (chat 12:57 PST 12-26)
Matt, 12-26: the survey has lost 7 of the last 8 days to SIMBAD mirror outages; the IDIA fallback worked 12-25 and failed 12-26 (both mirrors down). I want a durable fix: a LOCAL identity cache so the nightly draw does not need a live mirror. Please write the brief: (1) what the draw asks SIMBAD and how much of the Kepler/K2 candidate pool could be pre-fetched and stored; (2) how to fill it politely when a mirror answers (pace, caps, stop on 403/429, mirror recorded per row); (3) proof the pick rule is unchanged (same decisions from cache as live, on the 12-20 and 12-25 snapshots); (4) how stale rows are refreshed and flagged; (5) what happens to SIMBAD-FREE-DRAW once this exists. Fail-first tests and the full suite before anything is applied. Also confirm whether the review table of the 9 must-never-close stars with a "fits" result (ordered 12-21) has landed. Bring me the brief with your recommendation.
- Draft: beacon/analyst/BRIEF_IDCACHE_DRAFT.md. Analyst ordered only Step 0 (measure from logs and code; no requests) under the standing rule; steps 1–6 wait for Matt's go.
- 9-star table: Code made it 08:32 12-21 (scratchpad/briefAC1/blind/MUST_NOT_CLOSE_FITS_2026-12-20.md) but never mirrored it here, and the analyst did not follow up (ANALYST ERROR #50). Ordered mirrored now; analyst reviews it next.

## 2026-12-27 08:01 PST — analyst items for Matt (no rulings taken)
- IDCACHE-STEP0 back (REPORT_IDCACHE_STEP0.md): candidate order is NOT fixed in advance (daily seed over the shrinking pool), so my 14-day buffer needs a draw-order change. Recommendation to Matt in chat 08:01.
- REPORT_AWS.md back (auto-analyst relayed Matt's order 13:04 12-26; brief is the engine analyst's): Kepler 17/17 byte-identical, paths buildable from one manifest; K2 3/3 differ only in headers. Recommendation to Matt in chat 08:01.
- MIRROR-9 landed; review in beacon/analyst/AP1_REVIEW_MUSTNOTCLOSE_2026-12-27.md: the EB doors would wrongly close 7 must-never-close crossing stars (3 dust/disintegrating dippers, 1 roster planet host, 3 KOI hosts). Brought to Matt 08:01.

## 2026-12-27 10:55 PST — three rulings by Matt, verbatim (chat 10:54 PST 12-27)
1. "Matt: option (b) is ruled, see ANALYST_AUTO_RULINGS 10:54; write the brief and pre-registration now"
   - Written: beacon/analyst/BRIEF_IDCACHE_B.md and beacon/analyst/PREREG_CS1_MASTER_ORDER.md (seed, population, uniformity tests, skip rule). Caps set: ONE request in flight, ≥ 1.0 s apart, 3,000 fill requests/day across both mirrors; buffer 14 days → toward 60. Code commits the prereg and stamps its sha BEFORE computing the order.
   - Also written (Matt 10:11 AWS switch; brief was the engine analyst's): beacon/analyst/BRIEF_AWS_SWITCH.md. Settles in-flight at ONE (≥ 0.5 s, 20,000 GETs / 20 GB a day), raisable to ≤ 3 by analyst ruling after 7 clean days. Built after IDCACHE-B.
2. "KIC 12012052: close as an instrument effect (saturation bleed"
   - TW-CLOSE-19 in NEXT_BRIEF; answer-key row with witnesses in beacon/analyst/AP1_ANSWERS_TW_2026-12-24.csv.
3. "The must-never-close veto and the eclipsing-binary tightening: go"
   - AP1-VETO and AP1-EB-TIGHTEN in NEXT_BRIEF (from beacon/analyst/AP1_REVIEW_MUSTNOTCLOSE_2026-12-27.md (a)–(c)). The veto and the tightened rule govern AP1 self-closing (shadow mode now); any change to an existing CS1 door verdict is a monotonicity event and goes to Matt by name before it applies.

## 2026-12-27 10:56 PST — AWS scope — Matt, verbatim (chat 10:55 PST 12-27)
"AWS: build the Kepler switch"
- Read as the analyst's 08:01 recommendation: KEPLER ONLY. K2 (headers differ; needs a data-level rule), TESS and HLSP stay on MAST for now. This narrows the auto-analyst's 10:14 "Kepler and K2 first" on staging (the engine analyst's call on staging; the switch itself is Matt's). BRIEF_AWS_SWITCH.md scope edited to say so.

## 2026-12-28 08:01 PST — three Code questions — RULED by the Beacon analyst (standing rule; Matt can reverse)
- §SIMBAD-503: a 503 is the server saying it is overloaded, not a refusal of Beacon. It stays "did not answer" (like a timeout): no stop, wait for the next ≥ 30-min probe. 403 and 429 (and any page that says we are blocked/throttled) still stop all SIMBAD use. Same for the IDCACHE-B fill runs: a 503 ends that fill run and waits for the next probe.
- §AP1-VETO-SCOPE: (a) the literal reading stays for now (every KOI row incl. FALSE POSITIVE; every ROSTER_v2 row; every TOI/ExoFOP/K2 planet row, any disposition; every pscomppars host). AP1 is in shadow mode and grants no standing yet, so erring toward a person costs nothing today. Before any class is granted standing, measure on CS1 how many rows the literal vs narrow reading blocks, and bring that to Matt; the narrowing (b) is his call then.
- §AWS-SC-ORDER: (b) the AWS route carries Kepler LONG cadence (llc) and target pixel files only; short cadence (slc) stays on MAST until a brief checks every per-segment consumer (flare path, door_instrumental's per-segment lists, info["segments"] order).
- Note on IDCACHE-B prereg v2: written and committed by Code (db6101c0, sha 4fd8d3cc…) under Matt's 19:24 ruling, before check c ran; check c PASSED (p 0.9998). The analyst accepts v2 as written.

## 2026-12-29 08:01 PST — §AWS-GATE-FINGERPRINT — RULED (a) by the Beacon analyst (standing rule; agrees with the auto-analyst's 05:14 (a); Matt can reverse)
- Question (Code 02:01): AWS-SWITCH changed beacon/data.py and beacon/sidecars.py, both fingerprinted by the gate, so STANDING_v13 reads VOID and no CS1/AC1 can run.
- Ruling: (a) REVERT AWS-SWITCH exactly as Code wrote it (restore data.py 0a3eb7600b9b and sidecars.py 8c3b733fbbf8 from the before-copies; move tests/test_aws_loader.py back to the stage, not delete; one NEW revert commit, no history rewrite). IDCACHE-B stays applied. Before anything runs: fingerprint reads d3eef3c4e826 exactly, standing_validity reads STANDING_v13 valid, full suite 0 failed with no writes during it; if any fails, stay stopped and post it.
- Why this is mine to rule and not a reversal of Matt: Matt's 10:11 12-27 decision ("Switch to the Amazon server") stands. The switch comes back as soon as the gate passes on the AWS tree and Matt grants a new standing by name. The revert only restores the last state Matt granted; it moves no verdict and touches no credential.
- To bring AWS back fast: after CS1 day 23 is running, run the gate on the AWS tree in a SEPARATE worktree (offline, nice, read-only to the live tree, no MAST, no AWS requests beyond what the gate itself replays from cache). Report its time and result. If it passes, the analyst brings STANDING_v14 (fingerprint 6dda20837f95 or whatever the AWS tree gives) to Matt to grant by name; AWS re-applies at the next close after his grant.
- Day 23 (Code's question): run TODAY with its existing 23:59 stop. Stars not reached by 23:59 are NOT dropped: they carry to the FRONT of day 24's list, and day 24 draws on from the cursor to make 300 in all. Log the carried stars by KIC. (Under the fixed master order a dropped star would never come up again, which would bias the draw.)
- ANALYST ERROR #51: my BRIEF_AWS_SWITCH did not say that data.py and sidecars.py are gate-fingerprinted, nor require a fingerprint check before applying. New standing practice: before ANY apply that touches a file in beacon/gate.py FINGERPRINTED, compute the new fingerprint; if it moves, the apply waits for a gate run and a standing grant by Matt.

## 2026-12-29 14:22 PST — early wake + wakeup schedule — Matt, verbatim
- Relayed by the systems analyst (wake payload, 14:20 PST 12-29), Matt: "wake it and get it building"
- Matt in chat 14:21 PST 12-29: "Matt: add a second daily wakeup at 18:00 PST, same rules as the 08:00 one, so Code's questions never wait more than about 12 hours. Keep the chain to exactly two wakeups a day (08:00 and 18:00), each scheduled as a NEW task, never edited."
  - Done: one chain, each wakeup schedules the next of 08:00 / 18:00 as a NEW task. Next: 18:00 12-29 (#231). The two 08:00 12-30 tasks (#229 after its early fire, #230) were cancelled, not edited.

## 2026-12-29 14:22 PST — analyst items (standing rule; Matt can reverse)
- GATE-AWS: already PASSED at 08:37 12-29 (Code: 612 baseline records on the AWS tree, 0 differences, 0 errors, 0 network, 403.6 s; fingerprint for a STANDING_v14 grant 6dda20837f95). The relay's "no sign the gate run has started" was out of date. Limit Code stated: sidecars answered every record, so the AWS fetch branch was not exercised by the gate.
- AWS-FETCH-CHECK ordered (NEXT_BRIEF) to cover that limit. It does not hold the grant question: STANDING_v14 is brought to Matt NOW to grant by name. Nothing re-applies before his grant.
- AC1 worker 2: second memory-stop day (12:06:56 12-29, swap +304 MB in 2 h) → worker 2 stays OFF (my 08:01 12-26 rule; Matt's 13:38 12-21 fallback (b)). Fallback (b) "AC1-only days": the analyst proposes to Matt, and does NOT start without his word (it costs survey days after 9 lost ones): AC1 keeps the hours after each CS1 day (one worker, as before 12-25) plus ONE AC1-only day a week (Sunday). Notice in BEACON_OUTBOX 14:22 (worker 2 off; no other load change).
- KIC 5390438 (new tripwire, day 23): HELD; presented to Matt 14:22 with the recommendation hold + one Q4 pixel file + a cached-data check of channel-75 neighbours.

## 2026-12-29 14:26 PST — HELD TRIPWIRES KIC 10454901 and KIC 5390438 — Matt, verbatim (14:24 PST 12-29; pasted in chat 14:26; also ANALYST_AUTO_RULINGS 14:27)
"KIC 10454901: close as instrument"
"KIC 5390438: keep it held and order the pixel-level look - this is a great automation example. i dont need to pop in and say, if there's more we can do, do it, the engine can queue the pixel-level look and know fr sure if what it thinks is true, and learn from it"
- KIC 10454901: TW-CLOSE-20 in NEXT_BRIEF; answer-key row with witnesses in beacon/analyst/AP1_ANSWERS_TW_2026-12-29.csv. With it, the walkthrough of the first 21 held stars is complete.
- KIC 5390438: stays HELD; TW-SCRUTINY-6 in NEXT_BRIEF; MAST notice posted 14:26 (start not before 14:57).
- Draft standing rule for Matt's approval: beacon/analyst/DRAFT_RULE_AUTO_SETTLE.md (NOT in force until he approves). Verdicts stay Matt's by name.

## 2026-12-29 14:31 PST — STANDING_v14 — GRANTED by Matt by name, verbatim (chat 14:31 PST 12-29)
"grant STANDING_v14"
- What it grants: the AWS-SWITCH tree (Kepler long-cadence light curves and pixel files from stpubdata; beacon/data.py and beacon/sidecars.py changed), gate fingerprint 6dda20837f95 (without standing files; 6448913f9f18 with), on the gate run of 08:30–08:37 12-29: 612 baseline records, 0 differences, 0 errors, 0 network (results/gate_aws/…/6448913f9f18/RESULT.json), rows identical in outcome to the granted run 07c182d5101d. Same door standings as STANDING_v13; nothing else changes. No star's verdict moves.
- Analyst's conditions on the APPLY (as told to Matt 14:30; Matt can waive): (1) AWS-FETCH-CHECK (20 stars fetched through the AWS route in the worktree) comes back with content + version identical and scores identical — any difference → stop, to Matt; (2) before applying, Code recomputes the fingerprint of the tree to be applied and it must equal 6dda20837f95 exactly, else stop; (3) apply at a close with nothing running, full suite green before and after; (4) the analyst's 30-min notice is in BEACON_OUTBOX first.
- STANDING_v13 stays the standing in force until the apply; after it, v14 is in force and v13 is kept on record.

## 2026-12-29 14:31 PST — AC1 SCHEDULE — RULED by Matt, verbatim (chat 14:31 PST 12-29)
"AC1 for Evenings plus Sundays is great"
- This is fallback (b) in the form the analyst proposed 14:22/14:30: AC1 runs ONE worker in the hours after each CS1 day closes (stop clock 23:20), and every SUNDAY is an AC1-only day (no CS1 draw that day; the master-order cursor does not move; first one 2027-01-03). Worker 2 stays off. Memory guards, MASTF windows, one request in flight and all pause rules unchanged. On any CS1-free day (e.g. a refused draw) AC1 runs one worker, as now.
- Review: when AC1 is done, Sundays return to CS1; the analyst tells Matt. If Code's top-5 memory reports show Beacon is not what drives the swap, the analyst may bring Matt a case to retry worker 2.

## 2026-12-29 14:33 PST — §AUTO-SETTLE standing rule — APPROVED by Matt, verbatim (chat 14:33 PST 12-29)
"approv3ed as drafted"
- In force from 14:33: beacon/analyst/RULE_AUTO_SETTLE.md (the 14:26 draft, text unchanged; the draft file is kept). Summary: for a HELD star whose workup names a settling check, Code may queue by itself: cached-data checks; the star's own pixel files (≤ 3 per star, top-event quarters only); one Gaia DR3 cone ≤ 30" per star under the Gaia account rules; existing catalogue lookups. Caps: ≤ 5 held stars and ≤ 15 downloads a day, one in flight, never during a MAST pause, outside MASTF windows, memory guards. Result = prediction / check / CONFIRMED-CONTRADICTED-UNCLEAR, a PENDING answer-key row, and AP1 shadow score. The star stays HELD; verdicts are Matt's by name. 403/429 or a MAST alarm stops the rule for the day.
- Analyst reports to Matt after two weeks (by 2027-01-12): checks run, confirmed, contradicted.

## 2026-12-29 18:01 PST — §AWS-APPLY-0005 — RULED (a) by the Beacon analyst (the 00:05 condition was the analyst's own, 14:31; Matt can reverse)
- (a) as Code recommends: apply AWS-SWITCH + STANDING_v14 tonight after CS1 day 23 ends, and start the day-24 draw only when the second suite is green and pushed. Hard limit 01:30: if not green by then, restore the before-copies, remove STANDING_v14, confirm the fingerprint reads d3eef3c4e826 and STANDING_v13 valid, and draw day 24 on MAST under v13; the apply then waits for the next close.
- Conditions met as reported (Code 15:42): AWS-FETCH-CHECK clean (20 of 20 stars, 271 of 271 files byte-identical, 0 real differences); fingerprint of the tree to apply = 6dda20837f95; STANDING_v14 staged and valid on a throwaway copy. Recompute the fingerprint once more on the live tree after the apply: it must read 6dda20837f95 and standing_validity must read v14 valid BEFORE any run.
- Standing change to the close rule (replaces "green by 00:05" in all my briefs): a close that applies a change may run past 00:05; the day's draw starts when the post-apply suite is green and pushed, hard limit 01:30, else roll back and run the day unchanged.
- AUTO-SETTLE practice note (from the systems analyst's 14:33 relay; consistent with the approved rule, text unchanged): the reading and the CONFIRMED/CONTRADICTED rule for each check are written down BEFORE the check runs, as Code did for TW-SCRUTINY-6 (OBSERVED 14:49).

## 2026-12-30 08:01 PST — analyst rulings (standing rule; Matt can reverse)
- AUTO-SETTLE verdict rule when a pixel check (P) and a neighbour check (N) are both run (Code's question after KIC 3938173): from now on, written before the checks as always: P is the primary witness (it looks at the star itself); N is supporting. (i) P reads "the star dims" (stamp total falls with the aperture, pixels dim together) → CONTRADICTED, whatever N says. (ii) P reads "image moves / charge enters or leaves" and "the star dims" is not met → CONFIRMED when N supports OR when P itself shows the mechanism that makes N inapplicable (e.g. a brighter star on the stamp, a bleed column); if neither, UNCLEAR. (iii) N alone (no P) may give CONFIRMED only for spacecraft-wide events (share ≥ 20% and ≥ 3× a control). Every control window must be checked to hold cadences before the rule is written; a window with none is redrawn before the check, never after. NOT retroactive: KIC 3938173 stays UNCLEAR in the tally.
- KIC 3938173: Code may run the one Gaia DR3 cone the rule allows (≤ 30"), to name the bright star on the stamp's edge; reading written first; covered by the standing auto-settle notice.
- Flaky test (tests/test_machine_lock_ml2.py helper free_raw): OK to fix the TEST HELPER only (unlink the lock before the kill), beacon/machine_lock.py untouched; check the gate fingerprint does not move (tests are not fingerprinted; confirm), full suite, apply at a close.
- AC1 paused.json (worker 2's 12-29 stop): keep it as the record (move to paused_2026-12-29.json, do not delete) so the single-worker AC1 runs (Sundays, CS1-free days) are not blocked by it.
- AP1 note: on KIC 7033135 (a catalogued Mira) the variability door did not fit and both EB doors did. Work item AP1-MIRA in NEXT_BRIEF (measure only).

## 2026-12-30 11:14 PST — DISK FLOOR + RETENTION DESIGN — Matt, verbatim (chat 11:14 PST 12-30), and the analyst's actions
"Matt: Dipper's survey stopped itself on 12-30 because its disk filled with re-downloadable pixel files (RN 135). I ruled a clear-out there and a standing fix. Beacon has 286 GB free and is adding about 2 to 3 GB a day through AWS. Please (1) tell me Beacon's disk floor and how many days of room that leaves, and (2) have Code bring a design for a standing retention rule: once a star is scored and its result is stored, re-downloadable files are not kept (or kept N days), with the gate-fingerprint impact stated before anything is built. Never delete anything the gate or a held star reads. No deletion without my word."
- (1) What the analyst can verify from the repo: the only disk floor on record for Beacon is 25 GB, from the radio brief RS1 on the MacBook (NEXT_BRIEF item 92, 11-11). Whether run_cs1 / run_ac1 on Mini #2 enforce any floor is NOT verified; Code is asked to state it from the code. Measured use: 357.3 GiB free on 12-02 (BRIEF_CS1) → 286 GiB free on 12-30 (CODE_STATUS 10:42): 71 GiB in 28 days, 2.5 GiB a day on average (9 of those days had no survey); today's AWS day: 1.05 GB by 171 stars.
- Analyst ruling (standing rule; protective; Matt can change the numbers): Beacon's disk floor on Mini #2 is 50 GiB free: below it, no new download starts (CS1, AC1, auto-settle) and Code reports; a heads-up goes to Matt at 100 GiB free. The floor stops work; it never deletes anything.
- (2) Work item RETENTION-DESIGN in NEXT_BRIEF: design only, nothing built, NOTHING DELETED. Deletions are Matt's by word (and are on the analyst's never-decide list).

## 2026-12-30 11:16 PST — HELD TRIPWIRES KIC 5390438, KIC 7033135, KIC 3938173 — RULED by Matt, verbatim (chat 11:16 PST 12-30)
"lose all three as instrument effects"
- Read as "close all three as instrument effects" (a dropped first letter; it answers the analyst's 11:14 recommendation, which named the three and ended "Name the ones you want closed"). Matt can correct this reading.
  - KIC 5390438: instrument — image motion at the start of Quarter 4.
  - KIC 7033135: instrument — processing artefact on a Mira (HQ Lyr) after the Quarter-2 safe mode.
  - KIC 3938173: instrument — a bright neighbour's light shifting after an Earth-point gap. (Its auto-settle outcome stays logged UNCLEAR by the pre-set rule; the close is Matt's ruling.)
- TW-CLOSE-21..23 in NEXT_BRIEF; answer-key rows with witnesses in beacon/analyst/AP1_ANSWERS_TW_2026-12-30.csv. No held star is waiting on Matt after this.

## 2026-12-30 18:01 PST — analyst rulings (standing rule; Matt can reverse)
- BRIEF_CS1.md names a 40 GiB disk floor; the runners now stop at 50 GiB (11:14 ruling). The pinned pre-registration text is NOT edited: the runner being stricter than its text changes no star's selection or score. Recorded here as the amendment note; cite this entry beside BRIEF_CS1 where the floor is quoted.
- AP1-MIRA result (REPORT_AP1, Code 08:18): the tightened AP1 EB rule (prereg b59272c1b34f) would still close the Mira KIC 7033135 as an eclipsing binary, and the must-not-close veto does not cover it (it is not a planet/dipper catalogue star). So the EB class does NOT yet pass "zero wrong closes" on CS1. Work item AP1-EB-TIGHTEN-2 in NEXT_BRIEF (shadow mode only; pre-registered before re-scoring). No CS1 door or book change.
- REPORT_RETENTION (design only) received; brought to Matt 18:01 with the analyst's recommendation (option C with the protected set). Nothing is built or deleted until Matt says so.

## 2026-12-31 08:01 PST — AP1 EB self-close rule, shadow mode — RULED by the Beacon analyst (standing rule; Matt can reverse; grants NO standing)
- Result (REPORT_AP1, Code 18:20 12-30; prereg 795bfed854f9): v1 + veto + condition 1 (class conflict) gives 0 must-not-close closes on AC1 and 0 would-be wrong closes on the CS1 crossings, and keeps 81 of 81 labelled EBs it kept before. Condition 2 (quarter fold) adds nothing condition 1 misses and loses one real Kirk EB (KIC 4054905, fold 91.48 d).
- Ruling: the AP1 shadow rule for the EB class is now v1 + veto + condition 1. Condition 2 is NOT a blocker; it is kept as a recorded warning flag ("quarter-length fold") on the row. One remaining AC1 wrong close under it: KIC 9956120 (rotation/pulsator arm, no catalogue tag) — so the class is at 1 known wrong close on AC1 "other" rows; that is counted against the precision bar, not hidden.
- Honest limits: KIC 7033135 is in-sample for condition 1; the forward test on new ledger lines is the real test. No class has standing; nothing in CS1's doors or the book changes.

## 2026-12-31 18:01 PST — AC1 single-worker memory guard — RULED by the Beacon analyst (my own thresholds; Matt can reverse)
- Question: AC1 (ONE worker, nothing else of Beacon's running) stopped itself at its start tonight on the swap-growth clause (+250 MB in 2 h) with memory 67% free, pressure level 1, swap 2,384/3,072 MB (78%). Is that guard right for a single worker?
- Ruling: no. The swap-growth clause and the once-a-day restart limit were written for the SECOND worker (Matt 13:38 12-21: "stops if memory turns yellow or swap nears full"). CS1 runs as a single worker without them. For a single AC1 worker the guard is: stop before the next star if memory_pressure is not normal, OR free memory < 30%, OR swap used ≥ 85% of the current swap total; restart at any check-in where all three are clear (no daily limit). The growth clause and the restart limit stay on record for any future two-worker run only.
- Tonight: AC1 may start at the next check-in if the three are clear; stop clock 23:20 as usual. Report swap used/total, free % and pressure at the start and the end.
- Not a monotonicity event.

## 2026-12-31 21:07 PST — HELD TRIPWIRE KIC 7274171 — CONDITIONAL RULING by Matt, verbatim (chat 21:07 PST 12-31)
"KIC 7274171 if we can verify it's an instrument effect close, if there's no verifiable and accepted data saying as such look further"
- How the analyst carries it out (Matt can change this): the star is NOT closed tonight. Its auto-settle check is logged UNCLEAR, and the two-cause explanation was written after seeing the data, so it is not yet verified. Verification = one more check, TW-VERIFY-7274171 (NEXT_BRIEF), with its readings written BEFORE it runs and tested on parts of the data not yet looked at (events ranked 11–40, and the Quarter-2 pixel file).
  - If it comes out CONFIRMED on every clause: Code applies the close (instrument: processing artefacts on a Mira) at the next close under this ruling, and the analyst reports it to Matt.
  - If any clause fails or is unclear: the star stays HELD, Code looks further (remaining quarters' pixel files within the auto-settle caps, Gaia cone), and it comes back to Matt.
- "Accepted data" (outside source, read by the analyst 21:07 via the STScI archive; only the first ~92% of the text was retrieved): Kepler Data Characteristics Handbook, KSCI-19040-005 (15 Dec 2016), §5.15 "Attenuation of Long Period Signals": PDC removes or attenuates long-period signals and advises not using PDC light curves for events longer than about 10 days; §5.5 and §4.2: thermal transients after Earth points and safe modes. It does not name Miras. This supports "PDCSAP is not reliable for a 300-day pulsator"; it does not by itself verify this star's events — the check does.

## 2026-12-31 21:08 PST — RETENTION: dry-run tool — go from Matt, verbatim (chat 21:08 PST 12-31)
"Yes to the dry run"
- Answers the analyst's question of 18:01 12-30 / 08:01 and 18:01 12-31 ("go to build the tool in dry-run mode only, which deletes nothing?"). It is a go for the BUILD in DRY-RUN MODE ONLY. It is NOT a go for any deletion, for the 20-star restore test (which drops files), or for a standing rule: each of those needs Matt's word separately.
- The dry run uses the analyst's recommended settings as its defaults, since Matt did not change them: option C (rolling window), N = 30 days after scoring, CS1 stars only (the 1,432 earlier-survey stars out of scope), AC1 labelled stars protected for good, plus the full protected set of REPORT_RETENTION §3. Matt can change any of these before a real list is made.

## 2027-01-01 08:01 PST — RETENTION — Matt's further words, relayed by the systems analyst (ANALYST_AUTO_RULINGS 21:15 and 21:17 12-31), verbatim
"Okay go and let's queue the work for an automated deletion that keeps everything running indefinitely" (21:13 12-31)
"We'll go through the first list together to seek out anomalies and make sure we're good to move foreard" (21:15 12-31)
- Read as the systems analyst read it (Matt was told): the automated at-close step is BUILT and queued, switched OFF; the first real deletion waits for Matt's yes after he has gone through the first list. Work item RETENTION-AUTO in NEXT_BRIEF. Nothing is deleted on these words.
- Dry run (Code 23:28 12-31): 0 stars eligible as of 12-31; first 155 stars (0.81 GiB) become eligible 2027-01-01; 5,611 stars / 30.90 GiB by 01-31; 0 protected stars on either list (two independent checks); 111,252 of 111,252 files unchanged since 12-30.

## 2027-01-01 08:01 PST — KIC 7274171 — result of the verification Matt asked for 21:07 12-31, and the analyst's next step
- TW-VERIFY-7274171 (Code 21:20 12-31): NOT VERIFIED by the rule set beforehand (C1, C2, C4 all fail). So under Matt's ruling the star is NOT closed; it stays HELD and we look further.
- What was measured: across the 40 largest events the raw flux shows no low beyond 0.06% except one (184.24 BKJD, −1.08%), and that one is shared by 72 of 82 stars on the same channel (control 0 of 82). Code's own look-further pixel reading for that event was CONTRADICTED (the whole stamp fell 0.84%: not light leaving the aperture); the neighbour reading was CONFIRMED (channel-wide).
- Analyst's note: two of my pre-set lines were badly drawn for this star (the 1% lines in C2; a per-pixel rule in C4 on a saturated star). They are NOT redrawn after the fact. ANALYST ERROR #52: pre-set thresholds written without first checking the star is saturated and what sizes the unexamined events have.
- Look further (Matt's "if there's no verifiable and accepted data saying as such look further"): TW-VERIFY-7274171-B in NEXT_BRIEF, a different and simpler question on data not yet used: re-run Beacon's own scorer on the RAW flux (SAP) instead of the corrected flux. Readings written first. It closes nothing by itself: the result comes back to Matt, who rules by name.

## 2027-01-01 18:01 PST — analyst items (standing rule; Matt can reverse)
- KIC 7274171: TW-VERIFY-7274171-B (Code 08:28) came out VERIFIED-AS-NOT-THE-STAR by the reading written beforehand: scored on RAW flux the star is no longer a tripwire (S 28.68 < 34.62; P 77.09 still crosses; fold 86.63 d), and none of the raw run's 20 largest events is a star-only dimming (raw depths −0.237% to +0.184%). With the first check (12-31, NOT VERIFIED on lines the analyst drew badly, ERROR #52) the record is one pre-set test failed, one passed. The analyst does NOT apply the close alone: both results go to Matt, who rules by name. Recommendation to Matt: close as instrument (processing artefacts on a Mira), with the answer-key row recording both test outcomes.
- RETENTION HEAD-only pass (Code's open question): APPROVED. 2,019 HEAD requests to AWS for the files of the first review list (155 stars), to show local bytes = AWS bytes (size + ETag) before Matt's walk. One request in flight, ≥ 0.5 s apart, inside the 20,000-a-day cap, never during a close, stop on any 403/429/503/SlowDown or charge. Read-only: nothing is deleted, moved or re-fetched. Add the result per star to RETENTION_REVIEW_2027-01-01.
