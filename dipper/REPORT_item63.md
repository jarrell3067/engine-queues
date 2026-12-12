# REPORT — item 63: clear the board + standing health checks (Mac mini #1)

Started 22:47 PST 11-22 alongside kepler_survey_v37 (loop pid 9740, never stopped by
this item). Status at 22:58: A, B, C, E, F done; D built and tested, **deploy held for
Matt** (reason below); G = this file, updated each check-in until the board is clear.

## Alerts, before → after, by tier (bell count excludes `expected`)

| tier | before (22:51) | after now | target | what is left |
|---|---|---|---|---|
| blocking | 0 counted (+1 expected: serve-read-only) | 0 (+1 expected) | 0 | nothing — read-only is by design while the survey owns results/ |
| integrity | 4 | 4 | 0 | orphan bundle (D, deploy held), KIC 12169787 (Matt, RN 78a), 2 identity contradictions (Matt, RN 78b), 45 records with stale archive stages (external archives, queued; was 25 at 22:51) |
| workable | 5 | 5 | — | 585 auto-closes, 74 propose, 60 + 32 review prompts (Matt, RN 78c–e); 1 pixel triage (MAST, queued) |

After the D deploy, integrity drops to 3 (measured on a shadow: unexplained 1 → 0,
superseded 7 → 8, only KIC 4586482 moves). Full rows: `scratchpad/item63/ALERTS_2253.md`.

## What was fixed (AUTO, `scratchpad/item63/FIXES.md`)

1. RUN_STEPS.md: one serve agent (`com.dipper.serve` serves 8787 and the 8788 phone view);
   serve-phone marked obsolete; restart only com.dipper.serve. Pre-edit copy kept.
2. CODE_STATUS line 1: stale "git push FAILS" blocker cleared (Mini git 0/0 vs origin).
3. Machine lock and wait file checked: held by the live surveyloop, 0 waiters, nothing dead.

## Code fix (D) — ready, deploy held

`dipper/integrity.py` (reporting-only; NOT in TRUTH_FINGERPRINT_MODULES, so the gate key
stays 189af0f19e39): `classify_orphan_bundles` now treats a bundle as explained when a
NEWER regen copy of the same star and campaign carries a verdict (`_regen_reversal`).
Case: KIC 4586482, set aside on koi_fp_v3 (09-04), closed by Matt's item 56 on its regen
copy. Shadow: `scratchpad/item63/shadow/` (integrity.py sha256 0437c0b3…, new test
`tests/test_item63_orphan_regen.py` sha256 28095f2f…). Tests from a scratch root whose
dipper/ was the shadow: new test 6/6, test_dossier_invariant OK; live-data comparison as
above.

**Why the deploy waits:** surveyloop hashes dipper/*.py at start; ANY change makes it
deploy-stop (mid-batch it terminates the survey child; at a boundary it refuses to
launch), and a deploy stop is a human-resume stop — Matt resumes, Code does not. The loop
chains batches with no gap, so "between batches" does not exist unless Matt stops it.
After deploy: sequential suite (tests/run_suite.sh) + `dipper checkpoint` gate status on
189af0f19e39, restart com.dipper.serve only (stop/start), commit + push from the Mini.

## DASH (standing-loop item 4) — built in the same shadow, deploys with D

Audit of the Mini's live board (ssh tunnel, 23:23): no MacBook paths, no Desktop paths; the
"Engine state not checked" row exists only in the static build and the served page replaces
it with "Engine running"; the alert count (1 + 3 more integrity notices) matches the
inventory. Gaps found and built in `dipper/cabinet.py` (shadow): a **Machine** row ("Mac mini
#1 — Matt's Mac mini (Mac14,3, arm64) · board built here", measured, label from
`MACHINE_LABELS`), the truth gate's **run time**, and a **Memory** row (live free % and swap,
plus worst/max from `scratchpad/mini_logs/memory.md`). New test test_item63_dash 11/11.
Kit: `scratchpad/item63/DEPLOY.md`. The duotransit card's "26 failed archive stages" vs the
integrity row's "25 records" is a unit difference (stages vs records), both labelled.

**Audit pass 2 (23:55):** every drawer scanned for unknown/unavailable text. All hits are legitimate: d-gaps (32) and d-overview/d-campaigns describe checks that could not run, and the one bare "unknown" in d-findings is the `unknown` disposition row of the glossary ("we can't tell yet"), not an uncomputed cell. Nothing new to build.

**Phone view (8788), 01:53:** text scan of the served page (200, 8.3 MB). Its paths are the Mini's own repo path (`/Users/mattjarrell-ss/Developer/dipper-engine`, identical on both machines) inside copy-ready commands — not MacBook paths. 8788 answers `/status` (200, 8.7 s, during the survey), and the page carries the same engine poller as 8787, so its static "Engine state not checked" row and the staleness strip's build-time wording are the pre-JS placeholders the board also has. The one "unknown" is the glossary disposition. What a text scan cannot show is the JS actually replacing them on the phone; that is test_ew_phone's job, which needs Chrome on the Mini (RN 78g).

**Blocker found (RN 78g):** Google Chrome is not installed on the Mini. 7 suite files drive
headless Chrome and count could-not-measure as FAIL, so the suite cannot pass on the Mini —
which blocks this deploy and every later one until Matt installs Chrome or rules otherwise.

## What waits on whom

- **Ruled 00:45 (analyst, logged):** 78a (b) one re-search of KIC 12169787 at the next loop stop (the loop chained v37 → v38 generation at 00:46 with no MAST gap); 78f (b) deploy at the morning restart test; 78g (a) Matt installs Chrome first.
- **Matt (RN 78):**
  b) KIC 7024222 / 7024511 EB identity contradictions; c) 585 auto-closes; d) 74
  `dipper propose` (API spend); e) 92 review prompts; f) when to deploy D + DASH;
  g) install Google Chrome on the Mini (suite prerequisite).
- **MAST queue (behind the survey, one request at a time):** 45 (was 25) `dipper archcheck`
  re-runs (canaried) (`dipper vet "KIC 8984453"` done 06:25). The survey keeps its one MAST
  search in flight continuously, so these run only when the loop is stopped.
- **00:52 update (CODE-FIX, BUILT 01:26 in the shadow, deploys with D):** the 60 s heartbeat read timed out twice (00:22, 00:52), each time just after the /status key changed (00:52 = v37's batch end). Cause, from `serve.cached_status_text`: the request that finds the key changed computes the body INLINE with no bound (only waiters are bounded at STATUS_WAIT_S = 30 s), and a recompute takes ~150 s under survey load. Reads seconds later return in 0.06–4.5 s. Mitigated in the heartbeat script (one retry, which is a bounded waiter and gets the last good body). A proper fix would recompute in a background thread and serve the last good body to the trigger too; that is a serve.py change (not fingerprinted) for the same deploy window as D.
- **01:26:** built — `dipper/serve.py` (shadow sha256 8e8a9d85…) computes the /status body on a daemon thread and bounds the starting request like every waiter; new test test_item63_status_bg 9/9 on the shadow and 3 FAIL on the live serve.py (so it is not vacuous); test_serve_read_only 30/30 on the shadow (T4 single-flight, stale fallback, 503 path, mutant). Added to DEPLOY.md. Live dipper/ untouched; the survey loop was never stopped.
- **02:55:** morning-stop kit ready — `scratchpad/item63/preflight63.py` (read-only deploy gate) and `scratchpad/item63/rn78a.py` (RN 78a re-search: dry-run/--apply row move + v36's recorded command); both dry-run clean. DEPLOY.md now runs: preflight → swap → suite → checkpoint → serve restart → commit → 78a → Matt resumes.
- **03:24 (observation, not a fault):** v38 FINISHED 50/50 ok, 0 error (good Mini batch 2 of 3). At the batch edge two `dipper status` rebuilds ran together — one spawned by the board server at 03:22:16 (the first /status poll after v38's rows landed moved the fingerprint; this one was the heartbeat's), one the loop's own at 03:22:24. Free memory touched 31% and the loop logged `waiting: memory free 31% < floor 35%` at 03:24:00 — a pacing wait that re-polls, not a stop; 53% free at 03:24:1x. Writes are temp-and-rename, so the overlap cannot tear a file, but the duplicate build costs memory exactly at the batch edge. Candidate for later (needs a ruling, touches serve/ledger): let a serve-spawned build defer while the loop's own status build holds the results dirs.
- **04:23 re-inventory (live /status, body computed 03:57):** the SAME 10 alert ids as the 22:53 inventory — none new, none gone. Counts grew with v37 + v38, as expected from new batches: open candidates 167 → 174; auto-closes 585 rows/526 stars → 598/539; `dipper propose` rung 74 → 80; FOLD-RECOVERED prompts 32 → 33; escalation dossiers 60 → 60; pixel triage 1 (KIC 8984453). Integrity still 4 (orphan bundle, KIC 12169787, 2 identity contradictions, 25 archive stages). RN 78c–e quote the 22:53 numbers; these are the current ones.
- **04:55 — my sync mistake, caught and undone before it acted.** Sync (b) at 04:52:05 passed the four excludes as one unsplit zsh word, so they matched nothing and the MacBook's 11-21 `STOP_SURVEY` + `SURVEY_LOOP_STOPPED` landed on the Mini (old mtimes; ctime 04:52:05 gave it away). The loop reads stop files only at waits and before a launch, so v39 (27/50) was never touched, but after v39 it would have STOPPED on a stop file no human set there. Both files moved to `scratchpad/item63/sync_mistake_0452/` with a note (nothing deleted; MacBook copies untouched); no `*.lock` moved either way. The sync now runs from a script with the excludes in a bash array and a dry-run guard that refuses if a stop file or `*.lock` is in the transfer list (self-tested). Lesson L0546.
- **05:4x — 4th held fix found while auditing the board (DASH): a pool tile that could be computed and wasn't.** The kepler-active card reads "POOL RE-DERIVATION DID NOT ADOPT … McQuillan+2014 unavailable". Measured: 64 of 65 auto-stale attempts since 11-01 failed this way on both machines. Cause: CDS's main VizieR host answers 404 "Page unavailable" (RN 60 already records it as down); archcheck falls back to CfA/IDIA, but `targets._mcquillan_rotators` used astroquery's CDS default alone and turned the 404 into an empty set — which also put kepler-active target selection on its brute-scan fallback. Fix in the shadow: walk archcheck's one mirror list. Hermetic test 8/8; live 9087 rotators from CfA in 4.1 s. `targets.py` is not fingerprinted (gate key unchanged); it deploys with the other three at the morning stop.
- **05:5x — ESA's Gaia archive is DOWN for maintenance (no end time posted), and it is reaching new candidates.** `gea.esac.esa.int/tap-server/tap/sync` answers HTTP 200 with an "ESDC Archives downtime / Maintenance ongoing" HTML page (measured 05:5x 11-23; ESA points to its bulk CDN and partner data centres meanwhile). Two effects, both recorded honestly as could-not-run, never as a pass: (1) the survey-time Gaia blend scan reads `scan unavailable (E19)`, flag None, on **19 candidates** — 8 of v38's 12 and all 11 of v39's (first 02:45, one last success 03:20, none since); `pixelvet.blend_scan_state` renders each as "did not run", not "no neighbour". (2) archcheck stage 2 records `response lacks 'source_id' header: '<html…'` (34 such texts on the board) — its header check doing its job. Consequences: the queued 25 `dipper archcheck` re-runs must wait for a Gaia canary to answer (they would fail stage 2 again now); and nothing re-runs a blend scan alone, so the 19 holes stay until a backfill is ruled — **RN 78h**.
- **06:22 — v39 FINISHED 50/50 ok, 0 error (05:57), third good Mini batch in a row (v37, v38, v39).** The heartbeat's gate now reads `MACBOOK DELETE: criteria 1–2 MET — awaiting Matt 3–4` (max swap 1.32 GB over 29 samples, 0 red pressure). Nothing on the MacBook is touched. The loop now waits on its daily cap until 00:00 11-24, so no survey runs and Dipper holds no MAST request — the window the morning stop needs. Used now for the one Gaia-independent MAST row: `dipper vet "KIC 8984453"` (kepler_survey_v30, never triaged — its 11-15 auto pixel triage died on a MAST `RemoteServiceError`), run 06:24 as a single request, log `scratchpad/item63/vet_kic8984453_2026-11-23T06-24-05.log`.
- **06:27 — KIC 8984453 worked through the ladder (MAST row cleared).** `dipper vet` 06:24-06:25: ON-TARGET / INCONCLUSIVE (2 Q5 events, centroid 0.44-0.47 px, single-pixel 45-47%; blend scan did not run — its 11-15 Gaia timeout, stated as not-a-finding). Then the ladder's next step, `dipper workup` 06:26-06:27 (cached data, no download): **ESCALATED** — raw-truth supports-activity (0.99 survives the wider window) and diffuseness supports-activity, but one of its two structures (BKJD 476.33) runs off the data edge, so the battery DOWNGRADED to escalate rather than auto-dispose on the survivor; duration threshold-sensitive, rotation/recurrence/flare not measurable. No verdict written. Board effect: workable pixel-triage 1 → 0; the escalation dossiers gain this star (RN 78e's human-review list). Logs: `scratchpad/item63/vet_kic8984453_2026-11-23T06-24-05.log`, `…/workup_kic8984453_2026-11-23T06-25-59.log`; reports in `results/kepler_survey_v30/`.
- **06:5x — Beacon's BKJD 1120.84 (Q12) pointing/background event, checked against Dipper's record (read-only).** Over 3247 Kepler stars (one record per star, 99,794 dips): 56 stars dip within ±0.5 d of 1120.84 against a mission median of 55 per 1-day window (0.2σ, 56th percentile); at ±0.03 d, 5 stars vs a Q12 median of 4 (0.3σ). **No shared-time excess in Dipper's dip lists** — Beacon saw it in background/centroids, which Dipper's flattened light curves need not show. Two OPEN candidates dip 0.25 d earlier: KIC 5962877 (kepler_survey_v34, BKJD 1120.577) and KIC 8479655 (regen_v1 kepler-active v3, BKJD 1120.598, its residual event); 8 and 7 stars share those ±0.03 d windows (1.3σ / 1.0σ vs median 4) — not a cluster, but worth a line when a human reviews them (check Q12 pos_corr/background at those cadences). No record changed.
- **07:25 — stale archive stages re-measured: 45 records, not 25** (live `/status` integrity.stale_archive_stages 07:25 11-23, Mini, HEAD 2ac3872c+; board delta was 43 → 45 today). All 45 are external-archive failures, none a code fault: 28 Gaia stage-2 (18 the ESA maintenance page, 9 connect timeouts rc=28, 1 HTTP 429), 14 SIMBAD stage-1 (13 timeouts rc=28, 1 no CDS host answered), 5 VizieR keyword catch-all (stage 3; RN 67 routes it IDIA-first with a 300 s wait and IDIA did not finish), 1 KOA NIRSPEC (stage 5). By run: v29 8, v30 1, v32 1, v33 1, v34 11, v35 3, v37 1, v38 9, v39 10. The rise since 22:51 is v37–v39 reaching archcheck while Gaia is down. They stay queued as one-at-a-time canaried `dipper archcheck` re-runs once a Gaia canary returns a `source_id` header (still the HTML page at 07:25). No code change: the catch-all wait and mirror order were ruled in RN 67.
- **08:22 — Gaia is back; the 45 archcheck re-runs started.** At 08:22 PST 11-23 the ESA Gaia TAP returned a real `source_id` row; the canary (SIMBAD and Gaia cones at HD 209458, a known hit) passed at 08:25. With the loop idle on its daily cap (no Dipper MAST request in flight), `scratchpad/item63/arch_rerun.py` runs `dipper archcheck` on the 45 listed records ONE AT A TIME (pid 18417; log `scratchpad/item63/arch_rerun_2026-11-23T08-24-51.log`; dry-run plan `arch_rerun_plan.txt`). Each star re-runs exactly the stage set its stored block holds, because a `--stages` subset REPLACES the current block (the old block is kept in `archive_check_history`, append-only). archcheck writes only that block, under the star lock — never a verdict. The runner re-checks the canary every 8 stars and aborts on a blank, and stops before the next star if `scratchpad/item63/ARCH_PAUSE` exists (to be touched before item 64), if the loop leaves its wait, or if swap > 4 GB or memory free < 20%. The 19 survey-time blend scans (RN 78h) are a different record and are NOT touched by this.
- **Watch:** `/status` recompute ran 144–158 s past its 30 s bound under survey load
  (the board served its cached body); if it persists when no survey runs, it becomes a
  code-fix.
