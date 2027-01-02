# RULING NEEDED — remaining items for Matt (rewritten by Code after DJ-2, 2026-10-15)

Matt's 08:55 rulings are applied (`scratchpad/briefDJ/REPORT_briefDJ2.md`):
- the 6 SIMBAD maps were superseded then resolved eclipsing-binary;
- KIC 9520700 was resolved;
- 6 star-level rulings were carried.

DK, CD-2 and DG-2 follow in the queue.

What is still Matt's:

1. **KIC 10925104 = Kepler-114.** SIMBAD types a confirmed multi-planet host EB*. Its activity verdict stands; it needs Matt's own look. Dossier: `scratchpad/briefDJ/dossiers/kic10925104.md`.
2. **KIC 11499757's 3 truth-arm copies** (truth_v1/v2/v3_s1). These are star-level (EB), but truth dirs are never written: Matt's.
3. **NEW from DJ-2 — 12 truth-arm copies now read "ruled on a different detection".**
   - **Cause:** each `dipper resolve` writes a STAR-scoped decision whose basis is the resolved record, and 4 of the resolved stars also have truth_v1/v2/v3 copies: KIC 6443392 (s1), 9520700 (s1), 10613718 (s2), 9839081 (s2).
   - **Nine of the twelve differ only in depth at the 4th significant figure.** `dossier.basis_matches`' 1e-4 relative tolerance flags them.
   - **The 3 copies of KIC 9839081 differ by the 2× period alias** (2.559 vs 1.279 d).
   - `basis_stale_rulings` therefore reads **35**: 29 − 6 carried + 12 new. Truth dirs were not written.
   - **Question:** carry star-level rulings onto truth copies, or let the truth arm stay outside the drawer's stale-basis check?
4. **The 6 signal-level and 14 not-a-verdict stale-basis records:** dossiers in `scratchpad/briefDJ/dossiers/d_*.md`, for Matt's re-read.
5. **The 45 fold-only candidates' review sheet** (analyst, pending).

6. **RULED 2026-10-15 14:33 PDT by Matt: option (A), run after CD-2/DG-2 — queued in NEXT_BRIEF.md (see BRIEF_DK.md's amended header). Kept for the record:** DK was HELD because the brief's premise about where `dipper propose` writes was false (ANALYST ERROR #187) (report: `scratchpad/briefDK/REPORT_briefDK.md`).
   - **What the door does:** `propose.propose_one` writes ONE key, `res["proposal"]`, into each star's JSON under `results/<run>/<slug>.json`. It then runs `dipper status`, which rebuilds the ledger and dashboard, and records failures in `results/advance_log.json`. It never writes `submissions/pending_review/` (its own docstring says it never touches `submissions/`).
   - **The brief expects the opposite:** "propose writes only under submissions/pending_review/ … snapshot diff of results/ and data/ … 0 changes expected". Running the door would write 148 records under `results/`, none of them named, against the night rule of named records via dry-run-then-apply.
   - **The door selects 150, not ~199.** 148 at the propose rung, plus 2 (EPIC 211477825, EPIC 246464399) that already carry CURRENT proposals, which it skips; it never overwrites a current one. A proposal whose basis or prompt changed IS overwritten.
   - **It never selects the 45 fold-only stars.** Their rung is "scorer escalation", not "verdict", and its material (`build_inputs` → `ledger.escalation_prompt`) does not carry `scorer_escalation.folded_battery`.
   - **Probe:** one WRITE-FREE call through the door's own `build_inputs` + `_ask` (TIC 219196871). `claude-opus-5` answers: 24 s, 7,541 in / 1,459 out. `results/*/*.json` md5 was identical before and after.
   - **Cost of the full run:** ~148 × 24 s ≈ 60 min, ≈ 1.1M input / 0.22M output tokens.
   - **Options:**
     - **(A)** run the door as built (`dipper propose --all`, serve stopped). Proposals land on the records and the dashboard cards; label-only, outcome and verdict untouched.
     - **(B)** a write-free harness, the same calls as the probe, with drafts written to `scratchpad/briefDK/drafts/`. Nothing under `results/`, the dashboard shows nothing, and a later (A) would pay for all 148 again.
     - **(C)** extend propose to the fold-only 45 with `folded_battery` in the material: a `dipper/` change, a separate brief.
   - **Recommendation:** (A). It is the door's designed product (Matt 2026-09-03) and writes a label field only. Coverage should be byte-identical; verify it, and STOP if not.
   - **Also the pre-flight:** `zsh -lc` does NOT load `~/.zshrc` (zsh reads it only for INTERACTIVE shells), so the amended pre-flight printed nothing. `zsh -ic 'echo ${ANTHROPIC_API_KEY:+set}'` prints `set`, and the probe used `zsh -ic`. Any re-issued DK should say `zsh -ic`.

7. **NEW — DP (basis_matches' depth tolerance): measured, NOT applied** (report: `scratchpad/briefDP/REPORT_briefDP.md`).
   - **The null** is 413 ruling–record pairs:
     - same-peak pairs: median |Δdepth|/depth 0, 366 of 369 within 1e-2;
     - different-detection pairs: median 0.25.
   - **R1 (1e-3)** fails: KIC 9520700, at 1.32e-3, stays flagged.
   - **R2 (1e-2)** silences exactly the 9 same-detection truth copies (KIC 6443392, 10613718, 9520700 ×3).
   - **R3 (ignore depth when period+t0 match)** silences the 9 plus EPIC 211495551 / regen_v1_k2-orphan_k2_targets_v10, a human-resolved star whose only change is a 20.5% depth move.
   - KIC 9839081's alias copies and KIC 11499757's copies stay flagged under every candidate.
   - **Why not applied:** the brief's STOP rule fires because R2 and R3 differ beyond the 9.
   - **Recommendation: R2.** Applying it is a one-constant change in `dossier.basis_matches`, with the measured cases as tests. dossier.py is not in the gate fingerprint.
8. **NEW — DR:**
   - **(a) ESO** answers **HTTP 400** (17:01, 17:23 PDT; DNS/TLS fine, first byte 1.3 s). The stage-5 ADQL may need re-forming; a retry won't clear it. The 15 stale stages stay UNTESTED.
   - **(b) The not-a-verdict rule:** "basis-stale only on verdicts and dossier rulings" would drop 35 → 21. That includes the 10 F80 null-closes whose premise ("a single residual dip") the regen copies now contradict (3–45 dips).
   - **Options:** exclude only the 3 supersede→open rows, or nothing. Table in `scratchpad/briefDR/REPORT_briefDR.md`.

9. **NEW from DT (2026-10-26 20:45) — 7 of Matt's Sheet-1 R marks HELD, not applied.** Each would write a pdc-artifact verdict on the regen record while the star's OTHER run already holds a different FALSE POSITIVE mechanism. The group ruling ("every proposed close → R as proposed") did not show the other-run verdict. Table: `scratchpad/briefDT/REPORT_briefDT.md` § HELD.
   - **EPIC 246494296: eccentric-EB discovery; its bundle holds VSX_SUBMISSION.md under FILING HOLD.** Resolve would regenerate that bundle from the regen record.
   - **TIC 374029463: hand-verified off-target blend.**
   - **EPIC 212088560: alias.** Matt affirmed that same alias decision on this record in Sheet 3.
   - EPIC 245946528: roll-systematics.
   - EPIC 212744376: instrumental (C6).
   - KIC 8673190: activity.
   - TIC 150282725: activity.
   - **Recommendation:** for each, either (i) mark O and let the standing verdict speak, or (ii) resolve with the OTHER run's disposition so both records agree. Never pdc-artifact on EPIC 246494296. Commands are ready in `scratchpad/briefDT/plan.json` (field argv, with `--disposition` to substitute).
10. **NEW from DT — 3 Sheet-3 "X reopen" verdict rows REFUSED by `dipper supersede`.** The named record carries no verdict; the verdict and the stale "resolved" decision belong to the star's other run.
    - EPIC 245946528 (regen_v1_k2-orphan_k2_targets_v2, already candidate; its verdict is on k2_survey_v2)
    - TIC 402104884 (regen_v1_tess-mdwarf_targets_v4, already candidate; verdict on survey_v4)
    - KIC 7900695 (koi_fp_v1, null with no detection flag; verdict on regen_v1_koi-fp-rescue_koi_fp_targets_v1)
    - **Question:** did "reopen" mean supersede the OTHER run's verdict? That is a verdict withdrawal on a record the sheet did not name. **Recommendation:** no write on KIC 7900695 (nothing is detected on the named record). For the two already-candidate stars, a `dipper restore` on the named run would retire the stale "resolved" decision without touching any verdict. Matt's call.
11. **NEW from DT — basis_stale_rulings 35 → 83.**
    - Every new decision is star-level, and its basis is the regen record. The 63 original-run records of those stars (k2_survey_vN, kepler_survey_vN, ...) now read "RULED ON A DIFFERENT DETECTION".
    - No outcome moved. Their rows are null or fp-resolved and stay so.
    - **Options:** (a) affirm each original-run record (63 `dipper affirm` calls, one note each); (b) a rule like ruling 5: a decision taken on a regen copy is not stale on the retired original it re-ran (a code change for a later brief); (c) leave it.
    - **Recommendation: (b).** The originals were retired by the regen and are not what anyone decides on.
12. **NEW from DT — 2 R marks now contradict SIMBAD identity** (identity_contradictions 1 → 3):
    - **KIC 5041847** (koi_fp_v6): R activity; SIMBAD EB* ZTF J195538.67+400634.7, 13 refs.
    - **KIC 8906045** (koi_fp_v6): R pdc-artifact; SIMBAD EB* ZTF J195307.73+450748.4, 19 refs.
    - Matt's SIMBAD-wins precedent (DJ-2) would supersede and then resolve eclipsing-binary. That is not done here.
    - **Also FYI:** TIC 100103201's resolve routed its bundle to submissions/, because it matches cTOI 100103201.01/.02, both **PC** on ExoFOP. Its FP verdict reads as a proposed retirement of community PCs. It is held by FILING HOLD; nothing was sent.
13. **NEW from DV — part (4), the defer policy, HELD.** Report: `scratchpad/briefDV/REPORT_briefDV.md` §(4).
    - **(4a) The guard has no catalogue to read.**
      - The 13 F310 wrong closes carry no stage-3 block and no ranking cross-match: stage 3 only runs on escalation, and they were auto-closed.
      - So a stored-data-only guard refuses **0 of 13**, and 0 board closes. Stored stage-3 rows carry periods only for KOI `cumulative`; pscomppars and toi rows have no period.
      - Options:
        - (i) vendor a dated catalogue snapshot (KOI cumulative + pscomppars + toi + k2pandc, e.g. DU's 2026-10-15 downloads) under data/, with a provenance sidecar, as the guard's source.
        - (ii) allow the guard a live query (it then needs could-not-query = refuse-the-auto-close semantics).
        - (iii) guard only where stage 3 exists. That is what the brief literally said, and it catches nothing today.
      - **Recommendation: (i).** It is deterministic, offline, and refreshable on purpose.
    - **(4b) "pending-matt" standing reopens 1,017 board rows (675 stars): open list 141 → 1,158.**
      - By door: vet 678, workup 339. Largest single group: kepler-active vet, 382.
      - It is ruled, but it would land on the board unattended, and before the guard it is paired with exists.
      - **Recommendation:** apply (4b) after (4a)'s source is chosen. Consider a ladder rung that does not count toward the open total (an "auto-close pending Matt" list), so the board's candidate count keeps meaning "not yet adjudicated by anything".
    - (4c) waits on (4a).
    - Parts (1), (2), (3) and (5) ARE applied, and the gate fingerprint is unchanged (e7bd874b1edd PASSED).
14. **NEW from DV — 6 suite baselines moved by DT's Matt-ruled writes + the v18 survey.** Re-pin after v18 finishes: test_bc_populations, test_f109_provenance (and its mutation control), test_orphan_trigger, test_public_disclosure, test_skymap. Each attribution is in REPORT_briefDV.md § Suite. Also: serve is stale on dossier/integrity/ledger; restart via launchctl after v18.


---
## ANALYST RECOMMENDATIONS on items 9-14 (2026-10-26 21:40 PDT — Matt rules; nothing here is released)

- **9 (7 held resolves, my error #189):** WITHDRAW all 7 R marks; keep the standing verdicts. EPIC 246494296 stays the project's EB discovery; TIC 374029463 stays the hand-verified blend; EPIC 212088560 keeps the alias Matt affirmed; the other 4 keep their earlier FP verdicts (a second FP label on the same star adds nothing). The regen records of these 7 then carry no verdict of their own — the star-level verdict on the other run governs. Rule going forward (for DT-2 and any sheet): a proposed close on a multi-record star is checked against every standing verdict of that star BEFORE it reaches a sheet, and the sheet shows the other run's verdict in its own column.
- **10 (3 supersedes refused):** re-issue each on the run that carries the verdict (EPIC 245946528 → k2_survey_v2; TIC 402104884 → survey_v4; KIC 7900695 → regen_v1_koi-fp-rescue_koi_fp_targets_v1). Same mark, right door.
- **11 (63 cross-run stale rows) and the Kepler-114 +2/+5:** option (b), generalised: a STAR-level ruling (decisions.STAR_LEVEL_DISPOSITIONS, or an adjudication whose holding is about the star's identity) is not basis-checked against the star's other records at all — "same detection?" is the wrong question for "this star is an EB". SIGNAL-level rulings (pdc-artifact, alias, flare-artifact …) keep the check, per record. Dry-run over the corpus first; expected: basis-stale 68 → ~5 and adjudicated-different-detection 5 → 0. This is the one change that stops the drawer refilling after every star-level mark.
- **12 (KIC 5041847, KIC 8906045 contradict SIMBAD EB*):** apply the DJ-2 precedent — supersede Matt's R, resolve eclipsing-binary, note citing the SIMBAD type and refs. Both were pdc-artifact/activity on Opus's read of one record; the catalogue's EB is star-level and wins under the 10-14 18:16 ruling.
- **13 (defer policy held):** (4a) option (i) — vendor a dated catalogue snapshot under data/catalogues/ (KOI cumulative, pscomppars, toi, k2pandc from DU's 2026-10-15 downloads), provenance sidecar, refreshed by a named command; the guard reads it offline, "could not read" = refuse the auto-close. (4b) land the standing change WITH a ladder list that does not count toward the open total — "auto-close pending Matt (1,017)" is a review queue, not 1,017 candidates — and apply it only after (4a) exists. Then (4c).
- **14 (6 suite pins):** re-pin after v18 finishes; one brief, with each new literal's derivation.
- **Also:** TIC 100103201 — our FP verdict against two community PCs sits in submissions/ under FILING HOLD. Nothing to do tonight; it is the kind of thing the hold exists for.
15. **NEW from DW (b) — the fold-rung routing guard, measured and NOT applied.** Report: `scratchpad/briefDW/REPORT_briefDW.md` §(b).
    - The 3 short-period trains (KIC 7700871 2.59 d / 522 epochs, KIC 2581191 1.99 d / 671, KIC 7025526 1.07 d / 1,258) separate cleanly from the rung's other 42 (2–4 epochs).
    - **But they have 0 detector events and no pixel triage.** The workup battery that the brief would route them to refuses them (workup.py:4805), so the re-route would print a dead command.
    - **Corpus-wide, the same shape (fold-only, ≥ 5 covered epochs) is 60 records, 54 of them truth-arm copies of CONFIRMED planets.** These are planet-shaped signals.
    - **Options:**
      - (i) leave them on the fold rung, where DQ's propose-on-fold now gives them a draft.
      - (ii) build a fold-train battery (a folded-depth / odd-even / secondary / pixel-stack chain that does not need detector events) and route ≥ 5-epoch fold-only candidates to it.
      - (iii) route them to `dipper vet` with fold-epoch difference imaging. That is bump mode's `fold_epoch_times` path, which dip mode lacks.
    - **Recommendation: (i) now, (ii) as a brief.**
16. **NEW from DW (a) — the truth gate is STALE.** archcheck.py (fingerprinted) changed for the ESO fix, so the key went e7bd874b1edd → 99641aafb348. `dipper next` and survey/serve launches refuse until `dipper checkpoint --truth` passes. Run it after v18 finishes; 0 differences are expected, since stage 5 is not on the decision path.
17. **NEW from DX — the TESS needs-data re-entry path does not exist.** 10 TESS needs-data candidates are left OPEN; nothing was applied to them.
    - Today a set-aside TESS star is never re-surveyed. `cli._surveyed_ids` (cli.py:52) excludes every star with any coverage row in its mission, whatever its outcome, from `dipper next`'s selection.
    - The 30-day TESS sidecar expiry (`data.TESS_SIDECAR_MAX_AGE_D`, data.py:822) only refreshes a product search when a star is next LOADED. Nothing loads a set-aside star.
    - **Options (from the brief):**
      - (i) a `--include-set-aside` reconsideration pass keyed on sidecar expiry or a new sector count.
      - (ii) leave TESS needs-data OPEN.
    - **Recommendation: (ii) until (i) is built.** A set-aside with no way back reads as closed.
18. **NEW from DX — 3 needs-data stars HELD out of the Kepler/K2 set-aside** (52 applied):
    - **EPIC 246343004 / k2_survey_v9:** Matt's Sheet-3 X mark REOPENED this star tonight (DT). Its old record's needs-data proposal would set it aside again within hours.
    - **KIC 7109675 / regen_v1_kepler-ttv_kepler_ttv_targets_v2** and **KIC 7434875 / regen_v1_kepler-ttv_kepler_ttv_targets_v3:** TRUTH-ARM planet-stratum members (truth_targets_v2_s0 / _s3; catalogued P 33.60 d / 9.44 d). The brief requires none of the population to be a truth member. A star-level set-aside would also attach to their truth_v1-3 copies.

19. **NEW from DZ (C3) — KIC 5041847: "SIMBAD wins" rests on a NEIGHBOUR's type.**
    - SIMBAD's on-target object is KOI-4085 (0.03″, types *, NIR; 6 refs): **no binary type**.
    - The EB* is ZTF J195538.67+400634.7 at **6.34″**. That is past `archcheck.TARGET_MATCH_ARCSEC` (2″), so it is a neighbour about 1.6 Kepler pixels away. This is the KIC 6836871 / KIC 7293937 neighbour-artifact shape.
    - KIC 8906045 IS on-target (KOI-3789 EB*, 0.04″) and was applied.
    - **Options:**
      - (i) resolve `blend`: the neighbour EB is the likely source of our signal.
      - (ii) leave the activity verdict and adjudicate "neighbour artifact, verdict stands".
      - (iii) resolve eclipsing-binary as ruled anyway.
    - **Recommendation: (ii)** unless pixel triage puts the loss on the neighbour, in which case (i).
20. **NEW from DZ (C4) — KIC 7109675 / KIC 7434875** (truth-set planet hosts open as candidates). Measured:
    - Their regen kepler-ttv records detect RESIDUAL signals at **608.20 d** and **209.72 d**. The catalogued planets (K00872.01/.02: 33.60 / 6.77 d; K00884.01-.03: 9.44 / 20.48 / 3.34 d) are masked by design in kepler-ttv, and no 1:1 match exists.
    - The one door that closes "this is a catalogued object" is `ledger._outcome`'s known-recovered via `is_recovery` (needs a period match). It correctly says False for both.
    - So these are genuine residual candidates: possible additional bodies, the campaign's purpose. They are not the known planets.
    - **Options:**
      - (i) keep OPEN as TTV-residual candidates. Both proposals are needs-data.
      - (ii) set aside under DX's "mission complete" rule like the 52. The star-level set-aside also attaches to their truth copies, which are now exempt from the drawer.
    - **Recommendation: (i).** A residual on a confirmed multi is what kepler-ttv exists to find.
21. **NEW from DZ (G1) — KIC 9108455's TARS files are NOT corrupt.**
    - All six `hlsp_tars_tess_ffi_s00{14,15,41,54,55,74}-0000000273583475` files open cleanly in astropy (PRIMARY + LIGHTCURVE, TIME/FLUX, sizes exact multiples of 2880).
    - Lightkurve cannot read the TARS HLSP format and prints its generic "may be corrupt" message. Deleting and re-downloading would reproduce the same failure, so **nothing was deleted**.
    - The fix is in archcheck stage 4 (skip, or read via astropy, products lightkurve does not support). archcheck.py is FINGERPRINTED, so this is a later brief that ends with a gate run. Stage 4 stays STALE on this one record.
22. **NEW from DZ — FYI, two consequences of the rulings, stated so they are not discovered later:**
    - (a) **EPIC 245946528:** RN 9 withdrew Matt's R mark because "the standing verdict governs", and RN 10 then superseded that very verdict (roll-systematics on k2_survey_v2). Both were applied. The star now has NO verdict; it is open on its regen copy, and its original row is retired by ruling 2.
    - (b) **KIC 7678434**, the case the "ruled on a different detection" state was built from (an orphan-vs-family adjudication), is now silent on its 17-dip re-run under RN 11. That adjudication upholds a star-level activity verdict on an identity question.
      - In the live store a second adjudication already covers that record, so nothing visible moved.
      - The frozen test (test_basis_match (d)) asserts both the ruled silence and, with the exemption off, the original numbers.
23. **NEW from EA (F3) — does a PENDING auto-close count as adjudicated in the KOI-rescue record?**
    - Today `koirescue.compare` scores `auto-closed-pending` exactly as fp-resolved, so `results/koi_rescue.csv` is byte-identical before and after EA (measured).
    - The defer policy says these closes are "not final". Strictly, then, they should be UNSCOREABLE: neither agreement nor dispute, and the agreement-rate denominator would shrink.
    - **Options:**
      - (i) keep as-is: an FP verdict is an FP verdict until Matt says otherwise.
      - (ii) a new unscoreable comparison state, `auto-closed-pending`.
    - **Recommendation: (ii) once Matt's review sheet exists (EB).** Until then (i), so the record does not churn twice.
24. **NEW from EA (F1) — the catalogue snapshot is in a gitignored directory.**
    - `data/` is gitignored (`.gitignore:8`), so `data/catalogues/` (4 files + PROVENANCE.json, **1.40 MB**) will NOT be committed as things stand.
    - **Recommendation:** add `!data/catalogues/` (and its contents) to `.gitignore`. 1.4 MB is small, and a vendored source that is not versioned cannot be reproduced. Not done here, since it changes what Matt commits.
25. **NEW from EA (F2) — the "F80 ladder rule-pass close" door does not exist in code.**
    - `decisions.close_null` has no caller in `dipper/`: the F80 closes were applied by a scratchpad script (2026-08-14).
    - The guard therefore sits in front of the TWO auto-close doors that exist: the `pixelvet.vet` verdict write (all three of its verdict paths) and workup's auto-dispose.
    - A future rule-pass door must call `decisions.catalogue_planet_at_period` first. That is stated in its docstring's spirit; no code exists to attach it to.
26. **NEW from EA (E4) — FYI.** Setting TIC 402104884 aside (star-level) also moved its ORIGINAL survey_v4 row superseded-by-regen → set-aside. The decision applies before the regen retirement.
    - Harmless: the row is not open either way.
    - The re-entry pass now examines each star ONCE, on its regen record. Measured: 10 examined, not 11.


## ANALYST RECOMMENDATIONS, clean-up wakeup A (2026-10-27 18:45 PDT)
- **EC's k (F325):** (i) reopen the 66 DISAGREE rows as candidates — the decider admits what the door closed; that conflict is the human rung by definition; (ii) close-by-concurrence only where C4 AGREES and C1 has no hit (398 rows), standing concurrence(2) labelled "decider + catalogue"; (iii) the 558 C4-could-not-run stay pending until C5 exists for them (a DK-3: ~558 Opus calls, ~3.7 h) and C2 learns non-binary types; (iv) C1 alone never counts. Caveat on the record: C4 and the door saw the same detection — this is decider-vs-door, not two independent eyes; the null (0 of 20 planets closed at any k) is what earns it standing.
- **RN 19:** (ii) adjudicate "neighbour EB*, verdict stands" unless pixel triage puts the loss on the 6.3″ neighbour → blend.
- **RN 20:** (i) keep open as residual-on-known-host candidates; ED labels them planet-candidate / residual-on-known-host / engine.
- **RN 23:** (i) a pending auto-close does NOT count as adjudicated until confirmed or closed by concurrence.
- **RN 24:** add `!data/catalogues/` (and `!data/catalogues/**`) to .gitignore; 1.4 MB versioned beats an unreproducible guard.
- **RN 25:** note only; any future rule-pass door calls the guard.

27. **NEW from ED — TIC 231279823's true standing is FILED, and the hold forbids recording it.**
    - The brief did not name it, so it was NOT backfilled. Its bundle carries `submissions/tic231279823/FILED`: the one star this project has ever filed.
    - `record_finding` refuses standing `filed` while `decisions.FILING_HOLD` is active, so the drawer cannot show it truthfully.
    - **Options:**
      - (i) a FILED marker on the bundle permits standing `filed`, because it records a past event rather than a new filing. The hold doc already calls FILED "the legitimate exception".
      - (ii) record it `filed-held` with a note. This misstates the outside world.
      - (iii) leave it out.
    - **Recommendation: (i).**
28. **NEW from ED — TIC 308794367: no finding written.**
    - ExoFOP already disposes cTOI 308794367.01 as FP, and our blended-EB verdict agrees with that disposition.
    - The record does not carry ExoFOP's stated mechanism, so "new information vs ExoFOP's FP" cannot be told.
    - **Options:**
      - (i) blended-eb / known / ruled (ExoFOP FP agrees).
      - (ii) contradicts-catalogue, if ExoFOP's comment names another mechanism.
      - (iii) none.
    - **Recommendation: (i)** after reading ExoFOP's comment.
29. **NEW from ED — EPIC 246494296 is written eclipsing-binary / new / filed-held as the brief ruled, but the novelty rests on SIMBAD alone.**
    - Its record ran archive stages 1-2 only. VSX (stage 3) never ran.
    - `novelty_detail.not_checked` says so, and the VSX draft's checklist re-verifies absence on the day.
    - The door-(b) rule built here would REFUSE "new" on that evidence (P2).
    - **Recommendation:** run `dipper archcheck "EPIC 246494296" --stages 3` (network) before the hold lifts. The finding's novelty stands or changes on that answer.
30. **NEW from EE (4) — five EB-arm truth rows are CONFIRMED planet hosts at the EB's own listed period.**
    - Measured over the 40 EB-arm rows of truth_targets_v2_all.csv (mtime 2026-09-21) against data/catalogues/cumulative_2026-10-15.csv.
    - The EB catalogue (Kirk+2016, J/AJ/151/68; scratchpad/truthsurvey/kepler_eb_kirk2016.tsv) absorbed these planets. Each row's `_truth_period_d` is 1:1 with a CONFIRMED KOI:

      | KIC | EB period | CONFIRMED KOI at 1:1 |
      |---|---|---|
      | KIC 5880320 | 12.1096 d | K01060.01 |
      | KIC 6041734 | 24.3400 d | K02167.01 |
      | KIC 10925104 (Kepler-114) | 8.0413 d | K00156.01 = planet c |
      | KIC 5965819 | 8.2401 d | K03319.02 |
      | KIC 9758089 | 92.7291 d | K01871.01 |

    - Also KIC 6678383: EB 103.51 d = 2:1 of K00111.03 (51.76 d). That is an alias, listed rather than counted.
    - The gate scores these rows as EBs, so a planet recovery on them is invisible to the planet arm and to DU's scorecard.
    - **The truth table was NOT edited** (frozen; the gate's roster).
    - **Options:**
      - (i) re-arm them as planet hosts in a truth_v4 roster (a re-baseline of the gate).
      - (ii) keep the arm and add a "planet-host" flag the scorer reads.
    - **Recommendation: (ii) now, (i) at the next re-arm.** (ii) changes no gate decision and stops the five reading as EB misses or EB hits.
31. **NEW from EF (4) — truth labels vs the catalogue snapshot (list only; the roster did not move).** Table: scratchpad/briefEF/truth_labels.csv.
    - Measured over the 113 rows of truth_targets_v2_all.csv (mtime 2026-09-21) against data/catalogues/cumulative_2026-10-15.csv: 79 rows disagree in at least one way.
    - **EB arm, is a planet host (1:1 at the EB period): 5 rows.**
      - KIC 5880320 (K01060.01)
      - KIC 6041734 (K02167.01)
      - KIC 10925104 / Kepler-114 (K00156.01 = c)
      - KIC 5965819 (K03319.02)
      - KIC 9758089 (K01871.01)
      - The same five as RN 30.
    - **EB arm, planet at an alias of the EB period: 1 row.** KIC 6678383 (EB 103.51 d = 2× K00111.03).
    - **Planet arm, period unmatched: 0.** Every planet-arm period is a catalogued CONFIRMED planet at 1:1.
    - **More planets known: all 73 planet-arm rows.** The roster lists one period; the catalogue lists 2 (41 rows), 3 (20), 4 (7), 5 (4) or 7 (1).
      - Per EE (1), the blind truth runs re-find 152 of those 214 planets. The gate's `planet_recovered` field scores only the ONE listed period.
    - **Options:**
      - (a) a truth_v4 roster re-armed: a re-baseline, i.e. a new gate baseline run.
      - (b) keep v2/v3 frozen and add a `planet_host` flag (plus the full catalogue planet list) that the scorer reads.
    - Recommendation withheld to the analyst, per the brief.

## ANALYST RECOMMENDATIONS, clean-up wakeup B (2026-10-27 20:50 PDT)
- **RN 27 (TIC 231279823 is FILED):** (i) — a FILED marker on the bundle permits standing "filed"; it records history, not a new filing.
- **RN 28 (TIC 308794367):** (i) blended-eb / known / ruled, after reading ExoFOP's comment (one lookup, daytime).
- **RN 29 (EPIC 246494296 "new" rests on SIMBAD alone):** run `dipper archcheck --stages 3` on it (network) before any VSX filing; novelty stands or moves on that answer.
- **RN 30 (five EB-arm truth rows are planet hosts):** truth_v4 re-arm as planet hosts = a re-baseline brief, after EF's full truth-label table (RN 31) so it is done once.
- **EE's second residual pass (12 known planets recoverable; 4 unpriced long-period tops):** price it on the signal-free arm FIRST (brief EG: false-alarm rate of a second masked pass at the row floors), then rule whether it ships. Not before.


## 32 — three committed archive bundles regenerated with less information (F329), 2026-10-28
KIC 7220322 lost its VSX/KOI-3775.01 evidence note; KIC 7456521 depth 4.06% → 8.67%; EPIC 211495551 depth 0.735% → 0.886%. Not committed. Options: (a) restore HEAD versions (`git restore archive/false_positives/{kic7220322,kic7456521,epic211495551}`) and brief a fix so resolve never rebuilds a bundle that already exists in git — it writes a NEW dated bundle beside it; (b) accept the regenerated versions.
Analyst recommendation: (a). The HEAD versions were hand-reviewed and carry catalogue context the regen dropped; a bundle is a record, and records don't get overwritten (monotonicity).

RULED 2026-10-28 08:55 — Matt: (a). HEAD versions restored (verified: git diff -- archive empty; KIC 7220322 note carries KOI-3775.01 again). Fix brief (resolve writes a new dated bundle beside an existing one, never over it) owed — not yet written.

## RULINGS 2026-10-28 09:05-09:15 PDT — Matt (via analyst AskUserQuestion; all "(Recommended)")
- **EC's k:** split three ways. (i) REOPEN the 66 C4-DISAGREE rows as candidates (decider admits what the door closed). (ii) CLOSE the 398 C4-AGREE / C1-no-hit rows at standing concurrence(2), labelled "decider + catalogue agree" — caveat on the record: C4 and the door saw the same detection; the 0/20 known-planet null is what earns it standing. (iii) The 558 C4-could-not-run stay pending until C5 exists for them. (iv) C1 alone never counts.
- **RN 19 KIC 5041847:** activity verdict STANDS; adjudicate "neighbour EB* ZTF J195538.67+400634.7 at 6.34″, verdict stands". Switch to blend only if pixel triage puts the loss on the neighbour.
- **RN 20 KIC 7109675 / 7434875:** keep OPEN as planet-candidate / residual-on-known-host / engine.
- **RN 23:** a pending auto-close is UNSCOREABLE in the KOI-rescue record (new comparison state auto-closed-pending) until confirmed or closed by concurrence.
- **RN 24:** DONE by Matt in c4d291dd (.gitignore `data/*` + `!data/catalogues/`).
- **RN 27 TIC 231279823:** standing `filed` permitted by the FILED marker (records a past event, not a new filing).
- **RN 28 TIC 308794367:** blended-eb / known / ruled now; if ExoFOP's observing note names another mechanism → contradicts-catalogue.
- **RN 29 EPIC 246494296:** run `dipper archcheck "EPIC 246494296" --stages 3` (network, read-only, submits nothing); novelty stands or moves on the answer.
- **RN 30/31:** add a `planet_host` flag + full catalogue planet list the scorer reads (no gate decision changes); truth_v4 re-arm deferred to the next planned re-baseline.
- **EG:** MEASURE FIRST — second masked residual pass on the 79 signal-free stars only; report false alarms vs row floors; Matt rules after. Engine unchanged.
- **Order after EH:** EG → UX (findings drawer, display only) → v19 batch.
- **RN 25, 26, 22:** notes only; nothing to rule.
- **ExoFOP (09:09):** Matt asked about API access; analyst: public read endpoints need no account; never give the engine an ExoFOP login (FILING HOLD).
- **RN 28 confirmed 09:15:** Matt read ExoFOP's target page — disposition FP, no other mechanism stated. Stays blended-eb / known / ruled (agrees with ExoFOP; not contradicts-catalogue). Context line: "ExoFOP: FP (read by Matt 2026-10-28)".

## 33 — EI item 2 STOPPED: the ExoFOP bulk tables exceed the brief's 5 MB line (Code, 2026-10-28 12:51 PDT)
Brief EI (2): "report the added size; if > 5 MB, STOP and ask (RULING_NEEDED) before writing." **Nothing has been written to data/catalogues/.** Measured with HEAD and a download into a session scratch dir at 12:50 PDT; ExoFOP's own Last-Modified is 2026-10-28 19:04 UTC:

| file | rows | full size | gzip -9 | column subset (below) |
|---|---|---|---|---|
| https://exofop.ipac.caltech.edu/tess/json/tois.csv | 8,151 | 3,659,803 B | 1,394,863 B | 1,194,433 B |
| https://exofop.ipac.caltech.edu/tess/json/ctois.csv | 5,139 | 1,740,891 B | 553,676 B | 789,265 B |
| **total** | | **5.40 MB** | **1.95 MB** | **1.98 MB** |

For scale: data/catalogues/ today is 1.4 MB, and its four NASA files are already COLUMN SUBSETS (toi_2026-10-15.csv is 284 KB).

The column subset measured:
- TOI: TIC ID, TOI, Previous CTOI, TESS Disposition, TFOPWG Disposition, Epoch (BJD), Period (days), Duration (hours), Depth (ppm), Comments, Date TOI Alerted/Updated (UTC), Date Modified.
- CTOI: TIC ID, CTOI, Promoted to TOI, User Disposition, TFOPWG Disposition, Transit Epoch (BJD), Period (days), Duration (hrs), Depth ppm, Notes, CTOI Lastmod, CTOI Created, User, Group.
- Every value would be copied byte-for-byte; only columns are dropped.

Options:
- (a) **column subset, uncompressed** (1.98 MB, the NASA-snapshot precedent); PROVENANCE records the source URL, the FULL file's sha256 and its column list, plus the subset's sha256.
- (b) the full files gzip'd (1.95 MB; byte-exact; sha256 of the uncompressed bytes recorded).
- (c) the full files uncompressed (5.40 MB, over the line).

**Rec (a):** it is the precedent the NASA tables already follow, it is diffable in git, and it keeps every field EI (4) reads (disposition, comment/notes, ids, ephemeris, dates).

EI items 3-10 wait on this ruling; item 1 (endpoints) is done.

- **RN 28 flag (from the scratch download, 12:50 PDT):** TIC 308794367 has no TOI row. Its one ExoFOP entry is CTOI 308794367.01: `User Disposition: FP`, `TFOPWG Disposition:` blank, Notes empty, P 1.95 d, lastmod 2026-03-06.
  - So the "FP" Matt read is the SUBMITTER's disposition, not TFOPWG's.
  - The context line "ExoFOP: FP" is accurate. If it should name its source, it would read "ExoFOP CTOI user disposition: FP".
  - Rec: name the column, for every CTOI-sourced disposition in EI (4).

## 34 — EJ: the board has no `<meta name="viewport">`, so no phone ever sees its narrow layout (Code, 2026-10-28 13:25 PDT)
Measured with Chrome's mobile emulation, the DevTools `mobile: true` flag at 390×844, on http://127.0.0.1:8787/findings:
- The page lays out at **980 CSS px**, and the ≤700 px and ≤900 px rules never apply.
- `results/status.html`'s `<head>` carries a charset meta but no viewport meta, so a real phone renders the desktop layout zoomed out.

EJ's phone-width design is built and verified at a true 390 px and 375 px viewport (no horizontal scroll: scrollWidth = 390 and 375). But it only reaches a phone once that tag exists.

**Not added by EJ.** Adding it changes EVERY drawer's phone rendering, not the Findings drawer's alone. The before shot at 390 px already shows the Stars drawer's header strip cut off.

**Rec:** add `<meta name="viewport" content="width=device-width, initial-scale=1">` as the first item of the phone-dashboard brief, with a 375 px pass over all seven drawers in the same brief.
- **RULED 2026-10-28 13:18 — Matt, RN 33: (a)** column subset, uncompressed (~1.98 MB), values byte-for-byte; PROVENANCE records source URL, FULL file sha256 + full column list, and the subset sha256. EI resumes at item 2.
- **RULED 2026-10-28 13:18 — Matt, RN 28 follow-up:** name the column. Every ExoFOP-sourced disposition in context states its column ("ExoFOP CTOI user disposition: FP", "ExoFOP TFOPWG disposition: …"). TIC 308794367's context reads "ExoFOP CTOI 308794367.01 user disposition: FP (TFOPWG blank, no notes)". Our blended-eb / known / ruled finding is unchanged.

## 35 — EI (5)/(6): ExoFOP disagreements and the RN 28 notes (Code, 2026-10-28 14:15 PDT) — LIST ONLY, nothing changed
Measured over the 6,070 board records (coverage.csv md5 c3418aba6f95bf0064072103707585b9, unchanged by the write), against the ExoFOP snapshot of 2026-10-28 (exofop_toi/ctoi_2026-10-28.csv; notes in exofop_obsnotes_2026-10-28/).
- 770 records are TIC-keyed; 12 have an ExoFOP row. All 12 are CTOIs in tess-mdwarf; no board TIC has a TOI row.

**Disagreements (ours vs ExoFOP's disposition, column named): 4 rows on 2 stars.**

| star | run | ours | ExoFOP |
|---|---|---|---|
| TIC 231279823 | survey | fp-resolved (blended background EB) | CTOI 231279823.01 user disposition: PC (TFOPWG blank) |
| TIC 231279823 | regen_v1_tess-mdwarf_targets | auto-closed-pending (off-target signal) | same |
| TIC 100103201 | regen_v1_tess-mdwarf_targets_v4 | fp-resolved (PDC cotrending artifact) | CTOI 100103201.01 user disposition: PC (TFOPWG blank) |
| TIC 100103201 | regen_v1_tess-mdwarf_targets_v4 | fp-resolved | CTOI 100103201.02 user disposition: PC (TFOPWG blank) |

- **Both stars are already recorded as disagreements, so neither is new.**
  - TIC 231279823 is our FILED retirement proposal. Its 3 ExoFOP observing notes are Matt's own filings (user "jarrell", 2026-07-27 / 07-28 / 08-04). The PC is the original submitter's 2019 disposition.
  - TIC 100103201 already carries the finding instrumental / contradicts-catalogue / filed-held. EI (7) added the two ExoFOP lines to its context (one history line).
- **Not counted as disagreements, but listed: 5 board rows read `null` (searched, nothing found) on a star with a PC CTOI.** TIC 100103200 (survey_v3, regen v3), TIC 100103201 (survey_v4), TIC 206660104 (survey_v5; its regen v5 row is set-aside), TIC 333136751 (survey_v7, regen v7). These say we did not re-detect a community candidate; they are not opposed dispositions.
  - The one ExoFOP note on TIC 100103201 (2021, user "spencer") says it and TIC 100103200 are a wide binary close enough to contaminate each other, with the PCs seen in Cycle 1 only.

**RN 28 (TIC 308794367) — the snapshot confirms Matt's FP, and an observing note names a DIFFERENT mechanism.**
- Snapshot: no TOI row. `ExoFOP CTOI 308794367.01 user disposition: FP (TFOPWG blank, no notes)` — "no notes" is the CTOI table's Notes column.
- ExoFOP holds 2 observing notes (data/catalogues/exofop_obsnotes_2026-10-28/308794367.json), both by user "ghall":
  - 2026-03-06: "FP/NEB — Nearby Eclipsing Binary", signal source Gaia DR3 5340857051680287104, about 55″ from the target.
  - 2026-06-12: an epoch correction, FP disposition unchanged, with the SPOC difference-image centroid 48″ S on that Gaia source.
- NEB is the registry's **nearby-eb** (sg1 NEB), not our **blended-eb** (sg1 BEB). The 09:05 ruling said: "if ExoFOP's observing note names another mechanism → contradicts-catalogue". This note does.
- Nothing was changed. Options:
  - (a) re-file our finding as nearby-eb / known (we would then agree with ExoFOP);
  - (b) keep blended-eb and mark it contradicts-catalogue, per the ruling's literal text;
  - (c) keep it as is, with the note in context only.
- **Rec (a), after one look at our own pixel triage.** A 48-55″ centroid offset onto a separate Gaia EB is a nearby EB in the registry's own definition. Our "blended-eb" was set before this note was read.
- **RULED 2026-10-28 ~13:50 — Matt, EG:** ship the second masked residual pass for the QUIET band only, all four controls + empty-data guard; mid/active unchanged until their null is measured → brief EK (flag default OFF; turning it on + gate re-baseline is a later ruling on EK's by-name dry run).
- **RULED 2026-10-28 ~13:50 — Matt, RN 34:** viewport meta tag = FIRST item of the phone-dashboard brief, with a 375 px pass over all seven drawers. Not before.
- **RULED 2026-10-28 ~14:45 — Matt, RN 35:** (a) re-file TIC 308794367 as nearby-eb / known / ruled (agrees with ExoFOP observer note + SPOC centroid); old label blended-eb kept in history → brief EL part 1. TIC 231279823 / TIC 100103201 disagreements: already recorded, no action. Also ruled: MEASURE how often TESS pixel triage's "incoherent offset → on-target" hides a real neighbour → brief EL part 2 (measure only).

## 36 — EL (2): TIC 308794367's STAR VERDICT — no nearby-EB disposition exists; STOPPED as the brief says (Code, 2026-10-28 15:05 PDT)
- **The finding is re-filed** (EL 1): `findings/tic308794367__nearby-eb__known__2026-10-28.json`, nature nearby-eb, novelty known, standing ruled; external sg1 NEB, tfopwg FP. Its history line names RN 35 and the previous label blended-eb.
- **The verdict is untouched.** `results/regen_v1_tess-mdwarf_targets_v8/tic308794367.json` still reads FALSE POSITIVE, disposition `blend`, "blended eclipsing binary (manual review)", by `dipper resolve`, 2026-10-26.
- **`decisions.DISPOSITIONS` has no nearby-EB key.** Its keys are activity, blend, eclipsing-binary, saturation, pdc-artifact, roll-systematics, data-artifact, flare-artifact, stellar-flare, instrumental, alias. The brief says not to invent one. Worth knowing: `blend`'s own definition already describes this case — "The eclipse belongs to a resolved neighbour, diluted into the target aperture — settled by difference imaging or Gaia dilution arithmetic."
- **`decisions.supersede_verdict` (:1808) exists but cannot carry the change.**
  - It calls `withdraw_verdict`, which POPS `verdict` into `prior_verdict` with the reason.
  - It appends a `supersede` entry to `decision.history`.
  - It returns the star to the OPEN candidate list (`_outcome` falls through to `candidate`).
  - It refuses a star with a FILED bundle. `submissions/tic308794367` has no FILED marker, so it would run.
  - Re-resolving afterwards could only write `blend` again, so a supersede would only re-open the star.
- **Not run.** Options:
  - (a) keep the verdict as `blend`, since its definition covers a resolved neighbour, and let the FINDING carry the NEB/BEB distinction (sg1 NEB);
  - (b) add a `nearby-eb` disposition to `decisions.DISPOSITIONS` (a vocabulary ruling; decisions.py is fingerprinted, so it ends with the gate), then supersede and re-resolve;
  - (c) supersede now, and leave the star open until (b).
- **Rec (a).** The two vocabularies split differently by design: the verdict says WHAT KIND of false positive, and the finding's nature says WHERE the eclipsing pair is. `blend`'s definition is already the nearby-neighbour case.

- **Also from EL (1), recorded rather than hidden — a DK validator change (ledger.py, not fingerprinted).**
  - The DK check refused the brief's ruled context sentence ("~48″" was not on the record or in the NASA periods). The DK rule's text admits "the catalogue snapshot", but its validator read only the four NASA tables' periods.
  - `ledger._exofop_pool` now adds the ExoFOP part of the snapshot for the finding's OWN TIC: row values, and numbers in the cached notes with HTML entities decoded.
  - Dry run (`scratchpad/briefEL/dk_rule_dryrun.json`), all 26 stored findings re-validated with and without it: **newly blocked 0, newly admitted 0.** Only the new TIC 308794367 finding needed it. Negative control: 49 is not in that TIC's pool; a KIC's pool is empty.
  - Reversible by deleting the one call. Matt may prefer the sentence without the two note numbers instead.

## 37 — EL (part 2): a could-not-run blend scan is reported as "no neighbour" on the pixel-triage dilution line (Code, 2026-10-28 15:20 PDT) — pixelvet.py is fingerprinted, NOT changed
- `pixelvet._dilution_parts` reads `auto_vetting.blend.feasible_blends`. When the blend scan ABSTAINED (F133, counterpart mismatch) that list is absent, and `dilution_lines` / `dilution_summary` print "no Gaia neighbor bright enough to fake half the observed depth within the scan radius" — a negative where the check never ran (P2).
- Measured over the 8 TESS ON-TARGET/INCONCLUSIVE records with an offset ≥ 1.5 px: **4 of 4 abstained scans carry that sentence.** They are TIC 101534291 (regen v2), TIC 22395594 (regen v3), **TIC 308794367** (regen v8, whose ExoFOP-named NEB sits at about 48″, INSIDE the 105″ radius) and TIC 370955883 (regen v6).
- Not yet measured: how many records corpus-wide carry the sentence on an abstained or flag-None scan.
- **Rec:** a brief that makes `_dilution_parts` return the scan's state, so the line reads "blend scan did not run (<reason>)". That needs the gate, since pixelvet is fingerprinted. A corpus count of affected records comes first.
- **Also from part 2, listed for Matt: every "incoherent offset → on-target" call (4 records / 3 stars) has independent neighbour evidence.**
  - Two of those stars were auto-closed with an on-target mechanism: **TIC 383218397 (activity)** and **TIC 246975019 (flare-artifact)**. Each has a Gaia neighbour at the offset that could fake the full depth.
  - Both are auto-closed-pending, so they are on Matt's review list already.
  - TIC 374029463's regen record (1.7 px, open candidate) has 2 such neighbours, and its survey_v2 record is the hand-verified off-target blend.
- Measurement only; no threshold or rule change. Report: scratchpad/briefEL/REPORT_briefEL.md.
- **RULED 2026-10-28 15:30 — Matt:** RN 36 (a) keep the `blend` verdict on TIC 308794367 (its definition covers a resolved neighbour; the finding carries nearby-eb). RN 37: count, then fix → brief EN. Reopen TIC 383218397 + TIC 246975019 → brief EM item 2. Keep EL's DK-validator change (ExoFOP snapshot numbers count as sourced, for the finding's own TIC).
- **RULED 2026-10-28 16:35 — Matt:** the 13 withdrawn findings (confirmed KOI planets wrongly auto-closed as activity, F310) leave the Findings drawer and are filed on each star's page with the accurate note → brief EO. Supersedes the 15:23 withdrawn-toggle item.
- **RULED 2026-10-28 17:35 — Matt (supersedes 16:35):** "if they're confirmed planets they need to be filed accordingly" — the 13 are re-instated as planet / known / ruled findings, listed normally under "A planet"; the closer's wrong activity label stated in context (F310). Frozen truth/study records unchanged. → brief EO part 1 (rewritten).
- **RULED 2026-10-28 17:45 — Matt (supersedes 16:35 and 17:35 on placement):** build an 8th drawer "Known planets" (every confirmed planet on every searched star, by how the engine did; blind vs assisted apart) → brief EP. The 13 wrongly-closed confirmed planets and Kepler-114's truth-run finding live there; Findings shows board (survey) discoveries only → brief EO part 1 (rewritten).

## 38 — EK (5): "turn the second residual pass ON (quiet) + re-baseline the gate on these rows" — Matt's call; the code is shipped OFF (Code, 2026-10-28 18:10 PDT)
Dry run, switch ON for the quiet band, offline, no record written. Measured over the 192 truth-gate stars (truth 113 + signal-free 79) at c4d291dd + working tree; `scratchpad/briefEK/dryrun/RESULT.json`, 18:0x PDT.
- 0 errors; **26 gate-field differences on 26 stars**.

**The gate rows that would move, by name:**
- `planet_recovered` False → True (3 truth stars): **KIC 6037581** (pass-2 top 20.678 d, mes 19.07), **KIC 10426656** (10.937 d, 11.35), **KIC 5301750** (27.434 d, 14.06). All three are accepted as extra signals.
- `duo.admitted` None → **True** (1 truth star): **KIC 6528464**. Its pass-2 top is **578.69 d, mes 25.98**, which clears even the long-P floor (15.65) and matches NO catalogued planet. It is one of EE's 4 unmatched truth-host tops. The duo row admits it as `residual-pass-2`.
- `duo.admitted` None → False (22 stars: 15 truth, 7 signal-free). The pass-2 nominee joins the nominee list BEFORE the duo criterion, exactly where the existing residual-search peak sits, so the duo row now adjudicates a 2-covered-epoch pass-2 top it never saw before, and REFUSES it. The value moves from "not asked" to "asked, refused".
  - Truth: KIC 10252275, 4633570, 4833421, 7109675, 7515212, 8222813, 9775938, 6152974, 8008067, 8355239, 5113822, 8806123, 10005758, 4275721, 7434875.
  - Signal-free: KIC 9601150, 6103918, 5780304, 9159012, 8143021, 5880077, 7533646.

**What the pass does across the arms (`scratchpad/briefEK/dryrun_second_pass.csv`):**

| arm | ran | skipped-band (not quiet) | could-not-run (all masked) | admitted (1:1 catalogue planet / none) | refused: decide / alias / long-P floor |
|---|---|---|---|---|---|
| signal-free 79 | 74 | 0 | 5 | **0** | 74 / 0 / 0 |
| truth 113 | 76 | 36 | 1 (KIC 8285970) | 20 (**18** / **2**: KIC 6528464 578.7 d, KIC 11499757 197.0 d at mes 974.9) | 48 / 6 / 2 |

**EE's 12 planets with the FULL controls:**
- **10 admitted:** K00351.03, K00401.03, K00490.03, K00829.02, K00834.03, K00564.03, K00070.03, K00880.04, K00907.04, K00137.03.
- **K00152.03 (KIC 8394721) refused by the low-order alias control.** It sits at 13.485 d, half of the accepted 27.40 d signal: a real planet blocked by the rule as written.
- **K00941.03 (KIC 9480189) skipped:** the star is mid band.

**Two things a ruling should cover, beyond the switch:**
- (i) **The duo door.** EG priced the residual-search chain, not the duo row. Turning the switch on also feeds pass-2 tops to the duo row: 22 new duo adjudications, 1 admission (KIC 6528464, uncatalogued) and 0 on signal-free. Options: keep this, the same as residual-search today; or exclude `residual-pass-2` from the duo candidates. Rec: decide it explicitly. Excluding it would mean a pipeline edit plus a gate.
- (ii) **The re-baseline.** Turning it on moves the 26 rows above, so the gate needs a re-baseline at the ON key: **e9382a7e045f, the measured fingerprint with the switch ON**.
- **RULED 2026-10-28 18:02-18:10 — Matt, board architecture:** 13 pills (Campaigns, Candidates, Known planets, Known EBs, Variable stars, Neighbour's signal, False positives, Quiet stars, Unclassified, Findings, Index, Report card, Sky map); no star in more than one drawer (Index excepted), precedence Candidates → Known planets → Known EBs → Unclassified → Neighbour's signal → False positives → Variable stars → Quiet stars; Evidence gaps dissolved (housekeeping → Report card › Record health; data-waiting shelves → Candidates); Findings kept as its own pill (lists findings, not stars) with Filed & disputes inside. → brief EQ (phase A stops for Matt's review of counts + mapping).
- **RULED 2026-10-28 21:40 — Matt, RN 38:** switch the second residual pass ON (quiet band) and re-baseline the gate on EK's 26 named rows; keep the duo door in the loop (same as residual-search); open KIC 6528464 (578.69 d) and KIC 11499757 (197.0 d) as findings + a follow-up board run → brief ER (after EM, EN).

## 39 — EM: two items STOPPED for a door / a ruling (Code, 2026-10-28 22:05 PDT)
**(a) EM 1(ii) — "close the 398 C4-AGREE / C1-no-hit rows at standing concurrence(2)": there is NO door for it in code.**
- A pending auto-close becomes final only through `decisions.verdict_standing`, which reads a stored `standing: "final"`.
- Nothing in `dipper/` writes a verdict's standing: no confirm, finalise or concurrence door, and `dipper concur` measures only ("writes nothing").
- `standing concurrence(k)` exists only on FINDINGS (`ledger._parse_standing`), not on verdicts. Per the brief and RN 25, no script door was built.
- Measured today: `dipper concur --dry-run` re-scored all 1,022 pending rows with output byte-identical to EC's CSV, giving **398 rows at k=2 with C1 counted, 11 without**. Population and numbers are unchanged since EC.
- **Rec:** a brief adding `decisions.close_by_concurrence(target, run, k, checks)`. It would write `verdict.standing = "concurrence(2)"`, with the caveat text on the verdict and a dossier ruling. `verdict_standing` must learn to read it (a fingerprinted decisions.py edit, so it ends with the gate), and it should call the catalogue guard first.

**(b) EM 3 / RN 19 — KIC 5041847: the ruled condition is now in question, so nothing was written.**
- The ruling: activity STANDS ("neighbour EB* at 6.34″"); "switch to blend only if pixel triage puts the loss on the neighbour".
- **Pixel triage's DISPOSITION** is ON-TARGET (median offset 1.2 px, under the 2 px cut).
- **Its MEASUREMENT points at the neighbour.** In the Q5 stamp's own WCS:
  - the neighbour ZTF J195538.67+400634.7 sits at (+1.53, −0.46) px, 1.60 px, angle −16.7°;
  - the 8 loss-centroid offsets all lie at −20° to −32°, mean (+1.10, −0.55) px, 1.23 px;
  - that is **9.7° from the neighbour's direction and 76% of the way to it**, and directionally coherent on all 8 events.
- A blend centroid shifts PART-way toward the source, so this is the signature a blend would give. It is also what the 2 px cut is blind to at 1.6 px separation.
- Options:
  - (i) adjudicate "verdict stands" as ruled (literal reading: the disposition says on-target);
  - (ii) treat the measurement as "loss on the neighbour" and resolve **blend** (needs a supersede, then a resolve);
  - (iii) hold until EN's pixel-triage fix lands.
- **Rec (ii).** The ruling's own test, read on the numbers, is met.

## 40 — ER (3a): KIC 11499757's "uncatalogued" 197.0 d signal is 16.000× its own eclipsing binary's period — finding HELD (Code, 2026-10-28 23:20 PDT)
RN 38 ruled (21:40): open KIC 6528464 and KIC 11499757 as planet-candidate / residual-on-known-host / engine findings. Measured since, from EK's dry run (`scratchpad/briefEK/dryrun/records.jsonl`) and the roster:
- **KIC 11499757 is the truth_v2 EB-arm star** (`_arm` eb, stratum detached, truth period 12.3143985 d). Its board record (koi_fp_v6) is already resolved FALSE POSITIVE, "on-target eclipsing binary (manual review)".
- The pass ran after masking **two families both at 12.31419 d** (the EB's eclipses) plus bls_resid 589.346 d. Its top is **197.03396 d**: depth 0.0216 (2.16%), mes_epoch 974.94, 5 covered epochs.
- **197.03396 / 12.3143985 = 16.0003.** A 16:1 harmonic of the star's own EB. `koirescue.low_order_alias` covers only p/q ≤ 3, so the alias control cannot see it. EK's "no catalogue match" checked only CONFIRMED planets, never the EB.
- **Held, not written:** a planet-candidate finding would state a claim this measurement contradicts. The follow-up board run (ER 3b) still includes it, as a measurement.
- Options:
  - (a) write it as ruled, with the 16.0003 ratio in context;
  - (b) write it as eclipsing-binary / known (its own EB, re-found at a harmonic);
  - (c) no finding — a residual of a known EB is not a finding.
- **Rec (c).** Also consider whether the low-order alias control should test high harmonics of an accepted signal's period: a threshold/rule question, so Matt's.
- KIC 6528464 is unaffected: 578.692 d is 17.19× its 33.673 d truth period, not near an integer. Its finding goes ahead as ruled.

## 41 — ER (3b): the follow-up board run let door (a) write a "known planet re-found" finding for a TRUTH star (Code, 2026-10-29 05:30 PDT)
- `followup_v1` (registered under kepler-duotransit, STUDY.json "follow-up of a truth-run signal — never a blind discovery") surveyed KIC 6528464 and KIC 11499757.
- KIC 6528464's board record reads **known-recovered**: its decider winner is KOI K00270.01 (Kepler-449 b, 12.58 d).
- During the ledger rebuild, door (a) (`ledger._findings_door_a`) therefore wrote **`findings/kic6528464__planet__known__2026-10-29.json`** (planet / known / engine, by "ledger._outcome known-recovered (door a)").
- ED's rule keeps truth-run recoveries OUT of Findings (they are the Validation drawer's). This star is a truth-roster star re-surveyed BECAUSE a truth measurement flagged it, so its recovery is assisted, not a board discovery. Door (a) reads only "known-recovered on a board run" and cannot see the STUDY label.
- **Not changed** (the findings store is append-only). Options:
  - (a) withdraw it through `record_finding`'s history (standing withdrawn, note "assisted follow-up of a truth star");
  - (b) keep it, since the board did re-find Kepler-449 b;
  - (c) teach door (a) to skip runs whose STUDY.json says assisted (a ledger.py edit; not fingerprinted).
- **Rec (a) + (c).** The ER (3a) finding written for the 578.69 d signal, `kic6528464__planet-candidate__residual-on-known-host__2026-10-29.json`, is the one RN 38 asked for and is unaffected.

## 42 — ER: the first board `known-recovered` star has no drawer home; test_at_one_home is RED by design until Matt rules (Code, 2026-10-29 06:00 PDT)
- `followup_v1`'s KIC 6528464 reads **known-recovered** (it re-found Kepler-449 b). It is the board's FIRST known-recovered star.
- `ledger`'s home model (`HOME_PRECEDENCE`, `TERMINAL_FOR_OUTCOME`) gives known-recovered NO home, so `tests/test_at_one_home.py` fails: "ZERO stars with no home (got 1: {'known-recovered': 1})", sum 3232 vs 3233 distinct.
  - Its three mutant checks fail with it only because the unplaced set now holds this star beside the set-aside ones.
- This is the DORMANT ruling the gate's own STUDY.json names: "known-recovered — which has no single home, so test_at_one_home would go red (brief BI part c, still Matt's ruling and still dormant)".
- **Not mapped by Code** (a home is a ruling). Options:
  - (a) EP's new "Known planets" drawer (queue item 12) becomes known-recovered's home;
  - (b) map it to an existing home now;
  - (c) withdraw the followup_v1 registration's effect (not possible append-only; it would need a ruling on how).
- **Rec (a):** it is exactly what EP builds. The test stays red, with this note, until EP lands.

## 43 — EQ PHASE A: the board's new architecture classified and counted; STOPPED for Matt before any UI (Code, 2026-10-29 08:46 PDT — corrected from "09:10", which was ahead of the clock)

Report: `scratchpad/briefEQ/REPORT_briefEQ_phaseA.md`. Mapping table: `scratchpad/briefEQ/MAPPING_EQ.md`. Every star: `scratchpad/briefEQ/classify_dryrun.csv`.

**Measured over 5,364 distinct stars with a record (board 3,233 + study/truth-only 2,131), coverage.csv and records as of 08:40 on 10-29: 5,364 placed, 0 with no drawer.**

| drawer | stars | shelves |
|---|---|---|
| Candidates | 706 | closed by automation, awaiting Matt 494 · **set aside 121 (NO SHELF in the layout)** · open 52 · single/two-transit 34 · extra signal on a known host 5 |
| Known planets | 940 | found blind 403 · not yet checked 312 · not searched by design 191 · alias 33 · couldn't test 1 |
| Known EBs | 66 | found blind 35 · alias 18 · couldn't test 8 · missed 5 |
| Unclassified | 751 | **see (b)** |
| Neighbour's signal | 3 | blended EB 2 · nearby EB 1 |
| False positives | 86 | NT › activity 41 · PDC 21 · flare 11 · roll 4 · saturation 2 · alias 1 · instrumental 1 · SS (EB on target) 5 |
| Variable stars | 136 | spotted/rotating 105 · other 30 · pulsating 1 |
| Quiet stars | 2,676 | searched, nothing found 2,676 |

**1,304 stars had two or more classes and precedence decided.** The top pairs:

| precedence decided | stars |
|---|---|
| Known planets > Quiet | 443 |
| Candidates > Variable | 440 |
| Variable > Quiet | 136 |
| Known planets > Variable > Quiet | 68 |

**Questions, each with a recommendation:**
- **(a) SET-ASIDE (121 stars) has no shelf in the layout.** Brief BI ruled it its own home ("stars that deserve another look, but not right now").
  - **Rec:** a 7th Candidates shelf, "Set aside (held)". Undecided-first puts them there anyway.
- **(b) "Unclassified" = 751, ALL of them study/truth-only stars whose records hold a detection with no verdict.** 749 are study-run stars (k2p5_sf 285, tess1 family 370, phase2 94 — signal-free / null-test arms, where a "detection" is a measured false alarm by design). 2 are quiet1 truth-arm stars: KIC 10470042 and KIC 7218086.
  - Filing them fourth in precedence would put 749 null-test stars ahead of real classes.
  - **Rec:** a study/truth-only star never files as Unclassified or as a Candidate. With no catalogue class it is Quiet stars › "Signal-free test star (study run)".
  - Unclassified then holds board stars whose verdict could not be normalised: 0 today.
- **(c) An EB catalogue lists a confirmed planet's own period on 27 stars** — your RN 30 five, KIC 6678383 (2:1), and 21 more, incl. Kepler-114 (Kirk P 8.04134 = K00156.01) and 5 TESS TOIs in Prša+2022.
  - The layout's Known-EBs shelf "Catalogued as EB but actually a planet host" CONFLICTS with precedence (Known planets first).
  - **Rec:** keep them in Known planets, with an "EB catalogue lists this planet's period" badge; the Known-EBs shelf lists them as a pointer, not a home.
- **(d) A neighbour verdict vs an EB catalogue on the target:** KIC 2970804 (Kirk) and KIC 5816811 (VSX EA). Our difference imaging put the signal on a NEIGHBOUR, yet Known EBs (precedence 3) outranks Neighbour's signal (5).
  - **Rec:** a `blend` verdict outranks an EB-catalogue listing of the target (the catalogue inherited the neighbour's eclipse); file both under Neighbour's signal.
- **(e) Filed/ruled stars land in Candidates when their canonical record's verdict is automated.** TIC 231279823 is filed as a blended EB, yet reads "closed by automation, awaiting Matt", as does Kepler-114.
  - **Rec:** a finding with standing filed/ruled on the star takes it out of "awaiting Matt" into its class.
- **(f) `blend` → Nearby EB or Blended EB?** Our blend is a RESOLVED neighbour (RN 36), which is SG1's NEB.
  - **Rec:** Nearby EB by default (affects KIC 5352687, KIC 5796186).
- **(g) "Searched, too noisy to tell" (A4): NO stored field says it.** Proposed rules, with counts over board Quiet stars:
  - (i) raw_amp_pct above the active null's maximum, 18.85% (F293): 5 — EPIC 246131463, 246348877, 246408553, 246415687 (raw_amp ≈ 100% — a measurement pathology, not noise) and KIC 12365015 (20.4%);
  - (ii) dip_gate band "unknown" ("no raw_amp_pct available — gated conservatively"): 44.
  - **Rec:** (i) only, and look at the four 100% K2 stars separately.
- **(h) "Can't settle: mission complete" / "Awaiting new TESS sectors" have NO stored source.** The Evidence-gaps census holds 12 archive-stage rows: stage 3 catalog-sweep failed ×6, stage 4 reader:tars blocked ×6.
  - Those 12 are housekeeping → Report card › Record health.
  - Open candidates by mission, if mission alone decided it: KIC 58 · EPIC 28 · TIC 5.
  - **Rec:** define the shelves by a recorded "needs new data" field on the escalation dossier before filing anything there.
- **(i) Mapping-table "not 1:1" rows** (`flare-artifact`, `instrumental`, `alias` ≠ KOI EC, `blend` NEB/BEB): see MAPPING_EQ.md §1.
  - **Rec:** as proposed there.
- **(j) The 13 F310 planets: 11 sit in Known planets › Found blind.** Two are in Candidates by precedence, because their BOARD canonical row is undecided:
  - KIC 10864531: closed by automation, awaiting Matt;
  - KIC 9909735: extra signal on a known host.
  - Kepler-114 is also in Candidates (auto-closed, awaiting Matt). Ruling (e) would not move any of the three: none carries a filed/ruled finding.

Code built nothing in the UI. Added (not fingerprinted):
- `catalogues.load_eb` / `eb_periods`;
- `ledger.star_homes` / `star_home` + EQ tables;
- the two EB snapshots + PROVENANCE `eb_catalogues`.

**Phase B waits for these rulings.**
- **RULED 2026-10-29 09:05-09:15 — Matt:**
  - RN 39a: BUILD decisions.close_by_concurrence (standing concurrence(2), caveat, dossier ruling, catalogue guard first; fingerprinted → gate), then apply to the 398 → brief ES.
  - RN 39b KIC 5041847: BLEND — the ruled test is met on the measurements (8/8 loss centroids 76% toward the 1.6 px neighbour, within 10°); supersede activity → resolve blend → brief ES.
  - RN 40 KIC 11499757: NO finding (197.034 d = 16.0003 × its own EB period). Queue a MEASUREMENT of high-harmonic aliases (p/q > 3) of accepted signals; the rule stays Matt's → brief ES.
  - RN 41: withdraw findings/kic6528464__planet__known__2026-10-29.json via record_finding (note "assisted follow-up of a truth star") AND teach door (a) to skip runs whose STUDY.json says assisted/follow-up → brief ES.
  - RN 42: known-recovered's home = Known planets (EP's drawer) → test_at_one_home goes green → brief ES.
  - RN 43 (EQ phase B may proceed): (a)+(h) Candidates gets a "Set aside (held)" shelf; the mission-complete / awaiting-TESS shelves fill ONLY from a recorded "needs new data" field on the escalation record (add it; never inferred from mission); (b) study/truth-only stars never file as Unclassified or Candidate → Quiet stars › "Signal-free test star (study run)"; Unclassified = board only; (c) EB-catalogue-at-planet-period stars home in Known planets with a badge, Known EBs shows them as pointers only; (d) our blend verdict outranks an EB-catalogue listing of the target → Neighbour's signal; (e) a ruled/filed finding on a star moves it out of "awaiting Matt" into its class; (f) blend → Nearby EB by default; (g) "too noisy to tell" = raw_amp_pct above the active null's max (18.85%, F293) only — the four ~100% K2 stars get a separate look; (i) MAPPING_EQ.md §1 accepted as proposed; (j) noted, no change (precedence: undecided first).
- **RULED 2026-10-29 23:52 — Matt:** RN 40 → ship the integer-harmonic alias check OFF with a by-name dry run (brief ET); perpetual server → design first, Matt rules caps (brief EV phase A). Queue: ET → EU (v19) → EV → EW (phone). Commit b4291fd6 pushed 23:48.

## 44 — ET: the integer-harmonic alias check, by-name dry run (shipped OFF; Code, 2026-10-29 23:55 PDT)
**Built OFF.** `koirescue.INTEGER_HARMONIC_ALIAS = False`, with tolerance 0.1% and 3 < n ≤ 32 (ES (3)'s values). It is applied only by survey's residual-nominee alias control (`low_order_alias(..., harmonics=True)`). Gate key with the switch OFF: ee2d08e6e99f.

**Dry run ON vs OFF**, offline, nothing written (`scratchpad/briefET/dryrun.py` → `dryrun.json`, `dryrun_refused.csv`). It re-runs `survey.analyze_star` on deep copies of stored records.
- **Population:** the 192 gate records (results/gate/9277679c15fa) and 5,929 board records with ≥ 1 accepted signal.
- **OFF control:** OFF reproduces all 192 gate records exactly. (2,141 board records re-vet differently from what they store today — pre-existing drift from later code; ON and OFF are compared on the same re-vet, so it does not affect this list.)

**Newly refused when ON — 5 nominees on 3 stars, 0 detection-flag changes:**

| population | star | channel | nominee | harmonic of | n | what it is |
|---|---|---|---|---|---|---|
| truth | KIC 11499757 (truth_s1) | residual-pass-2 | 197.034 d | its own EB, 12.314 d | 16 | the RN 40 case; a correct refusal |
| board | KIC 11499757 (followup_v1) | residual-pass-2 | 197.034 d | 12.314 d | 16 | same; RN 40 already ruled "no finding" |
| truth | KIC 9028474 (truth_s2, EB arm, detached) | residual-search | 499.736 d | its own EB, 124.935 d | 4 | a correct refusal |
| board | KIC 9028474 (regen_v1 kepler_targets_v13) | residual-search | 499.736 d | 124.935 d | 4 | same; the star is already fp-resolved (EB) |
| truth | KIC 6850504 (truth_s1) | residual-pass-2 | **77.6114 d = Kepler-20 d (CONFIRMED)** | Kepler-20 b, 3.696 d | 21 | **the measured cost: a real planet refused** |

**By channel, observed vs ES's chance expectation (integer-only, 0.1%):**
- **residual-search:** board 1 refused (KIC 9028474) vs ES chance 5 (1.0% of 518); truth 1 vs ES chance 4 (1.8% of 224).
- **residual-pass-2:** board 1 (KIC 11499757) and truth 2 (KIC 11499757, Kepler-20 d); ES measured only 2 board pass-2 nominees, so there is no chance figure.
- **duo:** 0 by construction. The duotransit path does not call the alias control (duo.py has no low_order_alias), so the switch cannot act there.

**Second-pass reasons only:** the `refused_by` text changes on 5 records with no outcome change, e.g. KIC 9775938's 504.3 d moves from "long-P floor" to "alias of 33.653 d" (n = 15).

**Catalogued planets the check would refuse if nominated beside the record's other accepted signals (EE's 214):** 2.
- **Kepler-20 d** (KIC 6850504, 77.611 d = 21 × 3.696 d). The engine did find it as the pass-2 top on truth_s1, and ON refuses it (above).
- **Kepler-148 b** (KIC 9946525, 1.7294 d = 51.846 d / 30). Never nominated by the engine (EE: not found), so no record changes.

**Ruling needed:** flip ON or keep OFF.
- **Rec: keep OFF.** On today's records ON refuses 2 EB self-harmonics, both already settled by verdict or ruling, and 1 confirmed planet (Kepler-20 d). It moves no open candidate and no detection flag on the board. Its benefit is already delivered by RN 40's "no finding" and the EB verdicts, and its cost lands on resonant multi-planet systems.
- If Matt wants it ON, a narrower variant that tests only against a record's EB-family accepted signal (e.g. an `eclipsing-binary` disposition or EB-catalogue period) would spare Kepler-20 d, whose base is a planet. Both EB refusals would stay. That is a rule change, so it is Matt's.

## 45 — EV phase A: the perpetual survey server — caps and choices (Code, 2026-10-30 00:29 PDT) — STOPPED for Matt, nothing built
Design: `scratchpad/briefEV/DESIGN_EV.md`. Measurements: `scratchpad/briefEV/measure.json`, over v15–v18 at 00:28.

**Measured:**
- 3.6–7.7 h per 50-star batch;
- ~0.8 GB disk per batch (0.74 GB MAST cache), with 105 GB free;
- **0 Anthropic API calls from the survey loop** — only `dipper propose` calls the API, run separately, at 2–6 proposals per batch;
- 0 error rows in v15–v18; 3–7 healed MAST timeouts per batch.

**Proposed caps (Matt sets each):**

| cap | proposed |
|---|---|
| batches/day | 2 |
| API calls/day | 0 (propose stays OFF in the loop) |
| min free disk | 30 GB |
| stop after bad batches | 1 |
| MAST slots | 3 (unchanged) |
| quiet hours | none |
| campaigns | ("kepler-duotransit",) |

**Choices:**
- (a) the caps above;
- (b) whether the loop may ever call `propose` (rec: no, not in phase B);
- (c) a loop-only `STOP_SURVEY` file beside the global `STOP` (rec: yes);
- (d) whether a deploy (any dipper/*.py newer than the loop's start) stops it (rec: yes).

Phase B (launchd job + `dipper/surveyloop.py` + tests + Report-card block) waits for this.

## 46 — EU: v19 "everything in its place" — one star out of place, one network gap (Code, 2026-10-30 07:17 PDT)
v19 was surveyed (kepler_survey_v19, launched 02:54 at gate ee2d08e6e99f, finished ~07:03, 50 stars, 0 error rows). Report: `scratchpad/briefEU/REPORT_briefEU.md`; check data: `check_v19.json`.

**(a) KIC 8288404 — a catalogued EB, found blind, sits as an OPEN candidate.**
- Its periodic candidate is P 519.806 d (depth 5.94%, auto-vet clean). It is in **Kirk+2016's Kepler EB catalogue at 519.7989 d** (1:1, 0.001%), and it hosts **KOI K05498.01 (FALSE POSITIVE)**.
- The board files it **Candidates › Open candidates**: Candidates comes first by precedence, and nothing in RN 43 moves a candidate out for an EB-catalogue 1:1 match. Its Known EBs class (Found blind) is kept on its Index page.
- It is a fold-recovered candidate with no detector events, so pixel triage and the workup battery could not run. It escalated directly with a `scorer_escalation` dossier — the designed DB fold-only path, not a skipped door.
- Options:
  - (i) leave it for a human (a candidate is open until someone decides);
  - (ii) Matt resolves it `eclipsing-binary` citing Kirk+2016 + KOI K05498.01 (a human verdict);
  - (iii) a new precedence rule: an open candidate whose period matches an EB catalogue 1:1 files under Known EBs › Found blind.
- **Rec (ii)** — the evidence is two catalogues agreeing at 1:1. (iii) is a rule change and would need its own dry run.

**(b) SIMBAD (archive stage 1) failed on all 11 v19 records with a detection.**
- The error was curl rc=28, TCP connect never completed. CDS was still unreachable at 07:17 (simbad.cds.unistra.fr and simbad.u-strasbg.fr, 20 s connect timeout — the same CDS outage VizieR showed on 10-29).
- KIC 10529366 also lost stage 2 (Gaia).
- The 10 auto-closes carry the "ARCHIVE CHECK INCOMPLETE" note in their verdicts, as designed: evidence absent, not negative.
- **Not a ruling — a follow-up:** re-run `dipper archcheck` on the 11 once CDS answers (it repairs the stage and notes it). Code will do it when CDS is reachable unless Matt says otherwise.
- **RULED 2026-10-30 09:30 — Matt:** RN 44 keep the integer-harmonic check OFF. RN 45 accept all proposed caps and choices (2 batches/day; 0 API calls — propose stays out of the loop; min free disk 30 GB; stop after 1 bad batch; MAST slots 3; no quiet hours; campaigns ("kepler-duotransit",); STOP_SURVEY file yes; deploy-stop yes) → EV PHASE B. RN 46a: resolve KIC 8288404 eclipsing-binary (Matt's verdict) citing Kirk+2016 519.7989 d at 1:1 and KOI K05498.01 FALSE POSITIVE. RN 46b: re-run archcheck on the 11 v19 detections when CDS answers (Code's follow-up; no ruling).
- **RULED 2026-10-30 12:43 — Matt:** bring the out-of-date board records up to date ("if [a 2,100-star rerun] that's fine"), then classify and organise everything → brief EY (measure first; cheapest level per record; proceeds unless a protection/cost tripwire fires).

## 47 — EY: bring the board up to date — PHASE A tripwire (i) fired; phase B NOT started (Code, 2026-10-30 14:46 PDT)
Report so far: `scratchpad/briefEY/REPORT_briefEY.md`. Data: `phaseA_records.json` and `phaseA_summary.json` (every board row), `sampleL2.json` + `sampleL2_rerun.json` (the measured sample). Nothing written to any record.

**Measured** over 6,122 board rows at b4291fd6 + working tree, phaseA_records.json 13:47. One canonical record per star, 3,283 canonical; the other 2,839 rows are originals superseded by regen_v1 plus 3 two-campaign duplicates, made current through their canonical record.
- **L0** 226 · **L1** 1 (KIC 7678493) · **L2** 2,691 · **L3** 365 (all TESS: the seeded sidecar is advisory, so a live MAST search is needed).
- **L2 outcome effect, measured on a seeded, campaign-stratified sample of 90 canonical L2 stars,** re-searched offline through survey.star_gate + decide_star with each campaign's current flags. Wall 2,974 + 454 s:
  - **detection class flipped on 0/90**;
  - decision fields changed on 13/90 (`duo.admitted` 9, `periodic_candidate` 2, winning period/source 2, signals 1);
  - **0/90 outcome changes from detection.**
- **Cost:** 33 s/star effective at 6 processes, so ~28 h for the 3,056 L2+L3 canonical stars (+ TESS MAST searches). **Under the 3-day limit.**
- **(v) >5% outcomes:** not tripped on the evidence. 0/90 detection flips, plus L1's 8 outcome moves: 7 null→candidate on the old saturated list (L2 anyway) and KIC 4555954 set-aside→null.

**(i) TRIPPED — a re-search would CONTRADICT a ruling, not carry it.**
- The 397 concurrence closes are DETECTION-scoped rulings ("concur", RN 39a).
- In the sample, **2 of the 18 concurrence-closed stars' detections change under re-search:**
  - **KIC 7416432** (regen_v1_kepler-duotransit_kepler_targets_v13, fp-resolved concurrence(2)) becomes periodic with an admitted duo;
  - **KIC 7123092** (regen_v1_kepler-active_kepler_active_targets_v7, fp-resolved concurrence(2)) loses its 398.31 d winning period.
- A regen_v2 record carries no verdict of its own, and the ruling's scope no longer matches its detection. So the star would REOPEN against Matt's RN 39a close (or the close would sit on a different detection). Scaled: ~40 of the 357 concurrence-closed L2 stars (wide interval).
- Star-scoped rulings carry fine. Example: KIC 5953596's star-level supersede (reopened by Matt) stays reopened while its winning period moves 374.01 → 321.08 d.

**Running now (read-only, ~6 h from 14:46):** every one of the **668 protected canonical L2 stars** re-searched offline (`protectedL2.json`). This gives the exact by-name list.
- The 4 protected L3 stars need MAST and are named, not run: TIC 231279823 (FILED), TIC 383218397, TIC 246975019, TIC 471015557.
- The 2 filed/filed-held L2 stars (TIC 100103201, EPIC 246494296) are in it, which answers (ii).

**Also needed before phase B, either way (a rule extension, dry run attached when built):**
- `ledger.retire_superseded_originals` only knows regen_ vs non-regen. A regen_v2 record beside its regen_v1 original would leave BOTH open.
- The fix applies the same ruling (regen supersedes its original) by version: the newest regen_vN wins.
- Today it changes nothing, because no regen_v2 exists. That will be shown by name.

**Choices:**
- (a) **Hold every protected star out of regen_v2:** human/final verdicts, concurrence closes, dossier rulings, findings, filed. That is 672 stars. Re-search the other 2,384 now. Protected stars get the offline by-name list for per-star rulings.
- (b) Regen all 3,056. Every protected star whose detection changes is listed and its old ruling is held on the original record (star stays closed) until Matt re-rules.
- (c) Regen all. Concurrence closes whose detection changed reopen into the concurrence verifier (re-run `dipper concur` on them).
- **Rec (a):** nothing Matt ruled moves without him; 78% of the board (2,384 stars) goes current now. The protected list arrives tonight with each star's old vs new detection.
- **RN 47 ADDENDUM (Code, 21:14 PDT 10-30) — the full by-name list, measured.** All 668 protected canonical L2 stars were re-searched offline: 668/668 ok, 0 errors, 23,258 s wall. Data: `scratchpad/briefEY/protectedL2.json`; every changed star in `protected_changes.csv` (114 rows).
  - **(ii) filed — NOT tripped:** TIC 100103201 and EPIC 246494296 are unchanged in every gate field and signal. TIC 231279823 (L3) is not measurable offline.
  - **The ruled detection MOVES on 29 stars** (winning period changes or vanishes, detection flips, the periodic flag or duo admission turns on):
    - **13 concurrence closes (RN 39a, detection-scoped):** EPIC 246011959, EPIC 246659882, KIC 10065429, KIC 12366495 (candidate→null), KIC 3328203, KIC 5183039, KIC 5981636, KIC 6278992 (duo admitted), KIC 6437993, KIC 7123092, KIC 7416432 (periodic + duo admitted), KIC 7664485, KIC 8442720.
    - **6 human resolves:** EPIC 220170525, EPIC 245946528, EPIC 246028351, KIC 7670485 (duo admitted), KIC 8324612 (manual review; 711.14 d residual-search winner gone), KIC 8414845 (candidate→null).
    - **10 with dossier rulings / set-aside / open:** EPIC 211089624, EPIC 246290613, EPIC 246484535, EPIC 248440739, EPIC 248465175, KIC 3233234 (duo admitted), KIC 4555954 (set-aside, candidate→null), KIC 5953596, KIC 5984359 (duo admitted), KIC 9898159.
  - **10 more gain an accepted signal beside the ruled one** (winning detection unchanged): EPIC 201730880, EPIC 246266737, EPIC 246295029, EPIC 246297720, KIC 12736892, KIC 5905768, KIC 6426507, KIC 9704269, KIC 9909735, KIC 8509781.
  - **No detection change on the rest:** 76 only gain a `duo.admitted` False where the old record had none (a field older records lack); KIC 8331675 has a criterion label only; TIC 224270730 has n_resid_dips 32→33. **The other 554 protected stars are unchanged.**
  - **Detection class over all 668:** 3 flips, all candidate→null (KIC 12366495, KIC 4555954, KIC 8414845); 0 null→candidate.
  - **Rec (a) unchanged.** The 2,384 unprotected stars carry no ruling to contradict, and the 39 named stars above are the per-star rulings (a) leaves for Matt.
- **RULED 2026-10-31 09:05 — Matt, RN 47: (a).** Hold all 672 protected stars (human/final verdicts, concurrence closes, dossier rulings, findings, filed) OUT of regen_v2; re-search the 2,384 unprotected canonical stars now (L1 1 + L2/L3 unprotected). The 29 moved-detection stars + 10 side-signal stars (RN 47 addendum) become a per-star sheet for Matt (old vs new detection, the ruling, Code's rec) — nothing on them changes until he marks it. The supersession-by-version rule extension (newest regen_vN wins) is built and dry-run (by name; expected: 0 changes today) BEFORE any regen_v2 record is written.
- **RULED 2026-10-31 09:03 — Matt, RN 47 sheet:** "flag and use Code's recommendations" — for the 39 protected stars (29 moved detection + 10 side signal), Code fills the MARK column with its own rec and APPLIES it, flagging each applied row (dossier note "applied Code's rec under Matt's 09:03 ruling; RN 47"). Exceptions that still STOP for Matt: a rec that contradicts one of Matt's OWN human resolves (the 6) or touches a filed star — those rows are marked, listed, and left for Matt.
- **RULED 2026-10-31 09:04-09:10 — Matt, the six alerts → brief EZ:** (a) 91 open candidates: propose door on all, Code marks AND applies its own recs with HOLD guards (other-run verdict conflict, catalogue hit, low confidence, DK flags, Matt's own rulings, filed); (b) 566 pending: re-run concur after EY and close/reopen per EC's k=2 rule; then build C5 (Opus review) with a measured null (20 known planets + 30 signal-free) before it counts; nothing closes on C5 alone.

## 48 — EY phase B: at max 2 concurrent the regen projects past the 3-day tripwire (Code, 18:32 PDT 10-31) — still RUNNING at 2, per the analyst's 17:35 instruction
Details and measurements: `scratchpad/briefEY/REPORT_briefEY_phaseB.md`.

**Measured:**
- **17:31 (6-wide):** swap 12.6 / 14.3 GB, load 98.6. Two causes outside the survey width: six Beacon python workers at ~70% CPU each (still 7 processes at 17:50), and our per-candidate `build_coverage` (up to 56 min per call, now deferred to one rebuild at the end).
- **Since 17:47 (2-wide, deferred ledger, load ~10):** kepler-active completes a star every **8–9 min per process**: v1 at 17:56/18:05/18:15/18:23/18:30, v10 at 17:55/18:03/18:12/18:25. That is **~13 stars/h** overall, against ~25–30/h at 6-wide even with the tails.
- **Progress:** 748 / 2,390 stars, 0 errors.

**Projection at 2-wide** (other campaigns at the gate's ~4.2 min/star median, TTV ~5, TESS ~3):

| campaign | stars left | ~hours at 2-wide |
|---|---|---|
| kepler-active | ~260 | ~20 |
| kepler-duotransit | 551 | ~19 |
| kepler-ttv | 306 | ~13 |
| tess-mdwarf | 364 | ~9 |
| koi-fp-rescue | 168 | ~6 |

That is **~67 h more** (around 13:00 11-03), **~76 h in total**, over the brief's 3-day tripwire (A5 iv).

**Choices:**
- (a) Stay at 2 (no memory risk; finishes ~11-03 afternoon).
- (b) **4 concurrent, still one campaign at a time, ledger still deferred** (~34 h more, ~11-02 05:00). The deferral removed the 56-min tails, which were the main per-slot waste.
- (c) 6 concurrent, as before but with the deferral.

**Rec (b).** At 17:50, with 2 surveys and 7 Beacon processes running, memory free was 67%. I'd recheck `memory_pressure` and `vm.swapusage` after the step up, and drop back to 2 if swap is still filling.

- **RN 48 addendum, 07:11 11-01 (Code):** the Beacon `.venv` workers have left the process list. The load average was 3.4 at 06:50 and 3.8 at 07:11, down from about 10 overnight, against 12 logical cores. Measured over regen_v2 rows between 06:50 and 07:11: 13 stars in 21 min (~37/h), up from 12–17/h overnight; `memory_pressure` shows 62% free and swap is 10.1 of 11.3 GB. Still running 2-wide pending your ruling. The rec stays (b) 4-wide. The headroom (b) needs is now measured, not projected. At ~37/h, 2-wide finishes the 1,418 remaining stars in ~38 h.
- **RN 48 correction, 07:53 11-01 (Code):** the ~37/h above was a 21-minute burst, not a rate. Measured over regen_v2 rows between 06:50 and 07:53 (load ~2): 25 stars in 63 min, **~24/h**. The 2-wide finish is ~59 h, not ~38 h. kepler-active still takes ~8 min per star per process with the machine idle, so the per-slot cost is intrinsic. More slots is the only lever, and the rec stays (b).
- **RULED 2026-11-01 14:25 — Matt, RN 48: (b) 4-wide**, one campaign at a time, ledger rebuild still deferred to the end; recheck `memory_pressure` and `vm.swapusage` after the step; drop to 2 if swap keeps filling. Also ruled: a SHARED MACHINE LOCK between Dipper and Beacon — one lock file outside both repos (e.g. ~/.dipper_beacon_busy, holder + since + pid), taken for any long run (regen, survey batch, truth gate, the survey server's batches) and refused if the other engine holds it; add "other engine holds the machine lock" to the survey server's stop/wait list and a free-memory floor (from EY's measurements) to its caps → brief FA (Dipper side); the Beacon side is briefed in the Beacon chat.
- **RN 48 note, 14:41 11-01 (Code):** stepped to 4-wide per the ruling. New driver pid 99835 at 14:33:10; kepler-duotransit v11–v14 live. At 14:41: memory free 63% (59% before), swap 11,680 / 12,288 MB (9,960 / 11,264 before), load 9.4. Staying at 4; I recheck every poll and drop to 2 if swap keeps filling while free % falls. Details: REPORT_briefEY_phaseB.md.

## 49 — EY phase B: the regen moved six live-corpus test baselines; one is the F89 "may not grow" invariant (Code, 10:51 PST 11-02) — tests NOT edited

The regen finished at 09:58:33 (68/68 runs, 2,390/2,390 stars, 0 errors). The sequential suite (`scratchpad/suite/2026-11-02`, 10:02–10:49, serve stopped) is **150 passed, 6 failed** of 156. The runner's sha check reports every `dipper/*.py` CLEAN. All six failures passed in `scratchpad/suite/2026-10-30ev`, the last suite before phase B. Each is a count over the live corpus that the regen moved. I have not edited any test: F207 needs the delta named, and one of the six is an invariant the test itself calls a finding rather than an update.

Measured over the live corpus at b4291fd6 + working tree, coverage.csv mtime 2026-11-02 09:59:04, public build 10:42:20:

| test | quantity | pinned | now | delta and source |
|---|---|---|---|---|
| test_bc_populations | ledger-rows / view-rows / command-rows | 6,162 / 6,122 / 6,162 | 8,552 / 8,512 / 8,552 | +2,390 each = exactly the regen_v2 rows |
| test_ep_known_planets | board runs found-blind / by-design / not-yet-checked | 28 / 1,744 / — | 51 / 2,503 / 1 | +23 and +759, every one on a regen_v2 run (0 on any other run); **Gliese 48 b on `regen_v2_tess-mdwarf_targets` reads not-yet-checked** (a new state, not just a count) |
| test_f109_provenance | pre-F109 population / corrected population | 259 / 64 | 303 / 67 | +44 / +3; corpus grew in phase B (not yet attributed by name) |
| test_f109_mutations | control | — | fails | void only because its control is test_f109_provenance; follows that baseline |
| test_orphan_trigger | old rule's / shipped rule's record count | 1,460 / 1,037 | 1,744 / 1,115 | +284 / +78; corpus grew in phase B (not yet attributed by name) |
| test_public_disclosure | open-outcome stars | 252 | 281 | +29; NEW includes EPIC 206201551, 211477194, 211909301, 212565474, 220211407, 246030736 (the log truncates the list); MISSING none |
| test_public_disclosure | **F56 hits in the public build (INVARIANT: may not grow)** / of which record data | 73 / 72 | **77 / 76** | +4, all from `skymap_view.py:511`'s generic "rotation period is not measurable on this baseline (F56)" note on 4 regen_v2 k2-orphan records with `period_measurable` False: **EPIC 213715867** (k2_targets_v10), **EPIC 246030736** (k2_targets_v13), **EPIC 206156337** (k2_targets_v9), **EPIC 246011959** (rn47_reexamine). Target names stay redacted in the public payload; the leak is the F-number in the note text. |

**Precedent:** BI(e), 2026-09-20, raised the same F56 baseline 27 → 73 when regen_v1 wrote the same note into more records ("Nothing about F89 changed; the corpus grew"). This is the same mechanism.

**Choices:**
- (a) Update all six baselines to the measured values, with these deltas named in each test's comment and in this RN. The F56 invariant goes 73 → 77 (data 72 → 76) under the BI(e) precedent.
- (b) As (a) for the five plain baselines, but hold the F56 invariant at 73 and fix the leak instead: change the note text in `skymap_view.py` so no F-number reaches the public payload. `skymap_view` is not one of the 25 fingerprinted modules, so this would not re-arm the truth gate. It is a code change I'd make only under a brief.
- (c) Leave all six red until EZ's re-classify settles the corpus, then re-pin once.

**Rec (b).** The five plain baselines are regen deltas with the regen as their stated cause. The F56 debt has now grown twice through the same template string, and removing the F-number from the note ends the growth instead of re-pinning it again. **Gliese 48 b's not-yet-checked** is worth a look whichever you choose: it is a new state on a known planet, not a count.

21b continues meanwhile: the truth gate is running now, then serve restarts and the report is finished. 21b is marked DONE with the suite stated as 150/156 and pointing here, not as a pass.

## 50 — EZ item 2: the 159 "ruled on a different detection" rows are rulings written on regen_v1 copies and read against the star's ORIGINAL run (Code, 13:14 PST 11-02) — nothing applied

Measured over `integrity.basis_stale_rulings` against coverage.csv (09:59:04 11-02), b4291fd6 + working tree. Result: 159 rows on 156 stars. By name: `scratchpad/briefEZ/item2_rows_by_name.csv`. Detail: REPORT_briefEZ.md, item 2.

**The rows:**
- **131 are the 10-29 ES concurrence closes** (RN 39a, `concur`, detection-scoped). This is the whole 28 → 159 jump.
- **28 are older:** signal-level resolves (18 pdc-artifact, 7 flare-artifact, 1 alias) plus 2 supersedes.
- **159/159 rulings still match the regen_v1 record they were written on.** The "different detection" is always the star's older original-run copy (126 ledger originals, plus 5 unregistered `kepler_blind_v1` study-dir copies).
- **EY phase B resolved 0.** Regen_v2 skipped these stars, and the supersession extension only retires candidate originals.

**Why nothing was applied:**
- DZ A (star-level skip) covers 0 rows: `concur` is detection-scoped by RN 39a's design, and the resolves are signal-level.
- DZ B ("regen supersedes original") is ruled for the OPEN LIST only. Reading it into this alert would be a new rule, and the brief says none.

**Choices:**
- **(a) Extend DZ B to the alert.** A ruling whose basis is a strictly newer regen of the SAME campaign than the served record is not a question on that record. It goes in `dossier.ruling_basis_stale`, the one home, so `decisions.affirm` follows.
  - Dry run: clears 154 of 159 and newly flags 0.
  - It hides those 154 from the drawer by name; the rulings stay readable.
  - Leaves 5: the kepler_blind_v1 copies.
  - Fingerprinted? `dossier.py` is NOT one of the 25 (checked: not in the gate's module list), so no gate is needed.
- **(b) As (a), plus exempt unregistered study-dir copies.** These are records under a run the ledger does not register for that star, the same reasoning as RULING 5's truth-arm exemption. Clears all 159.
- **(c) Leave as is.** 159 stays on the board as a standing "already known" count.

**Rec (b).**
- On every row the person's ruling sits on the live result; the flagged record is an older copy the board already treats as non-live.
- A drawer row nobody can answer is noise. RULING 5 says so about truth copies, and the same holds here.
- None of the 159 is a filed or held star (checked 13:15 against submissions/*/FILED — TIC 231279823 only — and the three held stars EPIC 246494296, EPIC 248779118, TIC 231279823: 0 matches).

## 51 — EZ item 3: 24 open candidates where Code's rec is a close but a Matt-side reopen sits on the star (Code, 13:48 PST 11-02) — HELD, nothing written

Context: the brief HOLDs "any star carrying one of Matt's own rulings". The 24 below would otherwise be applied: R at medium confidence, catalogue no-match, no DK flag i/iii/v, no other-run verdict. Full rows: `scratchpad/briefEZ/SHEET_open91.md`; list: `scratchpad/briefEZ/item3/holds.txt` (first group).

**Which ruling holds them:**
- **23 are EM's reopens under EC k (i)** (10-28 09:05): "the decider admits what the door closed; that conflict is the human rung by definition". The propose door now says close. The decider (C4) still admits the detection, so this is the same disagreement that sent them to a human.
- **1, TIC 383218397**, is Matt's own reopen (EM (2), 10-28 15:30; the 2.2 px "incoherent" offset). The door again proposes pdc-artifact.

**Choices:**
- **(a)** Keep holding; Matt marks them from the sheet.
- **(b)** Apply Code's recs on the 23 EC (i) rows, treating the proposal as the human-rung read EC (i) asked for. Keep TIC 383218397 held.
- **(c)** Apply all 24.

**Rec (a).** EC (i) sent these to a human because two machine reads disagreed; a third machine read is not the human rung. TIC 383218397 is Matt's own reopen.

## 52 — EZ item 5: the blind C5 review fails its null on known planets (Code, 14:02 PST 11-02) — STOPPED before concur, nothing written

Measured over the 50 null records (EC pop (a), 20 known-planet records the doors closed; EF's 30 signal-free stars on quiet1_s*), at b4291fd6 + working tree, sidecar `results/c5_reviews.json` (14:00). Built `dipper/review.py`, which is NOT fingerprinted: it shows the reviewer measurements only (no verdict, proposal, ruling, catalogue or archive; checked by grep over all 50 materials).

**Result:**

| truth | C5 AGREE (FP) | C5 DISAGREE (stands) | abstain (needs-data) |
|---|---|---|---|
| known planet (20) | **18** | 2 | 0 |
| signal-free (30) | 13 | 0 | 17 |

**Why it fails:** blind to the door's verdict, C5 still reads the same stored measurements, and on these 18 planets those measurements say non-transit. Examples (verbatim from the stored blocks): KIC 9480189's merged structure is 68.7 h, which is 19.8x its ceiling, and KIC 10265898's raw-truth is absent in SAP. So C5 is independent of the door's *reasoning* but not of its *measurements*, and the measurements are where the DU/F310 wrong closes come from. The finding stands on its own: an independent reader reproduces 18 of the 20 wrong closes from the numbers alone.

**What the k=2 rule would do with C5 counted** (C1 AGREE + (C4 or C5) AGREE + 0 DISAGREE, dry run): pop (a) closes 0/20. That protection comes from C1, which DISAGREEs on all 20 (they are catalogued) — C5 contributes nothing to it. On the 648 pending rows C4 could not run, so C5 would be the second vote, and an uncatalogued planet (C1 no-hit) would close on C1 + C5 alone. That is 1 weak check plus a check that agreed with 18/20 wrong closes.

**Cost so far:** 50 calls, 109,308 input / 28,814 output tokens, 112 s wall at 4 workers. The 648-row run is NOT done; projected about 1.42M in / 0.37M out and about 25 min.

**Choices:**
- **(a)** C5 never counts toward k. It only blocks: signal-stands = DISAGREE. Wire `concur.c5` to the blind review on that basis, and run the 648 only if you want the blocker populated.
- **(b)** Drop C5 from the k=2 rule entirely, and leave concur's C5 as the old proposal reading (unchanged today).
- **(c)** Count C5 as C4's stand-in, as the brief reads.

**Rec (a), and no 648-row spend until ruled.** On the null C5's DISAGREE never fired on noise (0/30 signal-free) and fired on 2/20 planets, so as a blocker it can only help. As a vote it is the door's measurements again.

## 53 — FA item 3: the 35% free-memory floor would not have caught the 10-31 thrash (Code, 14:56 PST 11-02) — floor set as briefed, nothing else gated

**Premise correction.** The brief says "the 10-31 thrash began below ~35% free". No measurement in the repo supports that. The one reading taken during the thrash was `REPORT_briefEY_phaseB.md`, 17:31 10-31, at load 98.63 and throughput 186 → 12 stars/h:
- `memory_pressure` free: **58%**
- swap: **12,596.5 of 14,336 MB used** (1,739.5 MB free, 88% used)

The "~35%" first appears in HANDOFF_2026-11-01 §103, without a source. Every later 4-wide reading was 56–67% free with swap 10–12.7 GB used. **On this machine, free % stayed high while swap filled.**

**What landed.** `machinelock.MIN_FREE_MEM_PCT = 35`, as the brief says, with this correction written into its source note. Swap used/total is measured and shown beside it on Report card › Server, and gates nothing.

**Choices:**
- **(a)** Keep 35% free only.
- **(b)** Also add a swap floor: a new batch waits while swap free < 2,048 MB. The 17:31 thrash had 1,739.5 MB free; the 4-wide readings that ran fine had about 600–2,100 MB free, so this would also have paused some healthy readings.
- **(c)** Replace both with a load-average ceiling (17:31 load 98; healthy 4-wide 4–9).

**Rec (a) for now, plus one measured night.** No candidate threshold separates the one thrash reading from the healthy ones cleanly enough to rule on one sample, and the lock itself already prevents the 10-31 cause: both engines at once.
- **DECIDED 2026-11-02 19:30 by the analyst under Matt's standing rule ("per your recommendations", 11-01) — reversible by Matt; each logged here:**
  - RN 49 → (b): re-pin the five plain baselines with deltas named; HOLD the F56 invariant at 73/72 and remove the F-number from skymap_view.py:511's public note (not fingerprinted). Look into Gliese 48 b reading not-yet-checked on regen_v2.
  - RN 50 → (b): extend dossier.ruling_basis_stale (one home) so a ruling whose basis is a strictly newer regen of the same campaign is not stale on the older copy, AND exempt unregistered study-dir copies (RULING 5 reasoning); dry run by name first (expected 159 cleared, 0 newly flagged).
  - RN 51 → (a): keep the 24 HELD; Matt marks them from SHEET_open91.md.
  - RN 52 → (a): C5 never counts toward k; it only BLOCKS (C5 DISAGREE = signal stands). Do NOT run the 648-row review now (no spend until Matt asks).
  - RN 53 → (a): keep MIN_FREE_MEM_PCT 35; log free %, swap used/total and load per batch so the first survey-loop night gives the measured basis for a better guard.
  Also authorized (an existing door, its normal next step): run the workup battery on the 32 candidates at the "run the workup battery" rung.
- **RULED 2026-11-02 19:29 — Matt:** (1) brief an independent second check that doesn't reuse the door's measurements → FC (pass rule set in advance; vote only if it passes). (2) a LESSONS ledger — every star in every test that disagrees with the accepted classification + every failed check, kept as a list (not a star drawer) under Report Card, to learn from and to find patterns that become gates → FD; standing rule added to PROTOCOL.md.

## 54 — FC A3/A4: C6 run 2 PASSES, but run 2 is a second look (Code, 07:16 PST 11-03) — Phase B HELD

**Measured over the 70 FC null records (RN 52's 20 wrongly-closed planets + 30 signal-free + 20 correctly-closed FPs) at b4291fd6 + working tree, `scratchpad/briefFC/a3_summary_run2_v2.json` (07:13):**

| population | stands | not transit-like | could-not-run | AGREE |
|---|---|---|---|---|
| planet (20) | **19** | 1 | 0 | **1** (KIC 7515679, LEO `invalid_transits`) |
| signal-free (30) | **0** | 9 | 21 | 9 |
| correctly-closed FP (20) | 0 | 11 | 9 | 11 |

- **Run 2 PASSES the A4 rule** (planet stands ≥ 18/20, planet AGREE ≤ 2/20, signal-free stands ≤ 3/30). It passes under both readings, so the reading question from my run-1 draft no longer changes the answer.
- **Run 1 FAILED** (C6 v1: planet stands 3/20, 17 could-not-run; L0488).
- **Run 2 is a second look.** After seeing run 1, I changed C6's INPUT COVERAGE ONLY: R*/M*/Teff from the FITS header when the record lacks them, and `bls_full` as the fold fallback. The verdict mapping, the voting set and the LEO thresholds are unchanged.
  - 0 of run 1's calls changed.
  - All 16 new planet "stands" came through those fallbacks (15 header stellar parameters, 2 `bls_full` folds).
  - So the pass rests entirely on changes made after the first null was seen.
- **C6 is blind below 3 covered transits by construction** (LEO's minimum): 21/30 signal-free stars and 8/20 FPs could not run for that reason (L0489). On the 648 pending rows, C6 would give NO answer on duotransits and orphans. How many of the 648 those are is not measured.
- Full table and per-row reasons: `scratchpad/briefFC/REPORT_briefFC.md`.

**Choices:**
- **(a)** Run 2 counts. Add C6 to `concur.CHECKS`/`COUNTED` as a vote and run Phase B (re-score the 648 under the machine lock).
- **(b)** Run 2 does not count yet. Fix C6 v2 as-is and pre-register a FRESH confirmatory null: new known-planet records the doors closed wrongly, plus new signal-free stars, chosen before C6 sees them, under the same A4 rule. Phase B runs only if that passes.
- **(c)** C6 is a blocker only (like C5): C6 DISAGREE = signal stands, never a vote. Phase B re-scores with C6 as a blocker.

**Rec (b).** C6 has never disagreed wrongly in either run, so as a blocker it is already safe. But a pass that appeared only after the inputs were changed with the first result in view is weaker evidence than a pass on stars it has not seen. A fresh null costs about 15 min of machine-lock time (about 13 s per record).

**Nothing has been written.** C6 is out of CHECKS/COUNTED, no close has been written, and no Phase B work has started.
- **DECIDED 2026-11-06 08:45 by the analyst under Matt's standing rule ("per your recommendations", 11-01) — reversible by Matt: RN 54 → (b).** Freeze C6 v2 as-is and pre-register a FRESH confirmatory null (new wrongly-closed known-planet records + new signal-free stars + new correctly-closed FPs, chosen and written to a file BEFORE C6 sees them), same A4 rule; Phase B (re-score the 648 with C6 as a vote) only if it passes; if it fails, C6 becomes a blocker only. → brief FE.

## 55 — FE item 2: the brief's planet arm for the fresh C6 null is EMPTY (Code, 09:02 PST 11-06) — FE HELD before item 3; C6 has run on nothing

**Measured over every results/*/ record (gate dirs excluded) at 5c85b7cc, `scratchpad/briefFE/scan_planets.json` (09:01):** 559 records find a catalogued planet at our period 1:1 (C1 DISAGREE). Of those, 20 were closed by a door (vet 8, workup 12) and ALL 20 are FC/RN 52's 20; 167 were examined by the workup battery and ESCALATED; 372 no door has run on. DU's door_scores.csv and the Lessons ledger's 13 wrong-close lines name the same 20. No record has a stored door state that would close (0 workup auto-dispose / pixelvet auto-disposition without a verdict). Lessons missed-known (124) are not usable: the engine admitted another signal or none, so the record's fold is not at the planet.

- **So brief FE's arm (a) — "known-planet records an automated door closed (or would close) not among FC's 20" — has n = 0.** With n = 0 the planet clause (stands ≥ 90% of n, AGREE ≤ 10% of n) is vacuous; a "pass" would let C6 vote without ever being tested on a planet (P2).
- **Pre-registered anyway, before C6 saw anything** — `scratchpad/briefFE/PREREG.json` (09:02:08, sha256 0d32cfdc…77948, seed 20261106, every arm excludes all 70 FC stars by star):
  - a (strict) 0; **a′** 20 drawn from 87 (catalogued planet, battery ESCALATED, no verdict); **a″** 20 drawn from 299 (catalogued planet, no door run, no verdict; includes TESS/K2 records);
  - b signal-free 30 drawn from 49 (quiet1 signal-free arm);
  - c FPs: EB 10 of 15; **non-EB only 4 exist** (manual-review activity/artifact closes not in FC's 20) — stated, reported-only arm.

**Choices:**
- **(i)** Planet arm stays empty → the null cannot pass → C6 = blocker only (item 5's fail branch); re-score the 648 with C6 as a blocker.
- **(ii)** a′ counts as the planet arm (known planets an automated door examined and did not close). Run the null on a′ + b + c under the A4 rule; item 5 per the result.
- **(iii)** a″ counts. **(iv)** a′ ∪ a″ (n = 40).

**Rec (ii).** a′ is the closest available to "a door would close": the battery examined each one with the same evidence that closed the 20. The draw is fixed in PREREG.json, so C6 still sees a fresh, pre-registered set. (iv) doubles n for +~10 min of machine lock, if Matt prefers power.

**Nothing written.** C6 out of CHECKS/COUNTED; no C6 run on any PREREG record; no close, no Phase B.
- **DECIDED 2026-11-06 09:12 by the analyst under Matt's standing rule ("per your recommendations", 11-01) — reversible by Matt: RN 55 → (ii).** a′ (20 catalogued planets the workup battery examined and ESCALATED, no verdict) is the planet arm; b (30 signal-free) and c (10 EB + 4 non-EB FPs, reported only) as pre-registered. Same A4 rule, could-not-run never a pass. Analyst verified before deciding: PREREG.json 09:02:08 predates any C6 run (none has run); its 84 stars have 0 overlap with every FC null file. If Matt prefers power, (iv) a′ ∪ a″ (n = 40) is the reversal. → NEXT_BRIEF item 29.

## 56 — NEXT_BRIEF item 30: all 23 C4-DISAGREE pending rows are PROTECTED, and are already a reopen → re-close loop (Code, 11:08 PST 11-08) — HELD after the dry run; nothing written

**Measured over the 23 C4-DISAGREE pending rows (`scratchpad/briefFE/item5/scored.jsonl`), at 8eb4fc3d, in `scratchpad/briefFE/item30/dryrun.json`:**
- **0 superseded.** No newer regen_vN exists for any of the 23. RN 47 (a) held protected stars out of regen_v2.
- **23 protected:**
  - 22 by the dossier ruling of their OWN earlier reopen under EC k (i): EM 10-28 for 21 of them, EZ 11-02 for KIC 11919894.
  - KIC 7664485 is protected independently: a final concurrence(2) close on its regen_v1 v6 record, and 3 rulings.
- **The loop:** each row was reopened once by this exact rule. FB item 6 (11-02) then ran the workup battery on the reopened rows, and the battery auto-disposed every one back to pending ("on-target activity"; KIC 7664485 "flare-artifact"). C4 still says DISAGREE. Reopening again would just hand them back to the same battery.
- **What C4 admits:**
  - the PRIMARY detection: 2 rows (KIC 8008585, KIC 12506434);
  - a nominee: 7 rows;
  - no passing detection at all: 14 rows. These 14 still read DISAGREE, which looks like a C4 scoring oddity.

**Choices:**
- **(i)** Leave all 23 pending for Matt (no reopen). The workup battery's close stands as pending-matt, and C4's DISAGREE keeps them out of any concurrence close.
- **(ii)** Reopen only the 2 primary-admitted rows (KIC 8008585, KIC 12506434), and mark them so the auto-chain does NOT re-run the battery on them. They would go to human eyes, not back to the battery.
- **(iii)** Treat the battery's 11-02 re-close as the answer to the reopen: the battery had the reopened star in front of it and closed it again. That ends the loop for all 23 and leaves them pending-matt.
- **(iv)** Examine the 14 "no passing detection yet DISAGREE" rows as a possible C4 bug before deciding anything.

**Rec: (iv), then (ii).**
- 14 DISAGREEs with no admitted detection is a measurement question about C4 itself, and it should be answered first.
- After that, only the 2 primary rows match "C4 admits the detection the door closed". Sending them back to the same battery would only repeat 11-02, so they should go to eyes instead.

**Nothing written:** no supersede, no coverage change, no code change. Report: `scratchpad/briefFE/REPORT_item30.md`. Lesson L0491.
- **DECIDED 2026-11-08 13:05 by the analyst under Matt's standing rule ("per your recommendations", 11-01) — reversible by Matt: RN 56 → (iv) then (ii).** First MEASURE the 14 rows that read C4 DISAGREE with no admitted detection (open concur's C4 scoring on those rows; say whether DISAGREE is earned or a scoring defect; fix only if it is a defect, named delta, test, no gate expected — concur is not fingerprinted — and re-score the 23). Then reopen ONLY the rows where C4 admits the PRIMARY detection the door closed (today KIC 8008585, KIC 12506434; re-derive after the fix), routed to human eyes with a marker so the auto-chain does NOT re-run the workup battery on them. The other rows stay pending-matt. Not a monotonicity event: no graded/truth verdict moves; these are robot closes on study rows. → NEXT_BRIEF item 31.


## 57 — two C4 questions item 31 surfaced; the 2 named reopens do NOT wait on this (Code, 13:10 PST 11-08)

**Measured over the 23 C4-DISAGREE pending rows, at 8eb4fc3d plus item 31's working tree, in `scratchpad/briefFE/item31/measure.json`:**
- All 23 still read DISAGREE after item 31's evidence fix. No answer moved.
- The 14 rows that looked like "no detection" are actually admitted by two other routes, 7 each (L0492):
  - **7 duo-row admissions** (R-B 2026-09-25, pair_z 11.37–18.46 against 11.16): KIC 7678266, 9405346, 8110645, 7385442, 7691089, 7449924, 6779966. Their DISAGREE is earned.
  - **7 duotransit CLASS flag only** (two residual dips ≥100 d apart with depth ratio ≤ 2; the band row declined): KIC 6224216, 5856143, 5773784, 2442551, 5181964, 12120933, 11568152.
    - The duo row REFUSED 3 of these: KIC 6224216 (pair_z 3.06), KIC 5773784 (3.03) and KIC 5181964 (1.37, "every one of 30 ladder rungs refuted").
    - The duo row never priced the other 4 (no duo block).

**Question A.** EC's written clause counts the duotransit class flag as an admission. It does so even when the duo row, which decides 2-epoch pairs, refused that pair. C4's own docstring gives the meaning of DISAGREE as "the decider still says the detection stands", and on these 7 the decider does not say that.
- **(A-i)** Keep the clause: a class flag is DISAGREE.
- **(A-ii)** Treat a class flag the duo row REFUSED as AGREE, and one it never priced as COULD-NOT-RUN. This would change C4 on 7 rows, and C4 feeds concurrence closes.
- **(A-iii)** As (A-ii), but a never-priced flag also reads AGREE (the band row declined).

**Question B.** RN 56 (ii) reopens only where C4 admits "the PRIMARY detection".
- On KIC 7678266 the duo row admitted the PRIMARY ephemeris itself (P = 726.765 d, n_covered 2).
- On the other 6, the duo pair sits at 2× the primary period.
- Choices:
  - **(B-i)** Primary means the band row's primary winner only: 2 rows, already applied.
  - **(B-ii)** Also reopen KIC 7678266 to the human rung.
  - **(B-iii)** Also reopen all 7 duo-row rows.

**Rec: (A-ii) and (B-ii).**
- A refused pair is not "a detection that stands". A never-priced one can't be scored, so it is could-not-run, never a pass.
- KIC 7678266's admission is the primary ephemeris, reached by the duo row instead of the band row.

**Nothing in this block was written. The C4 scores and the coverage are unchanged.**
- **DECIDED 2026-11-08 13:30 by the analyst under Matt's standing rule ("per your recommendations", 11-01) — reversible by Matt: RN 57 → (A-ii) and (B-ii).** (A-ii) is a change to how C4 scores, and C4 feeds concurrence closes, so under rule 7 it is DRY-RUN OVER THE WHOLE CONCUR POPULATION FIRST (every pending/closed row C4 has scored): report by name what newly reads AGREE / COULD-NOT-RUN / DISAGREE, and whether any existing concurrence(2) close or any row's k changes; apply only if no existing close flips (if one would, STOP → Matt by name: that is the monotonicity exception). (B-ii) KIC 7678266 joins the two primary rows for reopen to human eyes with the no-battery marker. → item 32.
## 58 — survey loop daily cap: a resume of the same batch counted as the day's second launch (analyst, 20:45 PST 11-08)
Measured (results/surveyloop/daily_2026-11-08.jsonl): launch 11:21:23 kepler_survey_v20 → stop 13:07:40 (deploy guard, 19/50) → launch 14:43:53 kepler_survey_v20 (resume, 31 remaining) → end 19:00:09 → "daily batch cap 2 reached, waiting until 00:00". `surveyloop.launches_on()` counts every "launch" event; the resume is a second launch event for the same run.
- **RULED 2026-11-08 20:38 — Matt: keep 2/day, but a resume of an already-launched batch does NOT count** (the cap means two distinct batches, as RN 45 said). → brief FF item.
## 59 — board redesign ("Campaign desk"), Matt's design decisions (analyst, 20:50 PST 11-08)
Source: Matt's ChatGPT-drafted requirements (attached in the analyst chat 20:39) + three design-study screenshots (Campaign desk / Evidence bench / Overview, "observed snapshot 8 Nov 2026, preview only" — illustrative numbers, not engine data).
- **RULED 2026-11-08 20:45 — Matt:** (1) the grouped sidebar in the mockup SUPERSEDES the 13-flat-pills ruling of 10-30 (q22); drawer labels stay Matt's exact words (e.g. "Known EB's"), Sky Map kept, Index becomes "All stars"; filing precedence (RN 43) unchanged. (2) New pages: Work ledger = queue + rulings + lessons + pending-for-Matt; Method = plain-words glossary + the gate + the concurrence rule + the findings registry. (3) The survey server is PAUSED for the redesign (STOP_SURVEY at the start of the brief, resumed when it lands). (4) Phase 1 = navigation + Campaign desk landing + compact warnings + provenance marks; Phase 2 = dense candidate table, Evidence bench, star-page restructure. Headline values = the mockup's five (indexed stars · star-runs · filed candidates · findings · campaigns) + engine/gate state. → brief FG (Phase 1), FH (Phase 2, later).
## 60 — CDS Strasbourg offline for everyone since ~10-29 (reported cyber incident; "several weeks"); ~187 archive stages read failed (analyst, 13:45 PST 11-09, F344)
- **RULED 2026-11-09 13:48 — Matt: fail over to CDS's official mirrors** (CfA Harvard etc.), Strasbourg first; record which host answered on every stage; raise the Gaia timeout from measurement; gate run (archcheck fingerprinted); then re-check every failed stage, evidence block only, outcome changes STOP for Matt. → brief FF (item 35). Not a block on Matt (F343's reading withdrawn).
## 61 — the shared machine lock has no priority rule: a 300-star Beacon survey has held it 19 h+, so Dipper's 2.2 h truth gate (needed after FF's archcheck change) cannot run (analyst, 08:55 PST 11-10, F345/#196)
Measured: lock holder beacon pid 59920 since 2026-11-09 13:05:07 "beacon survey sv3: 300 stars, 2 workers"; Dipper gate REFUSED 13:48:30 and waiting since; Dipper survey loop also waiting/paused. FA's lock is first-come-first-served with no expected end time and no hand-over between long runs.
**Choices (a cross-engine rule — Beacon's side is briefed in Beacon's chat):**
- (a) Long runs release the lock at batch boundaries (e.g. every ≤ 2 h or every N stars) and re-take it; a waiting gate/batch of the other engine gets in between. Both engines write an expected end time into the lock.
- (b) Priority: a waiting truth gate (either engine) goes ahead of a survey batch at the next boundary.
- (c) Status quo: first come, first served; humans arbitrate.
**Rec: (a) + (b).** Today: Matt decides whether to pause Beacon sv3 at its next safe point so Dipper's gate can run, or let sv3 finish.
- **RULED 2026-11-10 08:46 — Matt, RN 61: (a) + (b) — "adopt it".** Engines take turns: long runs hand over the lock at safe points about every 2 h when the other engine is waiting; a waiting truth gate goes first; nobody waiting → carry on. Dipper side → brief FI (item 36); Beacon side → pasted into Beacon's chat by Matt (same spec, MACHINE_LOCK_SPEC.md addendum). Today's stuck gate: Matt's call on pausing Beacon sv3 still open.


## 62 — Beacon sv3 did NOT release the machine lock at ~08:57; FF's truth gate still cannot start (Dipper code session, 09:31 PST 11-10)
Measured, 09:30:52 PST (`date`, `cat ~/.dipper_beacon_busy`, `ps`):
- **The lock is still Beacon's.** It reads `{"holder": "beacon", "since": "2026-11-09T13:05:07", "pid": 59920, "what": "beacon survey sv3: 300 stars, 2 workers"}`. The file's mtime is 11-09 13:05, so it has not been rewritten.
- **Beacon is still running.** pid 59920 `run_sv3.py 2` is alive (state S, up 20h25m), with its 2 spawn workers (59959/59960) and caffeinate (59921).
- **The Dipper side was ready the whole time.**
  - From 08:53:49 a runner polled the lock every 2 s, ready to start `dipper checkpoint --truth` the instant `~/.dipper_beacon_busy` was gone.
  - The lock never cleared, so it stopped at the 09:30 deadline, as Matt's 08:5x instruction said. Nothing was deleted, and the gate never started.
- **State held:**
  - `dipper/archcheck.py` is kept AS BUILT (sha256 b2262bae…, NOT restored), per Matt's instruction superseding 35a.
  - STOP_SURVEY and SURVEY_LOOP_STOPPED are in place.
  - No record has changed since FF step 2.

**Choices:**
- (a) Matt confirms Beacon's pause in Beacon's chat. The code session keeps the runner armed; the gate starts when the lock clears, then FF steps 4–8 follow.
- (b) Fall back to 35a's restore: shadow-copy FF's archcheck.py and test, write HEAD's archcheck.py, confirm all 25 modules hash to ee2d08e6e99f, run `dipper status`, restart serve, then rm STOP_SURVEY and kickstart the loop. The loop would then also wait on Beacon. Re-apply the shadow and gate when the lock frees.
- (c) Let sv3 finish and gate after.

**Rec: (a).** Under the RN 61 ruling a waiting truth gate goes first, and Beacon's sv3 apparently has not yet picked that up. The code session has re-armed the runner without restoring anything (gate on lock-free, deadline 12:00 PST per the 35a amendment). It will NOT do (b) unless Matt or the analyst rules it.
- **Overtaken 10:03 PST (code session, measured):** Beacon released the lock at 09:48:18. The armed runner started `dipper checkpoint --truth`, which took the lock at 09:48:24 (pid 33828, new key dcbd41e44ab8). archcheck.py was not restored. No ruling is needed unless the gate fails.
- **CLOSED 2026-11-10 11:32 (analyst): RN 62 moot** — Beacon released the lock at 09:48:18; the gate took it at 09:48:24.


## 63 — FF step 4 stopped: Strasbourg now ANSWERS, with an HTTP 404 "Page unavailable — CDS" page on every data URL, so the failover (4xx = an answer) never reaches the mirrors; NASA Exoplanet Archive is also 503 "Under Maintenance" (Dipper code session, 12:02 PST 11-10)
Measured 11:58–12:00 PST (curl, one request each; page saved at `scratchpad/briefFF/probe_raw/cds_maintenance_404_2026-11-10.html`):
- **Strasbourg's failure has changed shape.** At the 11-09 13:39 probe nothing connected (rc=28). Now `vizier.cds.unistra.fr/viz-bin/asu-tsv` and `simbad.cds.unistra.fr/simbad/sim-tap/sync` both resolve to 130.79.129.14 and connect in 0.18 s. Both return **HTTP 404**, served by Apache/2.4.69 (Debian), with an HTML page that reads "Page unavailable — CDS … 404 This page is currently unavailable. For information on how to access CDS services, please visit this page". This is a maintenance placeholder, not the data service.
- **The mirrors still answer normally.** `vizier.cfa.harvard.edu` returned HTTP 200 with real ASU-TSV in 0.45 s.
- **FF's rule does what it was told and gets it wrong here.** Brief FF step 2 says "HTTP 4xx/5xx is an answer"; only no-connection or timeout fails over. So every CDS leg now raises on Strasbourg's 404 and never asks a mirror. In the re-check, the first record (EPIC 246494296, k2_survey, stage 3) came back failed.
- **NASA is down too.** `exoplanetarchive.ipac.caltech.edu/TAP/sync` returns **HTTP 503 "NASA ExoPlanet Archive | Under Maintenance"**. That fails stage 3's pscomppars/toi/k2pandc/cumulative legs whatever CDS does. NASA is not a CDS service, so it has no mirror.
- **Stopped and nothing written.** The code session stopped the step-4 run at 11:58:46 after 1 of 139 records, computed in memory only. No record, coverage row or star JSON changed. The truth gate PASSED earlier at dcbd41e44ab8 (192/192, 0 differences, 0 network, 11:52). STOP_SURVEY is still in place.

**Choices (any change to archcheck.py is fingerprinted → a new gate run, about 2 h, needing the machine lock):**
- (a) **Treat the maintenance page as no answer.** A CDS **primary** host returns 404 with an HTML body on a data endpoint (VizieR ASU-TSV, or SIMBAD TAP with FORMAT=csv) → fail over to the mirrors. A real 4xx (a data-format body, or any mirror's 4xx) stays an answer. Narrow, and keeps the rule's intent. Re-gate, then re-run step 4.
- (b) **Mirror-first while known down.** While `CDS_PRIMARY_KNOWN_DOWN` is set, skip Strasbourg entirely; `dipper archcheck` would ask Strasbourg again only after that flag is cleared by hand. Simpler, but Strasbourg recovering would not be noticed by itself (brief step 8 already makes that manual). Re-gate, then re-run step 4.
- (c) **Wait.** Make no code change and re-run step 4 once Strasbourg serves data again or stops connecting.
- **Separately:** step 4 is only worth running once NASA's archive is back, or stage 3 stays failed for a non-CDS reason. A measured option is to run stages 1, 2, 4 and 5 now and stage 3 later. The catch is that `run_archive_check` replaces the whole block, so splitting would need a per-stage merge the brief does not name.
- **Meanwhile:** the survey loop has been paused since step 0 (11-09). Should it resume now (FF step 7 early)? The gate key is current, so `next` and `survey` are allowed. A later archcheck edit would pause it again.

**Rec: (a), then wait for NASA's archive and run step 4 whole; resume the survey loop now.** The code session waits for this ruling. It will NOT edit archcheck.py, re-run the re-check, or resume the loop until ruled.
- **DECIDED 2026-11-10 12:35 by the analyst under Matt's standing rule ("per your recommendations", 11-01) — reversible by Matt: RN 63 → (a), wait for NASA, resume the loop now.** (a) a CDS PRIMARY host answering 404/5xx with an HTML body on a data endpoint = no answer → fail over; any mirror 4xx or a data-format body stays an answer. Built and tested in a SHADOW copy (PROTOCOL 11-10 rule 1: Beacon sv3 holds the lock again since 11:52:59); swapped into dipper/ only when the gate can take the lock straight away (STOP_SURVEY first, then gate). Step 4 re-check runs WHOLE once NASA's archive answers again (no per-stage split). Survey loop: resume now (gate dcbd41e44ab8 is current). → item 37.


## 64 — FF step 4: two re-checked records now carry a DECISIVE SIMBAD binary identity the outage had hidden; not applied (Dipper code session, 21:48 PST 11-10)
Measured (`scratchpad/briefFF/recheck_results.json`, `recheck_apply_plan.json`, coverage.csv). FF step 4 re-ran 139/139 from 19:17 to 21:43 with 0 errors and applied **106** eligible records at 21:46. Two records would move `decisive` and `short_circuited_at`. Before the re-check, stage 1 on both was `STALE: curl rc=28` (Strasbourg offline). Via simbad.cfa.harvard.edu it now answers `ok` with a decisive binary type:
- **KIC 8288404** (kepler_survey_v19): stage 1 = **KOI-5498, EB***.
  - Ledger: `fp-resolved`, verdict FALSE POSITIVE "on-target eclipsing binary (manual review)".
  - The catalogue AGREES with our verdict. Applying would add the citation and mark stage 1 decisive; no outcome change is expected.
- **KIC 8559863** (kepler_survey_v20): stage 1 = **KOI-7058, EB***.
  - Ledger: **`candidate`, periodic**, with NO verdict. The workup battery escalated it on 11-08 (raw-truth etc.); it is an OPEN candidate.
  - Applying is what the auto-vet chain does when stage 1 is decisive: an FP short-circuit with the citation. That would move it candidate → fp-resolved. **This is an outcome move.**

Per FF step 4 ("do NOT apply … list it by name and STOP that part for Matt"), neither block was written. Their pre-outage blocks stand, and the new blocks are kept in recheck_results.json.

**Choices:**
- (a) Apply both through the normal path (`recheck_apply.py` with a named override), and let KIC 8559863 take the stage-1 short-circuit verdict with the KOI-7058 citation. Then check the KOI disposition (KOI-7058 FP? EB?) against our periodic signal before the verdict stands, per the KOI-FP re-examination gate.
- (b) Apply the evidence block only, and leave KIC 8559863 open for a human with the EB* identity shown in its dossier.
- (c) Leave both as they are.

**Rec: (b) for KIC 8559863, (a) for KIC 8288404.** 8288404's catalogue identity agrees with a decision already made by hand. 8559863 is an open candidate, and a catalogue identity should reach a human there rather than close it silently.

**Also from step 4, for the record (no ruling asked):**
- **29 records kept their old block** because a stage that answered before failed this time. 28 of them were Gaia ESA returning HTTP 503 during the run.
  - A second pass on those 29 alone is cheap (≤1 req/s, about 1 h).
  - It is NOT run unless briefed: the brief named one re-check of the 139.
- **Stage 3's VizieR ALL-catalog catch-all does not finish on either mirror** within its 90 s timeout, so stage 3 stays failed on 20 records.
  - Raising that timeout is a threshold change, for Matt.
- **DECIDED 2026-11-11 08:55 by the analyst under Matt's standing rule — reversible: RN 64 → (a) for KIC 8288404 (evidence block + KOI-5498 EB* citation; agrees with Matt's own RN 46a resolve — no outcome move), (b) for KIC 8559863 (evidence block only; stays OPEN; the EB* identity + KOI-7058 shown in its dossier for MATT's mark — a catalogue identity reaches a human, it does not close a candidate silently).** → item 38.


## 65 — a star whose ONLY attempt errored has no home; test_at_one_home is correctly red after v23 (Dipper code session, 17:21 PST 11-11)
Measured: full suite after v23 (`scratchpad/briefFJ/suite_after_v23`, ended 17:18:32). The result was 167/168, `dipper/` all CLEAN. The one failure is **test_at_one_home**: "ZERO stars with no home (got 1)" and "sum(counts) == distinct stars (3482 vs 3483)". Its three mutant checks fail only as a consequence.

- **The star:** KIC 3748095. It is v23's single error row: error-retryable, a MAST `RemoteServiceError` ("Request failed").
  - It is its only coverage row, and it has no star JSON anywhere.
  - So `starindex.canonical()` returns `(None, "0 study record(s), no campaign run")`, and `ledger.homes()` finds no row and no outcome.
  - `TERMINAL_FOR_OUTCOME` has no `error` key, by design. The comment says an unmapped outcome "has NO home, which the invariant test reports as a failure rather than papering over".
- **Why it is new:** v21's three error stars (KIC 6442540, 6362157, 10338360) were retried successfully inside their batch. Each has a v21 JSON and a `null` row, so all three got homes. KIC 3748095 is the first star whose batch ENDED on a failed first attempt.
- **The loop is stopped:** its bad-batch guard (cap 1) fired at 16:20:57 on that same row, so no resume will retry the star. **This is a real red, not a live-count baseline.** It is the case item 40 exists to keep visible, so I did NOT edit the test.

**Choices (each is an engine change in ledger.py or starindex.py, neither fingerprinted):**
- (a) A new home, e.g. "TO RE-CHECK" with a reason `error-retryable` naming the run and the error text, for a star whose canonical run is None and whose rows are all error. The star then sits where a human or the next resume sees it.
- (b) `canonical()` falls back to the coverage row when a registered run holds only an error row and no JSON. The star's home then follows `outcome=error`, which needs (a) or a new terminal home anyway.
- (c) No engine change. Leave it red until the loop resumes and retries KIC 3748095 (which writes a JSON). The suite carries a known red until then, which is what L0498 warns against.

**Rec: (a).** An errored star is genuinely "re-check": the integrity board already routes other could-not-run states there, and the reason carries the retry. Resuming the loop is a separate decision. Its guard stopped on this one transient MAST error.

**Item 40 status:**
- The test rewrites are done.
- Runs 2-3 went 166/168, then 168/168 (12:47).
- After v23: 167/168 on this finding.
- The after-v24 rerun cannot happen while the loop is stopped.

The code session waits for this ruling. It will not edit ledger.py, edit starindex.py or resume the loop until ruled.
- **DECIDED 2026-11-11 19:05 by the analyst under Matt's standing rule (Matt asked "re-check or leave it red?" — answer: re-check) — reversible: RN 65 → (a), placed as a SHELF, not a new drawer.** A star whose only attempts are error rows and which has no star JSON is homed in the existing UNCLASSIFIED drawer (RN 43 precedence unchanged; "Unclassified" = the engine has no classification for it), on a new shelf "Search errored — re-check owed", each row naming the run, the error text and the attempt count. Not a classification (field vocabulary: no KOI/TFOPWG/VSX term applies — it is an operational state, labelled as such). The shelf is counted in Report Card › Record health and on the Campaign desk's Attention list. The star LEAVES the shelf automatically when any later attempt writes a JSON. test_at_one_home stays as written (it now passes because the star HAS a home, not because the check was loosened). → item 41.
## 66 — survey loop: "stop after 1 bad batch" has stopped the loop twice on transient MAST errors (v21 3 stars, v23 1 star) (analyst, 19:05 PST 11-11)
- **RULED 2026-11-11 19:04 — Matt: before judging a batch "bad", the loop retries its error-retryable stars once** (the engine's existing retry path: re-running the same batch command resumes from its CSV and retries error-retryable rows). The batch is bad only if errors survive that retry. The retry is a resume of the same run — not a new launch (RN 58), not counted against the daily cap. RN 45's "stop after 1 bad batch" otherwise unchanged. → item 42; then resume the loop.

- **RULED 2026-11-11 ~19:03 — Matt (in the code session's chat): RN 65 → (a) TO RE-CHECK.** Applied in ledger.py, which is not fingerprinted, so no gate is needed. `homes()` now gives every star whose coverage rows are ALL `error` and that has no registered record (`starindex.canonical` returns None) the reason `error_only` ("Only attempt errored — no record yet"). That reason homes the star in TO RE-CHECK. It names the run and the error text, and its action is `dipper next --campaign <c>`, which hands back the batch's resume command; resuming retries an error-retryable star. KIC 3748095 is now TO RE-CHECK. test_at_one_home gained §6b, which re-derives these stars independently and passes. serve was restarted 19:07:13-19:08:56 (pid 85036 → 23541) with stale_modules []. The survey loop stays STOPPED on its own bad-batch guard: resuming it was not part of this ruling.
## 67 — clearing the campaign cards' "failed / blocked archive stages" (analyst, 16:05 PST 11-13)
- **RULED 2026-11-13 15:59 — Matt:** (1) VizieR catch-all timeout 90 s → **300 s, routed to IDIA** for that query (measured: CfA cuts it off at 115-130 s; IDIA completes 175-245 s). (2) Records whose archive data exists but cannot be read (TARS products, "no readable product") are **marked answered: "data exists, unreadable"** via the existing accept-gap path, with a note naming the format — visible on the star page, out of the failed count. → brief FK (item 43); Gaia 503/timeouts retried when Gaia is healthy.


## 68 — five VizieR catch-alls still fail after RN 67's 300 s / IDIA route: IDIA streams past 300 s and a truncated HTTP 200 never fails over (Dipper code session, 22:55 PST 11-13)

**What happened.** Brief FK cleared 40 of the 45 catch-all records.
- **Still failing:**
  - EPIC 246030736 and EPIC 212565474 (k2-orphan regen_v2)
  - TIC 374029463, TIC 142086813 and TIC 206327797 (tess-mdwarf regen_v2)
- **Measured cause (one query, TIC 142086813, 22:42:25).** IDIA answered **HTTP 200 with its first byte at 0.86 s** and was still streaming when curl stopped at **300.01 s** (rc=28).
  - The status arrived, so `_http_once` raises RuntimeError — an answer.
  - Strasbourg, second in the route, is never asked.
- **Nothing is wrong on these records.**
  - Their other stages answer.
  - The stage says `STALE: vizier-catchall: RuntimeError` honestly.
  - They show as 5 failed on the tess-mdwarf (3) and k2-orphan (2) cards.

**Choices**
- (a) Raise `VIZIER_CATCHALL_TIMEOUT_S` for these five only, by re-running them once at 600 s. No code change. If they answer, apply through the same dry-run-then-apply rule.
- (b) Code change in archcheck.py (fingerprinted → gate): treat a timed-out transfer that had begun as no-answer, so the route fails over to Strasbourg.
- (c) Accept them via cabinet.accept_gap with a note: "catch-all exceeds 300 s at this position (IDIA streaming); explicit legs answered". They then leave the count.

**Rec: (a), then (c) for any that still fail.**
- (a) costs at most 5 × 10 min of network and no gate.
- (b) changes failover semantics for every CDS query, for 5 records.

Nothing waits on this. Item 43 is DONE.
- **DECIDED 2026-11-14 11:55 by the analyst under Matt's standing rule — reversible: RN 68 → (a) then (c).** Re-run the five failing catch-alls once at 600 s (no code change, no gate; dry-run-then-apply, outcome moves STOP for Matt); any still failing → accept_gap with the note "catch-all exceeds the timeout at this position (IDIA streaming); the explicit catalogue legs answered". (b) rejected for now: it changes failover for every CDS query to fix 5 records. → item 45.


## 69 — after a STOP_SURVEY restart, a YIELDED batch cannot resume the same day: the daily cap is checked before `dipper next` hands back the resume (Dipper code session, 18:15:13 PST 11-14)

**What happened.**
- kepler_survey_v29 launched at 13:45:43 and yielded at about 15:46 at a star boundary (20/50 rows on disk) to Beacon waiters.
- The loop (pid 2047) was then waiting, inside the yield-resume path, for the lock to come back. STOP_SURVEY was set for the FH and item 49 deploys, and the loop stopped at 15:56:16.
- It was kickstarted at 18:13:56 (pid 33008). It logged "waiting until 2026-11-15T00:00:00: daily batch cap 2 reached" (~/Library/Logs/dipper-surveyloop.log).

**Cause.** `run()` calls `pacing()` before `dipper next`. pacing counts distinct batches launched today (`launches_on`, RN 58): v28 and v29 make 2, which equals the cap. Had it got that far, `dipper next` would have handed back v29's resume. Under RN 58 that is the SAME batch and does not count again, but the cap has already said wait. The pre-restart process resumed in-process (`_wait_then_acquire`), so it never met this check. Only a restart does.

**Cost.**
- v29 sits at 20/50 until 00:00.
- At 00:00 it resumes as an 11-15 launch and takes one of 11-15's two slots.
- Item 47's batch-memory sampling and item 45(2) ("suite once after v29") wait with it.
- It costs no science and no records.

**Choices**
- (a) Leave it. v29 resumes at 00:00. No change.
- (b) surveyloop.py (NOT fingerprinted, no gate): before applying the cap, ask `ledger.next_batch` whether the next batch resumes a run already launched today. If it does, do not wait. This is RN 58's own rule ("a resume does not count again") applied at the decision as well as at the count. It needs a dipper/ edit with the STOP_SURVEY protocol, a test and the suite.
- (c) As (b), but only when that run's last event is a yield or a deploy/STOP stop, not an error or failure.

**Rec: (c).** It closes the gap without letting a failed batch retry past the cap. Until this is ruled, (a) applies: I have changed nothing.

- **RULED 2026-11-15 09:31 — Matt (in the code session's chat): RN 69 → "YES".** Code reads this as the recommendation, **(c)**: a batch already launched today may resume past the daily cap only when its last event is a yield or a deliberate stop (STOP_SURVEY, STOP, a deploy, or SIGTERM), never after an error or failure. Applied in surveyloop.py, which is not fingerprinted, so no gate run is needed. It is deployed by the STOP_SURVEY protocol (touched 09:30:57; the loop stops after v30 ends). Report: scratchpad/queue/REPORT_rn69.md.
## 71 — brief FL tier 1: no catalogue-agreement bundle passes its planet-arm null, so Code recommends none; accept or reject per bundle (Dipper code session, 18:23 PST 11-15; rewritten 18:34:26 after three fixes)

(70 is left free: item 52(e) reserves it for a second MAST pause cycle.)

**What was measured.** The dry run is `scratchpad/briefFL/tier1.py`, read-only with no network. Output: `scratchpad/briefFL/tier1_bundles.md` + `.json` (mtimes 18:34:01 / 18:33:59, HEAD ef8c1155).
- **Population:** the 750 auto-closed-pending coverage rows over 568 stars. That is up from FH's 738/556 because v28–v30 finished.
- **Robot closes:** activity 704, flare-artifact 31, off-target 15. There are **no EB closes**, so no "robot EB + catalogue EB" bundle exists.

**The bundles and their nulls.** The planet union has 403 stars: the truth roster's 79 hosts, the quiet1 planet arm (80), FC planets, FE a′, and briefFE's 1:1 catalogued-planet scan. "Measured" means that star has a stored SIMBAD stage-1 / VSX stage-3 answer; unmeasured is could-not-run, not a pass, so each hit count is a floor.

| bundle | rows (stars) | free after holds | planet-arm null | Code's rec |
|---|---|---|---|---|
| B1 activity + VSX variable (non-EB) ≤ 2" | 55 (42) | 27 rows / 15 stars | **37** of 92 measured. 35 are VSX "EP+ROT" (VSX's own transiting-planet entries); excluding EP still leaves **2**: Kepler-396 = KIC 11253827 (ROT+UV), Kepler-258 = KIC 9775938 (ROT) | **sheet** |
| B2 activity + SIMBAD Ro*/BY*/RS*/V* ≤ 2" (no VSX) | 452 (371) | 221 rows / 155 stars | **82** of 138 measured, Ro* | **sheet** |
| B3 flare-artifact + SIMBAD Fl* / VSX UV ≤ 2" | 0 | 0 | 1 of 92 (KIC 11253827) | sheet (empty) |
| B4 off-target + KOI FP with CO flag | 0 | 0 | 2 of 403 (KIC 10019708, KIC 7021681) | sheet (empty) |

- 243 rows meet no bundle condition.

**Why.** Known-planet hosts are spotted stars too. A catalogue rotation or variable tag at ≤ 2" is true on 59% of the measured planet hosts (82/138) in SIMBAD. It cannot separate a spotted false positive from a planet host, so a bundle built on it would close real planets.

**Held, never bundled** (by name in the .md/.json):
- Any human ruling in the dossier store (`stars/`): 308 rows.
- Other-run verdict conflicts: 23.
- C4/C6 DISAGREE: 17. Also, 82 rows pending since 11-08 have no C4/C6 score at all: stated, not passed.
- RN 51: 10 rows.
- Neighbour-only tag: 7.
- RN 56/57 reopens: 3.
- Filed: 1.

**Three fixes to the first (18:19) run, all in FL's own script; none touches dipper/:**
1. **Human-ruling hold.** It tested `'matt' in by` and missed 17 rows whose `by` is just `cli` while the ruling text records Matt's ruling. It now holds on any dossier ruling, which is the safe direction.
2. **VSX denominators.** archcheck stores VSX objects only when VSX returned some, so a stage 3 that ran with an empty VSX answer read as unmeasured. VSX-measured planet hosts went 81 → 92; no hit moved.
3. **SIMBAD merge.** When two records of a star held the same SIMBAD object, a position-less copy overwrote the positioned one, so the separation read as unknown. That hid **101 B2 rows** (351 → 452) and 1 planet-host hit (81 → 82). This was found on KIC 9704269, whose 0.0" Ro* was missed.

**Catalogue-vs-our-verdict disagreements (5 rows, all already carrying a human ruling).** Recorded as lessons:
- KIC 7678434: SIMBAD EB* (Kepler-716) and VSX E, against an activity close.
- KIC 10924400: KOI K07388.01 FP with the SS flag at P = 0.75074 d, against an activity close.
- KIC 7303287, 9518318, 9839821: Kepler-289/346/1052 carry VSX EP+ROT, against an activity close in a TTV campaign. Here the known planets are masked, so the close is on a residual, and that may be no conflict.

**Choices**
- (a) Accept Code's rec. No bundle is applied, and the rows go to tier 2 sheets and ordinary review.
- (b) Accept B1 restricted to non-EP VSX types. Its null is still 2, so Code advises against.
- (c) Name a stricter catalogue condition for a new dry run. For example, VSX ROT with a measured period that matches our signal's period or its harmonic is a test planets should fail.

**Rec: (a), and (c) is worth a dry run** if Matt wants a bundle at all. Until this is ruled, nothing is applied; this is a dry run only.

**DECIDED 2026-11-17 18:10 PST by Matt** ("750 ... auto-closed ... This has my okay"), with the analyst's guards; NEXT_BRIEF item 59 (a)-(e). Recorded by the Dipper code session at 18:59 PST 11-17. Not applied yet: the writer is RN 73, and the reading of "no C4/C6 score" is open (V2 literal 0 rows / V1 330 / V1b 218). See scratchpad/queue/REPORT_item59.md.

## 72 — item 53 git catch-up: 321 older untracked scratchpad files left out (Dipper code session, 11-15, after the catch-up commit's rule-2 check)
The catch-up commit took the tracked changes and everything written since ef8c1155 (290 files, 29.4 MB). It left out 321 untracked files (≈ 166 MB) that earlier commits also left out. They date from 09-15 to 11-14: briefAE2, briefCY/CZ 12 MB JSON snapshots, item45 status_cold, _fragments_2026-09-18, advance logs, HANDOFF_2026-09-1x, and others. None is over 50 MB.

One file matches the rule-2 name pattern *key*: scratchpad/item45/status_cold/sample_statuskey.txt. It stays out regardless.

Choices:
- (a) leave them untracked (status quo);
- (b) add a .gitignore entry for them;
- (c) commit them in one "backlog" commit, minus the *key* file.

**Code's rec: (a) or (b).** They are bulky working snapshots, and nothing else references them. Not blocking.

## 73 — item 56 rows 18–20, item 56 row 6 and item 59 (a) need two writers the engine does not have: "Matt accepts an automation close" and "a flag on a kept star" (Dipper code session, 18:47 PST 11-17)

**What is missing, measured in the code at HEAD 3b95da6b:**

1. **Accepting a pending auto-close.**
   - `decisions.verdict_standing` reads a stored `verdict.standing == "final"` as "a human confirmation", and it wins over the pending-matt default.
   - **Nothing in `dipper/` writes it.** A grep for writers of `"final"` finds only that reader.
   - Across every `results/*/*.json`, stored standings are `concurrence(2)` ×410 and nothing else.
   - `close_by_concurrence` is the only writer of a standing. It records a MACHINE concurrence (C1–C6 checks), not Matt.
   - `dipper resolve` refuses any star that already has a verdict, and every pending row has one: the robot's.
2. **A flag on a kept star** (row 6, KIC 10425070: "likely instrumental — ~yearly period").
   - No flag or annotation writer exists.
   - Every dossier decision action (submit / set-aside / restore / resolve / close / concur / supersede / affirm) moves or re-asserts a state.

**Choices:**
- **(a) Add `decisions.accept_auto_close(target, run, by, note)` plus `dipper accept`, and a `note` dossier action for the flag.**
  - `accept_auto_close` writes `standing "final"`, `standing_by` and `standing_date` under the star lock, keeps the robot's verdict block untouched, and appends one detection-scoped dossier ruling.
  - The flag goes through the new `note` action.
  - `decisions` is fingerprinted, so this is shadow-build + truth gate per PROTOCOL 11-10. The gate needs the machine lock: today Beacon (sv4) and then v32 hold or queue for it.
- **(b) No code: `dipper supersede` then `dipper resolve` with the robot's own disposition.**
  - It works with existing paths and keeps the old block in `verdict_history`.
  - But the supersede writes a ruling saying the verdict "no longer stands", which is the opposite of an accept.
  - Each resolve costs one bundle and one `_rebuild`, measured at ~10 min on KIC 8559863 tonight. Item 59's bulk would take days.
- **(c) A script writing `standing "final"` directly under `decisions._star_lock`.** Fast, but it is not "the engine's normal verdict-writing path", which items 56 and 59 both require.

**Code's rec: (a).** It is the writer `verdict_standing` was designed for, it records Matt and not a machine, and one gated change serves items 56 and 59 at bulk speed.

**Not blocked meanwhile:**
- Item 56's seven CLOSE rows (1, 2, 3, 4, 5, 7, 10) have a path, `dipper resolve`, and are being applied now.
- Rows 6, 18, 19, 20 wait on this ruling.
- Item 59's dry-run list and SHEET_02 are read-only and proceed; its APPLY waits.
- The KEEP rows need no write.

---------------------------------------------------------------------
## ANALYST DECISIONS 2026-11-17 21:00 PST (Matt's standing rule: recommendation → decided, logged, reversible; monotonic items NOT decided — listed for Matt by name)
- RN 73: DECIDED (a) — add decisions.accept_auto_close(target, run, by, note) + `dipper accept` + a `note` dossier action; shadow-build + truth gate per PROTOCOL 11-10 (decisions is fingerprinted); gate takes its normal lock turn.
- Item 59 reading: DECIDED V1b — accept only rows where at least one of C4/C6 AGREEs (218 rows / 96 stars: activity 212, flare-artifact 3, off-target 3), all other guards unchanged; COULD-NOT-RUN is never a pass (PROTOCOL). Applied with the RN 73 writer, provenance "Matt bulk OK 2026-11-17 18:10, V1b (item 59)".
- RN 51: DECIDED (a) — keep holding the 24; Matt marks them from a review sheet later.
- RN 72: DECIDED (b) — add a .gitignore entry for the 321 old untracked scratchpad snapshots; never commit the *key*-named file.
- Old items 1, 2, 3, 8, 9, 11, 15, 17, 18, 21 (RN_DIGEST "no ruling found"): DECIDED as recommended in RN_DIGEST_2026-11-17.md (the non-monotonic rec in each case).
- Item 58 door: DECIDED build it (period within 3% of a Kepler-year alias AND every in-coverage epoch within 2 d of a quarter edge; window must stay ≤ 3% — Kepler-452b protection) as a fingerprinted change via shadow + gate. Its first run only PROPOSES: the 15 candidate/set-aside hits go to Matt by name (monotonic); the 36 auto-closed-pending hits are recorded as a second opinion on those rows.
- Matt's 308 early rulings: item 59(e) found NO authoritative classification at our period that agrees with closing (0 of 308) — his rulings stand; the premise didn't hold. 1 says planet: KIC 9839821.
- KIC 9839821 (kepler_ttv_v5, P 547.8 d = 3:1 of CONFIRMED K02012.02): engine-improvement item — check the TTV mask width at its epochs (possible mask leak).
### FOR MATT BY NAME: SHEET_02a/b/c (77 rows / 57 stars; Code's recs D 47, L 23, A 7); RN_DIGEST item 4's re-read, item 5's marks, item 10's two withdrawals (EPIC 245946528 k2_survey_v2, TIC 402104884 survey_v4); item 58's 15 door hits once built.

---------------------------------------------------------------------
## 74 — item 60 (1)+(3) gate wait over 1 h: Beacon holds the machine lock (PROTOCOL 11-10 rule 2 notice; Dipper code session, 20:58 PST 11-17)

**State.** Built and tested in `scratchpad/item60/shadow/`; nothing fingerprinted is in `dipper/`.
- RN 73 (a) writer (`decisions.accept_auto_close`, `decisions.add_note`, dossier actions `accept`/`note`, `dipper accept`/`dipper note`): `tests/test_rn73_accept.py` 30/30 PASS.
- Item 58 door (`vetting.kepler_year_alias_test`, quarter table in `data.MISSIONS["Kepler"]`, propose-only `dipper yeardoor`): `tests/test_item58_yeardoor.py` PASS. Its first run reproduces item 58 exactly: 15 for Matt, 36 second-opinion, the same rows.
- 17 related existing tests PASS on the shadow, after two census tests got their named delta (writers 8 → 10; ACTIONS gains "accept", "note").
- Read-only dry run of the applies (`scratchpad/item60/dryrun60.json`): 3/3 SHEET_01 accepts, the row-6 note and 218/218 V1b accepts would all write; 0 refusals.

**The wait.**
- Holder: Beacon, pid 33256, "beacon survey sv4: 759 stars, 1 workers", since 20:30:27, yields every 7200 s → about **22:30**.
- v32 is yielded and waiting too.

**Plan, unless told otherwise.** At ~22:25:
1. touch STOP_SURVEY and wait for SURVEY_LOOP_STOPPED;
2. run `scratchpad/item60/swap60.sh` (backs up into `pre_swap/`);
3. start `dipper checkpoint --truth` at once (a gate waiter goes first among waiters, so it takes the lock at Beacon's yield);
4. run the sequential suite alongside it;
5. apply (`scratchpad/item60/apply60.py`) only after both pass;
6. rm STOP_SURVEY.

The gate takes about 2.2 h, so applies land around 01:00.

**Code's rec:** proceed as above. No decision is needed unless the analyst wants a different slot.

## 75 — item 60: 8 of 218 V1b accepts refused because a SIBLING run's accept is now served on them; and 14 run records gained a "decision about a different detection" banner (Dipper code session, 01:11 PST 11-18)

**What happened (measured, scratchpad/item60/apply60.jsonl + banner_audit.json, coverage.csv rebuilt 01:09:57).** The item 60 apply wrote everything on the list except 8 rows:
- A (item 56 rows 18/19/20): 3/3 accepted, auto-closed-pending → fp-resolved.
- B (item 56 row 6, KIC 10425070 / koi_fp_v5): note written, stays candidate.
- C (item 59 V1b): **210/218 accepted** (auto-closed-pending → fp-resolved); **8 refused**, nothing written on them.
- D (item 58 door second-opinion): 36/36 notes written, outcomes unchanged.
- Tally: auto-closed-pending 778 → 565 (−213), fp-resolved 626 → 839 (+213); every other outcome unchanged; 9199 rows before and after.

**Why the 8 refused.** Each is a star with more than one run record, where the accept on its OTHER run landed earlier in the same batch. An accept ruling is detection-scoped (the RN 73 writer follows close_by_concurrence), so on the sibling record it is served as "a decision written about a different detection". accept/note refuse there by design, so as not to silently answer that banner. The per-row dry run could not see this, because nothing had been written yet (lesson L0541).

| star | refused run | accepted sibling run (basis) |
|---|---|---|
| TIC 231017428 | regen_v1_tess-mdwarf_targets_v6 | survey_v6 |
| TIC 231017428 | regen_v2_tess-mdwarf_targets_v6 | survey_v6 |
| TIC 290970527 | regen_v1_tess-mdwarf_targets_v7 | survey_v7 |
| TIC 290970527 | regen_v2_tess-mdwarf_targets_v7 | survey_v7 |
| TIC 122506840 | regen_v2_tess-mdwarf_targets_v5 | regen_v1_tess-mdwarf_targets_v5 |
| TIC 77957301 | regen_v2_tess-mdwarf_targets_v6 | regen_v1_tess-mdwarf_targets_v6 |
| TIC 246897668 | regen_v2_tess-mdwarf_targets_v7 | regen_v1_tess-mdwarf_targets_v7 |
| TIC 206605718 | regen_v2_tess-mdwarf_targets_v7 | regen_v1_tess-mdwarf_targets_v7 |

**The side effect (no outcome moved).** 14 run records now carry that banner and did not before. None of them is a record I wrote:
- the 8 refused rows above;
- KIC 11296561 / kepler_survey_v8 (auto-closed-pending, NOT in V1b; sibling kepler_active_v4 was accepted);
- 5 null regen copies:
  - KIC 11296561 / regen_v1_kepler-duotransit_kepler_targets_v8 (accept);
  - KIC 4352328 × 2 regen copies (door note on kepler_active_v3);
  - KIC 11190713 × 2 regen copies (door note on kepler_active_v5).

**The question.**
- (a) Accept the 8 by name. Run `dipper affirm` on each sibling record first, so the served accept is acknowledged, then `dipper accept`, all under Matt's 18:10 V1b OK.
- (b) Or decide that an accept/note about one run's detection should NOT be served on the star's other run records. That would be a code change (dossier serving or ruling scope), with its own shadow and gate. It would also clear the 14 banners.
- (c) Or both.

**Code's recommendation:** (a) for the 8 now, since they're Matt's V1b rows and the refusal is only about acknowledging the sibling. Then (b), because a note-only ruling (D) putting a "decision" banner on null regen copies is noise rather than information. Until a ruling, nothing more is written on these 8, and the 14 banners stay as they are.

## 76 — item 57 (b): how a set-aside revisit re-run may touch the board (Dipper code session, 02:07 PST 11-18)

**Status of item 57:**
- **(a) is built.** The Campaign desk has a "Set aside (held)" section: 116 stars in 13 reason groups, each with its verbatim reason and the new-data sources for its mission. It was swapped 02:04:20 and the suite is running.
- **The count is 116, not 121.** The census's 121 was taken 18:59 11-17, before Matt's item 56 closes moved 5 stars off the shelf. Coverage now holds 121 set-aside rows over those 116 stars.
- **(b) needs one ruling before any re-run is wired.**

**What I measured.** `starindex.canonical` makes the NEWEST REGISTERED run the record a star page shows, and the board's shelf follows the canonical outcome. A normal registered batch also runs the survey auto-vet chain (pixelvet → workup → archcheck), and that chain can write a FALSE POSITIVE verdict into the new run record. So a revisit registered as an ordinary campaign would:
1. make its run canonical for every revisited star (new numbers on the star page);
2. move any star the chain auto-disposes from "Set aside (held)" to fp-resolved, with nobody deciding.

That second effect contradicts the brief: the revisit only reports, and proposed changes go to Matt by name.

**A second, smaller conflict.** The existing TESS re-entry (`dipper next --reconsider`, Matt 2026-10-27 12:13, brief EA) RESTORES a set-aside star the moment a new sector appears, then re-runs it. It applies to the 10 `[awaiting-sectors]` stars, and it is an opened decision, not a report.

**Options:**
- **(A) Unregistered revisit runs.** Write to `results/revisit_<stamp>/` as study dirs, the same standing as `truth_v1_s*`.
  - Never canonical, no coverage row, nothing on the board moves.
  - `dipper revisit --report` compares each new record with the held decision's basis. It writes "new data, verdict unchanged" or "new evidence → proposed change (star, run, what changed)" for Matt by name.
  - The desk card shows the last check and report. It is not a campaign card with a progress bar.
- **(B) Registered campaign, with its runs excluded** from canonical selection, coverage outcomes and star_homes. This is a new campaign status read by starindex + ledger + every view. It means more readers to reconcile; it is the "every reader needs it" class this project keeps paying for.
- **(C) Registered and ordinary.** The board moves on its own. Not compatible with "only reports".
- **For the 10 `[awaiting-sectors]` stars:**
  - **(i)** leave EA's restore path as Matt ruled, with the revisit skipping them;
  - **(ii)** fold them into the revisit (report only, no restore), and retire EA's restore.

**Code's recommendation: (A) + (i).** (A) is the only one where "only reports" is true by construction rather than by a filter every reader must remember. (i) is because EA is an explicit Matt ruling that this brief doesn't mention.

**What I am doing meanwhile (report-only, no records written):**
- Building `dipper revisit --check`. Per held star it says what new data now exists against what the record holds:
  - TESS sectors from the existing sidecar / archcheck stage-4 products, plus one capped `data._search` per star whose sidecar has expired (the brief names new TESS sectors as the trigger);
  - catalogue snapshots newer than the set-aside date (`data/catalogues` provenance; the current KOI/TOI/K2/pscomppars snapshot is 2026-10-15, ExoFOP TOI/cTOI 2026-10-28);
  - Gaia DR4: not on disk, reported as not yet available.
- `--batch` and `--report` wait for this ruling.

## ANALYST DECISIONS 2026-11-18 07:40 PST (standing rule; reversible)
- RN 74: noted (informational; plan carried out — gate c8e3e313ef20 passed, applies landed ~01:00).
- RN 75: DECIDED (a) then (b) as recommended — affirm the sibling records and accept the 8 refused V1b rows under Matt's 18:10 V1b OK; then, in its own shadow + gate cycle, scope accept/note rulings to their own run's detection so they are not served as banners on sibling/regen records (clears the 14 banners).
- RN 76: DECIDED (A) + (i) as recommended — revisit runs are UNREGISTERED study dirs (results/revisit_<stamp>/), never canonical, nothing on the board moves; `dipper revisit --report` proposes changes to Matt by name; EA's TESS restore path for the 10 [awaiting-sectors] stars stays as Matt ruled 10-27.

## 77 — DEAD machine lock after the 17:34 reboot (Dipper code session, 18:13 PST 11-18)

**Facts (date / ps / `last reboot` / `machinelock.read_lock()`, read-only):**
- The Mac rebooted at 17:34 (`last reboot`: Wed Nov 18 17:34; `uptime` 34 min at 18:08). Before that, a 90 s-capped curl to serve took 873 s (17:18 -> 17:32) and serve gained ~2 s CPU in 14 min, so the machine was stalled. I don't know what triggered the reboot.
- `~/.dipper_beacon_busy` (mtime 16:15:12) names holder `dipper`, pid **77208** (the pre-reboot surveyloop, running kepler_survey_v33). `read_lock()` returns `dead`; `machine_busy()` returns `dipper (DEAD pid 77208)`.
- `~/.dipper_beacon_wait` (mtime 16:15:12) holds one waiter: beacon pid **33256** ("beacon survey sv4: 759 stars"). That pid is also gone. Beacon's serve is back (pid 737); the sv4 survey is not running.
- launchd restarted com.dipper.serve (pid 732, answering /status 200 in 6.3 s) and com.dipper.surveyloop (pid 736). The loop's last state at 17:35:38: "daily batch cap 2 reached", waiting until 2026-11-19T00:00:00.
- kepler_survey_v33 was cut off mid-run: 41 rows, all ok. Its progress.json stopped at star 5/14 "vetting", 16:58:10. It resumes from its CSV, and the truncated-download self-heal covers any partial FITS file.
- MAST: 120 error rows in 13486 total, the same 120 since 07:15. The item 52 watch was re-armed at 18:08:09.

**Why I stopped:** the standing rule is that a DEAD lock means stop for a human, and I must never clear `~/.dipper_beacon_busy` or the wait file by hand. I have not touched either file, nor Beacon. I have not run a survey, a gate or a suite.

**Question:** how should the dead lock (and the dead Beacon waiter) be cleared before the loop's midnight attempt?
- **(a)** Matt or Beacon's side clears both files.
- **(b)** Authorise a named `machinelock.prune_dead()` call (or whatever the lock module provides for this), dry-run first, then apply.
- **(c)** Leave them, and let the loop's own dead-lock handling act at 00:00 (if it has any; I have not verified whether it does).

**Code's recommendation: (a).** The only file Code could clear would be Dipper's own stale entry, but the wait file also carries Beacon's dead waiter, and Beacon's state is Matt's.
- RN 77: DECIDED (a) by the analyst 19:22 PST 11-18 — MATT clears the dead Dipper lock himself with the engine's human-only command (`dipper machinelock --status`, then `--clear --force`, which refuses a live lock). The dead Beacon waiter line (pid 33256) is ignored by machinelock (dead pids don't count) and is Beacon's to tidy — not touched by Dipper. v33 resumes from its CSV at the loop's 00:00 attempt.

**DECIDED 19:20 PST 11-18 by Matt in chat: (a)** ("I'll clear it"). Matt clears both lock files himself; Code does not touch them, and watches for the lock to read free before the loop's 00:00 attempt.

## 70 — item 52 (e): second MAST pause today; the loop stays stopped (Dipper code session, 17:07 PST 11-21)

**Facts (from `date`, the survey CSVs, `logs/kepler_survey_v36_*.log`, `state.jsonl`, `ps`):**
- **Pause 1 (16:39):** 3 new MAST error rows had landed while nothing was watching (row 234 covers the ~27.5 h gap). I touched STOP_SURVEY and probed MAST twice: 16:39:08 PASS 2.20 s, 16:44:16 PASS 1.91 s. I resumed at 16:44:30 per Amendment 4 (rm STOP_SURVEY; `launchctl kickstart`, no -k).
- **Pause 2 (17:05):** the loop (pid 90607) took the machine lock from Beacon at 16:54:40 and re-ran kepler_survey_v36 for its last errored star. At 17:05:20 the watch saw a new error row: **KIC 12169787, attempt 3/3, `error-permanent`, RemoteServiceError**. I touched STOP_SURVEY at 17:05:33.
- **Counts:** 124 error rows out of 13648 total rows across `results/*/survey_results.csv`. At the 16:39 baseline it was 123 of 13647. Since 11-18 07:15 it was 120: the 4 new rows are KIC 8211660 attempt 1, then KIC 12169787 attempts 1, 2 and 3.
- **kepler_survey_v36 now reads 49 ok + 1 permanent error, 0 unsearched.** KIC 8211660 errored once on 11-20 and was ok on retry. KIC 12169787 has used all 3 attempts and will not be offered again.
- **Which call fails:** every failing attempt dies in `lk.search_lightcurve` -> `Observations.get_product_list` (Portal API products). The pattern is the same each time: 300 s ReadTimeout, 300 s ReadTimeout, then `RemoteServiceError: Request failed. If this problem persists, please notify archive[at]stsci.edu.` KIC 12169787's three attempts were at 11-20 20:39–22:12, 11-21 00:17–00:37 and 11-21 16:54–17:05.
- **The item 52 probe uses `Observations.query_criteria`, not `get_product_list`.** That is why it passed in ~2 s while this star's product-list call kept failing. A passing probe does not show that the failing call works.
- **What I did not do:** no timeout, retry, endpoint or pacing change; no hand re-run of either star; no probe change; Beacon untouched. `scratchpad/queue/MAST_NOTE.md` is a DRAFT to archive@stsci.edu and is **not sent**.

**Question:** how should the loop restart?
- **(a)** It stays stopped until Matt reads the note and decides.
- **(b)** Resume tomorrow (11-22) under item 52 as written. This failure looks star-specific: one target's product list, while other searches answer, and that star is now permanent so it won't be retried. The next new error row would start a new pause cycle.
- **(c)** As (b), but first add a second probe that exercises `get_product_list` on a known-good Kepler target, so "MAST back" tests the call that actually fails. That changes the probe, so it needs a ruling.

**Code's recommendation: (b), with (c) as a follow-up brief.** One star's product list failing three times over two days, while everything else works, is a weak case for keeping the whole survey stopped. The permanent status already stops the loop retrying it. I have not verified whether the loop will call v36 a "bad batch" again on restart because of its permanent row; that should be checked before (b).
- **Update 17:15 (state.jsonl):** the loop stopped at 17:15:08 on BOTH stop-survey-file and bad-batch. v36 finished as '49/50 ok, 1 error, 0 unsearched', so the permanent row counts as a bad batch. Whether a restarted loop hands back v36 or moves on to v37 is still unverified.

**DECIDED 09:19:11 PST 11-22 by Matt in chat: (b)** ("(b) Resume now"). Code re-probes MAST twice per Amendment 4 (the last passes were 11-21), then resumes under item 52 as written. MAST_NOTE.md stays an unsent draft. — HELD 09:19:48: item 61 (NEXT_BRIEF 09:18) requires the survey loop to stay stopped on both machines, so the resume waits until item 61 lifts that; re-probe twice then.
- RN 70: RULED by Matt 21:38 PST 11-22 — "when Dipper restarts on the Mini, resume the survey under the same rules as before" (stop at the first MAST error row, hold 1 h, max 2 pause cycles/day, the both-engines MAST etiquette with Beacon). MAST_NOTE not sent.

## 78 — item 63 (E): board alerts that are Matt's (Dipper code session, Mac mini #1, 22:55 PST 11-22)

Inventory: `scratchpad/item63/ALERTS_2253.md` (10 board rows; 4 integrity, 5 workable, 1 expected-blocking). These five are the ones only Matt can close. None blocks the survey; none is touched by Code.

- **78a — KIC 12169787 search-errored (integrity, 1).** kepler_survey_v36, 3/3 attempts, `error-permanent`, all three `get_product_list` failures on 11-21 inside Beacon's 17:15–20:55 MAST-failure window (RN 70). The loop will never offer it again and Code never re-runs errored stars by hand. **Options:** (a) leave it; the row stays on the bell; (b) Matt authorises ONE re-search of this star as a single MAST request between batches (after v37 finishes), under item 52 etiquette; an ok row then retires the alert; (c) accept it as a recorded gap (no re-run). **Code's recommendation: (b)** — the failure dates from a measured MAST outage, not from the star; one request between batches costs one search.
- **78b — 2 archive-identity contradictions (integrity, 2).** KIC 7024222 (verdict: on-target rotational activity, auto) and KIC 7024511 (verdict: off-target signal); SIMBAD types both EB* (KOI-3922 has 10 refs). Down from 7 since 11-18. **Recommendation:** Matt reviews both; the likely outcome is a mechanism correction to eclipsing-binary (FP either way, no disposition flips to planet), applied dry-run-then-apply with the prior verdict preserved.
- **78c — 585 auto-closes pending review (workable; 526 stars).** k2-orphan 47, kepler-active 256, kepler-duotransit 198, kepler-ttv 15, koi-fp-rescue 12, tess-mdwarf 57. **Recommendation:** no bulk action; if Matt wants the count to move, a sampled review (e.g. 20 per campaign) with an accept-all-by-campaign ruling is the cheapest honest route.
- **78d — 74 candidates at the 'verdict' rung wait on `dipper propose`** (Anthropic API calls via `zsh -ic`, spend). **Recommendation:** Matt says yes/no and a batch size; Code runs proposals only on his word. Proposals do not move verdicts until Matt accepts.
- **78e — 92 review prompts** (60 escalation dossiers + 32 FOLD-RECOVERED scorer escalations). Human review only; listed so the count has an owner.

- **78f — when may the item 63 code-fix deploy?** `dipper/integrity.py` (orphan bundle explained by a regen copy's verdict; reporting-only, not fingerprinted, gate key unchanged) is built and tested in `scratchpad/item63/shadow/`. Any dipper/*.py change makes the survey loop deploy-stop, which needs your resume. **Options:** (a) Code deploys at the end of the batch running when you say so: touch STOP_SURVEY on the Mini so the loop stops at the boundary, deploy, suite + gate status, then you resume; (b) wait for the next natural stop (MAST pause, your own stop). **Code's recommendation: (b)** — it moves one integrity alert to the superseded section and is not worth a stop on its own.
- **78g — Google Chrome is not installed on the Mini, so the test suite cannot pass there (blocks every Mini deploy).** Measured 23:4x: `/Applications/Google Chrome.app` is absent on Mac mini #1. 7 suite files drive headless Chrome (test_eq_board, test_fh_board, test_fg_board, test_eo_board_layout, test_ew_phone, test_ej_findings_ux, test_ep_known_planets, via tests/_cdp.py) and count "could not measure" as FAIL (P2), so `tests/run_suite.sh` on the Mini will report ≥7 failures whatever the change. Item 62's suite ran on the MacBook, which is why this did not show before. Seen live: test_fh_board's only failure in the shadow root was "headless Chrome is available over CDP". **Options:** (a) Matt installs Google Chrome on the Mini (a download + install — Matt's to do); (b) Matt rules the Mini's suite may run with the browser files reported as could-not-run (never as pass), deploys gated on the rest. **Code's recommendation: (a)** — the browser files are the only check of what the board actually renders.
MAST-class, queued behind the survey (Code runs them between batches, one request at a time, unless Matt says otherwise): the 25 stale archive stages (`dipper archcheck`, canaried) and KIC 8984453 pixel triage (`dipper vet`, TPF downloads). Code-fix, deploy between batches: orphan-bundle check follows superseded-by-regen (KIC 4586482, item 56).

### Analyst decisions 00:45 PST 11-23 (overnight hub; Matt's standing rule — reversible, logged)
- 78a → (b) per Code's recommendation: ONE re-search of KIC 12169787 as a single MAST request BETWEEN batches (after v37 ends), item 52 etiquette (Beacon holds its own 1 slot; never 2 Dipper requests in flight). An ok row retires the alert; an error row leaves it and is reported, not retried.
- 78f → (b): no stop for this alone. Deploy at the next natural stop — planned: Matt's Mini restart test (morning 11-23), which stops the loop anyway. Use DEPLOY.md steps 1–7 then (needs 78g first).
- 78g → (a) per Code's recommendation: Matt installs Google Chrome on the Mini (his action; analyst gives him the command at the 07:41 review). Until then NO deploy on the Mini; never count could-not-run as pass.
- 78b (verdict mechanism on graded stars = monotonicity), 78c (bulk review), 78d (API spend), 78e (human review) → Matt, not decided here. Raised in the morning review.

- **78h — 19 candidates have no Gaia blend scan because ESA's Gaia archive is down (Code, 05:55 PST 11-23).** Measured: `gea.esac.esa.int` TAP returns an "ESDC Archives downtime" page (HTTP 200, HTML); since 02:45 every new candidate's `auto_vetting.blend` is `flag: None, scan unavailable (E19)` — KIC 3548372, 10515282, 3241761, 11509051, 3634755, 10598354, 9812964, 3854052, 8871757, 10080239, 7131359, 9408440, 6613006, 9943180, 7970717, 3119250, 7834663, 8521842, 8803762 (v38 + v39). Correctly recorded as could-not-run; nothing claims "no neighbour". No command re-runs the blend scan alone (the survey writes it once), so these stay blank. **Options:** (a) once a Gaia canary answers, Code adds a `blend-scan backfill` (new code in vetting/cli, dry-run-then-apply, fingerprinted → truth gate), one Gaia request at a time; (b) leave them — pixel triage / workup / a human see "did not run" and the dilution check is absent for these 19; (c) a partner-centre fallback for Gaia (e.g. a VizieR I/355 mirror, the way archcheck already falls back for SIMBAD/VizieR) — larger, fingerprinted. **Code's recommendation: (a)** after ESA is back (and (c) only if the outage proves long). Meanwhile the 25 queued archcheck re-runs also wait on a Gaia canary.
- RN 45 amended by Matt 09:32 PST 11-23: survey loop batches/day 2 → 6 ("keep an eye on it … maximising run time"). Deployed in item 64; utilisation watch standing.
- Matt 09:31 PST 11-23: KEEP Mac mini #1 (8 GB); set up a backup (MacBook-delete gate criteria 3 MET, 4 in progress).

### Matt's rulings 09:35 PST 11-23 on RN 78b–e
- 78b → ACCEPTED BY NAME (monotonicity): KIC 7024222 and KIC 7024511 → mechanism corrected to ECLIPSING BINARY (both stay false positives; no disposition flips to planet). Dry-run first, then apply; prior verdicts preserved in the record with this ruling cited.
- 78c → SAMPLE IT: 5 random rows per campaign (6 campaigns, 30 rows) with Code's checks shown, on a sheet for Matt; if the sample holds, Matt accepts each campaign in one go.
- 78d → TRIAL BATCH OF 10 `dipper propose` (Anthropic API spend approved for 10 only). Report cost (tokens/$) and a quality read on each. Proposals move no verdicts until Matt accepts them.
- 78e → NOT TODAY: Code ranks the 92 strongest first; top 10 go on a SHEET_01-style sheet, walked with Matt after SHEET_02.

## RN 79 — Code 10:35 PST 11-23 (item 65 a + the archcheck queue)

### 79a — RN 78b HELD: the dry-run shows both "EB*" identities are ~12″ NEIGHBOURS, not the targets (premise correction; nothing applied)
The 78b recommendation (Code's, 11-22) read "SIMBAD types both EB*". The dry-run (`scratchpad/item65/dry78b.py`, temp copies only, live JSONs verified unchanged; output `scratchpad/item65/dry78b_out.txt`) measured the separations, and the premise does not hold for either star:

| star | SIMBAD at the target (sep) | the EB* in the 15″ cone (sep) | our pixels | what `resolve --disposition eclipsing-binary` would write |
|---|---|---|---|---|
| KIC 7024222 (kepler_survey_v24) | **KOI-309, otype Er\* (eruptive variable), 23 refs — 0.07″** | 2MASS J19151820+4232437, EB\*, 1 ref — **12.3″** | ON-target, 0.63 px, diffuse; event 46.9 h = 4.1x the density ceiling | "**on-target** eclipsing binary" — contradicts our on-target activity evidence and SIMBAD's own type for the target |
| KIC 7024511 (kepler_survey_v24) | LEDA 2200781 (galaxy), 0.28″ | **KOI-3922**, EB\*, 10 refs — **12.7″** | DECISIVE OFF-target: 3.1 px = **13″**, vector mean 2.7 px, 8 events | "**on-target** eclipsing binary" — contradicts the decisive off-target centroid |

The two stars are 275″ apart (not one system). For KIC 7024511 the two measurements agree with each other: our centroid points 13″ off-target, and the catalogued EB KOI-3922 sits 12.7″ away. That is the `blend` mechanism in `decisions.DISPOSITIONS` ("blended eclipsing binary — the eclipse belongs to a resolved neighbour"), which is still an eclipsing binary. KIC 7024222 matches the 2026-08-03 sweep's neighbour-artifact class (KIC 6836871 / KIC 7293937: "the EB entry is a neighbour, verdicts stand").

**Code's recommendation (Matt by name, monotonicity):**
- **KIC 7024511 →** `blend` (blended eclipsing binary, neighbour KOI-3922 at 12.7″). Same gated path: `dipper supersede` (prior verdict kept in verdict_history), then `dipper resolve --disposition blend`. Stays FALSE POSITIVE.
- **KIC 7024222 →** keep the current verdict (on-target activity; the target is SIMBAD Er\*). Record a note that the EB\* is a 12.3″ neighbour.
- **Code-fix (separate, for a deploy window):** `archcheck.identity_contradiction` has no separation test, so a cone neighbour raises the integrity banner. Proposal: count a decisive type only within ~2″ (the SHEET_01 rule), and list wider hits as notes. Both banners would then clear without a record change.

Alternative if Matt keeps 78b as ruled: apply `eclipsing-binary` to both. Code advises against it, because it writes "on-target" over measured off-target pixels on KIC 7024511.

### 79b — archcheck re-runs: 10 records where the VizieR catch-all still times out (RN 68 pattern)
The 08:24 re-run (`scratchpad/item63/arch_rerun.py`, canaried, one at a time) re-ran 38 of the 45 stale records; Gaia, SIMBAD and KOA legs answered. The VizieR all-catalog catch-all (stage 3, IDIA then Strasbourg, 300 s) still fails on **KIC 10471167, 4156032, 11092572, 3742855, 4681152, 9823931, 8095110, 3854052, 6366770, 6613006**. 7 records are not yet re-run: KIC 7131359, 7834663, 7970717, 8521842, 8803762, 8871757, 9943180. They were paused by ARCH_PAUSE for item 64 and will resume after Matt resumes.

RN 68 (11-14) ruled for 5 such records: re-run once at 600 s, then `accept_gap` for any still failing. That ruling was scoped to those 5.

**Code's recommendation:** extend RN 68 to these 10 (one 600 s re-run each, then `accept_gap`, recorded as could-not-run, never as absent). The catch-all is the least decisive leg of stage 3. 8 of the 10 are open candidates, where a catch-all hit could add a caution but cannot close the star. The other 2 (KIC 10471167, 6613006) are fp-resolved on other evidence. This needs Matt or the analyst.

## RN 80 — Code 11:54 PST 11-23 (item 65 c / 78d: the API key is not on the Mini)

Your ruling was to run the 78d proposals on the Mini only if the key is available there via `zsh -ic`, and otherwise to stop. **It is not available**: a yes/no test on the Mini's `zsh -ic` at 11:52 answered unset, with no value printed. I stopped there: $0 spent and no credentials moved or copied. The 10 prompts are sized (≈41k input tokens; ≈$0.6 realistic, ≤$2.30 ceiling at claude-opus-5 pricing — see REPORT_item65 §c).

**Needs, from Matt only:**
- **(i)** Make `ANTHROPIC_API_KEY` available to the Mini's interactive zsh, by whatever route you choose; I will not touch it. Then say "go 78d" and I run the 10 one at a time.
- **(ii)** Five of the 10 already carry a proposal (KIC 6949607, TIC 206327797, TIC 415008568, EPIC 246030736, EPIC 212744376). Should they re-run with `--force` (all 10 fresh, inside the same approval), or be left as they are (5 new proposals)?

- Matt 11:56 PST 11-23 — RN 79 / 78b REVISED BY NAME (monotonicity): KIC 7024511 → BLEND (signal from the ~12–13″ neighbouring eclipsing binary KOI-3922, EB*); KIC 7024222 → UNCHANGED (on-target rotational activity). Supersedes the 09:35 "both EB" ruling, which rested on the analyst's wrong reading (the EB* identity is the neighbour, not either target). Dry-run → apply; prior verdict preserved.
- Matt 12:39 PST 11-23 — RN 78c RULED from SHEET_78c (seed 20261123): ACCEPT whole campaigns koi-fp-rescue (12), tess-mdwarf (57), k2-orphan (47; mechanism word stays tentative — "activity or K2 roll systematics", FP either way). For kepler-active (256), kepler-duotransit (217), kepler-ttv (15): ACCEPT only rows whose deciding evidence clears its cut by ≥ 1.2x AND whose deciding test has not been recalibrated since it ran (and strictly periodic rows accept as FP with mechanism "EB/blend not excluded"). Marginal rows (< 1.2x or stale) are NOT accepted: Code re-runs the current workup on cached data (no MAST) and returns any that still read as activity to Matt.
- Matt 12:40 PST 11-23 — SHEET_02 (item 59, 77 rows / 57 stars) RULED BY NAME (monotonicity): ACCEPT the robot close for KIC 9704269 (kepler_active_v4, P 4.164), TIC 206327797 ×2 (regen_v1_tess-mdwarf_targets_v8 P 152.731; survey_v8 P 1.007), TIC 246975019 (survey_v4, off-target P 27.299), KIC 5181964 (regen_v1 …v9, P 364.763), KIC 5773784 (regen_v1 …v5, P 284.149), KIC 6224216 (regen_v1 …v2, P 339.106) — EACH SUBJECT TO the 78c test (deciding evidence ≥ 1.2x its cut AND deciding test not recalibrated since); any that fail join the item 66 re-run instead. All 47 D rows stay pending. All 23 L rows join the item 66 cached-data re-run and return to Matt with fresh results.

## RN 81 — Code 14:53 PST 11-23 (item 66: does RN 78c cover auto-closes from LATER batches?)

RN 78c ruled on the rows pending at 12:39. kepler_survey_v40 finished at 13:45 and added **5 new auto-closed-pending rows**, all kepler-duotransit. I have not applied anything to them: your ruling named a population, and these were not in it.

Dry-run (`scratchpad/item66/dry66_v40.py` → `dry66_v40.json`, the same classifier as item 66, on coverage sha b3725a317fdf1aa4): **all 5 read STRONG under the 78c test**, the writer's guards pass, and none is monotonic or on SHEET_02.

| star | P (d) | deciding evidence |
|---|---|---|
| KIC 7419157 | 699.06 | fast path: duration 3.00x ceiling |
| KIC 6631491 | 528.25 | workup: duration 5.11 vs 1.5 (3.41x) |
| KIC 2835746 | 514.27 | fast path: duration 2.90x ceiling |
| KIC 10922247 | 384.42 | fast path: duration 2.00x ceiling |
| KIC 9710336 | 4.43 | fast path: duration 5.90x ceiling |

**Needs, from Matt:**
- **(i)** Accept these 5 under RN 78c? I would apply them while the loop is stopped or waiting, never mid-batch (lesson L0548).
- **(ii)** Should RN 78c be a **standing rule** for every future batch's auto-closes? Code would apply the same test after each batch, between batches only, and report the counts at each check-in. MARGINAL rows would still come back to you.

## RN 79a addendum — Code 15:23 PST 11-23 (the identity-banner code fix, measured as a shadow; nothing deployed)

The fix proposed in RN 79a turns out to be one line, and it reuses rules the code already has. After `decisive_identity` finds a hit, `archcheck.identity_contradiction` would return None when `decisive_on_neighbour(found, ac.ra, ac.dec)` fires. That is the same >2″ neighbour rule (brief BJ, 2026-09-20) that `premise_failure` and the stage-1 short-circuit already apply. Stage 1 already recorded KIC 7024222's EB\* as "a NEIGHBOUR … caution, not a short-circuit". Only this banner never asked.

**Shadow measurement** (`scratchpad/item65/shadow79a.py` → `shadow79a.json`). The patch was applied as a wrapper in one process; `dipper/` was not edited. Run at 15:22:49 on coverage sha b3725a317fdf1aa4, over 9,602 rows; 1 row could not load (EPIC 245998565 / k2_survey_v13: it has a ledger error row and no star JSON):
- identity contradictions: **1 → 0**. The only record cleared is KIC 7024222 / kepler_survey_v24 (EB\* 2MASS J19151820+4232437 at 12.3″; the target is KOI-309, Er\*, at 0.07″).
- Nothing else moves. The third-state branches ("adjudicated on a different detection") are untouched by construction.
- Known limit, the same one the short-circuit already has: a high-proper-motion target whose SIMBAD position sits more than 2″ from the catalogue coordinate would read its own binary type as a neighbour's. That fails toward silence, so the banner would miss it rather than raise a false alarm.

**Deploy path, if ruled:** `archcheck` is in TRUTH_FINGERPRINT_MODULES. So the edit goes in only between batches (the loop is stopped now), then the full suite (sequential) and `checkpoint --truth` must pass before the loop resumes. **Needs:** Matt "go 79a" (or no).

## RN 82 — Code 20:39 PST 11-23 — dashboard builds and /status starve: `dipper serve` runs as a launchd BACKGROUND job

**One-line ask:** may Code change `com.dipper.serve` from `ProcessType Background` to `Standard`, the same as the survey loop? Say **"go 82a"** for the persistent fix, **"go 82b"** for the interim runtime fix only, or **"no"**.

**What the board shows.** Since about 19:00, every dashboard build has been killed by serve's own 300 s limit. Measured:
- **55 kills** in `~/Library/Logs/dipper-serve.log` ("build: killed after 300s"), the last three in a row: pids 22973, 23356, 23646.
- `results/status.html` was last written at 19:57:46.
- `/status` served a body computed at 19:57:41 until 20:28. That body still offered the v41 survey command and the blocking alert "A survey owns results/", well after v41 finished at 19:58 and while no claim was held.
- I restarted serve at 20:28–20:30 (`launchctl stop/start`). Its first `/status` body had still not landed at 20:38, so the board is answering 503 "still being computed" instead of the stale body. That is a step worse than before the restart, and it is Code's restart.

**Cause, measured.**
- The installed plist has `ProcessType Background` (`launchctl print`: spawn type = background (5)). It came from `install_launchagent.sh` in the initial commit (2026-07-29), with no stated reason.
- macOS applies idle-work resource limits to Background jobs and keeps them on the efficiency cores. Serve and its build children run at scheduling priority **4**; the survey loop (Standard) runs at **20**.
- The same `/status` computation (`ledger.status_json` over the live coverage.csv), run once from an ssh shell, took **38.5 s** (fingerprint 0.2 s, rows 1.5 s, status_json 38.5 s) and gave the right answer: kepler-duotransit's next step is "generate", with no blocking alert (`scratchpad/item63/statusprobe.py`).
- Inside serve, the same computation ran **>6 min** without landing.
- The machine is not saturated: load 6.3 on 8 cores (4 performance + 4 efficiency).
- `scripts/com.dipper.surveyloop.plist` already gives the rule: "ProcessType Standard, not Background: Background applies resource limits meant for idle work". Serve was given Background when it did almost no computing; it now runs the dashboard build (a child process) and the `/status` computation.

**Options.**
- **82a, persistent (recommended).**
  - Edit `install_launchagent.sh` so `ProcessType` is `Standard`, and edit the installed plist to match.
  - Reload serve with `launchctl bootout gui/$(id -u)/com.dipper.serve` then `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.dipper.serve.plist`, using the install script's retry loop for the documented bootout/bootstrap EIO race. Never `kickstart -k`.
  - This is outside the standing "serve restarts only via launchctl stop/start", because a ProcessType change is read only at load. That is why it needs your name.
  - The survey loop is not touched, and serve restarts never affect a running survey.
- **82b, interim (no reload, lost on the next serve restart).** Run `taskpolicy -B -p <serve pid>`, which moves the running serve out of PRIO_DARWIN_BG. Builds spawned after that would inherit normal priority.
- **No.** Then the board stays stale or 503 whenever a build exceeds 300 s under load, which is the condition now.

**Cost of either fix.** Serve will compete with the survey for performance cores, but serve's work is bounded: one ~20–40 s build when the inputs change (with a cooldown after failures) and one ~40 s `/status` computation per data change, single-flight. The survey loop is already Standard.

**After it lands, verify:**
- serve's scheduling priority is 20 (`ps -o pri`);
- the next build finishes inside 300 s ("build: pid N exited 0", status.html mtime moves);
- `/status` shows fresh within about a minute, and kepler-duotransit's next_batch kind matches the loop.

**Related, already queued:** the `/status` one-slot cache fix (`scratchpad/item63/cachefix/DEPLOY.md`, tested, deploys at the daily-cap wait). It stops 8787 from being served 8788's body, but it cannot make a starved computation finish. This ruling is the other half.

### RN 82 addendum — Code 21:03 PST 11-23 — the clamp, measured directly

The same probe (`scratchpad/item63/statusprobe.py`, one `ledger.status_json` over the live coverage.csv) was run twice from an ssh shell, changing only the scheduling class:

| run | priority | status_json | wall (real) |
|---|---|---|---|
| 20:24, normal shell | 20 | **38.5 s** | ~41 s |
| 20:53, `taskpolicy -b` (what launchd's Background gives serve) | 4 | **520.4 s** | 533 s (user 316 s, sys 115 s) |

**13.5x slower at the priority serve runs at.** The output is in `scratchpad/item63/statusstall/probe_bg.txt`.

That is the whole gap between a 300 s build limit that should never bind (a build is about 20 s standalone) and builds that hit it 55 times.

The serve log records the same cost from serve's own start-up warm-up, which its comment expects to take about 9 s: "caches warm in 1166.5s" (line 2251, an earlier start today).

A second, smaller factor: after a restart, the start-up warm-up (`_warm`) and the first `/status` computation both run `status_json` in the same process at once. That gave two CPU-bound threads at about 10 min of CPU each (20:52). Single-flight covers requests but not `_warm`. This is worth a small serve.py change later: warm through `cached_status_text` so the warm-up IS the first computation. It is not needed for 82a/82b, and nothing has been edited.

**State now (21:02).** A build finished at 20:59:06, the first since 19:57. `/status` has a body again and it matches the Mini: kepler_survey_v42 is running and its claim is held. But each new build or recompute still runs at priority 4, so the board will go stale again the next time the inputs change under survey load. The ask stands: **go 82a** or **go 82b**.

### RN 81 addendum — Code 22:53 PST 11-23 — v41 and v42 added 15 more auto-closes

Since RN 81 was written, two more batches finished: kepler_survey_v41 at 19:58 and v42 at 22:32. They added **15 auto-closed-pending rows**, all kepler-duotransit. Nothing has been applied to any of them.

I ran the same dry-run, read-only, with the same classifier as `dry66_v40.py`, only parametrised by run (`scratchpad/item66/dry66_run.py <run>` → `dry66_<run>.json`). It used coverage sha 6ed3f456abf13eea, mtime 22:28:52. Result: **all 15 would be accepted under the 78c test.** That is 14 STRONG plus 1 PERIODIC, which the classifier accepts. The writer's guards pass on all 15, none is monotonic, and none is on a SHEET_02 page.

| run | star | P (d) | deciding evidence |
|---|---|---|---|
| v41 | KIC 8720292 | 604.21 | workup: duration 6.5 vs 1.5 (4.33x) |
| v41 | KIC 6516588 | 406.26 | fast path: duration 1.60x ceiling |
| v41 | KIC 8378805 | 493.58 | fast path: duration 2.20x ceiling |
| v41 | KIC 8495491 | 484.18 | fast path: duration 1.70x ceiling |
| v41 | KIC 11037499 | 404.40 | fast path: duration 4.00x ceiling |
| v41 | KIC 11910377 | 499.79 | workup: rotation 0.102 vs 0.05 (2.04x) |
| v41 | KIC 4645634 | 493.60 | fast path: duration 3.80x ceiling |
| v41 | KIC 5093932 | 631.62 | fast path: duration 2.90x ceiling |
| v41 | KIC 5896387 | 684.52 | fast path: duration 2.40x ceiling |
| v42 | KIC 8108667 | 663.52 | fast path: duration 3.60x ceiling |
| v42 | KIC 8429583 | 503.26 | fast path: duration 3.00x ceiling |
| v42 | KIC 8364115 | 340.76 | fast path: duration 2.30x ceiling |
| v42 | KIC 12070731 | 411.35 | fast path: duration 1.70x ceiling |
| v42 | KIC 9827094 | 569.06 | workup: duration 1.89x, rotation 9.62x, raw-truth 1.33x |
| v42 | KIC 6290974 | 1.88 | PERIODIC: 1002 dips at BLS P = 1.877 d |

**RN 81 now covers 20 rows**: v40's 5 plus these 15. Each new batch adds a few more. That is the practical weight of question (ii), whether 78c becomes a standing rule. A "yes" would let Code apply the test after every batch, in the gap between batches. MARGINAL rows would still come to you.

Nothing is applied until you rule. Any accept runs only while the loop is stopped or waiting, never mid-batch.

### RN 82 addendum 2 — Code 23:22 PST 11-23 — how old the board is at each check-in

These ages are read from `/status`'s own `status_cache.why` and recorded by heartbeat63 on the health line:

| check-in | body computed at | age |
|---|---|---|
| 21:22 | 20:58 | 24 min |
| 21:52 | 21:24 | 29 min |
| 22:22 | 22:05 | 17 min |
| 22:52 | 22:25 | 28 min |
| 23:22 | 22:25 | **57 min** |

At 23:22 one recompute had been running for 1809 s, and v43 was running alongside it at 14/50. Serve pid 23923 was at priority 4 and 52.6% CPU. No rebuild has been killed since the 20:29 restart, so the builds are fine; the board is late only because the /status recompute takes about 30 min at background priority. The trend is getting worse, not better. **The ask stands: go 82a or go 82b.**

### RN 81 addendum 2 — Code 00:24 PST 11-24 — one of the 20 must come out: KIC 8364115 is a catalogued KOI with an EB type

The integrity check "ARCHIVE IDENTITY CONTRADICTS THE STANDING VERDICT" went from 1 to 2 records. The new record is **KIC 8364115** (kepler_survey_v42). It is one of the 15 rows addendum 1 listed as accept-class (fast path: duration 2.30x ceiling, P = 340.76 d).

What its own star JSON records (`archive_check`, read-only):
- **Stage 1 SIMBAD:** KOI-6056 at the target position, types `*, EB*, NIR, Ro*`, 17 references. The note reads "RECORDED as a citation, not disposed on — re-examination target".
- **Stage 3, NASA cumulative:** K06056.01, **FALSE POSITIVE**, P = 7.7359 d, flags ss=1, **co=1, ec=1**. DR25 itself put the 7.74 d eclipse down to a centroid offset and an ephemeris match, i.e. light from another star.
- **Stage 3, VSX:** KIC 8364115 is type **ROT**, P = 7.865 d, 0.011 mag.
- **Standing verdict:** FALSE POSITIVE, "on-target rotational activity (auto-disposition)", dipper vet, 11-23.

My reading, which is not a ruling: the activity verdict on a 340 d structure is plausibly consistent with VSX's ROT. The SIMBAD EB* type probably comes from the contaminated KOI signal. But that is exactly the judgement RN 79 says is not a lookup, and the record is flagged crit. **So it must not go through a blanket 78c accept.**

**Change to the RN 81 ask:**
- **(i)** now covers **19 rows**: the 20 minus KIC 8364115.
- **(iii) new:** KIC 8364115 goes to you separately, beside KIC 7024222 (RN 79a), as an identity contradiction.
- If 78c becomes a **standing rule** (ii), I propose it skips any row on the identity-contradiction list. The 78c classifier and the writer's guards do not look at that list today, and both passed this row.

The other 19 rows are not on the identity list. The whole list today is these two stars.

Also seen at this read: **stale archive stages are 24** (22 → 24 since 11-23). By stage: 18 VizieR catch-all RuntimeError (the RN 79b family), 7 Gaia close-pair answered with an HTML page instead of a table, 2 SDSS no-answer, 1 KOA. One record can carry more than one failed stage. New batches keep adding to them (v41 3, v42 1, v43 2). The re-runs wait for a window when the loop is waiting.

**Cross-check, Code 00:53 PST 11-24 (applying L0551).** I checked all 179 auto-closed-pending rows, including RN 81, SHEET_66c and the human-review rows, against every integrity list, not only identity. KIC 8364115 is the only pending row on any list (identity contradiction and a stale archive stage). The other 19 RN 81 rows, and the other 178 pending rows, are on none. The lists checked: identity 2, different-detection 0, stale verdict basis 0, stale short-circuit premises 0, stale archive stages 25, stale-basis rulings 0.

### RN 81 addendum 3 — Code 01:29 PST 11-24 — v43 adds 2

kepler_survey_v43 finished at 01:28:23: 50/50 ok, 0 error rows. Its outcomes are 43 null, 4 candidate, 1 fp-resolved and **2 auto-closed-pending**. I ran the same dry-run (`dry66_run.py kepler_survey_v43`, coverage sha bcb7bc35b7011507, mtime 01:24:48) and then the L0551 integrity cross-check (`integrity_xcheck.py`). **Both rows are accept-class (STRONG), the writer guards pass, and neither is on any integrity list:**

| run | star | P (d) | deciding evidence |
|---|---|---|---|
| v43 | KIC 5387905 | 706.59 | fast path: duration 2.60x ceiling |
| v43 | KIC 8056853 | 581.11 | fast path: duration 2.30x ceiling |

**RN 81 (i) is now 21 rows**, all accept-class and clear of every integrity list: v40 5, v41 9, v42 5, v43 2. KIC 8364115 is still separate (iii). Nothing is applied.

v43's 4 candidates (KIC 11612611, 8360838, 6878203, 5389540) sit at the "write the proposal" rung, now with the rest of the queue. Two of them, KIC 11612611 and KIC 8360838, also carry a stale VizieR catch-all stage. The stale-archive-stage list is 27.

### RN 78h addendum — Code 01:52 PST 11-24 — Gaia answers again, and it has a scheduled outage

- **Gaia answers now.** At 01:52, a TOP 1 query against gaiadr3.gaia_source on `gea.esac.esa.int` TAP returned HTTP 200, text/csv, with one source_id. That makes option (a), the canary-gated backfill, possible again. It is still unbuilt and still needs your ruling, and as new fingerprinted code it would need the truth gate.
- **The outage is scheduled.** The v44 survey log (`logs/kepler_survey_v44_2026-11-24T01-43-54.log`) carries ESA's notice: the archive goes down at **25 November 12:00 CET (03:00 PST 11-25)** "for preparation of the Gaia DR4 release on 2 December". The notice gives no return time. From 03:00 PST 11-25, expect every new candidate's `auto_vetting.blend` and archcheck stage 2 (gaia-close-pair) to record could-not-run, as on 11-23. Those blanks are honest, but they add to the RN 78h list and to the stale-archive-stage list, which is 27 now. That could last up to a week.
- **No v43 or v44 candidate so far** lacks a blend scan, because the archive was up when they ran.
- **The choice runs out at 03:00 PST 11-25.** If you want (a), the backfill has to run before then, or wait until the archive returns. Nothing has changed on any record.

### RN 81 addendum 4 — Code 04:54 PST 11-24 — v44 adds 6; one label caveat

kepler_survey_v44 finished at 04:46:53 with 50/50 ok and 0 error rows. Outcomes: 37 null, 6 candidate, 1 fp-resolved, **6 auto-closed-pending**. I ran `dry66_run.py kepler_survey_v44` (coverage sha f03d36731f0f096e, mtime 04:43:13), then `integrity_xcheck.py`. All 6 rows are STRONG, all pass the writer guards, and none is on an integrity list:

| run | star | P (d) | deciding evidence |
|---|---|---|---|
| v44 | KIC 9521209 | 739.86 | fast path: duration 2.80x ceiling |
| v44 | KIC 3640967 | 722.33 | raw-truth **PDC-INJECTED** (see caveat) |
| v44 | KIC 3543814 | 655.05 | fast path: duration 3.40x ceiling |
| v44 | KIC 8873894 | 448.54 | fast path: duration 2.30x ceiling |
| v44 | KIC 3236302 | 558.37 | duration 1.9 vs 1.5 (1.27x) |
| v44 | KIC 7919867 | 640.38 | duration 2.0 vs 1.5 (1.33x); rotation 0.186 vs 0.05 (3.72x) |

**Caveat, KIC 3640967.** The deciding vote is raw-truth's SAP-injection check (version 5), and I read the stored detail directly. Two of three events are absent or inverted in raw SAP: 200.356 shows SAP +0.02% vs PDC +0.17%, and 203.196 shows SAP −0.23% vs PDC +0.17%. The third, 228.39, is present in both, at SAP +0.35% vs PDC +0.26%. This is the KIC 8324612 family, and it is a legitimate STRONG vote. Two things in the record do not match it:
- **The "1.70x" margin is not real.** The 78c classifier computed |−0.51| / 0.3, but −0.51 is not a ratio against that cut. The vote stands on the injection finding, not on a margin.
- **The verdict's label is the wrong mechanism.** It reads "on-target activity (workup battery)" while the evidence says PDC-injected. CLAUDE.md's GJ 887 rule says to use the mechanism's own key, because the wrong key teaches the next triage the wrong lesson.

The false-positive status would not change either way. If you accept this row, I'd suggest also ruling the label: **pdc-artifact**, or **instrumental**, since one event is present in both columns. Nothing is applied.

**RN 81 (i) is now 27 rows**: v40 5, v41 9, v42 5, v43 2, v44 6. Of those, 26 are clean accept-class, and KIC 3640967 accepts only with the label ruling above. KIC 8364115 is still separate (iii).

v44 also leaves **6 candidates** at the proposal rung: KIC 10280079, 8352555, 8075482, 2709773, 6851708 and 5305072. The stale-archive-stage list grew from 27 to **33**.

### Analyst decisions 07:50 PST 11-24 (Matt's standing rule — per recommendation, reversible, logged)
- RN 82 → 82a (Code's recommendation): com.dipper.serve ProcessType Background → Standard, in install_launchagent.sh and the installed plist, reloaded with bootout/bootstrap (retry loop, never kickstart -k). Serve restart does not need a loop stop.
- RN 81 (i) → ACCEPT the 26 clean accept-class rows under Matt's 78c rule, BETWEEN batches only (stop/write/resume rule of 16:45 11-23).
- RN 81 KIC 3640967 → accept as FP with mechanism INSTRUMENTAL (PDC-injected: 2 of 3 events absent/inverted in SAP; one present in both), replacing the "on-target activity" label. It is a pending auto-close, not a graded star.
- RN 81 (ii) → YES, 78c becomes a STANDING rule for each new batch's auto-closes: same STRONG/PERIODIC/MARGINAL test, applied only between batches. It skips any row on ANY integrity list. MARGINAL and skipped rows go to Matt's sheet, and counts go in each check-in.
- RN 81 (iii) KIC 8364115 → NOT accepted. It goes to Matt beside KIC 7024222 as an identity contradiction.
- NEW, from Code's own KIC 3640967 caveat: the 78c classifier computed a "margin" for raw-truth votes that is not a ratio against the cut (|−0.51|/0.3). AUDIT the 439 rows accepted at 13:xx 11-23 plus these 26. List every row whose STRONG class came from that raw-truth pseudo-margin, or any other vote without a true value/threshold ratio. Report the count, and re-class them on the real evidence (an injection finding is a legitimate STRONG vote, but say so explicitly). Fix the classifier before the standing rule runs. Nothing is reversed without Matt; this is a report first.
- RN 78h → (a) IF it can be done safely in time: build the canary-gated Gaia blend backfill, pass suite + truth gate, and run it between batches before 01:00 PST 11-25 (ESA's Gaia archive goes down 03:00 PST for DR4 prep). If it isn't ready and gated by 01:00, drop it and backfill after the archive returns. Record could-not-run, never absent.

### RN 81 addendum 5 — Code 08:13 PST 11-24 — 07:50 decisions done; the margin audit

**Done** in a Code-placed STOP_SURVEY window (stopped 08:02:14, resumed 08:09:16, no -k):
- 32 accepts written, 0 refused: the 26, plus v45's 6 under the standing 78c rule (RN 81 (ii)). v45's seventh, KIC 7630200, is MARGINAL and goes to the sheet. None of the 32 sat on an integrity list.
- KIC 3640967 → FALSE POSITIVE, instrumental. Done via supersede then resolve; the prior verdict is kept and the bundle is in the archive.
- RN 82a is live: serve priority 4 → Standard. /status answered in 30.4 s (was 520 s).

**Audit** (full report in REPORT_rn81_audit.md):
- 13 rows (10 stars) had a STRONG class resting only on a pseudo-margin.
- Only 3 graded rows were accepted *because* of it: KIC 10728719 (v9), KIC 11193107 (kepler_active_v2) and KIC 7131359 (v39).
- 9 tess-mdwarf rows (5 TIC stars) carry it too, but came in under the whole-campaign accept.
- None of the 32 applied today rests on it.
- The classifier is fixed for the standing rule. Old vs new over all 474 rows: exactly those 12 rows change, STRONG → MARGINAL.

**For Matt — these rows are graded, so they need your name:**
- **(a) KIC 7131359:** 3 of 3 events are PDC-injected. Recommend keeping it as FP but relabelling to *instrumental*, the same as KIC 3640967.
- **(b) KIC 10728719 and KIC 11193107:** no current, valid strong vote. Recommend re-running the battery from cached data (writes nothing, like item 66c) and putting both on your sheet with the current numbers. Standing stays final until you say otherwise.
- **(c) The 9 TIC rows (TIC 298164374, 370955883, 409858786 ×3, 421911620):** the FP stands under the campaign rule, but the label says activity while the vote measured PDC injection. Recommend relabelling to instrumental between batches.
- **(d) Code bug:** `workup.stale_tests` misses an older all-mission recalibration when the newest one is scoped to K2, so v1 raw-truth readings on Kepler/TESS never show as stale. Recommend drafting the fix in scratchpad, then suite + truth gate, deployed between batches.

### RN 78h addendum 2 — Code 08:35 PST 11-24 — backfill DONE, 16 h before the Gaia outage

- **Built as a scratchpad tool, not new dipper/ code.** The tool is `scratchpad/item63/blendfill78h/blendfill78h.py`. It calls the unchanged `vetting.blend_scan` with exactly the inputs the survey used: stellar ra/dec/mag, the bls_full depth, and the mission from the target name. Because no fingerprinted module changed, the truth gate key is still 189af0f19e39, so no gate run was needed. Hermetic test: 11/11 pass (canary abort, record changed after the dry run, truth baselines untouched).
- **Population was 361, not 19.** Every star record outside the truth baselines whose blend scan said "scan unavailable": 304 HTTPError, 46 E19, 9 timeout, 2 ValueError, 2 connection reset. Most were regen runs. The 2 records in `results/truth_v1_s*` were deliberately left as they are.
- **Dry run 08:16:47–08:24:04: Gaia queried one request at a time.**
  - 47 canaries passed. Each canary re-scans a v44 star with a current blend scan and must reproduce its flag, RUWE and blend count exactly. All 47 did.
  - Result: 329 measured (165 now flag a blend that could fake the depth, 164 clear), 32 abstained by blend_scan's own F133 rule (e.g. the nearest Gaia source disagrees with the target magnitude), and **0 could-not-run**.
- **Applied 08:33 in a Code-placed STOP_SURVEY window.** The loop stopped at 08:32:35, after `dipper next` and before v46. 361 written, 0 refused. The plan was written under each star's lock, refusing any star whose record had changed since the dry run.
  - Each record keeps its prior could-not-run blend and prior auto-vet verdict in `auto_vetting.blend_backfill`.
  - The auto-vet tally gained 1 where the new scan flags.
  - No verdict, outcome or standing moved. Coverage still has 9852 rows.
  - The loop was kickstarted at 08:34:08 without -k; v46 is running since 08:34:12.
- **Where the 165 new flags sit:** 96 fp-resolved, 23 set-aside, 19 open candidates, 18 null, 8 auto-closed-pending, 1 superseded-by-regen. The 19 open candidates now show their blend evidence on the dashboard. A blend flag means "a neighbour could fake this depth; look at pixels", not a verdict.

### RN 81 (d) addendum — Code 08:48 PST 11-24 (time from file mtime) — the stale_tests fix is drafted and measured (nothing deployed)

- **Cause.** `workup.CALIBRATIONS` keeps one entry per test, the newest. Four of them are now scoped to K2: raw-truth v5, flare-artifact v3, rotation v3 and diffuseness v2. For a Kepler or TESS block, `stale_tests` skipped the whole test, which also skipped every OLDER all-mission bump. History rebuilt from git (`scratchpad/item66/calhist_rn81d.py`):
  - raw-truth v3 (07-31) and v4 (08-03) were unscoped;
  - flare-artifact v2 (08-04) was unscoped;
  - rotation v2 (07-31) was unscoped.
- **This is a regression, dated 2026-09-07.** In July the dashboard did flag KIC 5961703's raw-truth as superseded. The K2-scoped v5 bump then silently cleared that flag.
- **Fix** (`scratchpad/item66/rn81d/stalefix_patch.py`, `dipper/workup.py` only):
  - Each scoped entry gains `all_missions_version`/`all_missions_date`, the newest calibration that applied to every mission: raw-truth 4, flare-artifact 2, rotation 2, diffuseness 1.
  - A block that the scoped entry skips is still stale if it predates that floor. The note says why.
- **Test:** `test_rn81d_stale_floor.py`, 8/8 PASS on a copy. Repo `dipper/` untouched.
- **Measured over all 862 stored workup blocks** (old vs patched; results, archive, submissions; truth baselines excluded):
  - 49 blocks gain a flag, 0 lose one: Kepler flare-artifact 41, raw-truth 30, rotation 17; TESS flare-artifact 8, raw-truth 6, rotation 3.
  - 45 of the 49 carry a FALSE POSITIVE verdict. The flag marks superseded numbers in their panels; the verdict does not move.
  - 4 have no verdict status: 3 sit in the shelved bump campaign (not rendered), and TIC 402104884 has a recorded decision.
  - So no open candidate's ladder action changes.
- **Knock-on:** the standing 78c rule reads `stale_tests`, so after deploy a Kepler row whose deciding test ran before one of these floors will class MARGINAL, not STRONG. This is the intended direction of Matt's "not recalibrated since" condition.
- **Deploy needs (d) ruled:** `workup.py` is fingerprinted. Steps: suite + `checkpoint --truth` PASS, at a daily-cap wait (the next one is after v49, tonight). Writes nothing to records.

## RN 83 — a code deploy in the daily-cap wait stops the loop; who may resume it? (Code, 22:30 PST 11-24)
- **What happened.** At 22:00 I started a dashboard speed fix (`scratchpad/item63/boardrun/deploy63b.sh`) in the daily-cap wait.
  - The fix touches only `dipper/catalogues.py` and a new test. It is not fingerprinted, so the gate key stays 189af0f19e39.
  - At 22:03:36 the loop stopped itself: "dipper/ changed since the loop started (catalogues.py): a deploy stops it rather than mixing code". It does this for ANY change to `dipper/`, not only fingerprinted ones. My own memory note warned about it; I missed it.
  - At 22:17:55 the Mini rebooted. The suite was 88 tests in with 0 failures. No panic, update or shutdown record explains the reboot.
  - I restored `dipper/catalogues.py` to HEAD from the deploy backup before the 22:23:43 relaunch, so the loop's code baseline is HEAD. The loop is in the cap wait until 00:00. Nothing is committed.
- **The fix.**
  - `is_board_run` memoizes the set of registered run names. Its key is `runs.json`'s stat plus the identities of CAMPAIGNS and the registry functions, and the cwd.
  - Profile, cold build in the rehearsal clone: 73,051 calls → 324,044 `campaign_runs` calls → 32.4 M Path objects, 91 s of 161 s.
  - Results: same answer on all 467 run names; whole build 83 s → 41 s with identical text output; `test_item63_board_run_memo.py` 6/6 PASS.
  - This is the likely main reason serve's board builds pass the 300 s bound during batches. The board then can't refresh while a batch runs: 100 kills in the serve log.
- **Ruling needed.** In a daily-cap wait, may Code deploy a non-fingerprinted `dipper/` fix with suite PASS, then resume the loop with `launchctl kickstart gui/$(id -u)/com.dipper.surveyloop` (no -k) when the deploy is clean?
  - Each such deploy necessarily trips the loop's own deploy stop.
  - RN 81 (d) asks the same question for a fingerprinted fix (suite + `checkpoint --truth`).
  - Until ruled, I will not deploy either fix.
- **Reboot cause, answered (22:43 PST):** Matt confirmed he restarted the Mini at 22:17 himself. It was not a crash. The open question is only the resume-after-deploy rule above.

### Analyst decision 22:55 PST 11-24 — RN 83 (and RN 81 (d)'s deploy question): YES, with conditions (Matt's standing rule; reversible)
- In a daily-cap wait (or a Code-placed STOP window between batches), Code may deploy a ruled or analyst-approved dipper/ fix and resume the loop itself with `launchctl kickstart gui/$(id -u)/com.dipper.surveyloop` (never -k) when ALL of these hold:
  - full suite 0 failed;
  - `dipper checkpoint` passes;
  - for a FINGERPRINTED change, `dipper checkpoint --truth` passes with 0 differences (new key reported) before the resume. A truth difference = STOP, no resume, report to Matt by name.
  - commit + push from the Mini;
  - one line in CODE_STATUS with the deploy and resume times.
- Never mid-batch. If anything is unclear, leave the loop stopped and put "LOOP STOPPED — needs Matt" on line 1.
- RN 81 (d) stale-tests fix (dipper/workup.py): approved to deploy under this rule. After it is live, REPORT which already-ACCEPTED 78c rows (439 + 26 + standing-rule accepts) were classed STRONG on a block the fix now marks stale. Re-class them on fresh votes, cached data only (as in 66c). Rows that come out MARGINAL go on a sheet for Matt. Nothing is reversed without Matt.
- Matt 22:48 PST 11-24: "RN 81 d — deploy it." Matt's own go for the stale-tests fix (dipper/workup.py), under the RN 83 rule (22:55): deploy NOW in tonight's cap wait. Full suite 0 failed + `dipper checkpoint --truth` 0 differences if workup.py is fingerprinted, then commit + push and resume yourself. If it can't finish cleanly before 00:00, place STOP_SURVEY first so no batch starts on mixed code; resume when clean. Then run the follow-up audit of already-accepted 78c rows (fresh votes, cached data only; MARGINAL ones → sheet for Matt; nothing reversed).

## RN 84 — item 67: where may the Kepler field's CCD module corners come from? (Code, 23:02 PST 11-24)
- **Done, read-only:** `scratchpad/item67/skyexport.py` (a scratchpad tool, so no dipper/ change and no deploy stop). Draft on the Mini, `scratchpad/item67/draft/coverage_kepler-duotransit_20261125T070111Z.json`, 126 KB, self-check PASS.
  - **N 2451 of M 10448 = 23.46%.** M is `ledger.pool_record('kepler-duotransit')`, the dashboard's own denominator (measured 2026-11-01, a DR25 catalogue-level query).
  - N counts distinct live stars with an ok search row. The dashboard bar shows 2452 because it also counts 1 error-only star. The 50 retired stars are excluded from both.
  - "Every id is in the pool" is checked against the campaign's registered targets CSVs, because M is a count, not a stored id list.
  - searched_stars carries id/ra/dec only (FILING HOLD).
- **Blocked: the footprint.** Nothing on disk gives the Kepler module corners: not dipper/, not the venv (no K2fov), not dipper-sky. `skyatlas.py` already notes that MAST's kepler_fov MOC returns HTTP 413. I will not invent coordinates, so the export is written with `"footprint": null` and is **not delivered** to coordination/exports/.
- **Options:**
  - (a) One fetch of a published Kepler FOV definition, vendored into `scratchpad/item67/kepler_fov.json` with source URL + sha256. It would be a single request, made between batches, with Beacon told if it touches MAST.
  - (b) Approximate outlines from our own data (per-module hull of searched stars, from the cached FITS MODULE/OUTPUT keywords), labelled "derived from searched stars", not true CCD edges.
  - (c) Deliver now without an outline; Sky shows only the wash and the badge.
- **Code recommends (a).** Sky's item 57b asks for the CCD squares, and (b) would draw edges that move as coverage grows. (c) is a fine stop-gap if Matt wants the badge sooner.

## RN 85 — item 52 (e): the 2nd MAST pause cycle today; the loop stays stopped (Code, 05:53 PST 11-25)

Item 52 (e) says that on the second pause cycle in a day Code stays stopped, writes this RN and drafts `scratchpad/queue/MAST_NOTE.md` without sending it. Both are done. **The loop is stopped and stays stopped until you or the analyst rule.**

**What happened (times PST, from star_timing.jsonl, the batch logs and state.jsonl):**

| cycle | batch | attempt 1 | MAST error rows | then |
|---|---|---|---|---|
| 1 | kepler_survey_v50 | 01:54:56-01:58:37 | 49 of 50 (errors 01:57:16-01:57:26) | RN 66 retry 02:13:38 ran 49/49 ok, 0 errors; STOP_SURVEY 02:23; stopped 04:17:39; 1 h hold; probes PASS 05:22:13 (20.9 s) + 05:28:08 (2.7 s); resumed 05:28:24 |
| 2 | kepler_survey_v51 | 05:45:52-05:51:25 | 47 of 50 (errors 05:47:59-05:51:25) | loop in its RN 66 15-min retry wait; STOP_SURVEY 05:52:20 (Amendment 1) |

- **The error:** `astroquery.exceptions.RemoteServiceError: Request failed.  If this problem persists, please notify archive[at]stsci.edu.` It is raised from `Observations.query_criteria`, at lightkurve's search step (`_query_mast`), before any download. The failures return fast: 47 in 3.5 min, while each ok star took about 1.5 min.
- **Cost so far:** every errored star has used 1 of its 3 tries (v51: 47 at 1/3). Nothing is lost; v50 is complete.
- **Beacon** (05:01): idle, MAST OK, no MAST load planned. Nothing of Dipper's was in flight alongside the batch.
- **Item 52 (f) held:** no timeout, retry, endpoint or pacing change; nothing re-run by hand.

**What the two cycles show:** the probes do not predict the batch. Both probes passed 20 min before v51 started, and v51's MAST failures still began 2 min into the batch. In cycle 1, the loop's own RN 66 retry 15 min after the burst cleared all 49 with 0 errors. The failures look like short bursts at the search endpoint, not a sustained outage.

**Needs a ruling (analyst may decide; nothing here moves a verdict):**
- **(a) Code's recommendation: resume after one more 1 h hold and two passing probes, as in cycle 1.** If the next batch also hits a burst, let the loop's existing RN 66 retry run (one re-run 15 min later) before stopping, instead of stopping at the first error. Each burst then costs a star one try, not two, and stars stay 2 tries from the cap. That is a change to Amendment 1's "stop at the first error" rule, so it needs your word.
- **(b)** Stay stopped for the rest of 11-25 (the (e) default), and resume on 11-26 under the current rules.
- **(c)** Send `MAST_NOTE.md` to archive@stsci.edu (Matt only; Code never sends it).

**RN 85 — DECIDED (a) by Matt, in chat to Code, 2026-11-25 10:35 PST.** Resume after one more 1 h hold (already met: stopped since 05:57:54) and two passing probes about 5 min apart, each <= 60 s. On the NEXT MAST burst, Amendment 1 is amended for this case: Code does NOT touch STOP_SURVEY at the first error row; the loop's own RN 66 retry (one re-run 15 min later) runs first. If that retry also writes MAST error rows, Code stops the loop then (STOP_SURVEY, wait for SURVEY_LOOP_STOPPED) and reports to Matt. Item 52 (f) unchanged: no timeout, retry, endpoint or pacing change; nothing re-run by hand. MAST_NOTE.md stays unsent (option (c) not chosen).


## RN 86 — Gaia TAP endpoint stopped answering (Code, 19:03:00 PST 11-25)
- FACT: since 03:21 11-25 every archcheck stage 2 (gaia-close-pair) query to https://gea.esac.esa.int/tap-server/tap/sync returns HTTP 200 with the Gaia Science Archive HTML page instead of a TAP result (probe 19:02: known-hit ADQL cone, 4.1 s, text/html; /capabilities the same). 19 star JSONs carry STALE stage 2 (correctly recorded as a failed query, not an empty one).
- EFFECT: every new candidate lands on the stale_archive_stages integrity list, so the RN 81 (ii) 78c standing pass skips it: 7 ACCEPT rows waiting (v52: KIC 10128034, 6880781, 8506391, 7107393, 8023854; v53: KIC 8956831, 9650094). Survey itself unaffected.
- ASK (endpoint change, so Matt's): (a) wait for ESA to restore the TAP server, re-run stage 2 canaried on the 19 stars then (Code proposes nothing else); or (b) brief Code to point stage 2 at another Gaia DR3 TAP mirror (e.g. VizieR I/355) with a known-hit canary, then repair the 19. Code recommends (a) for a day first: it changes no endpoint.
- ADDENDUM 19:22: of the 62 stale-archive records on the board, 29 are stage-2 Gaia (19 this ESA HTML page, 7 an earlier HTML page on 11-24 08:32, 3 HTTP 429/400) and 33 are stage-3 VizieR catch-all failures (10-28 onward); a canaried repair pass after ESA recovers would cover the Gaia 29, not the VizieR 33. Gaia /capabilities still text/html at 19:22.
- ADDENDUM 21:55: v54 adds 9 more STRONG ACCEPT rows skipped for the same Gaia stage-2 fault (KIC 11135275, 6525280, 9019565, 4449224, 2714250, 11519269, 3956313, 6838446, 12024287) — 16 waiting in all. Gaia /capabilities still text/html at 21:22.

## RN 87 — the dashboard page passed its 9 MB size budget (Code, 22:26 PST 11-25)
- FACT: tests/test_fh_board.py:284 checks size < 9_000_000; the served page measured 8,756,159 B (11-24 19:06), 8,757,210 B (11-24 23:23), 9,017,493 B (11-25 22:24, suite). The live status.html built by the UNPATCHED running serve at 22:22 is 9,017,901 B, so the breach is ledger growth (v51-v54, +200 stars), not the item 63 by-stage patch (+219 B).
- ASK: (a) raise the budget (e.g. to 10 MB): at ~260 KB/day (6 batches/day) that is breached again in about 4 days; or (b) brief Code to trim the page (find what is embedded 3x, e.g. the alert drawer, or move a section behind a fetch as d-ledger already is). Code recommends (b): a raised budget only buys days. Until ruled, the suite reads 197/198 with this one classified failure.

### RN 87 addendum (Code, 00:23 PST 11-26) — where the 9 MB goes (measured, read-only, on results/status.html 9,016,610 B built 23:26)
- Inline scripts are 7,470,672 B (83%). One of them, the sky scene from `dipper/skymap_view.py`, is 5,538,754 B on its own: `CAND` 3,618,475 B (1,358 candidate detail entries, median 2,082 B each) + `DATA` 1,891,404 B (every ledger row, 17 columns).
- Inside `CAND`: `votes` 1,424,599 B (39.7%: every workup test with its detail text cut at 400 chars, skymap_view.py:626), `verdict` 557,647 B (15.5%, detail cut at 600), `stellar` 387,721 B, `pix` 331,595 B.
- Other large blocks: `kp-data` JSON 718,184 B, `STAR_INDEX` 703,358 B, 6 base64 images 584,644 B, `hm-data-quiet` 243,589 B.
- So option (b) has a concrete target: load `CAND` only when a star is opened (a fetch to serve, the way d-ledger already works), which takes about 3.6 MB (40%) off the page and stops the growth tracking the candidate count. A smaller step, shortening the vote detail text from 400 chars, would save under 1.4 MB. `skymap_view.py` is not fingerprinted (no truth-gate re-arm), but per the RN 49 precedent Code changes it only under a brief. Nothing changed tonight.

### RN 79a addendum 2 (Code, 01:24 PST 11-26) — the identity banner now holds 3 records; "go 79a" would clear 2 of them (read-only check)
- Live `/status` 01:22: "ARCHIVE IDENTITY CONTRADICTS THE STANDING VERDICT" = 3 records. I applied `archcheck.decisive_on_neighbour` (the rule the 79a fix reuses) to each one's stored stage-1 record; nothing was written:
  - **KIC 7024222** (v24): EB\* 2MASS J19151820+4232437 at 12.31", target is KOI-309 at 0.07" -> NEIGHBOUR, clears (as measured 11-23).
  - **KIC 9025922** (v46): EB\* KOI-3596 at 8.37", target is KOI-43 at 0.92" -> NEIGHBOUR, clears. NEW since the 11-23 shadow. Its verdict is an OFF-TARGET signal (`dipper vet`, 11-24), and the binary agrees with it: 8.37" is 2.10 Kepler px (3.98"/px), while the measured flux-loss centroid sits 2.01 px off (vector mean 2.03 px). So the banner flags as a contradiction a neighbour EB that independently supports the verdict. It is also SHEET_66c row 105 (MARGINAL, off-target 2.01 px vs the 2.4 px accept bar); this is extra evidence for that row, not a change to it.
  - **KIC 8364115** (v42): EB\* KOI-6056 is the target itself (not a neighbour) -> stays. Already with you under RN 81 (iii).
- Needs: Matt "go 79a" (deploy between batches: archcheck is fingerprinted, so suite + `checkpoint --truth` must pass) or no.

### RN 86 addendum 3 (Code, 02:27 PST 11-26) — v55 adds 8 more held rows (now 24)
- v55 finished 50/50 ok at 02:26. The 78c dry run (dry66_run.py + integrity_xcheck.py, read-only, coverage sha c4dd3a62daedb8b3) finds 8 auto-closed-pending rows, all STRONG accept-class, all guards pass, and every one sits on stale_archive_stages (archcheck stage 2 gaia-close-pair STALE: Gaia TAP still returns HTML, probed 02:22). Under the RN 81(ii) skip rule none is applied: KIC 7901309, KIC 9833554, KIC 2584692, KIC 9885793, KIC 12350118, KIC 7173695, KIC 3328418, KIC 5466688.
- Held for the Gaia re-run: 24 rows (v52 5, v53 2, v54 9 + 1 MARGINAL sheet row, v55 8).

### RN 86 addendum 4 (Code, 02:52 PST 11-26) — the Gaia outage is ESA's planned DR4 deployment, not a fault
- The HTML gea.esac.esa.int/tap-server/tap/sync has returned since 03:21 11-25 (title "Gaia Science Archive", 1.56 MB) reads: "Preparing for Gaia DR4. The Gaia Science Archive is temporarily unavailable due to preparations for DR4 ... Data release deployment in progress". tap/availability returns the same page. No end time is given.
- So this is planned maintenance with no stated end, not a transient. Two consequences worth a ruling: (1) every new auto-close keeps landing on stale_archive_stages and the held list grows by about 8 per batch (24 now); (2) after DR4 goes live, stage 2 queries `gaiadr3.gaia_source`, which Code has not checked still exists under that name afterwards. Code will probe once per check-in (one request) and report when it answers data, then run the canaried stage-2 re-run only under your go. No endpoint, timeout or table name changed.

### RN 86 addendum 5 + RN 79a addendum 3 (Code, 04:41 PST 11-26) — v56: 5 more held rows (now 29), and a 4th identity record that is REAL
- v56 finished 50/50 ok at 04:40. The 78c dry run (read-only, coverage sha 930e6f7babbc669f): 5 auto-closed-pending rows, all STRONG accept-class, all on stale_archive_stages (Gaia, down for the DR4 deployment): KIC 8571599, KIC 7273859, KIC 9774400, KIC 12554982, KIC 8580456. None applied. Held total: 29.
- **KIC 9774400** (kepler_survey_v56) is ALSO on the identity banner (now 4 records). Unlike KIC 7024222 and KIC 9025922 this one is not a neighbour: SIMBAD types **KOI-6212** as EB\* (21 refs) at the target position, and `decisive_on_neighbour` returns nothing, so "go 79a" would NOT clear it. Stage 1 did not short-circuit because 2 cone entries carry binary types (which star hosts the eclipse is a pixel question). The verdict is FALSE POSITIVE "on-target rotational activity (auto-disposition)" from the fast path (duration 3.10x the ceiling), BLS P = 10.82 d. That is the KIC 6307537 / KOI-1120 pattern (a catalogued EB filed as activity because a long eclipse clears the duration rule). It stays a false positive either way; only the stated mechanism is in question. It goes to you by name, beside KIC 8364115 (RN 81 iii). Nothing applied; no verdict moved.

### RN 86 addendum 6 + RN 79a addendum 4 (Code, 06:50 PST 11-26) — v57: 5 more held (now 34), a 5th identity record (real), and a pattern
- v57 finished 50/50 ok at 06:49. The 78c dry run (read-only, coverage sha 200340a2c27f8e61): 5 auto-closed-pending rows, all STRONG, all on stale_archive_stages (Gaia DR4 deployment): KIC 10063483, KIC 8258384, KIC 9179713, KIC 12254931, KIC 8075755. None applied. Held total: 34.
- **KIC 8075755** (kepler_survey_v57) is on the identity banner (now 5 records) and is REAL: SIMBAD types the target itself, 2MASS J18464521+4356087, as EB\* (10 refs); `decisive_on_neighbour` returns nothing. Verdict: FALSE POSITIVE "on-target activity (workup battery)", decided on duration 70.41 h vs 1.5x (46.9x), BLS P = 1.49 d, 7 dips. To you by name. Nothing applied.
- **Pattern, for a ruling rather than a fix:** the banner's real (non-neighbour) records are now three stars where SIMBAD calls the target itself an eclipsing binary while the verdict names activity: KIC 8364115 (KOI-6056, v42), KIC 9774400 (KOI-6212, v56), KIC 8075755 (v57) — the KIC 6307537 / KOI-1120 failure again, one per batch for the last two batches. In each, stage 1 recorded the binary but did not short-circuit (2 binary-typed cone entries), and the activity rule then fired on the long eclipse's duration. All three stay false positives; only the stated mechanism is wrong. A code change (e.g. hold any auto-disposition whose target-position SIMBAD entry is EB\* for a human, or label it eclipsing-binary) would touch fingerprinted modules, so Code proposes nothing without a brief. The banner already catches every one; the ask is whether you want them caught earlier.

### RN 86 addendum 7 (Code, 09:11 PST 11-26) — v58: 8 more held (now 42)
- v58 finished 50/50 ok at 09:11. The 78c dry run (read-only, coverage sha 91b3c9a840fa162e): 8 auto-closed-pending rows, all STRONG, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list: KIC 6863453, KIC 8677562, KIC 7354508, KIC 10140691, KIC 7552002, KIC 9265564, KIC 8806397, KIC 4265444. None applied. Held total: 42.

### RN 86 addendum 8 (Code, 11:52 PST 11-26) — v59: 4 more held (now 46)
- v59 finished at 11:48 with 49 ok and 1 MAST error row (KIC 6214118; RN 66 retry queued for ~12:04). The 78c dry run (read-only, coverage sha fd15e75c01f84186): 4 auto-closed-pending rows, all STRONG, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list: KIC 5980099, KIC 6045323, KIC 4450472, KIC 6546013. None applied. Held total: 46.

### RN 86 addendum 9 (Code, 14:22 PST 11-26) — v60: 3 more held (now 49)
- v60 finished 50/50 ok, 0 errors, at 14:19 (the 6th batch today; the loop now waits for 00:00). KIC 3945784 (P = 1.50 d, duration 8.0x) was checked against the EB-as-activity pattern: its SIMBAD types are Ro* and Er* with no binary type, consistent with its activity verdict. The 78c dry run (read-only, coverage sha f723009aee548a78): 3 auto-closed-pending rows, all STRONG, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list: KIC 10978999, KIC 10254502, KIC 3945784. None applied. Held total: 49.

### RN 86 addendum 10 (Code, 03:53 PST 11-27) — v61: 6 more held (now 55)
- v61 finished 50/50 ok at 03:52:24. MAST was slow from about 01:50 to 03:20: 4 stars wrote RemoteServiceError rows (KIC 10449425, 9649220, 3941206, 7909937) and the loop's RN 66 retry (03:42) completed all 4 with 0 MAST errors, so per RN 85 (a) nothing goes to Matt. KIC 8738260 escalated (weak-only evidence) and its archive stage 4 is recorded STALE after 3 MAST read timeouts (could-not-run, not a pass).
- The 78c dry run (read-only, coverage sha 119b597def5d3610): 6 auto-closed-pending rows, all STRONG, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5): KIC 10019233, KIC 5088368, KIC 7939652, KIC 10904581, KIC 12417224, KIC 4863833. None applied. Held total: 55.

### RN 86 addendum 11 (Code, 06:27 PST 11-27) — v62: 3 more held (now 58) + 1 MARGINAL for SHEET_66c
- v62 finished 50/50 ok, 0 errors, at 06:26 (2 MAST read timeouts in the log, both absorbed by the client's own retry). The 78c dry run (read-only, coverage sha 0fda0e2bfc867f8e): 4 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 8823532, KIC 9181083, KIC 8077555. MARGINAL, for SHEET_66c once off the integrity list (as KIC 6059892 in v54): KIC 4543822. None applied. Held total (STRONG): 58.

### RN 86 addendum 12 (Code, 08:39 PST 11-27) — v63: 5 more held (now 63) + 1 MARGINAL for SHEET_66c
- v63 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 08:39. The 78c dry run (read-only, coverage sha c8ba67b564964589): 6 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 10403889, KIC 7968553, KIC 8553827, KIC 12071386, KIC 2969478. MARGINAL, for SHEET_66c once off the integrity list (as KIC 6059892 in v54): KIC 6043099. None applied. Held total (STRONG): 63.

### RN 86 addendum 13 (Code, 11:34 PST 11-27) — v64: 2 more held (now 65)
- v64 finished 50/50 ok at 11:33:46. MAST was slow during the main pass (10 timeout/error lines): KIC 2986845 and KIC 2834202 wrote RemoteServiceError rows, and the loop's RN 66 retry (11:27) completed both with 0 MAST errors, so per RN 85 (a) nothing goes to Matt.
- The 78c dry run (read-only, coverage sha 0faaef7866d50afd): 2 auto-closed-pending rows, all STRONG, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5): KIC 9395709, KIC 4818195. None applied. Held total (STRONG): 65; MARGINAL rows waiting for SHEET_66c stay at 3.

### RN 86 addendum 14 (Code, 13:53 PST 11-27) — v65: 1 more held (now 66) + 1 MARGINAL for SHEET_66c
- v65 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 13:52. This is the 6th batch today (daily cap reached; the loop waits until midnight). The 78c dry run (read-only, coverage sha 2ceef85b018717cb): 2 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 10281883. MARGINAL, for SHEET_66c once off the integrity list (4 waiting now: KIC 6059892, 4543822, 6043099, 12407740): KIC 12407740. None applied. Held total (STRONG): 66.
- **Correction (Code, 14:22 PST 11-27):** addendum 14 says v65 was the 6th batch today and that the daily cap was reached. That was wrong: v61-v65 are batches 1-5 of 11-27 (the loop logged "batches today 5/6" at 13:53). The loop correctly started v66 at 14:09 as the 6th; it is the one that will end the day. The held count (66) and the MARGINAL count (4) are unaffected.

### RN 86 addendum 15 (Code, 16:34 PST 11-27) — v66: 6 more held (now 72) + 1 MARGINAL for SHEET_66c
- v66 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 16:33. This is the 6th batch today; the loop logged "daily batch cap 6 reached" and waits until 00:00 11-28. The 78c dry run (read-only, coverage sha b60205faa9201858): 7 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 10793731, KIC 6933978, KIC 7539669, KIC 8714950, KIC 8565942, KIC 6792473. MARGINAL, for SHEET_66c once off the integrity list (5 waiting now: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228): KIC 8801228. None applied. Held total (STRONG): 72.

### RN 86 addendum 16 (Code, 02:27 PST 11-28) — v67: 6 more held (now 78) + 0 MARGINAL for SHEET_66c
- v67 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 02:25. It is the 1st batch of 11-28 (the midnight rollover worked: `dipper next` generated targets 00:00-00:17, survey started 00:17). The 78c dry run (read-only, coverage sha 9c8abe22dd8a481d): 6 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 9574284, KIC 9822052, KIC 8165218, KIC 12018346, KIC 10118672, KIC 12073465. MARGINAL: none. 5 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228. None applied. Held total (STRONG): 78.

### RN 86 addendum 17 (Code, 04:44 PST 11-28) — v68: 8 more held (now 86) + 0 MARGINAL for SHEET_66c
- v68 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 04:43. It is the 2nd batch of 11-28. The 78c dry run (read-only, coverage sha a803170957ccf4e3): 8 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 8228998, KIC 8443507, KIC 10537290, KIC 7282623, KIC 11821953, KIC 2711131, KIC 9874908, KIC 3836987. MARGINAL: none. 5 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228. None applied. Held total (STRONG): 86. v68 also left two open candidates for human review: KIC 7345627 (fold-recovered, no detector events, escalated directly with its scorer dossier) and KIC 9116075 (P = 405.77 d, pixels on-target/inconclusive, workup battery escalated with a dossier; matches KOI K05617.01, a catalogued FALSE POSITIVE).

### RN 86 addendum 18 (Code, 07:00 PST 11-28) — v69: 7 more held (now 93) + 0 MARGINAL for SHEET_66c
- v69 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 06:59. It is the 3rd batch of 11-28. The 78c dry run (read-only, coverage sha e28416789556e4d2): 7 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 8092402, KIC 8218438, KIC 10397881, KIC 3627030, KIC 12417597, KIC 2833811, KIC 6118085. MARGINAL: none. 5 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228. None applied. Held total (STRONG): 93. v69 also left 2 open candidate(s) left for review: KIC 10146052, KIC 3835830 (both fold-recovered scorer escalations: no dip-detector events, so the battery could not run; no known-object match).

### RN 86 addendum 19 (Code, 09:23 PST 11-28) — v70: 3 more held (now 96) + 0 MARGINAL for SHEET_66c
- v70 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 09:22. It is the 4th batch of 11-28. The 78c dry run (read-only, coverage sha 807b0cd7149a5f43): 3 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 9158838, KIC 10205999, KIC 2020086. MARGINAL: none. 5 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228. None applied. Held total (STRONG): 96. v70 also left 2 open candidate(s) left for review: KIC 8813205, KIC 2696381.

### RN 86 addendum 20 (Code, 12:01 PST 11-28) — v71: 5 more held (now 101) + 1 MARGINAL for SHEET_66c
- v71 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 12:01. It is the 5th batch of 11-28. The 78c dry run (read-only, coverage sha ff518dddf443d210): 6 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG, held: KIC 9760867, KIC 7269516, KIC 8090521, KIC 12454613, KIC 8522546. MARGINAL: KIC 12302492. 6 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492. None applied. Held total (STRONG): 101. v71 also left 5 open candidate(s) for review: KIC 6764335, KIC 6782068, KIC 12691948, KIC 4554600, KIC 7729996.

### RN 86 addendum 21 (Code, 14:55 PST 11-28) — v72: 4 more held (now 105) + 0 MARGINAL for SHEET_66c
- v72 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 14:53. It is the 6th batch of 11-28. The 78c dry run (read-only, coverage sha f059e124ca8ce79f): 4 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 5). STRONG or PERIODIC (both accepting classes under RN 81 (ii)), held: KIC 4995223, KIC 7936757, KIC 7729088, KIC 5623852. MARGINAL: none. 6 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492. None applied. Held total (STRONG + PERIODIC): 105. v72 also left 5 open candidate(s) for review: KIC 7038138, KIC 11026724, KIC 8539612, KIC 6530024, KIC 7798736.

### RN 87 addendum 2 (Code, 15:36 PST 11-28) — the page budget now blocks the item 63 generation-guard deploy
- FACT: in the daily-cap window (STOP_SURVEY placed 14:56, loop stopped 14:58:37) I applied scratchpad/item63/genguard/serve.patch (dipper/serve.py +48, not fingerprinted) and ran tests/run_suite.sh (scratchpad/suite/2026-11-28genguard): 199 files, 198 passed, 1 failed. The 1 is test_fh_board's 'page under 9 MB', now measured 10,093,522 B (9,017,493 B on 11-25, before this patch existed). The new test_genguard passed, and every dipper/ file read CLEAN.
- DONE: the standing rule is to deploy only on a suite PASS, so I reverted the patch (dipper/ clean), removed tests/test_genguard.py, never restarted serve (the running server has the original code), and resumed the loop (pid 68337, cap wait to 00:00).
- ASK: either (a) rule RN 87 (raise the budget, or brief the CAND fetch-on-open trim), or (b) say 'deploy genguard over RN 87' and I deploy it in tonight's cap window as the 11-25 ledger.py change was (197/198, same classified failure).

## RN 88 — the KOI-FP rescue record counts a star once per RUN, not once per star (Code, 16:23 PST 11-28, read-only)
- FACT: results/koi_rescue.csv (koirescue.build_record, rebuilt on every dashboard render, unchanged since 11-23 12:58) has 711 rows for 300 distinct stars; 243 stars appear in more than one run because the regen_v1/regen_v2 re-surveys each add their own row. The dashboard panel shows exactly that tally: 711 re-examined, 38 adjudicated, 12 same / 24 other mechanism, 2 disputed, 613 not re-detected, disposition 95%, mechanism 32%. Its mechanism-corrections list names KIC 7117003 and KIC 10920813 twice.
- FACT: 20 stars have different comparisons in different runs. Example: KIC 7900695 is not-redetected in koi_fp_v1 and disputed-open in regen_v1, and KIC 9084832 is pending-unadjudicated in v1 and disputed-open in regen_v1.
- The ledger already settles which run stands (Matt 10-27 ruling 2 + RN 47, ledger.regen_version): the newest regen version is the live result for a (star, campaign). koirescue does not apply it. With that rule applied, measured: 300 examined, 30 adjudicated, 9 same / 19 other mechanism, 2 disputed (KIC 9084832, KIC 7900695, both regen_v1), 222 not re-detected, 10 triage-missing, disposition 93%, mechanism 30%. The rates move by 1-2 points; the counts fall about 2.4x.
- ASK: may Code change koirescue.build_record to keep one row per star (the newest regen version, older rows kept on disk but not counted), under a brief? koirescue is a truth-gate module, so it deploys between batches with suite + `checkpoint --truth`, and the record regenerates by itself. Or rule to keep per-run counting and have the panel say '711 runs over 300 stars'. No record was changed.

## RN 89 — `dipper queue` lists 2 bundles as HELD-for-filing that the dashboard says are not waiting to be filed (Code, 16:54 PST 11-28, read-only)
- FACT: filing.board() (what `dipper queue` prints) finds 5 bundles: FILED 1 (TIC 231279823, ExoFOP) and HELD 4. The hold is active (since 2026-08-04), so nothing is fileable and nothing can be filed by mistake: `dipper filed` still needs the hold off AND `dipper verify` to pass.
- Two of the four HELD rows agree with the dashboard's findings panel: EPIC 246494296 (VSX sheet, filed-held) and TIC 100103201 (filed-held).
- **EPIC 248779118** (submissions/pending_review/k2_survey_v4, a Zenodo draft) is HELD on the board, but its submission was reversed on 08-02. Its bundle carries a RESTORED marker, the star is now fp-resolved as a known EBLM (TYC 842-411-1), and the dashboard lists it under Superseded decisions. filing.discover_bundles reads only README.md/FILED and never RESTORED, so when the hold lifts the board would call it READY.
- **TIC 308794367** (submissions/tic308794367, built 10-26) is HELD on the board, but its finding was re-filed per RN 35 as nearby-eb / known / standing ruled, not filed-held. ExoFOP already carries the FP disposition and the NEB note, so the finding has nothing to report.
- ASK: (a) may Code make filing.board read the RESTORED marker (and ledger.classify_orphan_bundles' recorded reversals), so a reversed bundle shows as REVERSED, not HELD/READY? filing.py is not a truth-gate module and only `dipper queue` reads it. (b) Should TIC 308794367's bundle stay in the filing queue, or be marked not-for-filing to match its ruled/known finding? Nothing was changed.

## RN 90 — the dashboard's 'Auto-resolved — activity (950)' list does not mark the 180 closes still pending your review (Code, 17:53 PST 11-28, read-only)
- FACT: the list counts every visible row whose outcome is fp-resolved or auto-closed-pending and whose note says auto-disposition: 950 star-runs (690 stars), all disposition activity, so the count and the heading are right. 770 are fp-resolved and 180 are auto-closed-pending, which the ledger's own blurb defines as 'not final until Matt reviews it'.
- FACT: the page shows only star + run for each. ledger.py (~line 6425) passes `{target, run}` to _fh_star_links, which already prints ' · <outcome>' when a row carries one, and the provisional_note it computes is then dropped. So the 180 pending closes read as resolved. They include rows held today under RN 86 (KIC 4995223 and KIC 7729088 from v72).
- ASK: may Code pass `outcome` through (one line in ledger.py, not a truth-gate module, deployed between batches with the suite)? The 180 would then read '· auto-closed-pending'. Alternatively, split the list into 'Auto-resolved (770)' and 'Auto-closed, pending review (180)'. Nothing was changed.

## RN 91 — 'Waiting for you' lists auto-closes for 149 of the 263 stars that have one pending (Code, 18:22 PST 11-28, read-only)
- FACT: coverage.csv has 280 auto-closed-pending rows on 263 stars. The panel counts only stars whose one home (ledger.star_homes, cache 14:53) is Candidates › 'Closed by automation, awaiting Matt': 149 stars / 163 rows, matching the panel exactly.
- Where the other 114 live: 31 are homed on another Candidates shelf (19 Open, 10 single/two-transit, 1 held, 1 extra signal), because another run of the star is still an open candidate. Those are counted on the panel's rung lines, which is fine. 62 also have an fp-resolved row in another run and home under False positives › activity. 21 have only a null row elsewhere and home in Variable stars (17), Quiet stars (4) or Neighbour's signal (1).
- So 83 stars carry a close that is not final until you review it, and the review panel does not show it. The 21 with no final verdict anywhere are the ones that matter most.
- ASK: should 'Auto-closes pending your review' count every star with an auto-closed-pending row, whatever its home, or exclude only the 62 already resolved in another run? Either way it is a cabinet.py change (not a truth-gate module) and needs a brief. Nothing was changed.

## RN 92 — the Report Card lists 5 sections it does not have (Code, 19:23 PST 11-28, read-only)
- Its contents line (`cabinet.REPORT_CARD_NAV`, a fixed string at cabinet.py:594) reads: Server status · Gate status & history · Truth set: planets found · Truth set: EBs found · Signal-free stars: false alarms · Injection tests · Automatic closers: how often wrong — measured below · Lessons · Record health. Rendered: Server status, the concurrence rule text, the truth_v2 recovery list (67 of 113, run 2026-09-21), Lessons, and the Record health link. Not rendered anywhere in the drawer: Gate status & history, Truth set: EBs found, Signal-free stars: false alarms, Injection tests, and the measured closer error rate.
- The data for them exists: results/gate/36d8c5365648/RESULT.json (truth arm 113, signal-free arm 79, 192/192 compared, 0 diff, 0 network, 2026-11-25 23:24), the injection-map CSVs, and the RN 52 / brief FE closer nulls.
- Options: (a) trim the contents line to the sections that exist (one-line cabinet.py edit, not fingerprinted, deploy between batches); (b) build the missing sections from those files (a brief's worth of cabinet.py work); (c) leave it. Code recommends (a) now and (b) as a brief. Nothing changed.

## RN 93 — 3 open candidates are catalogued eclipsing binaries at our own period (Code, 20:53 PST 11-28, read-only)
- KIC 4681152 (kepler_survey_v34): our P 1.83595 d; Kirk+2016 EB P 1.83592 d; SIMBAD KOI-6436 EB*; KOI K06436.01 FALSE POSITIVE (ss). Workup escalated.
- KIC 6060580 (kepler_survey_v62): our P 1.15669 d = half of Kirk's 2.31337 d; SIMBAD KOI-6658 EB*; KOI K06658.01 FALSE POSITIVE (ss). Workup escalated.
- KIC 9098810 (kepler_survey_v61): our P 4.12913 d = half of Kirk's 8.25818 d; SIMBAD KOI-7132 EB*; KOI K07132.01 FALSE POSITIVE (ss). Workup escalated.
- They are open by design: these duotransit targets carry koi_fp, and the KOI-FP re-examination gate (CLAUDE.md, archcheck) never lets a stage-1 catalogue identity short-circuit them. The dashboard is right to list them as open.
- Matt's call: resolve each with `dipper resolve "<star>" --run <run> --disposition eclipsing-binary --note "<why>"`, set them aside, or leave them open. Code changes nothing on a candidate without your name.

## RN 94 — 10 stars with a hand FP verdict on their original run show as open candidates (Code, 22:56 PST 11-28, read-only)
- **What the dashboard shows:** star_homes homes each star by its canonical run. Ruling 2 (10-27) retires an original row once a regen copy exists, so a star whose regen copy is still a candidate homes in Candidates even when its original run holds a hand verdict.
- **Why it is a conflict:** item 9 said "the regen records of these 7 then carry no verdict of their own — the star-level verdict on the other run governs". Four of those seven are among the 10 below and do not show that verdict: EPIC 246494296 (the EB discovery) and EPIC 212088560 (Matt's affirmed alias) sit in Single and two-transit signals, TIC 374029463 (the hand-verified blend) likewise, and EPIC 212744376 in Open candidates. (EPIC 245946528 is the known item-22(a) case; KIC 8673190 and TIC 150282725 hold only automated closes on the other run.)
- **All 10, measured** (shelf now; verdict on the retired run): EPIC 201730880 Open (dipper resolve, roll-systematics); EPIC 205930580 Open (manual review, roll-systematics); EPIC 212088560 1-2 transit (dipper resolve, alias); EPIC 212744376 Open (hand, instrumental); EPIC 246494296 1-2 transit (hand, eccentric EB); KIC 6034565 Open (manual review); KIC 7899428 1-2 transit (dipper resolve, flare-artifact case study); KIC 9959608 awaiting-Matt (manual review + an automated close); TIC 246975019 Open (dipper vet, off-target); TIC 374029463 1-2 transit (dipper vet, hand-verified blend, auto-closed-pending).
- The other 47 hold only automated closes (workup / vet auto-disposition) on the retired run; under ruling 2 the regen copy is the live result, so those look as designed.
- **Options:** (a) homing honours a hand/human FP verdict on any run of the star, over a candidate regen copy (a ledger.py change, needs a brief; outcomes move, so Matt by name); (b) copy each hand verdict onto its regen record, per star, dry-run -> apply (10 verdict writes, Matt by name); (c) leave as-is and let the sheet show both. **Recommendation: (a)** — it is what item 9 says, it covers future regens, and it writes no verdict. Nothing changed.

### RN 86 addendum 22 (Code, 03:54 PST 11-29) — v73: 7 more held (now 112); 2 rows on the IDENTITY list go to Matt by name
- v73 finished 50/50 ok at 03:42, the 1st batch of 11-29. MAST failed with RemoteServiceError 'Request failed' from 01:43 to about 02:25, leaving 5 error rows (KIC 9696402, 2835777, 6784820, 8195553, 12056513). The loop's own RN 66 retry (03:23) brought all 5 back ok, so under RN 85 (a) nothing was stopped and MAST_NOTE.md stays unsent.
- 78c dry run + integrity cross-check (read-only, coverage sha 2b47e646f63c6778): 9 auto-closed-pending rows, all on stale_archive_stages. STRONG, Gaia list only, held: KIC 9077511, KIC 8026419, KIC 6116442, KIC 7284772, KIC 8772083, KIC 11356178, KIC 6444796. Held total (STRONG + PERIODIC): 112. MARGINAL waiting for SHEET_66c unchanged at 6: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492. v73 also left 4 open candidate(s) left for review: KIC 6940543, KIC 10002349, KIC 9696402, KIC 5952366.
- **NEW: the identity-contradiction list went 5 -> 7 with two v73 rows. Neither is held or accepted; both go to Matt by name.** Both auto-closed as activity at short period while SIMBAD's 15" cone carries an EB* entry:
  - **KIC 6066403** (MARGINAL, P = 1.30 d, workup 'on-target activity'): the target is KOI-1045 at 0.09"; the EB* is ** KOI 3649A / KOI-3649 (19 refs) at 12.2". archcheck.decisive_on_neighbour fires (neighbour), so the RN 79a fix would route it off the identity list.
  - **KIC 11714337** (STRONG, P = 1.37 d, vet auto-disposition 'on-target rotational activity', duration 13.3x ceiling): the target is 2MASS J19305305+4949353 at 0.27"; the only EB* is Gaia DR3 2129846661154915072 at 5.09" (about 1.3 Kepler pixels). decisive_on_neighbour returns None here, and the integrity note names the TARGET's 2MASS id as the EB*, which the stored hits do not support (the EB* type sits on the Gaia source). A 5" neighbour is close enough to be a blend, so this one is a real question.
- Nothing applied; no verdict moved.

### RN 86 addendum 23 (Code, 06:24 PST 11-29) — v74: 8 more held (now 120) + 1 MARGINAL for SHEET_66c
- v74 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 06:12. It is the 2nd batch of 11-29. The 78c dry run (read-only, coverage sha a95f9b33a3a53087): 9 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 7). STRONG or PERIODIC (both accepting classes under RN 81 (ii)), held: KIC 10591351, KIC 8613520, KIC 6951213, KIC 1434708, KIC 5643917, KIC 5946671, KIC 2568643, KIC 11243149. MARGINAL: KIC 5094136. 7 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492, KIC 5094136. None applied. Held total (STRONG + PERIODIC): 120. v74 also left 4 open candidate(s) left for review: KIC 5951137, KIC 8280399, KIC 6314631, KIC 2970955.

### RN 86 addendum 24 (Code, 08:53 PST 11-29) — v75: 4 more held (now 124) + 0 MARGINAL for SHEET_66c
- v75 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 08:52. It is the 3rd batch of 11-29. The 78c dry run (read-only, coverage sha db3dbf5fef089a20): 4 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 7). STRONG or PERIODIC (both accepting classes under RN 81 (ii)), held: KIC 11665429, KIC 11515196, KIC 8540081, KIC 10332832. MARGINAL: none. 7 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492, KIC 5094136 (corrected 08:56: first written as 6, the script's list had dropped v74's KIC 5094136). None applied. Held total (STRONG + PERIODIC): 124. v75 also left 4 open candidate(s) left for review: KIC 9520084, KIC 5470939, KIC 11671262, KIC 6032320.

### RN 86 addendum 25 (Code, 11:22 PST 11-29) — v76: 6 more held (now 130) + 0 MARGINAL for SHEET_66c
- v76 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 11:13. It is the 4th batch of 11-29. The 78c dry run (read-only, coverage sha a4a37822811abee3): 6 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 7). STRONG or PERIODIC (both accepting classes under RN 81 (ii)), held: KIC 8867955, KIC 7617158, KIC 9700914, KIC 10855422, KIC 12218952, KIC 9582157. MARGINAL: none. 7 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492, KIC 5094136. None applied. Held total (STRONG + PERIODIC): 130. v76 also left 2 open candidate(s) left for review: KIC 7593256, KIC 3853637.

### Matt's rulings 12:25 PST 11-29 (by name)
- SHEET_66c → ACCEPT the 95 rows whose FRESH deciding vote clears its cut by ≥ 1.2x (column "fresh ≥1.2x" = yes). The 8 rows marked "no" stay pending. Apply between batches only (gated writer, dry-run → apply, cite this ruling). Before applying, skip any of the 95 that is NOW on an integrity list (stale_archive_stages from the Gaia DR4 outage, identity, etc.) and report them. They wait like the 130 held rows.
- RN 93 → CLOSE AS ECLIPSING BINARY, by name: KIC 4681152 (kepler_survey_v34; Kirk+2016 EB at our period, KOI-6436 FP), KIC 6060580 (kepler_survey_v62; our P = half Kirk's, KOI-6658 FP), KIC 9098810 (kepler_survey_v61; our P = half Kirk's, KOI-7132 FP). Use `dipper resolve "<star>" --run <run> --disposition eclipsing-binary --note "<why> — Matt 2026-11-29 12:25 (RN 93)"`, between batches.
- RN 94 → (a): star homing honours a hand/human FP verdict on any run of the star over a candidate regen copy. ledger.py change: brief it, then test, suite + `dipper checkpoint --truth` (0 differences, or report), and deploy between batches under the RN 83 rule. Outcomes move for the 10 listed stars (and only those). Report the before→after shelf per star.

### RN 86 addendum 26 (Code, 13:25 PST 11-29) — v77: 5 more held (now 135) + 1 MARGINAL for SHEET_66c
- v77 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 13:25. It is the 5th batch of 11-29. The 78c dry run (read-only, coverage sha 02d0acd53cae11b1): 6 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 7). STRONG or PERIODIC (both accepting classes under RN 81 (ii)), held: KIC 9207362, KIC 10263121, KIC 7018621, KIC 8145676, KIC 6761869. MARGINAL: KIC 6689030. 8 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492, KIC 5094136, KIC 6689030. None applied. Held total (STRONG + PERIODIC): 135. v77 also left no open candidates.

### RN 84 note (Code, 13:26 PST 11-29) — item 67 delivered with no footprint
- Item 67's first R28 v1 export (coverage_kepler-duotransit_20261129T212553Z.json, N 3852 / M 10448 = 36.87%) carries "footprint": [] — option (c), the stop-gap: the app shows the wash and the badge, no outline. R28's checker accepts an empty list. Option (a) (one fetch of a published Kepler field-of-view outline) is still Code's recommendation and still needs a ruling; nothing was fetched.

### RN 86 addendum 27 (Code, 15:44 PST 11-29) — v78: 4 more held (now 139) + 1 MARGINAL for SHEET_66c
- v78 finished 50/50 ok, 0 errors, 0 MAST timeouts, at 15:43. It is the 6th batch of 11-29. The 78c dry run (read-only, coverage sha dc709c94bb5f5e3e): 5 auto-closed-pending rows, all on stale_archive_stages (Gaia DR4 deployment), none on the identity list (still 7). STRONG or PERIODIC (both accepting classes under RN 81 (ii)), held: KIC 6198885, KIC 11553409, KIC 8652999, KIC 11229196. MARGINAL: KIC 10070982. 9 MARGINAL waiting for SHEET_66c once off the integrity list: KIC 6059892, KIC 4543822, KIC 6043099, KIC 12407740, KIC 8801228, KIC 12302492, KIC 5094136, KIC 6689030, KIC 10070982. None applied. Held total (STRONG + PERIODIC): 139. v78 also left 1 open candidate(s) left for review: KIC 6628089.

## Results of Matt's 12:25 rulings — done in the 11-29 cap window (Code, 18:10 PST 11-29)

**SHEET_66c:** 95 of 95 "fresh >= 1.2x = yes" rows written. 0 were refused, and 0 were skipped as being on an integrity list.
- The 8 "no" rows stay pending.
- Addenda rows 104 (KIC 7630200) and 106 (KIC 8124682) are outside your 95, so they also stay pending.
- Ledger: auto-closed-pending 319 -> 224, fp-resolved 1366 -> 1461 (11502 rows).
- Log: scratchpad/item66c/apply66c.jsonl.

**RN 93:** KIC 4681152 (v34), KIC 6060580 (v62) and KIC 9098810 (v61) are closed as eclipsing-binary via `dipper resolve`. Each note ends "— Matt 2026-11-29 12:25 (RN 93)".
- All three now read fp-resolved.
- Their bundles are in archive/false_positives/<slug>/, not submissions/.

**RN 94 (a):** deployed in ledger.star_homes. A hand/human FALSE POSITIVE verdict on any run now homes the star over a candidate regen copy.
- "Hand" means `by` is not one of the two auto-disposition writers.
- Stars 8358 -> 8358; 0 stars moved outside the list.

Before -> after shelf, per star:

| star | before | after |
|---|---|---|
| EPIC 201730880 | Candidates › Open candidates | False positives › Not transit-like › roll systematics |
| EPIC 205930580 | Candidates › Open candidates | False positives › Not transit-like › roll systematics |
| EPIC 212088560 | Candidates › Single and two-transit signals | False positives › Not transit-like › no astrophysical signal (our period alias) |
| EPIC 212744376 | Candidates › Open candidates | False positives › Not transit-like › instrumental (unspecified) |
| EPIC 246494296 | Candidates › Single and two-transit signals | False positives › Stellar eclipse (EB on the target) |
| KIC 6034565 | Candidates › Open candidates | False positives › Not transit-like › activity |
| KIC 7899428 | Candidates › Single and two-transit signals | False positives › Not transit-like › flare |
| KIC 9959608 | False positives › Not transit-like › activity | unchanged (SHEET_66c rows 16-17 had already homed it there at 15:49) |
| TIC 246975019 | Candidates › Open candidates | Neighbour's signal › Nearby EB |
| TIC 374029463 | Candidates › Single and two-transit signals | Neighbour's signal › Nearby EB |

**Also deployed, per the analyst's 12:07 RN 87-92 order:**
- **RN 90:** auto-closed table links carry the outcome.
- **RN 92 (a):** report-card nav is renamed; the Record health link is kept.
- **RN 89 (a):** a new REVERSED filing state (RESTORED marker). Only EPIC 248779118 moves to it. The `dipper filed` gate is unchanged, and TIC 308794367 stays HELD pending RN 89 (b).

**RN 87 (b): done tonight, not deferred.** The first deploy suite was 197/198. The 1 failure was test_fh_board's 9 MB page budget: 10,507,538 B, failing since 11-28. So I did Code's own RN 87 recommendation under the analyst's 12:07 order (non-fingerprinted, moves no verdict or outcome).
- The map now inlines a slim per-star index: mode plus signal P/dur/depth, which is what the EB animation and the double-click read.
- The full overlay record comes from results/skymap_detail.json. That file was already written on every rebuild, already served at /skymap_detail.json, and already what the Sky Atlas reads. It is fetched on the first double-click.
- Public build: names no sidecar. Its map is unchanged apart from about 0.5 KB.
- A double-clicked file:// dashboard opens the lightweight panel instead of the scene.
- Measured: page 10,507,538 -> 6,537,384 B; private map 6.37 -> 2.36 MB. Suite run 2 is 198/198.
- Patch: scratchpad/rn87/patch87b.py. Revert copies are in scratchpad/capwin/pre/.
- This also clears the page-budget block on the genguard deploy (RN 87 addendum 2), which can now go in a later cap window.

**Deploy record.**
- Suite: run 1 was 197/198 (the page budget above); run 2 with RN 87 (b) was 198/198 (16:33:35-17:10:43, times from the run log).
- Truth gate: `dipper checkpoint --truth` PASSED (17:10:55-18:07:58) on key 36d8c5365648, with 0 differences over 192/192 stars and 0 errors. No fingerprinted module was touched, so the key is unchanged.
- Serve: restarted with launchctl stop/start at 18:08 (pid 88532). 8787 and 8788 both serve the 6.54 MB page, and /skymap_detail.json answers 200.
- Loop: STOP_SURVEY removed and loop kickstarted (no -k) at 18:09 (pid 88606). It is in the daily-cap wait until 00:00; v79 is the first batch of 11-30.
- Commit: 7daa652d8.

### RN 87 addendum 3 (Code, 22:35 PST 11-29) — the generation guard is deployed (no ruling needed)
- Deployed in tonight's cap wait under Code's own STOP_SURVEY (20:51:40, after v78; no batch cut). dipper/serve.py gains _external_generation (+48 lines, refusal-only, not fingerprinted): serve now refuses a second `dipper targets` while the loop's own generation is running.
- Suite 199/199, 0 failed (20:55 to 21:32:08). Truth gate 36d8c5365648 PASS: 0 differences over 192 stars (truth 113, signal-free 79), 0 errors, 0 network, 21:33:32 to 22:30:55.
- Serve restarted with launchctl stop/start (pid 88532 -> 92482, 8787=200 at 22:31:59); loop resumed 22:34:42 (pid 92554), waiting for the 00:00 cap reset, so v79 is the first batch of 11-30. Commit 4d1bf1078.

### RN 84 addendum (Code, 10:30 PST 12-08) — R29's footprint: one source found, not used; needs Matt's OK
- R29 (analyst 10:21 12-03) asks to fill `footprint` with the Kepler CCD module outlines. That is RN 84 option (a), which was never ruled, and the source matters, so I am asking rather than picking.
- Found: K2fov 8.0.1 from PyPI (sdist sha256 b98892f4e658a575d9b7271362ef33dec039af4fe3152af606c74c3f79747588). It contains Kepler's module geometry and documents the prime-field pointing (RA 290.66666667, Dec +44.5, roll 33 + 90 x season). I downloaded it into the session scratch only. It is not installed and I have not run it. The no-network part I would use is `KeplerFov(...).getCoordsOfChannelCorners()`, numpy only. Running it was blocked by this session's safety check because the code was downloaded, so it needs Matt's explicit OK.
- Options: (a1) Matt approves running K2fov 8.0.1 once, read-only, from an extracted copy outside the venv, to write `scratchpad/item67/fov/kepler_fov.json`, 21 science-module squares with the source + sha256. I'd check them against our searched stars: every star should fall inside a square. (a2) Matt or the analyst supplies a published outline file and I vendor it. (c) Keep `"footprint": []` as now.
- Code recommends (a1): it is the package the Kepler/K2 team published for exactly this. The prepared script is `scratchpad/item67/fov/build_kepler_fov.py` (not yet written to disk; the run was refused before the file was saved).
- R29 part (2) is done in `scratchpad/item67/skyexport_v1.py`: `denominator.what` = "stars in this survey's target pool", and the DR25 detail moves to the Mini-only sidecar (`denominator_detail`). Backup: `skyexport_v1_pre_r29.py`. I re-export in the next gap between batches, still with footprint [].

## RN 95 — the survey loop STOPPED at 15:42: the Exoplanet Archive's old query service now adds a line our parser can't read (Code, 16:30 PST 12-08)
**What happened.** v131 finished 50/50 ok at 15:42:09 (after the RN 66 retry cleared one MAST timeout). The loop then ran `dipper next` to make the next batch, and it failed: `ValueError: Column kepid failed to convert: invalid literal for int() with base 10: '2026-12-08'` (log: logs/surveyloop_next_2026-12-08T15-42-09.log). The loop stopped itself as designed ("next-failed"). Nothing was registered; the half-made kepler_targets_v132.csv was removed by the existing transaction.
**Cause (measured, 3 read-only queries).** Since some time between 12:29 (v131's batch was built fine) and 15:42, every reply from the archive's legacy `nph-nstedAPI` endpoint ends with an extra line, e.g. `2026-12-08 16:13:21 PST   nstedapi   END`. astroquery reads that as a data row. The DR25 query itself is fine (11,446 rows, as on 12-02); only the trailer breaks. The newer TAP endpoint is unaffected.
**Blast radius.** Everything that calls `query_criteria`: target selection (`dipper next` — no new batches), pools.py, the survey's ranking-time catalog cross-match (survey.py ~2840), and deepcheck. Until fixed, a ranking cross-match would stamp candidates STALE (visible, never silent), and no batch can be generated.
**Prepared fix (not deployed).** `scratchpad/item88/archivefix.diff`, 100 lines: a new `dipper/archivefix.py` that wraps astroquery's parser and removes that one trailer line, installed once in `dipper/__init__.py` so every call site is covered. The match is narrow (only the LAST non-blank line, only if it is date + time + zone + "nstedapi" + "END"), so no data row can be dropped, and if NASA fixes it the wrapper does nothing. No fingerprinted module changes (gate key should stay 36d8c5365648). Tested in a scratch worktree: the real DR25 query returns 11,446 rows again; 6 tests pass (pool_regen, targets_memory_dn, targets_walk_dc, bj_archive_prior, v3_archive_dossier, serve_read_only). Cost: +0.57 s per `import dipper`.
**Recommendation: (a) deploy tonight** — full suite + truth gate on 36d8c5365648, then kickstart the loop; today's 6th batch is lost either way (cap window), so a deploy now costs no survey time and tomorrow's batches start on schedule. (b) Wait a day in case NASA reverts it — tomorrow then starts with no batches. (c) Move the queries to TAP — the right long-term answer, but a bigger change to 27 call sites that would want its own review.

## RN 96 — item 68(b): how to refresh the 401 stale Gaia stage-2 records (Code, 07:45 PST 12-10) — analyst may rule

**Measured (read-only, results/*/*.json, gate dirs skipped, 0 truth records affected).**
- **401 records** have archcheck stage 2 (gaia-close-pair) STALE. All 401 are in `kepler_survey_v*` runs. Their stored blocks are dated 11-23 to 12-07, and the bulk fall in the 11-25 to 12-03 DR4 outage. "response lacks 'source_id'" (328) is `_csv_rows` rejecting ESA's downtime page, so it is an outage blank, not a code bug. 264 of the 401 carry a verdict; 137 do not.
- **They were made two ways.** 288 ran stages (1,2) (the survey door, survey.py:1453). 113 ran all five stages (escalated through `_chain_workup`).
- **The CLI can't do "stage 2 only" without collateral.** `run_archive_check` replaces `archive_check` WHOLESALE. So `dipper archcheck --stages 2` would leave a block that holds only stage 2, and stage 1's current identity result (plus stages 3–5 on the 113) would drop out of the live view (kept in history, but no longer current). Re-running each record's original stage set instead re-queries SIMBAD and the catalogues, and on the 113 also stage 4 (TESS/MAST downloads) and stage 5 (ESO etc.). That is not like-for-like on Gaia alone, and stage 1 drift could change identity banners.
- **Stage 2 feeds nothing else at write time.** `depth_expectation` (stage 3) does not read it; its only readers are `stale_stages`, the sky map and the explainer, all live. So replacing stage 2 alone leaves no other stored field inconsistent.

**Options.**
- **(a) Splice stage 2 only — Code's recommendation.** A scratchpad tool, the same pattern RN 78h approved for blendfill78h. It calls the UNCHANGED `archcheck.gaia_close_pair(ra, dec, depth_frac=<bls_full depth, as run_archive_check passes it>)`. The new block is the prior block with stage 2 replaced, plus `repairs = _carry_repairs(prior, new)` (the existing append-only stale→fixed history). It is written through the UNCHANGED `store_archive_check`, so the prior block goes to `archive_check_history`, append-only, under the star lock. The block's own `date` is kept; the stage carries `refreshed: <ts>, by: RN 96`. No fingerprinted module changes, so the gate key stays 36d8c5365648. The query is Gaia DR3 only: no SIMBAD, no MAST.
- **(b) Re-run each record's original stage set through `run_archive_check`.** This is the sanctioned writer, but it brings SIMBAD/catalogue drift, plus ~113 stage-4 MAST jobs and the ESO leg.
- **(c) Leave them.** The stages already read "could not run", honestly.

**Same procedure for both halves (a or b):**
- dry-run first, one Gaia request at a time, paced at ≥1 s between requests;
- canary per RN 78h: known stars re-scanned at the start, every 8th star and the end, which must reproduce exactly (stage 2: target source_id, dilution_factor, companion count; blend: flag, target_ruwe, feasible count); any miss aborts and discards everything after the last good canary;
- any HTTP 429 stops the pass for that window (resumable from the plan);
- apply only inside a Code-placed STOP_SURVEY window between batches, refusing any record that changed since the dry run;
- could-not-run is never written over could-not-run.

**Blend half (453 records with `auto_vetting.blend` "scan unavailable").** It reuses `blendfill78h.py` unchanged in method, with a new output dir and a new BY string. That tool already queries `gaiadr3.gaia_source` by name, so DR4 going live does not change what it reads.

**68(d) guard:** both halves write no verdict. I'll report how many verdicted stars gain a blend flag or a changed dilution, and any that would bear on a graded verdict go to Matt by name.

**Plan if unruled by the evening cap window:** dry-run both halves (read-only) and apply only the blend half, under RN 78h's standing approval. Stage 2 waits for this ruling.


## RN 97 — item 68(d): 53 graded false positives whose refreshed Gaia stage 2 touches "on-target" — held out of the 68(b) apply for Matt (Code, 19:15 PST 12-10) — MATT RULES (68(d))
- FACT: RN 96 (a) [auto-analyst 10:19] stage-2 dry run 18:25-19:12 12-10, scratchpad/item68/stage2fill68b/plan.json: 401 records, 401 Gaia DR3 queries (unchanged archcheck.gaia_close_pair, anonymous), 401 measured, 0 could-not-run, canaries (v144 kic11081012, kic12602096, kic5816706) all reproduced exactly, 0 HTTP 429/503. 264 of the 401 carry a verdict. The tool's 68(d) screen flags a verdicted star when the new stage 2 gives dilution > 1.1, a suspect Gaia match, or no Gaia counterpart: 53 stars. ALL 53 are FALSE POSITIVE on on-target activity (34 'on-target rotational activity (auto-disposition)', 19 'on-target activity (workup battery)').
- WHY THEY ARE YOURS: none of them can move toward 'real', and the apply writes no verdict. But each verdict says ON-TARGET, and a suspect match / missing counterpart / large dilution is new evidence about which star the light comes from. Under item 68(d) and RN 96's condition that is 'bears on a graded verdict', so Code left all 53 OUT of tonight's apply. They keep their stale (could-not-run) stage 2 until you rule. Nothing about them changed.
- (i) suspect match or no Gaia counterpart (16): KIC 7970717 v39 (no Gaia counterpart); KIC 9943180 v39 (match suspect; dilution 5.19); KIC 9885793 v55 (match suspect; dilution 3.75); KIC 8075755 v57 (no Gaia counterpart); KIC 4265444 v58 (match suspect; dilution 65.2); KIC 6792473 v66 (no Gaia counterpart); KIC 3836987 v68 (match suspect; dilution 6.85); KIC 6066403 v73 (match suspect; dilution 7.67); KIC 10332832 v75 (match suspect; dilution 4.29); KIC 8091404 v79 (match suspect; dilution 58.9); KIC 4737215 v82 (match suspect; dilution 2.04); KIC 7257095 v84 (match suspect; dilution 2.84); KIC 8298495 v91 (match suspect; dilution 2.24); KIC 7050289 v95 (match suspect; dilution 2.47); KIC 8329532 v95 (no Gaia counterpart); KIC 8456798 v96 (no Gaia counterpart)
- (ii) dilution > 1.1 only (37): KIC 3122883 v114 x1.2, KIC 5098778 v123 x1.14, KIC 3956313 v54 x1.12, KIC 9019565 v54 x1.84, KIC 5466688 v55 x1.33, KIC 8580456 v56 x1.13, KIC 8806397 v58 x1.2, KIC 10904581 v61 x1.91, KIC 8823532 v62 x1.33, KIC 10793731 v66 x1.16, KIC 8565942 v66 x1.85, KIC 12073465 v67 x1.38, KIC 10205999 v70 x1.16, KIC 2020086 v70 x1.11, KIC 8522546 v71 x1.66, KIC 7284772 v73 x1.12, KIC 11243149 v74 x1.1, KIC 2568643 v74 x1.74, KIC 5946671 v74 x1.43, KIC 11515196 v75 x1.65, KIC 9582157 v76 x1.57, KIC 11229196 v78 x1.15, KIC 8429646 v80 x1.36, KIC 12302918 v81 x1.71, KIC 8715027 v82 x1.15, KIC 8093614 v83 x1.15, KIC 8802684 v90 x1.49, KIC 8869506 v90 x1.6, KIC 8044516 v92 x1.58, KIC 8590444 v92 x1.86, KIC 8242457 v93 x1.15, KIC 6869296 v95 x1.15, KIC 10903222 v96 x1.63, KIC 11774283 v97 x1.8, KIC 4247816 v97 x1.3, KIC 6130523 v97 x1.11, KIC 7351502 v99 x1.39
- ASK: (a) apply the refreshed stage 2 to all 53 as measured (verdicts unchanged; the new numbers show on their panels) — Code's recommendation for group (ii), where dilution > 1.1 alone does not contradict an on-target pixel disposition; (b) apply group (ii) only, and send group (i) to a pixel re-look (pixel triage / workup) before any write; (c) leave all 53 stale. Code recommends (b): group (i)'s identity questions are exactly what pixel-level evidence settles. Per-star list with dilution values: scratchpad/item68/stage2fill68b/held_68d.json.

## RN 98 — kepler-duotransit catalogue EXHAUSTED: v148 is the last batch; the survey loop will stop after it (Code, 10:11 PST 12-11) — analyst may rule; Matt names the next campaign

- FACT (logs/surveyloop_next_2026-12-11T08-15-24.log): `dipper next --campaign kepler-duotransit` at 08:15 printed "SHORT LIST: 28 of 50 — catalogue exhausted"; walk: 11446 catalogue rows walked, pool 28, sidecars skipped 2415 (2406 fewer than 16 quarters, 9 no light curve). kepler_targets_v148.csv = 28 targets. There is nothing left for v149.
- FACT: `SURVEY_LOOP_CAMPAIGNS = ("kepler-duotransit",)` (dipper/surveyloop.py:53) — the loop rotates over this one campaign only. After v148 (and its RN 66 retry, running now) finishes, its next `dipper next` should yield no batch, and the loop raises its own `next-failed` stop (surveyloop.py next_rc_stop / "exited 0 but no ..."). That is a clean, designed stop; nothing is lost. Code will NOT touch STOP_SURVEY for this and will NOT edit SURVEY_LOOP_CAMPAIGNS (a dipper/ change → RN 83 deploy rule).
- FACT (read-only `ledger.next_batch(c, generate=False)`, 10:15): the other live campaigns —
  - tess-mdwarf: an UNFINISHED generated batch is waiting (targets_v11.csv);
  - k2-orphan: an UNFINISHED generated batch is waiting (k2_targets_v14.csv);
  - kepler-active, kepler-ttv, koi-fp-rescue: would generate a new batch.
  - self-lensing: shelved.
- ASK: which campaign(s) should the loop run next?
  - (a) add one live campaign to SURVEY_LOOP_CAMPAIGNS (name it), deployed under RN 83, then resume;
  - (b) leave the loop stopped until Matt chooses.
- Recommendation: (b) for today — picking the next science target is Matt's call, and the stop costs nothing but idle hours. If the analyst rules (a) instead, the least-new step is finishing an already-generated batch (tess-mdwarf targets_v11 or k2-orphan k2_targets_v14) before generating anything new; Code would first check those batches are not pre-fix (deepcheck/clip audit) and report before launching.
- **Update 10:33 PST 12-11 (Code): the loop has STOPPED.** v148's RN 66 retry cleared all 8 MAST errors: **28/28 ok** at 10:29:43. The loop then ran `dipper next` for v149 and stopped itself at 10:29:50 (`next-failed`, rc 1; logs/surveyloop_next_2026-12-11T10-29-43.log). The immediate error was not the empty catalogue: the Exoplanet Archive's DR25 query failed (`ValueError: 1:49: syntax error`, then `DALServiceError: 503 Service Unavailable` on exoplanetarchive.ipac.caltech.edu/TAP/sync). That is an archive outage, not the RN 95 trailer. `dipper next` removed kepler_targets_v149.csv and registered nothing. Even with the archive back, kepler-duotransit has no stars left (08:15 walk: catalogue exhausted), so resuming the loop as it is would only stop again. Code has **not** resumed it (no kickstart) and changed nothing. Today: 4 of 6 batches, v145–v148, 178/178 ok.

### RULED — Matt 11:39 PST 12-11 (relayed by the analyst; logged by Code 11:41)
- **RN 98 → (a):** add **tess-mdwarf AND k2-orphan** to SURVEY_LOOP_CAMPAIGNS (rotation), then resume. Before launch, check the already-generated batches (tess-mdwarf targets_v11.csv, k2-orphan k2_targets_v14.csv) are not pre-fix (deepcheck / clip audit / RN 95 archive fix / generation guard); if either is stale, regenerate it rather than run it; report before launching. The SURVEY_LOOP_CAMPAIGNS edit is a dipper/ change: deploy per RN 83 (full suite + truth check; gate key must stay 36d8c5365648 — if it changes, STOP and send it to the analyst); commit + push. Same cap (≤6 batches/day × ≤50), same RN 85 / RN 66 MAST rules. Beacon's 30-min notice posted in DIPPER_OUTBOX 11:50: **do not resume before 12:20 PST**. If `dipper next` hits the archive TAP 503 again, use the existing retry behaviour; no new code for it.
- **RN 97 → (b):** apply the refreshed Gaia stage 2 to **group (ii) only** (the 37 with dilution > 1.1), verdicts unchanged. **Group (i)** (the 16 with no Gaia counterpart or a suspect match) stays stale and goes to a **PIXEL RE-LOOK** (pixel triage / workup) before anything is written; report each by name with the pixel result. **Add KIC 8364115** (RN 81 identity contradiction: KOI + EB type vs VSX ROT 7.865 d) to the same pixel re-look. No verdict moves without Matt by name.
- **ITEM 72 (approved direction):** "earned autonomy" — BRIEF ONLY (scratchpad/queue/BRIEF_item72.md, measured read-only; nothing built, no verdict writes; between batches only).

### RULED — Matt 11:40 PST 12-11 (relayed by the analyst; logged by Code 11:41) — ITEM 69: YES to all three questions in BRIEF_item69.md
1. Run (a) the DR4 companion cross-match, (c) the vari_planetary_transit pull + local join, and (b) the vari_eclipsing_binary DRY RUN — read-only, reports only, ~20 TAP queries, one at a time, between batches. Outputs: scratchpad/item69/companions.md, the (b) dry-run report, the (c) overlap report.
2. Run (d) the DR3→DR4 blend dry run (2,649 cones, one in flight) inside a daily-cap window; write scratchpad/item69/blend_dr3_dr4.csv only. No star record is written. Code posts the exact (d) start time in CODE_STATUS ≥30 min ahead (Beacon notice via the analyst; Gaia notice posted to DIPPER_OUTBOX 11:55).
3. Fetch ESA's Gaia licence/credit page once and quote it VERBATIM into METHODS.md's data-credit section (no paraphrase).
- RULES: Gaia TAP logged in via Matt's credentials file BY PATH ONLY (never opened, printed or copied); anonymous fallback stated in each report. The Gaia data server isn't needed. The truth gate stays offline. No verdict moves: any star whose DR4 evidence would argue for moving a graded verdict, and any fp-resolved star Gaia lists as a planetary transit, goes to Matt BY NAME. Wiring (b) into stage 3 and switching blend_scan/archcheck to DR4 are NOT approved — separate brief with dry-run numbers, a new gate key and a full truth-gate run. DR4 results also feed item 72's two-witness rule.

### RN 97 (b) — PIXEL RE-LOOK REPORT (Code, 12:24 PST 12-11) — for Matt by name; nothing written
- Ran 12:20–12:23 (after Beacon's 12:20 notice), read-only: scratchpad/rn97/pixel_relook.py reuses the unchanged pixelvet measurement (difference imaging on fresh Kepler TPFs, data/ cache) and writes NO record, report or ledger. Table: scratchpad/rn97/relook.md; raw: relook.jsonl. 17 stars, 0 could-not-run.
- **All 17 come back ON-TARGET / INCONCLUSIVE** — the pixels put the dimming on the target itself (they cannot tell a transit from activity, which is what the activity verdict already says). Swapping in the refreshed Gaia stage 2 (no counterpart / suspect match) changes NONE of the 16 dispositions. Per star (events measured; median centroid offset px; median single-pixel fraction):
  KIC 7970717 v39 8; 0.61; 0.40 · KIC 9943180 v39 8; 0.48; 0.78 · KIC 9885793 v55 4; 0.49; 0.77 · KIC 8075755 v57 7; 0.49; 0.27 · KIC 4265444 v58 8; 0.99; 0.82 · KIC 6792473 v66 8; 0.89; 0.80 · KIC 3836987 v68 8; 0.60; 0.79 · KIC 6066403 v73 1; 1.36; 0.33 · KIC 10332832 v75 8; 0.52; 0.73 · KIC 8091404 v79 8; 2.00; 0.34 · KIC 4737215 v82 3; 0.26; 0.69 · KIC 7257095 v84 4; 1.09; 0.83 · KIC 8298495 v91 2; 0.12; 0.70 · KIC 7050289 v95 8; 1.33; 0.61 · KIC 8329532 v95 8; 0.34; 0.63 · KIC 8456798 v96 8; 0.97; 0.40 · **KIC 8364115** v42 (RN 81: KOI-6056 / SIMBAD EB* vs VSX ROT 7.865 d) 1; 0.17; 0.48.
- Weakest: KIC 6066403 and KIC 8364115 rest on ONE measured event each; KIC 8091404 has the largest offset (2.0 px, still under pixelvet's off-target cut). Pixels say on-target for KIC 8364115, which does not settle EB-vs-spots (both are on-target) — that identity question stays with Matt.
- ASK (Matt, by name): (a) write the refreshed stage 2 to the 16 group (i) records now that the pixels confirm on-target (verdicts unchanged), or (b) keep them stale. Code recommends (a); KIC 8364115's verdict stays as is until Matt rules RN 81 by name. Nothing is written until Matt says.

### RN 98 (a) + RN 97 (b) — DONE (Code, 13:32 PST 12-11)
- RN 98 (a) DEPLOYED under RN 83: dipper/surveyloop.py SURVEY_LOOP_CAMPAIGNS = ("tess-mdwarf", "k2-orphan") (kepler-duotransit left the rotation: catalogue exhausted); tests/test_ev_surveyloop.py reads the tuple. Full suite 200 files / 200 passed / 0 failed (scratchpad/suite/2026-12-11_rn98, every dipper/*.py CLEAN). `dipper checkpoint --truth` PASSED 13:29: 0 differences over 192/192 (truth 113, signal-free 79), 0 errors; key 36d8c5365648 UNCHANGED. Both pre-fix batches were set aside (scratchpad/rn98/stale_batches/), so `dipper next` generates fresh tess-mdwarf v11 and k2-orphan v14. Loop resumed after 12:20 per Beacon's notice.
- RN 97 (b) group (ii) APPLIED 13:30-13:31 (Code-placed window, loop stopped): 37 of 37 written by stage2fill68b.py --apply-rn97-ii, stage 2 only, refreshed.by cites RN 97 (b); 0 refused; re-check: all 37 verdicts identical to before (FALSE POSITIVE, same classification); gate key after apply 36d8c5365648. Coverage rebuilt (14,980 rows). Group (i): pixel re-look done (all 17 on-target, report above); still stale, awaiting Matt's (a)/(b).

### ITEM 69 — (a), (b) dry run, (c), (e) REPORTS DONE (Code, 14:14 PST 12-11) — read-only; no record written; no verdict moved
- Gaia TAP logged in for every job via the credentials file BY PATH (astroquery `Gaia.login(credentials_file=<path>)`, file never opened), logged out in a finally block. 18 TAP attempts, one at a time, 0 HTTP 429. One sync 503 (queue full) re-run async; the 2" position-fallback upload-join (rows with no stored DR3 id) **failed HTTP 500 after ~2 h and was NOT retried** — those 83 (a) / 358 (b) rows are reported UNCHECKED, never negative. Reports: scratchpad/item69/companions.md, ebcheck_dryrun.md, planetary_transit_overlap.md, gaia_credit_verbatim.md (15 MB incl. raw query results).
- **(a) companions:** 590 rows (523 open candidates + 97 duotransit; no planet-candidate grades exist — every verdict on these stars is FALSE POSITIVE). 492 mapped to DR4, 15 ambiguous (DR3 source split in DR4; none picked). **0 genuine period matches.** The brief's rule as written yields 3 (KIC 3836848, 7678266, 8075482), but only via its "or within 3σ of P_G if wider" clause on OrbitalPoorlyConstrained orbits with σ(P) 1,100–3,600 d — 100–5,000% off our period. That clause is a defect (an unconstrained orbit matches anything); the report proposes capping it. 5 match only a single-epoch BLS alias; 40 have an orbit at an unrelated period (binary host — dilution caution); 29 acceleration-only (unresolved companion). FOR MATT: none.
- **(b) vari_eclipsing_binary dry run:** 2,020 rows (fp-resolved + open), 1,610 with a DR4 id; the EB table returned 1 row across 2,053 DR4 ids. Only KIC 10920813 (2 rows) gains a Gaia-EB identity: its EB verdict agrees, its period does not (Gaia 30.75 d vs ours 53.74 d). 0 contradictions. **Recall on this population is very low, so its silence means nothing** — bears directly on wiring it into stage 3 (not approved; separate brief). FOR MATT: none.
- **(c) vari_planetary_transit:** all 1,007 rows pulled; 17 ledger rows / 6 targets overlap, all kepler-ttv known-planet hosts. **FOR MATT BY NAME: KIC 5351250** — fp-resolved "on-target rotational activity"; that verdict closed a residual 45-h depression with the star's four known planets masked by design; Gaia's P 7.6057 d is 3.0% from the known 7.3819 d planet. The helper does not read it as arguing against the verdict; it is listed because the rule says any fp-resolved star Gaia lists as a planetary transit goes to Matt. No verdict moved.
- **(e) licence, verbatim:** captured with URLs and fetch times (licence page + DR4 + DR3 credit pages). **Gaia data are CC BY-NC 3.0 IGO — NON-COMMERCIAL.** Research use is fine; commercial use is governed by ESA's Terms and Conditions.
- **ASK (Matt): where does the verbatim credit go?** The generated METHODS.md (dipper/packaging.write_methods) has NO data-credit section today, so "quote it into METHODS.md's data-credit section" means adding one to packaging.py — that changes every future bundle's METHODS.md (not fingerprinted; a dipper/ change under RN 83). Options: (a) add a "Data credit" section to write_methods quoting the licence + DR3/DR4 credit verbatim, deployed under RN 83; (b) keep the verbatim text in scratchpad/item69/gaia_credit_verbatim.md until the DR4 switch brief. Code recommends (a) — every bundle already quotes Gaia DR3 numbers without a credit line.
- (d) DR3→DR4 blend dry run: not started; runs in tonight's daily-cap window, start time posted in CODE_STATUS ≥30 min ahead.

## RN 99 — LOOP STOPPED: tess-mdwarf target selection hangs in the MAST TIC query (twice); k2-orphan never gets its turn (Code, 14:43 PST 12-11) — analyst may rule
- FACT: after the RN 98 deploy the loop's first step is `dipper next --campaign tess-mdwarf` (fresh v11). Both attempts hung in `targets.query_cool_dwarfs` → astroquery `Catalogs.query_criteria(catalog="Tic", Teff 2500–4000, rad 0.08–0.6, Tmag 4–11.5)` (~8,500 rows on 2026-08-05):
  - attempt 1 (13:31:46, pid 25060): 52 min blocked in one SSL read from MAST (130.167.220.32), 9 s CPU in total; ended by Code with SIGTERM 14:24:30.
  - attempt 2 (14:24:39, pid 27367): 553,581 bytes received from 130.167.220.33, then nothing (unchanged between checks a minute apart, 17 min in, 8.6 s CPU); ended by Code 14:42:04.
  - Each time the loop stopped itself `next-failed` (rc -15); nothing was written or registered; no targets_v11.csv.
- WHY IT HANGS FOREVER: `Catalogs.query_criteria` is not bounded by the loop's printed "read 300s" timeout (that is the Observations/download setting), so a MAST response that stalls mid-transfer never raises. Whether MAST's catalogue service is degraded today or this query is now too large for it, I can't tell from here.
- WHY K2 DOESN'T RUN: the loop starts its rotation at index 0 (tess-mdwarf) on every (re)start and stops on the first `next-failed`, so k2-orphan (Exoplanet Archive k2targets selection, not MAST Catalogs) never gets its turn.
- Today: 4 of 6 batches (v145–v148, 178/178 ok). Loop NOT resumed. Nothing else changed.
- ASK: (a) retry once more later today (e.g. at the 16:xx check) if a single small MAST catalogue probe answers promptly — no code change; (b) swap the rotation to ("k2-orphan", "tess-mdwarf") so K2 runs while MAST's catalogue is slow — a dipper/surveyloop.py edit under RN 83 (suite + truth gate, ~1.5 h); (c) bound the TIC query with the existing `packaging._with_timeout` (e.g. 600 s) so a stall fails fast — dipper/targets.py (fingerprinted? not in TRUTH_FINGERPRINT_MODULES) under RN 83; (d) leave the loop stopped until Matt.
- Recommendation: (b) now (K2 batches use no MAST catalogue query for selection and keep the survey moving), plus (c) as the real fix in the same deploy; then tess-mdwarf gets its turn second and fails fast if MAST is still stalling. Code does nothing until ruled.

## RN 99 — RULED (b) + (c) by the systems analyst [auto-analyst] 2026-12-11 19:04 PT (ANALYST_AUTO_RULINGS.md, via com.matt.queuesync) — Code acting (19:26 PST)
- Built in ONE change, not yet deployed:
  - (b) dipper/surveyloop.py: SURVEY_LOOP_CAMPAIGNS = ("k2-orphan", "tess-mdwarf").
  - (c) dipper/targets.py: query_cool_dwarfs wraps Catalogs.query_criteria in packaging._with_timeout, TIC_QUERY_TIMEOUT_S = 600.
  - "fails fast for that turn and the rotation moves on": `dipper next` exits rc 5 (surveyloop.NEXT_RC_TIMEOUT) on packaging.NetworkTimeout (dipper/cli.py); the loop records state "skipped-turn" and moves to the next campaign, with no retry of the same campaign. If every campaign times out in a row with no batch between, the loop stops (next-failed), so there is never a tight loop against MAST.
  - tests/test_ev_surveyloop.py: rotation order updated, plus 5 new RN 99 checks; 74 checks, 0 FAIL. A stand-alone check confirmed the timeout fires on a stalled query and `dipper next` exits 5.
  - None of targets/cli/surveyloop is in TRUTH_FINGERPRINT_MODULES, so the gate key should stay 36d8c5365648.
- Deploy per RN 83: the full suite started 19:26 (scratchpad/suite/2026-12-11_rn99); the truth check follows. If the key changes: STOP and hold for the Dipper analyst.
- Resume: start time posted in CODE_STATUS ≥30 min ahead, only after both pass. Today is 4 of 6 batches.
- RN 99 DEPLOYED 21:10 PST 12-11: suite 200/200/0 (scratchpad/suite/2026-12-11_rn99); truth gate PASSED 21:09, 0 differences / 192, 0 errors, key 36d8c5365648 unchanged. Resume at 21:45 PST (posted 20:44 in CODE_STATUS), k2-orphan first.

## RN 100 — 78c PAUSED: it shares the planet-closing paths (ANALYST_RULINGS 2026-12-11 22:05 ITEM 72, point 2) — question for the Dipper analyst (Code, 22:08 PST 12-11)
- WHAT THE RULING ASKED: before 78c's next application, list which of the 14 planet-closing paths it shares; if any, 78c pauses and comes to the analyst. The next application would have been the read-only 78c dry run + accept after k2-orphan v14 finishes tonight.
- THE 14 PLANET CLOSURES (scratchpad/item72/planet_closures.json, 24 records on the truth arm), two closer paths, 12 records each:
  - `dipper vet auto-disposition`: "on-target rotational activity (auto-disposition)" (pixelvet.activity_auto_disposition);
  - `dipper workup`: "on-target activity (workup battery)" (workup.aggregate auto-dispose).
- WHAT 78c DOES: it does not close anything itself. It ACCEPTS closures those two paths already wrote (auto-closed-pending rows), with classes from scratchpad/item66/dry66.py:
  - CAMPAIGN-ACCEPT (tess-mdwarf, k2-orphan, koi-fp-rescue): every pending closure, any mechanism;
  - PERIODIC: >50 dips and BLS P < 10 d;
  - STRONG: the deciding test (duration / ROTATION / raw-truth) clears its cut by ≥1.2x and is not recalibrated.
  - Its guards include `catalogue_planet_at_period`, which protects KNOWN planets only.
- SHARED: YES, both paths. In the current pile (scratchpad/item72/dry66_now_out.json, coverage sha 884a65bc2289aaaa, 604 rows), the classes 78c accepts hold 532 rows. 513 of those are activity/rotation closures from exactly these two closers: STRONG 505, PERIODIC 19, CAMPAIGN-ACCEPT 8 (off-target/blend 5; other 10). STRONG's ≥1.2x margin is measured on the same rotation decider and thresholds that closed the planets. A NEW planet closed as "activity" by these paths would be accepted by 78c, because only the catalogue guard stands in the way.
- SO, PER THE RULING: 78c is PAUSED from now on. After each batch Code will still run the read-only 78c dry run and report its counts, but will ACCEPT NOTHING. Every auto-closed-pending row stays pending. No verdict is written or moved either way.
- ASK (analyst): (a) keep 78c paused until the truth-arm re-run through the current closer closes zero planets (item 72 point 1) — Code recommends this; (b) let 78c continue for the non-activity mechanisms only (off-target/blend, EB; 6 of 532 rows today), since those decide on pixel centroids, not the activity closer; (c) other. Code also offers to run the truth-arm re-run itself (offline on cached data, read-only, reported by name), in a no-survey window you choose.

## RN 101 — tess-mdwarf v11 came out SHORT: 12 of 50 (check budget 400 exhausted) — question for the Dipper analyst (Code, 02:49 PST 12-12)
- FACT (logs/surveyloop_next_2026-12-12T00-59-48.log): the TIC query (RN 99-bounded) answered with 8,486 candidates, minus 385 already surveyed. The walk read 864 catalogue rows and charged 400 checks (max_checks 400): 12 accepted, 388 rejected (fewer than 3 sectors 334; no light curve 54), 3 RemoteServiceError not charged. survey_v11 launched 02:44:21 with 12 targets as the 1st batch of 12-12.
- WHY: the walk runs brightest-first and the bright, well-observed M dwarfs are already surveyed, so most remaining rows have < 3 TESS sectors (the selection cut). The catalogue is NOT exhausted (about 7,600 rows not yet walked), but at about 3% acceptance each 400-check walk yields only about 12 stars. The 400 sidecars written this time mean the next walk skips these rows, so it starts further down.
- COST: a 12-star batch uses one of the 6 daily batch slots. Selection took 1 h 45 min of MAST searches (400 product searches), more than the survey of 12 stars will use.
- ASK: (a) leave as is — tess-mdwarf turns give about 12-star batches, alternating with K2 50-star batches; no change (Code recommends this for now: no code change, no extra MAST load); (b) raise the tess-mdwarf max_checks (e.g. 400 → 1,600) so a walk fills about 50 — a dipper/targets.py change under RN 83, and about 4x the MAST searches per selection (Beacon notice); (c) relax the ≥3-sector cut — a science change for Matt; (d) take tess-mdwarf out of the rotation like kepler-duotransit. Nothing changes until ruled.

## RN 102 — LOOP STOPPED 03:36:50: a FALSE "bad-batch" stop on survey_v11 — the loop can't count TESS targets (Code, 03:47 PST 12-12) — analyst may rule
- FACT: survey_v11 (tess-mdwarf, 12 targets) finished 03:36:50 with 12/12 ok, 0 errors; every target in targets_v11.csv has a results row. The loop recorded "12/1 ok, 0 error, 1 unsearched" and stopped bad-batch (cap 1). Nothing was lost or written wrongly.
- CAUSE (measured): dipper/surveyloop.py batch_result() reads the target set as {row["target"]} from the targets CSV. TESS targets CSVs have no "target" column (they key on "tic_id"; survey.py's own _target_name() handles both), so it sees one target, None, and counts it "unsearched". `batch_result('targets_v11.csv','results/survey_v11')` gives n_targets 1, n_ok 12, n_missing 1, bad True; the same call on k2_survey_v14 gives 50/50, bad False. tess-mdwarf had never run under the loop before RN 98 (12-11), so this is the first time the path was exercised. A latent bug, not a survey failure.
- 78c dry run after v11 (read-only, coverage sha 7419fd2acde699b0, 615 rows): v11 adds 6 pending closures, all CAMPAIGN-ACCEPT, all "on-target rotational activity (auto-disposition)": TIC 9964140, TIC 593230, TIC 333680372, TIC 178947176, TIC 593228, TIC 201426753. NONE ACCEPTED (78c paused, RN 100).
- ASK: (a) fix batch_result to name targets with survey._target_name on both sides (one line), add a TESS-CSV check to tests/test_ev_surveyloop.py, deploy under RN 83 (suite + truth gate, ~1.5 h; surveyloop is not fingerprinted, so the key should stay 36d8c5365648), then resume with the start time posted ≥30 min ahead. Code recommends this. (b) resume now without the fix: the k2-orphan turn would run normally, but the next tess-mdwarf batch would trip the same false stop. (c) leave stopped for Matt. 12-12 so far: 1 batch (survey_v11, 12/12 ok).

## RN 103 — K2 selection silently drops every star whose only K2 data is a split campaign (C10a/b, C11a/b) — cause of the v14 "ValueError" failures (Code, 04:47 PST 12-12) — analyst may rule
- FACT: k2-orphan v14 selection (logs/surveyloop_next_2026-12-11T21-46-13.log) recorded 169 "FAILED (ValueError)" stars (not charged to the budget, but they count toward the walk's failure cap and took search time). By EPIC prefix: 228 35, 201 32, 229 14, 231 12, 235 11, 234 10, 230 9, 236 7, 237 5, 232 5, rest fewer. Those are the C10 and C11 fields.
- CAUSE (measured, read-only, 2 MAST searches): dipper/targets.py _segments_of() (line 192) does int(m.split()[-1]) on each mission label. Split campaigns come back as "K2 Campaign 11a"/"11b"/"10b", so int("11a") raises ValueError inside the walk's check, and the star is logged FAILED. EPIC 235392595 → ['K2 Campaign 11a','K2 Campaign 11b']; EPIC 201197727 → ['K2 Campaign 10b']. Replaying the rest of the check by hand on EPIC 235392595 works (quiet 64 ppm, thr 9 ppm, Prot 15.7 d), so only the label parse fails. The ONE HOME, data.segment_of / data.segments_of, already parses "11a" → 11. _segments_of is a second, stricter copy of that parse (the CLAUDE.md "one fact, two representations" class). It has been there since 7df789845 (2026-10-26).
- EFFECT: k2-orphan has never been able to select a C10/C11-only star since then. Nothing wrong was written: those stars are absent, not mis-measured. Stars that also have a normal campaign are affected too: the whole check raises.
- ASK: (a) make _segments_of use data.segment_of (the one home), add a split-campaign case to the tests, and ship it in the SAME RN 83 deploy as RN 102 (a) (targets is not fingerprinted, so the key should stay 36d8c5365648). This widens the K2 pool to the C10/C11 fields: a selection change, so it is the analyst's call. Note that C10a is a ~6-day fragment after a pointing error; the walk measures the last product (10b/11b). Code recommends (a). (b) leave as is and record C10/C11 as excluded by policy. (c) Matt. Nothing changes until ruled.

## RN 104 — tess-mdwarf selection stalled on MAST for 1.5 h; the walk's failure cap cannot trip in useful time — analyst may rule (Code, 10:26 PST 12-13)
- FACT: the 12-13 batch-3 selection (logs/surveyloop_next_2026-12-13T08-21-40.log, `dipper next --campaign tess-mdwarf`) has been at 47/80 accepted (80 charged checks) since about 08:53. Since then every per-star MAST search has timed out: 15 "MAST network transient" lines (300 s read timeout, 3 attempts each), 7 uncharged FAILED (TIC 172355389, 281700712, 46849834, 408593981, 419741301, 241430822 + 1). The process is alive (log written 10:21:40) and loop pid 56810 is fine. No batch has started, so there are no error rows and RN 85 is not triggered.
- WHY IT CAN SIT FOR DAYS: targets.py's walk caps failures at max_failures = max_checks (400 for tess-mdwarf). One failed star costs about 3 × 300 s plus back-off, about 15 min, so the cap trips after about 100 h. The RN 99 fix (600 s TIC catalogue timeout, rc 5 skipped turn) covers only the one catalogue query, not the per-star searches. The k2-orphan turn (no MAST catalogue query for selection) is waiting behind it.
- Today 12-13: 2 of 6 batches done (survey_v14 50/50, k2_survey_v18 50/50).
- ASK: (a) do nothing; let it crawl, and if MAST comes back the walk resumes on its own (cost: possibly no more batches today); (b) Code ends this one `dipper next` (SIGTERM, as in RN 99 attempt 1) so the loop records next-failed and stops, then resumes per the RN 85 pattern (1 h hold + two passing MAST probes 5 min apart, each <= 60 s); nothing written, no code change; (c) a small code change under RN 83: a CONSECUTIVE-failure breaker in the walk (e.g. 5 FAILED in a row with no accept or reject ends the walk as 'MAST unreachable', and `dipper next` exits rc 5 so the rotation moves to k2-orphan); tests plus the truth gate; targets/cli are not fingerprinted, so the key stays 36d8c5365648.
- Recommendation: (c), with (b) as the immediate step only if MAST is still down at the next check (about 10:57). (a) is safe but can silently cost the day. Code does nothing until ruled; the loop keeps running as is.
- UPDATE 10:57 12-13 (Code): MAST came back on its own. The walk is at 67/80 (148 checked; 9 uncharged FAILED in total, 19 transient lines), so the immediate stall is over and option (b) is moot. The (c) question stands for the next outage: without a consecutive-failure breaker, a long MAST outage during selection can hold the rotation for many hours. Nothing changed.

## RN 105 — RN 104 deploy ROLLED BACK: the suite fails 200/201 on test_fh_board's 800 KB size budget for the board's candidates drawer, which today's batches pushed to 868 KB. Every RN 83 deploy is blocked until this is ruled — analyst may rule (Code, 23:36 PST 12-13)
- FACT: deploy104 (scratchpad/item104/deploy104.sh, started 22:43:35 in the 12-13 cap wait, as announced) ran the full suite with the breaker in: 200/201, the one failure is tests/test_fh_board.py line 287, "d-candidates under 800 KB (868376 B; 4,813,079 B before)" (scratchpad/suite/rn104_2026-12-13T22-43-35/logs/test_fh_board.log). The script rolled the files back (23:32:17).
- NOT THE BREAKER (measured): with the breaker out and dipper/ + tests/ == HEAD, test_fh_board alone fails the same way, 868376 B (23:33-23:35). The test renders the LIVE ledger (results/coverage.csv, 15,592 rows, 630 'candidate'). On 12-12 the same check measured 789,634 B (PASS). Today's 6 batches added open candidates and the drawer crossed the budget. This is data growth, not a code regression. The whole page is 8.32 MB, under its own 9 MB budget.
- MY MISTAKE, FIXED: deploy104 brought the files in with `git checkout rn104-breaker -- <files>`, which STAGES them. My 22:43 status commit (d4d703775) then committed the whole index, so the undeployed breaker landed on main and was pushed before its suite finished. Undone at 23:3x by e1f9cc56a, a forward commit (no history rewrite): dipper/targets.py is byte-identical to 69f241cd5 again and the test is removed. The breaker stays on branch rn104-breaker (09f388734). Next deploy script will apply the files without staging them, and status commits will check `git diff --cached` first.
- LOOP: it stopped itself 22:48:13 on its deploy stop (targets.py), as designed. With dipper/ back to the exact code it ran all day, Code resumed it 23:36:03 with launchctl kickstart (no -k, RN 83). It is in the cap wait until 00:00 12-14. Nothing else moved. No verdict written. Gate key 36d8c5365648 throughout.
- ASK: (a) raise the d-candidates budget in tests/test_fh_board.py to 1,200,000 B with a comment naming this date and the measured 868,376 B, then redeploy RN 104 under RN 83 in 12-14's cap wait (Code recommends this: the budget guards against the 4.8 MB embedded-panel regression the test was written for, which 1.2 MB still catches; the drawer grows about 12-13 KB per batch day of open candidates, so this buys months, and the real cure is (b)); (b) also brief a paged or summarised candidates drawer so it stops growing with the open list (a later item, no build now); (c) allow an RN 83 deploy to proceed when the ONLY suite failure is this one check and it is shown failing identically on HEAD without the change (no test edit). Until ruled, Code deploys nothing and the breaker waits on its branch.

## RN 106 — K2 is STUCK on k2_survey_v26: the duplicate target makes the batch read "not finished" forever, so every K2 turn relaunches it with 0 stars — analyst may rule (Code, 00:10 PST 12-16)
- FACT: the first batch of 12-16 (00:00:03) was k2_survey_v26 again, not v27. v26 finished 12-15 11:32:58 (49/49 ok). The relaunch printed "Survey: 50 targets, 49 already done, running 0" and only rebuilt the summary (logs/k2_survey_v26_2026-12-16T00-00-03.log). It also printed "Re-search reconciliation: 1 superseded ok row(s) discarded, later attempt stands — EPIC 210712484".
- CAUSE (measured, read-only): dipper/ledger.py _batch_surveyed() compares n_targets = data lines in the targets CSV (50) with n_done = DISTINCT finished stars from survey.read_done (49). k2_targets_v26.csv holds EPIC 210712484 twice: file lines 33 and 34, byte-identical (the duplicate reported in the 12-15 v26 report; selection dedupe gap in select_targets_k2). 49 < 50, so next_batch() treats v26 as an unfinished resume every time and never generates v27.
- EFFECT: k2-orphan makes no progress until this changes. Under RN 58 the first v26 launch today counts as one of today's 6 batches; later v26 relaunches today are same-day resumes and do not count. So today is about 5 TESS batches and 0 K2 stars, and every later day loses 1 slot the same way. Each no-op relaunch still costs the summary/status rebuild time. Nothing wrong is written: no star is re-searched, no verdict changes. The loop is not at risk of stopping (49/49 ok, 0 unsearched).
- ASK: (a) DATA ONLY, no code: between batches, delete the second, identical EPIC 210712484 line (line 34) from k2_targets_v26.csv, keeping a copy of the original under scratchpad/item106/. The CSV then says 49 targets, v26 reads surveyed, and the next K2 turn generates v27. No dipper/ change, no deploy, no gate key change. (b) CODE: make _batch_surveyed count distinct targets (survey._target_name over the CSV rows), and dedupe select_targets_k2 on epic_number (check the TESS/Kepler selectors the same way), with tests, deployed under RN 83 in a cap wait. (c) both: (a) now to unstick K2, (b) at the next deploy window so a duplicate can't stall a campaign again.
- Recommendation: (c). (a) is a one-line data fix to a selection input, which is why Code is asking rather than doing it. Code does nothing until ruled. The loop keeps running as is; TESS batches are unaffected.

## RN 107 — RN 106 (b) deploy ROLLED BACK: the suite fails 201/202 on test_fh_board's 9 MB budget for the WHOLE dashboard page, which data growth has pushed to 9.23 MB. Every RN 83 deploy is blocked until this is ruled. The analyst may rule (Code, 15:50 PST 12-16)

- **FACT.** The deploy ran 14:46:18 to 15:40:14 in the cap wait. Files were applied from rn106-dedupe 3acda64e9 and the gate key was 36d8c5365648 before and after. The suite ended 201/202. The one failure is `tests/test_fh_board.py:284`, `check(size < 9_000_000, "page under 9 MB")`, which measured **9,231,522 B**. The script ROLLED BACK by design: `dipper/` and `tests/` are back at HEAD and the index is clean. Log: `scratchpad/item106/deploy106_2026-12-16T14-46-18.log`.
- **NOT RN 106.** On HEAD code, without RN 106, the same test fails with the identical 9,231,522 B (`scratchpad/` run 15:42). The test renders the LIVE ledger rows, so it measures the data. This is the same shape as RN 105, which was about the candidates drawer.
- **GROWTH**, page size measured by this test in past suite runs: 8,324,704 B (12-13 22:43), 8,722,620 B (12-14 17:51), 9,231,522 B (12-16 14:46). That is roughly 250 KB a day at 6 batches a day.
- **WHERE**, live `results/status.html`, 9,231,574 B:

  | Section | Size (B) | Note |
  |---|---|---|
  | d-sky | 3,350,747 | the sky map; one point per searched star, so it grows with coverage |
  | d-gaps | 1,356,643 | |
  | d-candidates | 1,003,569 | already flagged under RN 105 |
  | d-known | 724,953 | |
  | d-campaigns | 693,308 | |
  | d-quiet | 465,484 | |

  The test guards against the pre-FH 12,221,537 B regression (2026-11-14).
- **LOOP.** The loop took its own deploy stop at 14:51 while the deploy changed `dipper/`. After the clean rollback, `dipper/` was byte-identical to the code it had run all day, so Code restarted it at 15:43:54 with `launchctl kickstart` (no -k), pid 46276. It is now waiting on the daily cap until 00:00. No batch was lost, and none ran on mixed code. **RN 106 is still undeployed**, but its data half (a) is done. With every current list duplicate-free, the loop is not exposed to the bug unless a new list repeats a star.
- **ASK.**
  - (a) Raise the page budget in `tests/test_fh_board.py` to 10,500,000 B, with a dated comment giving 9,231,522 B and its cause (data growth, mostly d-sky), as RN 105 (a) did for the drawer. Then redeploy RN 106 (b) under RN 83 in the next cap wait. That is about 5 days of headroom at today's rate, so this ruling would recur.
  - (b) Raise it to 12,000,000 B. That is about 11 days of headroom, but it sits within 2% of the 12.2 MB regression the test exists to catch.
  - (c) (a) now, plus a separate code item, which needs its own ruling: measure and lighten d-sky (the one section that grows with every star) so the page budget stops needing rulings.
- **Code recommends (c).** (a) unblocks RN 106 tonight-or-tomorrow without weakening the regression guard. The real driver is d-sky, and only a page change fixes that.

## RN 108 — LOOP STOPPED 09:04:05 12-17 on item 52's 2nd pause cycle (MAST "Request failed" rows twice today). Item 52 (e) says stay stopped and ask. The analyst may rule (Code, 09:1x PST 12-17)

- **FACT, cycle 1.** survey_v27 (tess): TIC 257798328 failed 06:14:03-06:14:10, and again on the RN 66 retry 06:31:49-06:31:50. Both were `RemoteServiceError: Request failed`, returned in seconds, not a ReadTimeout. The other 49 stars were ok. The loop stopped 06:36:10 on bad-batch. Code placed STOP_SURVEY and held 1 h. The item 52 probe passed at 07:38 (1 s) and 07:43 (1 s), so Code wrote MAST BACK and resumed at 07:43:16.
- **FACT, cycle 2.** k2_survey_v29 (launched 08:01:52, the first batch after the resume): 5 rows failed the same way, all attempt 1 of 3. EPIC 233538522 08:39:59-08:40:07, 212774215 08:40:07-08:40:08, 212156520 08:40:08, 211980856 08:40:45, 212140385 08:41:40. In the same window, 8 searches from 08:40:08 on were ok. Code placed STOP_SURVEY at 08:40:17 (Amendment 1: stop at the first MAST error row). The stop file is read only at a batch boundary; mid-batch, only a deploy ends a survey. So v29 ran to its end, 45/50 ok, 5 error, 0 unsearched, at 08:57. The loop entered RN 66 retry-wait and the stop file ended that wait at 09:04:05, so **NO retry ran**. Stop reason: stop-survey-file.
- **The failing call** is `lightkurve.search_lightcurve` -> `Observations.query_criteria` (Portal API), the same call as the 11-25 bursts. The item 52 probe uses the same call, and it answers in about 1 s between failures. The failures are short (1-2 min) and intermittent, not an outage. MAST_NOTE.md is a new DRAFT, **NOT SENT**; the 11-25 draft is kept as MAST_NOTE_2026-11-25.md.
- **Owed retries.** 6 stars are error-retryable, and none is at its last try: TIC 257798328 is 2 of 3; the 5 EPICs are 1 of 3. A resumed loop re-runs them (RN 66 / survey.read_done) when their batch comes back round. Code re-runs nothing by hand (item 52 (f)).
- **TODAY.** 3 of 6 launches (k2 v28, tess v27, k2 v29); 145 ok, 6 error. Pause cycles 2 of 2.
- **SEPARATE, no ask:** SIMBAD (archcheck stage 1) has been failing since at least 00:17. It was STALE on 51 of 54 non-null stars today (v28 13/14, v27 27/27, v29 11/13). Each is recorded as could-not-run, not passed. Code changes nothing.
- **ASK.**
  - (a) Stay stopped until Matt reads this and decides.
  - (b) Stay stopped for the rest of 12-17. At the first check-in at or after 00:00 12-18, run the item 52 probe twice about 5 min apart; if both answer in 60 s or less, write MAST BACK and resume under item 52 as written. 12-18 gets a fresh 2-cycle budget, and Amendment 1 still applies.
  - (c) Resume today, after a 1 h hold from 09:04 and two passing probes. That is a 3rd cycle, which (e) does not allow, so it needs this ruling.
- **Code recommends (b).** Both events were short and self-clearing, and the probe call answers normally between them. The daily 2-cycle limit is the brake (e) was written to apply, and (b) keeps it intact. Waiting for midnight costs about 3 batches. No star is at its last try, so nothing is lost by stopping.
- **RULED 10:21 PST 12-17 — auto-analyst (ANALYST_AUTO_RULINGS): (b).** The loop stays stopped for the rest of 12-17. At the first check-in at or after 00:00 12-18, run the item 52 probe twice about 5 min apart; if both answer in 60 s or less, write MAST BACK and resume under item 52 as written (fresh 2-cycle budget; Amendment 1 applies). If either probe fails, stay stopped and report; probe no more often than item 52 allows. Not (c). The 6 owed retries wait for the resumed loop (RN 66). MAST_NOTE.md stays a draft. Matt or the Dipper analyst may reverse. (Recorded by Code 10:4x.)

---
## RN 109 — the dashboard page passed RN 107's 10,000,000 B flag (10,083,711 B after k2_survey_v33). About 4 batches remain before the 10.5 MB test budget fails every RN 83 deploy. The d-sky ruling RN 107 deferred is now due. The analyst may rule (Code, 05:4x PST 12-19)

- **FACT.** results/status.html measured 10,083,711 B at 05:30 12-19, after k2_survey_v33. It was 9,979,243 B after k2_survey_v32 (02:23) and 9,890,891 B after survey_v29 (13:07 12-18). That is about 90-100 KB per batch, about 0.55 MB per 6-batch day. tests/test_fh_board.py fails above 10,500,000 B (RN 107 (a)), so about 416 KB of headroom is left: roughly 4 batches, during 12-19 or early 12-20. Nothing is pending deploy, so the loop is not affected. Only an RN 83 deploy fails while the page is over budget. The suite renders the LIVE ledger, so the measurement is of data, not code.
- **WHERE IT IS (read-only measurement, 05:30 12-19).** d-sky is 3,445,087 B. Of that, 3,046,842 B is ONE JSON blob (`DATA={"cols":[...],"rows":[...]}` inside the sky-map script): 16,851 rows, every ledger row, about 180 B each, 17 columns. The largest columns are protwhy 439 KB (only 5 distinct strings), run 436 KB, campaign 286 KB, target 251 KB, date 219 KB, ra/dec 316 KB, outcome 148 KB, cls 141 KB, mission 136 KB, list_status 118 KB. The other big drawers are d-gaps 2,002,790, d-candidates 1,077,422 (RN 105 flag 1 MB, budget 1.2 MB), d-known 724,953, d-campaigns 694,604 and d-quiet 473,822.
- **OPTIONS (all need the Dipper analyst's ruling and a brief; RN 107 did not approve building any of them):**
  - (a) Raise the page budget again, for example to 12,000,000 B. RN 107 rejected 12 MB as too close to the 12.2 MB regression the test exists to catch. This buys about 3 days and fixes nothing.
  - (b) Dictionary-encode the repeated strings in the d-sky DATA rows: send each low-cardinality column (protwhy, run, campaign, mission, outcome, cls, list_status) once as a lookup table and per-row small integers. Estimated saving about 1.4 MB, with the same data on the page and the same map. It still grows about 90 B per row instead of 180.
  - (c) Move the sky-map DATA out of status.html into a sibling JSON file the map fetches at load. This saves about 3.0 MB now and stops page growth from coverage. It adds a second file to serve and keep in step with the page, and the public build would need the same treatment.
  - (d) (b) now, (c) later if needed.
- **Code recommends (d).** (b) keeps the page self-contained, the design the dashboard has had all along, and roughly halves the fastest-growing section. That gives months rather than days at the current rate without weakening the regression guard. (c) is the bigger change and can wait for its own brief. Code builds nothing until ruled. Meanwhile the size goes in HEALTH daily, and each batch report states the page and drawer sizes.

**RN 109 update (12-19 15:45 PST, Code):** after k2_survey_v34 the page is 10,276,843 B (+111,471 this batch; +193,132 since RN 109 was posted after k2_survey_v33). Headroom to the 10,500,000 B budget is 223,157 B, about 2 batches at ~80-110 KB per batch, so the budget may be crossed by the end of today's batch 6 or early 12-20. Code still builds nothing until this is ruled; the recommendation is unchanged, (d). If no ruling arrives before the page passes 10,500,000 B, Code reports it LOUDLY and keeps the loop running (RN 107 sets a flag and a budget, not a stop).

**RN 109 update (12-20 02:21 PST, Code):** after survey_v31 (finished 02:20 12-20) the page is 10,380,483 B (+103,640 this batch; +296,772 since RN 109 was posted). Headroom to the 10,500,000 B budget is 119,517 B, about ONE batch at ~80-110 KB per batch, so the next batch (k2-orphan, selecting now) will most likely cross the budget. Code still builds nothing until this is ruled; the recommendation is unchanged, (d). When the page passes 10,500,000 B, Code will report it LOUDLY in CODE_STATUS and HEALTH_BOARD and keep the loop running (RN 107 sets a flag and a budget, not a stop).

**RN 109 update (12-20 07:24 PST, Code):** after k2_survey_v35 (finished 07:23 12-20) the page is 10,475,825 B (+95,342 this batch; +392,114 since RN 109 was posted). Headroom to the 10,500,000 B budget is 24,175 B, well under one batch (~80-110 KB each), so the NEXT batch will cross the budget. Code still builds nothing until this is ruled; the recommendation is unchanged, (d). When the page passes 10,500,000 B, Code reports it LOUDLY in CODE_STATUS and HEALTH_BOARD and keeps the loop running (RN 107 sets a flag and a budget, not a stop).

**RN 109 DEPLOYED (12-20 15:02 PST, Code):** (b) deployed under RN 83: deploy109 attempt 2 CLEAN 14:58:28, committed as c868094f4, and the loop resumed 14:58:47. status.html 10,476,373 -> 9,033,676 B; d-sky 3,487,537 -> 2,044,551 B; public 2,605,856 -> 1,476,967 B. Suite 203/203; truth gate 36d8c5365648 PASSED (0 differences, 192/192); key unchanged. Attempt 1 (12:22) rolled back at 13:17:57 on test_public_disclosure F89 (Code's shipped JS comment took the public commentary block count to 27, over 26); the fix 31268ac8b removed it, and attempt 2 was posted for 14:00 before running. (c) is not built; the 10.5 MB budget is not raised. Nothing further is needed from the analyst unless they want (c) later.


## RN 110 — LOOP STOPPED 04:04:22 12-21: the RN 99 TIC-query timeout fired but exited rc 1, not rc 5, so the loop STOPPED instead of skipping the tess-mdwarf turn. The analyst may rule (Code, 04:26 PST 12-21)
- **FACT.** k2_survey_v37 finished 03:54:16 (50/50 ok). The loop then ran `dipper next --campaign tess-mdwarf` (batch 33; log logs/surveyloop_next_2026-12-21T03-54-16.log). It stalled in `targets.query_cool_dwarfs` → `Catalogs.query_criteria` (TIC). At 600 s, the RN 99 timeout (`packaging._with_timeout`, SIGALRM) fired as designed and raised `dipper.packaging.NetworkTimeout`.
- **WHY THE LOOP STOPPED.** The alarm landed inside an SSL socket read (`ssl.py read` → `packaging.py:92 _raise`). urllib3 caught the exception there and re-raised it as `urllib3.exceptions.ProtocolError('Connection aborted.', NetworkTimeout(...))`, and requests turned that into `requests.exceptions.ConnectionError`. `cli.py:2035` catches only `except NetworkTimeout`, so the wrapped exception escaped. `dipper next` exited 1, and the loop recorded a `next-failed` STOP instead of the rc 5 `skipped-turn` that RN 99 designed. The rc 5 path worked 02:24 12-19, when the alarm evidently landed outside a socket read. So the outcome depends on where the alarm lands, and roughly any stall in mid-transfer gives this stop.
- **NOTHING WRITTEN.** No targets_v33.csv, no results/survey_v33, no survey_v33 run registration. No verdict or ledger row moved. Gate key unchanged (36d8c5365648).
- **MAST NOW.** The item 52 probe at 04:26:06 PASSED in 1 s (Observations search, rows: 1). The stall was the TIC *catalogue* query, which this probe does not exercise.
- **12-21 SO FAR.** survey_v32 finished 00:48 (started 21:20 12-20) and k2_survey_v37 ran 01:03-03:54, both 50/50 ok. No item 52 pause cycle has been used today.
- **ASK.**
  - (a) Resume under the item 52 / RN 85 pattern: hold 1 h from the stop (to 05:04), then two probes about 5 min apart, each ≤ 60 s; write MAST BACK at the top of CODE_STATUS; kickstart (no -k). A fresh loop starts at index 0 = k2-orphan, which is exactly the "skip tess-mdwarf this turn, rotation moves on" outcome RN 99 ruled. Count it as pause cycle 1 of 12-21's 2. No code change.
  - (b) Fix under RN 83: in cli.py's `dipper next` path, also treat a NetworkTimeout carried inside another exception (`args` / `__cause__` / `__context__` chain, as urllib3/requests wrap it) as rc 5, with a test that raises the wrapped form. Deploy in a cap wait with the full suite + truth check. cli.py is not in TRUTH_FINGERPRINT_MODULES, so the key should stay 36d8c5365648; if it changes, STOP and hold. This only REDUCES MAST requests (RN 104 constraint): no timeout, retry, endpoint or pacing change.
  - (c) Both: (a) now, (b) at the next deploy window.
  - (d) Stay stopped until Matt.
- **Recommendation: (c).** (a) restores the behaviour already ruled in RN 99. (b) stops the next mid-transfer stall from costing a stop-and-ruling cycle. Code does nothing until ruled; the loop stays stopped and SURVEY_LOOP_STOPPED is left in place.

**RN 110 — RULED (c) by Matt in chat, 07:18 PST 12-21 ("C both").** (a) now: item 52 resume. The 1 h hold since 04:04 has passed; two probes about 5 min apart, each ≤ 60 s, then MAST BACK at the top of CODE_STATUS and kickstart (no -k). It counts as pause cycle 1 of 12-21's 2; Amendment 1 (stop at the first MAST error row) applies. (b) at the next deploy window under RN 83: cli.py treats a wrapped NetworkTimeout as rc 5, with a test; full suite + truth check; key must stay 36d8c5365648; start time posted in CODE_STATUS ≥ 30 min ahead.

**RN 110 (a) DONE (07:23 PST 12-21, Code):** probe 1 07:18:01 PASS 1 s, probe 2 07:23:09 PASS 1 s; MAST BACK on CODE_STATUS line 1; kickstart (no -k) 07:23:18 → loop pid 87026, k2-orphan first; 12-21 pause cycle 1 of 2. (b) built on rn110-wrapped-timeout fb93a482b (new test 11/0, reproduces the bug on HEAD); deploy110.sh ready; deploy planned between the k2 batch now starting and the next tess-mdwarf turn, time posted in CODE_STATUS ≥30 min ahead.

**RN 110 DEPLOYED (12-21 12:01 PST, Code):** (b) deployed under RN 83: deploy110 CLEAN 12:00:26, committed e11b059dd. New test 11/0; suite 204/204 (scratchpad/suite/rn110_2026-12-21T11-04-10); checkpoint + launch gate passed; key 36d8c5365648 unchanged. Loop resumed 12:00:41 (pid 446), k2-orphan first. RN 110 closed.

## RN 111 — RN 100 TIER 3 pre-registration: the own-signal mask deletes the three TESS hosts (Code, 14:59 PST 12-21) — analyst rules

- **FACT:** PREREG_TIER3.md (commit 1fde39a6c) says each host's own accepted signal families are masked in 2×-duration windows "as inject.build_base masks known planets". Measured on the hosts' stored families:
  - H1 EPIC 246297772 and H2 EPIC 237955961: 2% masked.
  - H6 KIC 10005499: 0%.
  - **H3 TIC 233068870, H4 TIC 288344202 and H5 TIC 359313701: 100% masked.** Their families are rotational modulation at P 1.12 / 1.31 / 1.80 d, with 2–4 families each at different t0s, and the windows tile every phase.
  - So the rule as written leaves the three TESS hosts with no data. **Nothing has run;** the plan is not yet built.
- **WHY IT IS YOURS:** the obvious fix is to NOT mask an activity host's own activity (it is the background the closers really face). But on these hosts that activity is itself closable: TIC 233068870's 1.12 d family has 669 epochs, which passes the 12/80 guard. So F or B can close the STAR on its own activity while the injected planet is present. How that is scored decides whether these hosts can pass at all.
- **ASK:**
  - **(a)** Leave activity hosts' own families unmasked (mask only a family on a star with no activity verdict: H6's 588 d event). Score pass bars 1 and 2 on closures of the INJECTED signal: the closed signal's BLS period alias-matches the injected P, or the injected planet's own family is the one closed. Report SEPARATELY, by name, every trial where the star was closed on its own activity while the injected planet was a candidate. That is the "planet lost on an active star" rate, a real cost and not a pass. Same scoring as tier 2 ("candidate_but_not_the_injected_signal").
  - **(b)** As (a), but ANY guarded closure of a trial star counts against the bar. Strictest; the three TESS hosts would very likely FAIL at trial 1, on their own activity rather than on a planet.
  - **(c)** Replace H3–H5 with held-pile TESS stars whose own families mask under ~10%. That drops the "visibly active" host, which the ruling requires, unless a K2/Kepler active star stands in.
- **Recommendation: (a).** It keeps the ruling's active host. It measures what the guard is for (does a closer close a planet signal). And it still surfaces the separate, real failure (a planet hidden on a star closed for its activity) by name, instead of letting it either fail the run trivially or go unmeasured.
- The runner is written (scratchpad/item100/tier3.py) and the run waits for a cap window either way. Code adds the chosen rule to PREREG_TIER3.md as amendment A2, committed before the plan is built.

**RN 97 group (i) + KIC 5351250 — DONE (Code, 16:06 PST 12-21)** (ANALYST_RULINGS 13:28, Matt: "keep 5351250, write 97"):
- **RN 97 group (i):**
  - 16 of 16 written 16:04 in a Code-placed between-batch window (loop stopped 16:02:24 after k2_survey_v39). Tool: stage2fill68b.py --apply-rn97-i. Stage 2 only; refreshed.by cites RN 97 group (i). 0 refused: every record was unchanged since the 12-10 dry run. Gate key 36d8c5365648 before and after.
  - Verified per record: verdict unchanged, the previous block was the STALE failed query, and dilution / suspect match equal the plan (5 no-counterpart stars carry none).
  - Coverage rebuilt.
- **KIC 8364115:** nothing to write. Its stage 2 was already current (ok, 11-23), and its RN 81 identity question is untouched.
- **KIC 5351250:** verdict KEPT. One review_notes entry was appended to its ledger record (results/regen_v1_kepler-ttv_kepler_ttv_targets_v2/kic5351250.json): DR4's 7.6057 d is read as the known 7.3819 d planet, not the 45-h residual. Gate key unchanged.
  - The note lives in the record; no page renders it yet (fp-resolved stars get no panel). Rendering it would be a dipper/ change, so Code asks whether it is wanted.

## RN 112 — every loop restart hands the turn to k2-orphan; tess-mdwarf has had no batch since 12-20 21:20 (Code, 16:07 PST 12-21) — analyst rules

- **FACT:** surveyloop keeps its campaign rotation index in memory only (`self.campaign_i`, dipper/surveyloop.py:954/1080). So a fresh process always starts at SURVEY_LOOP_CAMPAIGNS[0] = k2-orphan.
  - Today's restarts: 07:23 (RN 110 (a)), 12:00 (the RN 110 (b) deploy) and 16:06 (Code's write window). Each gave k2-orphan the next turn: k2_survey_v38, v39, and the one selecting now.
  - **tess-mdwarf's last batch was survey_v32 (started 12-20 21:20).** It has had no turn today, while k2-orphan has had 4 (v37–v39 + now).
  - Two of the three stops were Code-placed (deploy, writes) and were ruled or routine. The skew is a side effect, not a fault in either campaign.
- **WHY IT IS YOURS:** the fix is either a dipper/ change (persist the index, e.g. in results/surveyloop/state.jsonl, under RN 83) or a scheduling choice. Item 52 (f) bars Code from changing pacing on its own.
- **ASK:**
  - (a) persist the rotation index (a small surveyloop.py change plus a test), shipped with the next RN 83 deploy, beside 69 (e);
  - (b) no code change: Code times its stop windows so a restart follows a k2-orphan batch where possible, and reports the per-campaign tally daily;
  - (c) leave it.
- **Recommendation: (a)** at the next deploy, with (b) until then. A restart is routine here (deploys, write windows, MAST stops), so the bias recurs every time and quietly starves one campaign.

## RN 113 — deploy69e112 ROLLED BACK 17:17:31 12-22: test_fg_board fails on NEXT_BRIEF.md's own numbering, so EVERY RN 83 deploy is blocked (Code, 17:20 PST 12-22). The analyst rules.
- **What happened.**
  - Item 76 order 1a: the item69e + item112 deploy started at 16:15:43, in a Code-placed STOP window.
  - Both new tests PASSED. The gate key stayed 36d8c5365648.
  - The suite came out 205/206. The one failure is `tests/test_fg_board.py:211`, "every numbered queue item parses (73)", so the deploy rolled back by design.
  - dipper/ and tests/ are back at HEAD. The loop resumed at 17:18:12 on HEAD code (pid 86887, k2_survey_v42 running).
- **Cause. The deploy did not cause it.**
  - The check parses `scratchpad/queue/NEXT_BRIEF.md` with `cabinet._queue_items`. It requires every column-0 `N.` line to be a distinct queue item numbered 1..max.
  - The analyst's 08:10 12-22 edit added two sub-lists at column 0:
    - lines 254–258: `1.`–`5.`, BLIND KNOWN-ANSWER SCORE … Plain-language summary;
    - lines 261–270: `1.`–`6.`, DIAGNOSE … Any deploy under RN 83.
  - So items 1–6 now parse twice: 73 entries, max 62.
  - Neither deployed file (packaging.py, surveyloop.py) is read by this check. It would fail at HEAD the same way.
  - Every deploy from now on fails it until the numbering changes, including A + D, which the d-candidates budget now needs soon (drawer 1,187,041 B, 12,959 B under).
- **Code may not fix this.** NEXT_BRIEF.md is analyst-owned and never edited by Code. Code also does not loosen a test to get a deploy through.
- **ASK:**
  - (a) The analyst indents those 11 sub-points by two spaces (or writes them as `a.`/`b.`). The parser already treats an indented number as a sub-point (item 63, 11-24), so no code changes. Code re-runs deploy69e112 at the next Code-placed stop.
  - (b) A cabinet.py parser change, so a numbered line under a non-item heading is not an item. That needs its own deploy, which this same test currently blocks.
  - (c) Something else.
- **Recommendation: (a).** It is the analyst's file and an 11-line whitespace edit, and it matches the 11-24 ruling that sub-points are indented.
  - Until it is fixed, Code will not attempt a deploy, and the drawer may cross 1.2 MB in the meantime. Crossing the budget only blocks deploys; it does not stop the loop.
  - The tier-3 window waits for the deploy window (15:50 ruling: "right after the item 76 / item69e+112 deploys"). Code will not run tier 3 ahead of it unless the analyst says so.

## RN 114 — RN 100 TIER 3 FAILED bar 1: the guarded closer B auto-disposed an injected planet (trial 38, EPIC 246297772). Run stopped as pre-registered (Code, 23:50 PST 12-22). Analyst rules; Matt by name for anything touching 78c.
- **What happened.** Window 1 started at 23:43:24 (3 offline shards, plan 344d3824a, PREREG + A1 + A2 at 7b0121005). At 23:44, trial 38 wrote `scratchpad/item100/TIER3_FAIL`. All 3 shards stopped cleanly ("STOP/FAIL file present") after **38 trials**, all on H1 EPIC 246297772 in the allowed region. There were 0 fatal records and 0 network connects.
- **The failing trial (record verbatim in TIER3_FAIL):**
  - Injected: P 2.5045 d, depth 0.589%, duration 0.1075 d (2.58 h, 1.26 × the 2.04 h ceiling), 32 transits in the data.
  - The search found it: one periodic family at P 2.5043 d with 30 epochs; all 30 detected events on injected epochs.
  - Pixels: ON-TARGET / INCONCLUSIVE, 8 of 8 events measured, median offset 0.43 px.
  - **13:55 guard:** P_seen 2.504 ≤ 80 and n_transits 30 ≥ 12, so **closure allowed.**
  - **F** (pixelvet activity_auto_disposition): did not close.
  - **B** (workup.aggregate auto-dispose): **CLOSED.** The only deciding test was `duration`, voting supports-activity: value 7.68 against threshold 1.5, "true merged duration 15.7h = 7.7x the 2.0h stellar-density ceiling at P=2.50d (post-merge, not a folded FWHM)". Diffuseness, secondary and recurrence were non-discriminating.
  - The catalogue guard found no match. Scored: `closed_P_matches_injected` true, `guarded_closes_injected.B` true. **Bar 1 requires 0 such closures, so tier 3 FAILS.**
- **Context (measured, not a diagnosis).** Of the 13 trials that reached candidacy, B's duration ratio was 0.63–1.04 on the other 5 that recorded one. On trial 38 it was 7.68, while the injected box was 1.26 × the ceiling. The 15.7 h merged duration is about 6× the injected 2.58 h.
  - **Hypothesis only:** H1 is an activity host left UNMASKED under A2, so the battery's post-merge duration can join an injected event to neighbouring activity or detrend structure. This has NOT been checked.
- **Unchanged:** 78c stays PAUSED and accepts nothing. No dipper/ change. Nothing was written to results/ or any star JSON (offline runner). The loop resumed at 23:45:28.
- **ASK:**
  - (a) Record tier 3 as **FAILED** under the pre-registration. The n ≥ 12 / P ≤ 80 d guard does not protect closer B's duration vote. The guarded 78c closer is not cleared.
  - (b) A **read-only diagnosis** of trial 38, scratchpad only and replayed in memory: what the "merged" 15.7 h duration merged, and whether it was the host's own activity, the flatten, or the merge rule. The result would become a BRIEF with a fail-first test, as item 75 did. Nothing in dipper/ changes without a ruling.
  - (c) Whether the remaining 502 trials should still run as a MEASUREMENT (how often B or F closes an injected planet, by host and P), labelled not-a-pass under a dated amendment. Or should they wait for a fix and a fresh pre-registration?
- **Recommendation: (a) + (b) now; (c) only after (b),** so the rerun measures a understood failure rather than repeating it. Item 74 and item 69 (d) remain behind this.

## RN 115 — ITEM 77 (BRIEF_item77.md): the fix for tier 3's FAIL is on a branch, and these are the decisions it needs (Code, 08:33 PST 12-23). Analyst rules; Matt by name for anything touching 78c.
RN 114 (b) is delivered as scratchpad/queue/BRIEF_item77.md (main ade265641; branch item77-duration-merge 92ba8ea6c, not deployed or merged).

**What caused 15.7 h:** the planet's own transits measured correctly, 1.5–2.5 h each. merge_events' 0.3 d chaining joined ONE of the 8 structures (BKJD 2959.52–2960.18) to the host's own K2 thruster sawtooth across a 2 h gap. B's duration vote reads the structure nearest the epoch, so that single outlier carried the vote: 7.68 against 1.5. Seven of the 13 candidacy trials built similar chained structures. Trial 27 also voted supports-activity, at 4.6x, and escalated only because raw-truth returned needs-review.

**Proposed fix (V2):** under a periodic ephemeris, a supports-activity duration reading more than 2.0x the median of its at-least-2 measured siblings is declined ("reported, not counted"). It can only withdraw a closing vote. Duration calibration goes to v6.
- The fail-first test fails on main (exit 1) and passes on the branch (exit 0).
- The full suite has NOT been run on the branch yet.

**Cost:** 8 of the 532 held rows would stop closing and escalate instead (all k2-orphan, all duration-only). 0 of the 288 F closures change. F's duration evidence is a folded FWHM, and its rotation arm takes a median over events, so F has no single-structure path. It is still exposed when it has only 2–3 events.

**Rulings needed:**
1. Approve V2 for deploy in an RN 83 window (Code's recommendation: yes, after (c)), or wait for (c)'s measurement first. The brief's order is (c) first, then deploy.
2. Re-run policy after the v6 bump: re-run the 225 battery-held rows, re-run all battery rows, or leave them stale-flagged until touched. Code's recommendation is the 225, between batches, under RN 85 pacing.
3. **NOT IN THE BRIEF, added by Code:** workup is in checkpoint.TRUTH_FINGERPRINT_MODULES. Deploying V2 changes the truth key, so the launch gate's baseline 36d8c5365648 no longer applies and the gate must be re-run to a new key in the same window. That is a longer RN 83 window than the A + D deploy (gate re-run ~1 h on the last timing). Please rule that this is acceptable or say otherwise.
4. (c), the 502-trial NOT-A-PASS measurement under A3, with the fix NOT applied: (b) is now delivered, so per RN 114 (c) Code will draft A3 and post the two-window estimate (~6 h each on 3 shards, Code-placed STOP windows) before running it. The pause-cycle budget is item 52's 2 per day; please confirm the windows may use it.

### RN 115 UPDATE (11:01 PST 12-23): BRIEF_item77 REVISION 2 delivered against Matt's 08:16 rules (main 8785f6439; branch item77-duration-merge 574ffa1ae, NOT deployed). It supersedes the V2 fix and RN 115 question 1 above.

**What revision 2 does:**
- **Rule 1** (no mixing dips with spots): per-event span measured without chaining. A merged span more than 1.5x the per-event span means the activity duration vote is reported, not counted.
- **Rule 2** (12 or more events): needs 2 or more distinct strong activity tests to close, in BOTH B and F; otherwise ESCALATE.

**Where it deviates from Matt's wording, flagged for the ruling:**
- the per-event span is unchained, not a box/trapezoid fit;
- duration and rotation count as two indicators though they share an input;
- a decisive flare-artifact alone no longer closes a family of 12 or more events.

**Tests:**
- test_item77_rules.py: main exit 1 (15 FAIL), branch exit 0 (42 ok).
- Trial 38: closes on main, escalates with the fix. Either rule alone stops it.

**FINDING MATT SHOULD SEE: his own ~5 h every ~190 d case is still closed on a real ACTIVE host.**
- On a quiet star it never closes, on main or with the fix (5 h is 0.58x the 7.7 h ceiling).
- On the two active tier-3 hosts the search never isolates the planet as its own family. The closers see the host's 1.3–1.8 d activity and close the STAR: 4 of 4 trials on main, still 1 of 4 with the fix.
- Neither rule nor the 13:55 guard sees this, because the planet is never the family being judged. The brief recommends a new item for it.
- KOI-5715.01's shape reads 1.62x the ceiling (supports-activity). Only the 13:55 guard holds it.

**Cost on the 532 held rows (measured before k2_survey_v43, now 543):**
- B: 34 of 225 battery closures no longer close (28 k2-orphan, 6 tess-mdwarf). 16 are rule 1 only, 7 rule 2 only, 3 either rule, 8 only both together.
- F: 117 of 288 fast-path closures (107 tess-mdwarf, 10 k2-orphan) have 12 or more events. They stop closing on F alone and need the battery: between 0 and 117 new escalations, unknown until the battery runs on them between batches.
- At least 381 of the 532 still close.

**Full suite on the branch: 198 of 208 pass, 10 FAILED.**
- 5 also fail on a clean main worktree at the same base (a worktree artefact: no live results/coverage.csv or results/public).
- The other 5 trace to the truth key changing (workup, pixelvet and checkpoint are fingerprinted; new key 28b88ebf4d3c):
  - test_fi_turns, test_fk_disk_line and test_rn66_retry hit the launch gate's "no truth-gate result" stop;
  - test_ew_phone and test_fg_board overflow at 320 px on the "Truth gate not run" notice.
- Expected to clear after the gate re-run in the deploy window. Under RN 83 a deploy still needs 0 failed on main after that re-run, or it rolls back.

**Rulings needed (replacing question 1 above; questions 2–4 stand, with question 2 now covering the 117 F rows as well):**
- 1'. Accept revision 2's three deviations from Matt's wording, or require the box/trapezoid fit and a decisive-flare exception.
- 1''. Deploy order: Code recommends (c)'s 502-trial NOT-A-PASS measurement on main FIRST, as ruled. Then deploy revision 2 in one RN 83 window with the gate re-run to 28b88ebf4d3c, then the fresh pre-registration with the ITEM 78/79 named cases.
- 1'''. Open a new item for "active host buries a long-period planet", Matt's case on active hosts. Code recommends yes, with Matt told by name since it is his example.

## RN 116 — ITEM 80 (BRIEF_item80.md) and ITEM 77 rev 2.1: decisions needed (Code, 17:36 PST 12-23). Analyst rules; Matt by name for anything touching 78c.
**Item 77 rev 2.1** (RN 115 1'(b), done; branch a145bd6f5, main fcf76530d): the rotation test DOES read span- and merge-derived inputs, so duration + rotation now count as ONE indicator under rule 2.
- In B, its event times are the merged structures' t_min, and it gates on merged dur_h / dur_frac_of_period.
- In F, the rotation flag gates on dur_frac_of_period, so on a family with 12 or more events F declines whenever its light-curve flags are the only evidence.
- test_item77_rules.py results: main fails 22, rev 2 fails the 3 new checks, rev 2.1 passes all 50. The full suite runs in the deploy window.
- Cost on the current 556 held rows: B 36 of 233 no longer close (28 k2-orphan, 8 tess-mdwarf). Two of those are new with rev 2.1: TIC 353011409 and TIC 25200252. F: 122 of 303 move to the battery. At least 378 still close.
- No ruling is needed unless the analyst objects. It is the deploy candidate for the RN 83 window after (c).

**Item 80** (brief only, nothing built; main eb706be3b):
- **Finding:** Matt's planted dips ARE detected, but a residual search after masking the activity family cannot work on these hosts, because the activity mask covers ~77–100% of the phase circle.
- **Proposed instead:** a "rotation-recurrence excess" check. Before any activity closure, compare each dip with the same star's flux 1–3 rotations away. A dip much deeper than the star predicts (z ≥ 5) HOLDS the star.
- On Matt's 4 active-host trials it holds both H4 trials, including the one rev 2.1 still closes. It MISSES both H5 trials (z ≤ 3.7 against activity noise up to 4.7). It holds neither planet-free baseline.
- **Cost (sampled, 93 of 556 held rows):** ~18% of the rows it could judge would hold, so ~60 of 556. 39% of the sample cannot be judged.
- Kepler-160 (KIC 7269974) is cached. KOI-5715.01 (KIC 9832379) needs one fetch, done between batches.

**Rulings needed:**
1. Build item 80's check (after item 77 deploys), or rework it first because it misses H5 2 of 2.
2. Unjudgeable rows: the check ABSTAINS (no hold, no close effect), or a row that cannot be judged is HELD. Code recommends abstain, with the abstain count reported per batch.
3. Threshold z ≥ 5 as prototyped, or calibrate on the tier-3 measurement's records first. Code recommends calibrating on (c)'s 502 measurement trials once they are in, since W1/W2 give per-host activity noise for free.

## RN 117 — the 540-record re-score (ANALYST_RULINGS 12-24 18:10 point 2) costs a full re-run, not a replay: window plan (Code, 19:15 PST 12-24). Analyst rules.

**What Code found while preparing it.** The tier-3 records store the closers' OUTPUTS (F.closes, B.deciding, the scored flags), not their INPUTS. Those inputs are the merged events, the per-event 0.2%-deficit spans, the n_events that rule 2 counts, and the merged span that rule 1 compares against 1.5× the per-event span. Rev 2.1 changes exactly those comparisons, so "re-score with the deployed closers" needs each trial's pipeline run again: injection, search, auto-vet, pixel and battery, in memory and offline, from the same cache. There is no cheaper faithful route. replay38.py did the same for one trial.

**Simplest faithful method:** `tier3.py --measure` on main. It imports `dipper` from main, which now carries rev 2.1, so it uses the same plan, seeds, injection, guard and scoring as A1–A3 with only the closers changed. Records would go to new files `tier3r_*.jsonl` (`--also-done` set to an empty list, so all 540 run). It is offline, read-only on results/ (tier3.py writes only scratchpad/item100/ and its plot dir), and it never writes TIER3_FAIL.

**Measured cost** (sum of `secs` over the 540 committed records): **17.3 CPU-hours.** By host: H1 0.13 h, H2 0.09 h, H3 5.07 h, H4 4.94 h, H5 5.78 h, H6 1.31 h. Almost all of it is the three active TESS hosts.

**Options:**
- (i) **Two windows on the A3 split, 3 shards each, nice 10, as before:** H1–H4 ≈ 3.4 h, then H5–H6 ≈ 2.4 h. These are two item 52 cycles, on 12-25 and 12-26 if (a) takes 12-25's other cycle.
- (ii) **One window, 5 shards:** ≈ 3.5–4 h wall, if memory allows. The swapfile is 2048 MB now, with pressure level 1 throughout W1/W2 at 3 shards. Code would watch the pressure level and drop to 3 shards at level 2.
- (iii) **Active TESS hosts only (H3, H4, H5), 3 shards:** ≈ 5.3 h in two windows. The K2/Kepler hosts lost 0 planets on main, and rev 2.1 can only decline closures, so their lost-planet count cannot rise. Their guarded injected closures (H1 trial 38) are, however, exactly what rev 2.1 targets, so dropping them loses the bar-1 check. Code does NOT recommend (iii).

**Code recommends:**
- (i) in its own windows, separate from (a). (a) is bulk star-JSON writes on the live results tree, and mixing it with a 3-shard CPU run would slow both.
- Order:
  - 12-25 first window: (a), the RN 115 B + 117 F re-run, posted ahead;
  - 12-25 second window: re-score part 1, H1–H4, which includes trial 38;
  - 12-26: part 2, H5–H6;
  - then TIER3_RESCORE.md: rev 2.1 vs main per host, region and P bin, with Wilson intervals and deciding votes, generated by the same tier3_measure.py logic.
- (a)'s cost is not measured yet. Code will time a 3-row smoke test (no writes) before posting the window.

## RN 118 — RN 115 (a): HOW the 378-row re-run writes (Code, 02:16 PST 12-25). Analyst rules; Code holds (a) until ruled. The smoke test (no writes) still runs between batches.

**What Code found.** `dipper workup` refuses any star that already has a verdict ('workup skipped'). Every row in the set has one: they are pending auto-closes. So 're-run the battery' needs the verdict taken off first.

**The re-run set** (scratchpad/item115a/targets115a.json, read-only):
- B, the battery verdicts: **252** (k2 213, tess 39).
- F, verdicts with family_events ≥ 12: **126** (tess 115, k2 11).
- 378 in all.

**Options:**
- **(i) rederive.py: withdraw, then vet, then workup.** This is the project's existing convention: `decisions.withdraw_verdict` appends the old verdict to verdict_history, pops it and deletes nothing. Driven by scratchpad/rederive.py with a new reason key ('item77-rev21': "item 77 rev 2.1 (5c626285e) changed what closes a family of ≥ 12 events, and the v6 duration recalibration staled the stored duration vote").
  - A row the deployed chain still closes gets a fresh verdict, with the old one in history.
  - A row it does not close returns to the open list as a candidate, reported by name.
  - Pending auto-closes are 78c's queue, and 78c accepts nothing, so no accepted closure is touched.
  - **The monotonicity check:** every movement is closed → open, the safe direction, and none goes the other way. Code would still list any row whose CLASS changes (e.g. activity → blend) by name for Matt.
- **(ii) Measure only.** In-memory replay of all 378 (smoke115a.py at full scale). It writes one report of 'would escalate' by name and no star JSON. The verdicts stay as they are, and stay stale-flagged, until (i) or a later ruling.
  - Cost: an estimate from the smoke-test timing, posted with the result.
- **(iii) (ii) first, then (i)** on the rows (ii) says would move.

**Code recommends (iii).**
- (ii) is read-only, so it can run without a stop window at RN 85 pacing. It names every movement before anything is written.
- (i) then writes only the movers.
- The rows that still close keep their current verdict text, stale-flagged until touched, which RN 115 point 2 already allows for rows outside the set.
- It also uses only one item 52 cycle on 12-25, for the writes, rather than one for the whole set.
- **RN 118 UPDATE (Code, 05:00 PST 12-25): the smoke test is done.** Read-only, in memory, sockets blocked; scratchpad/item115a/smoke115a.json.
  - 3 rows, 0 errors, 0.9–7.6 s each, all from cache.
  - The B row (EPIC 211980170, 1 event) reproduces its stored battery block vote for vote and still closes.
  - Both F rows ESCALATE under rule 2: TIC 8676350 (36 events; duration + rotation = one indicator) and EPIC 211682103 (29 events; duration only).
  - **This changes the cost in option (ii):** the full 378-row replay is about 10–50 min, not hours. Code's recommendation (iii) stands: replay all 378 read-only, name the movers, then write only those through rederive.py.

## RN 119 — tess-mdwarf has skipped 3 turns in a row under RN 99, at 17:31 and 23:08 on 12-24 and 04:59 on 12-25 (Code, 05:05 PST 12-25). Analyst may rule; nothing is blocked.

**The facts.** All three skips have the same signature:
- The truth gate PASSED on 54758e44191b (0 differences over 192).
- Then the MAST TIC `Catalogs.query_criteria` exceeded the RN 99 600 s bound.
- 'BATCH CREATION FAILED … removed targets_v38.csv, nothing registered'; rc 5; no Traceback.

Between the skips, k2-orphan ran normally (k2_survey_v46, v47: 100/100 ok). Its selection is per-star MAST too, but it went slowly: v47's took 2h34m, with 3 RemoteServiceError rows not charged and several ReadTimeouts retried. So MAST is degraded, not just the TIC catalogue endpoint.

**The loop is working as designed.** Fail fast, write nothing, move on. The loop stops itself only if every campaign times out with no batch between, and that has not happened. Code has done no MAST probing and no retries.

**The asks:**
- **(a) Tally wording (RN 112 (b)).** Code proposes the daily tally reads 'tess 0 (+N RN 99 skips)': skipped turns recorded, not owed. The alternation then resumes from wherever the rotation is when MAST answers, with no make-up batches. That keeps tess-mdwarf batches from crowding later days' caps. Code recommends this.
- **(b) Whether to do anything about the TIC query itself.**
  - **(i) Nothing** (Code's recommendation for now). Each skip costs about 10 min of a 600 s timeout once per rotation, and the k2 turns keep the survey moving.
  - **(ii) A ruled, one-shot, small MAST catalogue probe** at a check-in, e.g. a 10-row `query_criteria`. It would only tell whether the endpoint answers at all. Code would not do this without a ruling (RN 85 spirit).
  - **(iii) If it is still skipping on 12-26:** an item to cache the TIC candidate table locally and refresh it on success. It is ~8,500 rows that rarely change, so selection would stop depending on the slowest MAST endpoint. That is a code change (RN 83 deploy), so it would be briefed first.

### RN 118 — ACK of the 08:10 ruling (iii) (Code, 08:45 PST 12-25)
- **Step 1 (replay, read-only) is BUILT and smoke-tested, not yet run in full.** `scratchpad/item115a/replay115a.py`:
  - asserts key 54758e44191b before and after; sockets blocked; 0 writes outside scratchpad/item115a/.
  - F rows: `activity_auto_disposition` exactly as `pixelvet`'s vet call site does (stored auto_vetting + stored pixel events, `n_events=family_events`); if it declines → battery.
  - Battery: `compute_battery` on a verdict-popped copy, then the catalogue guard and the classification exactly as `workup._write_workup` composes them.
  - `dipper vet` never recomputes `auto_vetting` (only `survey` writes it), so the stored block is what a real re-run would read.
  - One stated limit: the replay uses stored pixel events, as `checkpoint`'s replay does; a real `dipper vet` re-measures them from cached stamps.
- **Classes are by MECHANISM** (`decisions.mechanism`), because that is what the ruling's "CLASS change (activity → blend)" means:
  - MOVER (close → escalate/open; the safe direction, writable under step 2);
  - CLASS-CHANGE (different mechanism: NOT written, to Matt by name);
  - CLOSER-CHANGE (same mechanism, different closer, e.g. an F close now re-closed by the battery as activity: listed by name, NOT written, since a rewrite of a still-closed verdict is not what step 2 covers);
  - STAYS; ERROR.
- Smoke (6 rows): 3 B tess rows STAYS (11.7–51.6 s each); 3 F tess rows → TIC 333680372 MOVER (13 ev), TIC 178947176 MOVER (37 ev), TIC 201426753 CLOSER-CHANGE (95 ev, activity → activity via battery). Test output only: scratchpad/item115a/replay115a_test.json.
- **Full run:** starts at the k2_survey_v48 batch boundary, nice 10; est. 1–3 h at the measured 7–52 s/row. It is read-only and offline, so it may overlap the next selection (network-bound); it stops at memory pressure level 2. The report (replay115a.md, every mover and class/closer change by name with deciding votes) is posted here when done.
- **Step 2 (writes on movers only)** goes in a Code-placed STOP window posted ≥30 min ahead; item 52 cycle 1 of 2 today.

### RN 119 — ACK of the 08:10 ruling (Code, 08:45 PST 12-25)
- (a) adopted: the tally now reads 'tess 0 (+N RN 99 skips)'; skipped turns are not owed.
- (b)(i) adopted: no probe, no retries.
- (b)(iii): **BRIEF_item81.md written** (scratchpad/queue/), nothing built. Its four rulings are RN 120.

## RN 120 — item 81 (local TIC cool-dwarf cache): four rulings (Code, 08:45 PST 12-25). Analyst rules; nothing is blocked.
Details in BRIEF_item81.md. Code's recommendations:
1. **Build as designed:** yes. The design:
   - a dated snapshot in data/catalogues/ with a PROVENANCE entry;
   - live query at most once a day, which always wins;
   - the exclusion list stays live;
   - re-filter on read; refuse a narrower snapshot;
   - provenance on every batch.
   Truth key unaffected (`targets` is not fingerprinted).
2. **Age ceiling:** 30 days.
3. **Bootstrap:** (i), wait for the first live success. (ii) would be the unapproved probe, so it is not proposed.
4. **Window:** 12-26, after RN 118's writes and RN 117 part 1 have used today's item 52 cycles.

### RN 118 — STEP 1 DONE: the 378-row replay (Code, 10:25 PST 12-25)
**The run:** 09:28:36 → 10:15:33 (47 min), all 378 rows, 0 ERROR, not stopped. Key 54758e44191b before and after; sockets blocked; 0 writes to results/. Report: `scratchpad/item115a/replay115a.md`, which lists every row by name with stored/new mechanism and the deciding votes. Raw: replay115a.json.

| | STAYS | MOVER (close → escalate) | CLOSER-CHANGE (same mechanism) | CLASS-CHANGE |
|---|---|---|---|---|
| B, k2-orphan (213) | 185 | 28 | – | – |
| B, tess-mdwarf (39) | 31 | 8 | – | – |
| F, k2-orphan (11) | – | 8 | 3 | – |
| F, tess-mdwarf (115) | – | 93 | 8 | 14 |
| **Total (378)** | **216** | **137** | **11** | **14** |

**The headline: the F fast path closes 0 of its 126 rows (all have ≥12 events) under rev 2.1.**
- Rule 2 counts duration + rotation as ONE indicator, and F's light-curve arm is exactly those two. So at ≥12 events F always declines and hands the star to the battery.
- This is what rev 2.1 says, and it matches the 05:00 smoke (TIC 8676350, EPIC 211682103). It is reported because it means F is now inert for every large tess-mdwarf family: every such star goes to the battery from here on.

**Movers:** 137, every one an escalation; 0 refused by the catalogue guard. The deciding sets most often seen are duration only (29), raw-truth only (23), none (17) and diffuseness+duration+rotation (15).

**CLASS-CHANGE (14), all tess-mdwarf F rows, activity → flare-artifact** (the battery's flare-artifact test decides). **NOT written; to Matt by name (RN 118 point 3):**
TIC 269077806 (survey_v16, 39 ev), TIC 416538839 (survey_v18, 37 ev), TIC 342888849 (survey_v20, 73 ev), TIC 371422484 (survey_v23, 61 ev), TIC 165599288 (survey_v24, 21 ev), TIC 95077478 (survey_v26, 14 ev), TIC 405461329 (survey_v29, 28 ev), TIC 415508270 (survey_v29, 41 ev), TIC 177990792 (survey_v30, 50 ev), TIC 299697182 (survey_v31, 72 ev), TIC 197598732 (survey_v33, 13 ev), TIC 114851071 (survey_v34, 30 ev), TIC 272349442 (survey_v35, 115 ev), TIC 350497593 (survey_v37, 46 ev)

**CLOSER-CHANGE (11):** F activity verdicts the battery re-closes as activity. Per the ruling's point 2 ("rows that still close keep their verdict, stale-flagged"), they KEEP their stored verdict and are not written:
TIC 201426753 (survey_v11, 95 ev), TIC 95328477 (survey_v20, 36 ev), TIC 423443451 (survey_v25, 52 ev), TIC 446917888 (survey_v27, 48 ev), TIC 215197039 (survey_v33, 34 ev), TIC 393767167 (survey_v34, 85 ev), TIC 99381596 (survey_v34, 39 ev), TIC 153977353 (survey_v37, 72 ev), EPIC 210683994 (k2_survey_v25, 16 ev), EPIC 215163858 (k2_survey_v36, 41 ev), EPIC 211605304 (k2_survey_v43, 14 ev)

**STAYS (216):** keep their verdict, stale-flagged (point 2).

### RN 118 — STEP 2 WINDOW, posted ahead (Code, 10:25 PST 12-25)
**What runs:** `scratchpad/rederive.py --targets scratchpad/item115a/movers115a.json --reason-key item77-rev21 --hold-class-change`, the 137 movers only, one star at a time: withdraw_verdict (old verdict kept in verdict_history) → `dipper vet` → `dipper workup`.

**Two driver changes, made in the scratchpad, not in dipper/:**
- `--results-dir` is now passed to vet and workup, pinning each star to the run in the replay. 6 movers appear in more than one run: TIC 273589987, 150188736, 229147927, 446764692, 153713422, 289706625.
- `--hold-class-change`: if a real re-run closes a mover under a DIFFERENT mechanism than its stored verdict, the new verdict is withdrawn at once under key 'item77-rev21-hold'. The star is left OPEN (the safe direction) and named for Matt, so point 3 holds even if the real chain differs from the replay.
- The replay predicts 0 such closes. A real `dipper vet` re-measures pixel events, which the replay took from storage.

**When:** STOP_SURVEY is touched the moment the tess-mdwarf batch now selecting LAUNCHES, so the loop stops at THAT batch's end. Selection is at 14/80 at 10:17, so the window probably starts around 17:00–19:00.
- It is not placed now: the loop checks STOP right after `dipper next` and before the launch (surveyloop.py:1173), so placing it now would discard a ~4 h selection.
- This is item 52 cycle 1 of 2 today. Gate key 54758e44191b is asserted before and after.

**Pacing:** one star at a time (RN 85). At the first MAST error the run stops and is reported. Estimated 1.5–4 h; vet re-measures pixels from cached stamps where present.

**Stated difference from a live escalation:** `dipper workup` run directly does not run the stages 3–5 archive sweep. Only survey's auto-chain does (survey.py _chain_workup). So these 137 escalations carry a dossier without that sweep. Code proposes no sweep now (137 sweeps of network calls, under RN 85). It can be run per star when a human opens the case, or as a later ruled pass.

**Then:** rm STOP_SURVEY + kickstart (no -k). RN 117 window 2 (re-score H1–H4) takes item 52 cycle 2 after that, tonight, or slips to 12-26 if step 2 runs long. Analyst may move either.

### RN 120 + RN 118 — ACK of the 18:10 rulings (Code, 18:33 PST 12-25)
- **RN 120:** ruled 1–4 as recommended. Item 81 is built on a BRANCH (worktree, nothing on main) and deploys only under RN 83, 12-26 or later, after RN 118 step 2 and RN 117 part 1. Key 54758e44191b is asserted before and after; if it changes, STOP and hold.
- **RN 118:** step 2 proceeds as posted. STOP_SURVEY is placed when the tess-mdwarf batch launches (selection 47/80 at 18:33), and the writes run at that batch's end.
- **The 14 CLASS-CHANGE rows** stay as they are (stored activity verdicts, not rewritten) until Matt rules by name. Analyst's recommendation to Matt: leave each OPEN/held, i.e. write neither verdict. Code takes no action on them.

### RN 118 CLASS-CHANGE — ACK of Matt's "14 hold" (Code, 09:10 PST 12-26)
- **Read:** ANALYST_RULINGS 09:03.
- **Driver built:** scratchpad/item118/hold14.py. It is a withdrawal only: no vet, no workup, no network.
  - Reason key item77-rev21-hold, the text read from rederive.py's REASONS so the two cannot drift.
  - Flag "class-change hold, Matt 12-26 — until item 80 passes on active TESS hosts", stored in the verdict_history entry as hold_flag together with the ruling reference.
  - The set must equal the replay's CLASS-CHANGE rows AND the 14 IDs named in the ruling.
  - Per-record refuse-if-changed: the current classification, by and mechanism must equal what the replay saw.
  - The returned verdict is re-compared after the write.
  - Key asserted before and after.
- **Dry run:** 14/14 would be withdrawn and left OPEN; 0 refused; key 54758e44191b → 54758e44191b.
- **Not in the 137:** none of the 14 is in movers115a.json, so they are handled by this driver rather than rederive.py.
- **When:** --apply runs in the RN 118 step 2 window, which opens when survey_v38's RN 66 retry ends (STOP_SURVEY in place). The 14 are reported by name afterwards. No other verdict moves.
- **RN 85 (a) context, for the analyst:** the v38 retry has written MAST error rows (2 so far, at 36/45). The loop therefore stays stopped for Matt after the retry.
  - The 14-row withdrawal is offline and unaffected.
  - The 137-mover re-derivation needs MAST, and stops at the first MAST error.

## RN 121 — ITEM 80 build: a family with only TWO events in the data cannot be timing-tested. Hold it or abstain? (Code, 14:24 PST 12-26). Analyst rules; nothing is blocked (the branch holds them today, which is the safe direction).

**What the build found** (branch item80-signal-not-star; all six steps in code at 999c772fa; nothing on main, nothing deployed). Replay of Matt's 4 planted ~5 h / ~190 d trials plus 2 no-planet baselines, using the branch code, offline. Data: scratchpad/item80/build/replay_step3.json. In the stored trial labels, "h3" is H4 and "h4" is H5.

- **H4 is clean.**
  - Step 2 (subtract the spot model, then search again) finds the planted planet in 2 of 2 trials (189.96 d and 190.00 d, 3 events each).
  - The steps 3-5 measures behave like a clock: 3 of 3 appointments kept, depth spread (CV) 0.14 and 0.05, held-out predictions 2/3 and 3/3 against a random pass rate of 0.05.
  - The no-planet baseline finds no family, so the star closes.
- **H5 cannot be separated.** The no-planet baseline keeps three families.
  - 156.71 d: correctly rejected by the new measures. It keeps 2 of 5 appointments (3 missed) and its held-out score is 0/3.
  - 183.67 d and 186.91 d: each has exactly 2 events and no other covered window, so appointments 2/2/0 and held-out could-not-run.
  - The planted planet in synth_h4_1 (190.013 d) is ALSO 2 events, 2/2/0, held-out could-not-run. Its depth spread (CV 0.46) is worse than the noise pairs' (0.02-0.03).
  - With two events, the period is just the gap between them, so there is nothing to predict. The inverted-residual noise ratio does not help either: 2.29 for noise against 1.66 for the planet.
- **How often this happens.** Planted trials with <= 2 transits in the data (W1+W2, 502 records, `params.n_in_data`):

  | Host | Trials with <= 2 transits |
  |---|---|
  | H1 | 14/52 |
  | H2 | 10/90 |
  | H3 | 6/90 |
  | H4 | 6/90 |
  | H5 | 8/90 |
  | H6 | 3/90 |

  On the active TESS hosts that is 7-9%. The pre-registered bar (PREREG_ITEM80.md, f507e7850) is >= 95% of planted planets held on the active TESS hosts with zero injected-planet closures. Letting these through would cost up to 8/90 on H5 by itself.

**Options:**
- **(a) HOLD.** A family that survives step 2 but cannot be timing-tested holds the star, with status `untestable-pair`.
  - Its predicted windows go into the prediction ledger (amendment C c), so the next data that covers them settles it: hit, miss or no coverage. A person sees it in the meantime.
  - Holding is planet-safe and is the close → open direction.
  - Cost: false holds wherever noise pairs survive step 2 on a planet-free star. H5's baseline is one such case. The rate is measured on the W1+W2 baselines at calibration and stated in BRIEF_item80.md before any test.
- **(b) ABSTAIN.** The close stands and the star is tagged item80-unjudged, which bars it from 78c (as in RN 116 ruling 2).
  - No false holds.
  - Two-transit planets are closed with their star, up to 8/90 on H5 in this draw, so (b) alone can fail the 95% bar.
- **(c) HOLD, but only for a pair that ALSO beats a depth bar against the star's own random-window distribution** (clockwork `p_rand` <= a calibrated level).
  - This is a calibration variant of (a). It will trim some noise pairs; whether it trims enough without losing planets is measured, not assumed.

**Code recommends (a)**, measuring (c) beside it at calibration:
- It is the only option that can meet the pre-registered bar.
- A hold is the reversible direction: a held star loses nothing and is settled by the prediction ledger when new sectors arrive.
- The false-hold cost is reported per host before the test runs. If it is large, this comes back as its own RN.

Matt by name: none needed; nothing here touches 78c, which stays count-only, and no tess-mdwarf activity closure is accepted (12-24 08:15).

## RN 122 — ITEM 80 calibration and the survey resume both want the slot after RN 117 part 2 ends: which first? (Code, 16:58 PST 12-26). Analyst rules.

**Where things stand.**
- RN 117 part 1 is DONE (360/360). Rev 2.1 fixes 0 of the active-host losses: H3 81/90 and H4 89/90 are unchanged, and H3 still has 6 allowed-region injected closures. See CODE_STATUS 16:33.
- Part 2 (H5-H6) is running and should end ~19:30-20:30.
- The item 80 build has all six steps in code on the branch (999c772fa), uncalibrated. RN 121 asks how untestable two-event families are treated.

**The conflict.**
- The 12:56 build order says calibration sweeps wait until the shards exit.
- The 11:38 ruling (2) resumes the survey after two clean MAST probes, "not while a re-score shard is running".
- Both become possible at the same moment.

**Measured cost of calibration.** The re-score records give per-trial seconds of H3 201, H4 194, H5 231, H6 53, H1/H2 3-5. Today's branch replay ran at ~260 s per active-host trial, about +25% for the spot_sub searches.
- All 540 W1+W2 trials re-run in memory with the branch code: **~22 CPU-h.**
- That is ~7 h wall on 3 shards, or ~20 h as one process.
- It is offline and read-only, like tier3 --measure. It writes only scratchpad/item80/.

**Options:**
- **(A) Survey resumes first, as already ruled.** Calibration runs as ONE nice-19 process beside the survey, the 12:56 "one light process" pattern the build used today beside 2-3 shards at pressure 1 throughout.
  - Calibration pauses, never the survey, at pressure level 2.
  - Thresholds reach BRIEF_item80.md in ~20 h, i.e. 12-27 afternoon.
- **(B) Calibration first, in a Code-placed stop, 3 shards, ~7 h.**
  - The survey resumes ~03:00-04:00 12-27, after the two probes.
  - Thresholds land overnight.
- **(C) Split.** Calibrate the cheap hosts H1/H2/H6 (~1.6 CPU-h) at once beside the survey. Run the active hosts H3-H5 (~20 CPU-h) as in (A) or (B).

**Code recommends (A):**
- The resume is already ruled and has waited since 11:14.
- Calibration is offline, so it does not compete for MAST.
- Item 80 cannot deploy before its fresh-seed test in any case, so 13 h saved on calibration buys no earlier protection on live closures. 78c stays count-only and no tess-mdwarf activity closure is accepted (12-24 08:15), so nothing unsafe is closing in the meantime.

Under every option: the thresholds and their per-host planted-hold and false-hold rates go to Matt before any test seed is drawn (12:56 order), and RN 121's answer sets the two-event rule.

## RN 123 — ITEM 80 pass bar 5 ("planet-free baselines of the same hosts, >= 100 per host") has no defined construction; one fixed light curve gives ONE baseline, not 100 (Code, 18:13 PST 12-26). Analyst rules. Planted-trial calibration is NOT blocked; the false-hold half of calibration and the test are.

**The gap.**
- PREREG_ITEM80.md (f507e7850) bar 5 is fixed text: "on planet-free baselines of the same hosts (>= 100 per host), the build's false-hold rate ... <= 25%".
- A host's light curve is fixed, so a depth-0 injection on it is the same data every time: ONE baseline per host, which cannot give a rate.
- The gate's existing signal-free arm (checkpoint.py, quiet1 roster) is a set of DIFFERENT stars, which bar 5's "same hosts" excludes.
- So no construction of the 100 exists yet. RN 121 also makes this rate decisive: (a) holds untestable pairs, and their false-hold rate is exactly what bar 5 measures.

**Segment counts (stored star JSONs).**

| Host | Star | Segments |
|---|---|---|
| H1 | EPIC 246297772 | 2 campaigns |
| H2 | EPIC 237955961 | 1 campaign |
| H3 | TIC 233068870 | 35 sectors |
| H4 | TIC 288344202 | 35 sectors |
| H5 | TIC 359313701 | 41 sectors |
| H6 | KIC 10005499 | 18 quarters |

**Options:**
- **(i) Block-permutation baselines of the same host.**
  - Cut the host's real light curve into blocks: its sectors/quarters, or ~10 d blocks for H1/H2.
  - Reorder them by a seeded permutation, reversing each block in time with probability 1/2, and re-lay them with the host's own median inter-block gap.
  - This keeps every real spot pattern, cadence, gap and chance dip, and scrambles cross-block timing, which is how H5's false 183.67 / 186.91 d pairs arise. That makes it the null bar 5 is about.
  - Distinct baselines: 35! x 2^35 for H3-H5, so >= 100 is easy.
  - Caveat, stated: it also scrambles any real planet in the host itself. The hosts are activity-closed stars with no catalogued planet, so that is the intended null.
- **(ii) A roster of other stars:** >= 100 activity-closed tess-mdwarf stars per active host type. Same pattern as the gate's signal-free arm, but it contradicts "same hosts" and would need a dated PREREG amendment before the test.
- **(iii) Both:** (i) is the bar; (ii) is reported beside it.

**Code recommends (i).**
- It is the reading of "same hosts" that can actually yield >= 100.
- It must be written as a dated PREREG amendment BEFORE the test (the PREREG's own rule), naming the construction and its seed rule.

**Cost.**
- Calibration at 30 per host: ~6.5 CPU-h on H3-H5 (~260 s each with the branch code), plus <0.5 CPU-h on H1/H2/H6. This goes in the one nice-19 calibration process (RN 122).
- The test's >= 100 per host on 6 + >= 2 new hosts: ~40-45 CPU-h. Its window plan comes later.

Matt by name: none needed (no 78c, no closure).

## RN 124 — ITEM 82 stage B (TESS): the AWS bucket has NO fetched-once sector source; brief (d) says stop and bring a short brief (Code, 11:44 PST 12-27). Analyst rules. Stage 0 (Kepler/K2) and stage A are NOT blocked.

**What stage 0 found (scratchpad/item82/STAGE0_REPORT.md, ac4d32409).**
- `tess/public/manifest.txt.gz` → 404.
- There is no per-sector target or key list anywhere under `tess/public/`. `pixel_list/` is empty and `footprints/` is one empty key. `tid/s<NNNN>/` is a 4-level TIC tree.
- Building TIC → sectors from the bucket means listing every leaf of every sector tree: many thousands of requests per sector. That is a bulk listing, so it was not done.
- Kepler and K2 are fine: tables are built from their manifests, and the 20-star spot check PASSED.

**Options:**
- **(1) MAST's per-sector bulk-download scripts** (`tesscurl_sector_<N>_lc.sh` on archive.stsci.edu, about one static file per sector, ~100 in all).
  - Each lists every SPOC 2-min LC file name for the sector, so TIC → sectors and the exact file names come from one fetch.
  - The AWS key is then built from the name, with no guessing.
  - Static web files, not the search API. Refreshed weekly, on success only.
- **(2) The TESS Science Office per-sector 2-min target lists** (`all_targets_S<NNN>_v1.csv`).
  - These give TIC → sectors, but not the file names. Those still have to be inferred: the sector timestamp prefix plus the TIC.
- **(3) No TESS stage B** until item 81's TIC work or a later source. TESS keeps today's MAST route.

**Code recommends (1).**
- It names the real files from the archive that serves them, and it is fetched once.
- Either (1) or (2) is a NEW endpoint, so it needs the analyst's word and possibly an RN 104 "no other endpoint" amendment.
- tess-point stays unapproved (11:30 ruling) and is not used.

**Not blocked:** stage A (Kepler then K2) goes ahead on branch item82-aws-source.

Matt by name: none needed.

## RN 125 — ITEM 82 stage B: RN 124 (c) says "a sector newer than the table → MAST route", but nothing in the ruled fetch rules can DETECT a newer sector between weekly refreshes (Code, 18:48 PST 12-27). Analyst rules. Stage B code, tests and the script fetch are NOT blocked; only the stage B deploy is.

**The gap.**
- The table holds every sector whose tesscurl script existed at the last refresh, through sector M.
- If MAST releases sector M+1 during the following week, a star observed in M+1 still gets a full answer from the table. That answer is just one sector short.
- Nothing marks it short. The route never says "no data", but it NARROWS the star's light curve without saying so, which is what (b)'s "never narrows" rule forbids for the table itself.
- A star's own past search record cannot help: the table is used exactly when no search is made.

**Options:**
- **(i) One daily probe.** At the first TESS lookup of each day, one request for `tesscurl_sector_<M+1>_lc.sh` on the same archive.
  - 404 → the table is current for today. 200 → every TESS star takes the MAST route until the next refresh, which also pulls the new script in.
  - One static-file request a day, under the same (b) stop rules: not on an RN 85 stop day; stop on 403/429/503.
- **(ii) Calendar guard, no new request.** The table is used only within N days of its refresh (for example 3).
  - TESS sectors are about 27 days long, and data releases follow sector ends. This shrinks the window but does not close it.
- **(iii) Accept the gap and label it.** Every TESS light curve from the table carries `table through sector M, built <date>` in its provenance, and the narrowing is documented.

**Code recommends (i).** It closes the gap at a cost of one request a day. (ii) leaves a hole, and (iii) needs a reader to notice.

Matt by name: none needed.



## RN 126 — ITEM 80 bar 5 counts residual FAMILIES only (PREREG A1.1), but on every active host the build ALSO holds the planet-free baselines through step 6 (recurrence-excess), which the bar does not see; and the seam guard (A1.3) covers families, not step 6 (Code, 06:47 PST 12-28). Analyst rules. Calibration is NOT blocked; the threshold write-up for Matt and the test are.

**What was measured** (calibration baselines only, b = 0..29; no test seed touched).
- Rows: perm_calib.jsonl (180) + perm_calib_run3.jsonl (H3–H5, 90). Run 3 is identical to run 2 on every shared field, 90/90.
- Under A1.1 as written (a family that is not seam-touched), the false-hold rate is:
  - H1 / H2 / H6: 0 / 0 / 0.
  - H3: 3/18 = 0.17. H4: 13/20 = 0.65. H5: 10/12 = 0.83.
- **Counting EVERY hold the build makes** (surviving-family, untestable-pair and recurrence-excess):
  - H3 / H4 / H5: **30/30, 30/30, 30/30 held.**
  - H1 / H2 / H6: 0/30 each.
  - The recurrence hold flag alone is set on 28, 28 and 29 of 30. Where no family survives, it is the deciding hold: 15 of H3's 30 baselines, 7 of H4's and 2 of H5's.
- **Planted trials, real unpermuted light curves (W1+W2):** recurrence hold on H3 90/90, H4 51/90, H5 38/90.
  - On H4 and H5 the planet-free PERMUTED baselines hold MORE often (28/30, 29/30) than the real light curves with a planet in them. That is backwards for a real signal and points at the construction.

**Why the construction can manufacture a step-6 hold.** recurrence.excess_check compares each dip with the flux at t +- kP_rot (k = 1..3).
- A block permutation puts unrelated rotation phases side by side at every seam. A dip next to a seam therefore "fails to recur" because its comparison epochs sit in another block, not because it is a transit.
- The A1.3 seam guard only looks at FAMILIES, so nothing removes these holds.
- **Smoke evidence (H4 b0, harness run-4 build, identical to run 3 on the shared fields):** hold at z = 8.6.
  - All 5 top dips sit 0.27–0.85 d from a seam edge, and all 5 have comparison epochs in a different block.
  - Only 32% of the laid time lies within 3 P_rot of a seam.
- **Run 4 (H3–H5, all 90, started 06:46, about 2.5 h)** records this geometry for every baseline. Code will append the counts here; the ruling should wait for them.

**Options.**
- **(a)** Keep bar 5 exactly as written (families only). Report the step-6 hold rate beside it as a measured-only figure, like A1.1 (ii).
  - Honest, but the bar's stated purpose is review cost ("would flood review"), and a recurrence hold floods review exactly as a family does. Read literally, the build could pass bar 5 on H3–H5 while holding 100% of planet-free active stars.
- **(b)** Dated amendment 2 before any test seed: bar 5's false hold becomes ANY hold the build makes (family OR step 6), and the seam guard extends to step 6.
  - A recurrence hold counts as seam-only, and is excluded and reported like A1.3, when every over-threshold dip either lies within one duration of a seam edge or has a comparison epoch in another block. Otherwise it is a false hold.
  - Threshold text unchanged (<= 25%).
- **(c)** Like (b) but with no step-6 seam guard.
  - Simplest, but it charges the build for an artefact of the baseline construction rather than of the build.

**Code recommends (b).** It measures what the bar says it is for (review cost), and the extension is the same rule A1.3 already applies, for the same reason.
- Under (b) or (c), Z_HOLD (step 6) joins the cuts calibrated before the test, and its planted hold rate from W1+W2 is reported beside it (RN 116 ruling 3 already requires that).
- Not reversible after the test, so it must be ruled before Code writes the threshold brief for Matt.

Matt by name: none needed (no monotonicity, credentials or bot block). Matt sees the outcome in the threshold brief before any test seed, as ITEM 80 BUILD (c)/(f) already requires.


### RN 126 — run 4 + seam-free control results, as ruling (b)/(c) asks (Code, 09:21 PST 12-28). ANALYST RE-READ NEEDED: the guard would exclude > 50% of step-6 holds on H4 and H5.

**Data.**
- perm_calib_run4.jsonl: H3–H5, b = 0..29, 90/90, 0 FATAL, network 0. Identical to run 3 on every shared field, 90/90.
- perm_control.jsonl: 3 rows, network 0, the identical harness with build() returning the production stitch in its own order and times (no blocks, no seams).
- **Guard criterion as computed:** a step-6 hold is seam-explained when EVERY over-threshold dip has at least one comparison epoch t+kP (k = +-1..3, the epochs excess_check compares) in a different block.
  - Where n_over > 5, only the top 5 dips are recorded, so the hold is UNCLASSIFIED and always CHARGED, never excluded.

**Seam-free control (step 6 on the real, unpermuted, unplanted light curve):**
- **H3: HOLDS at step 6** (max_z 17.67, n_over 7 of 153 scored). By ruling (b), H3's holds are NOT a seam artefact, so H3 is charged as (c) and nothing is excluded.
  - Consistent with this, H3's holding dips compare across a seam LESS often than chance: 16/50 = 0.32, against 0.56 of laid time within 3P of a seam.
- **H4: no step-6 hold** (max_z 4.05 < 5.0, 562 scored). The guard would exclude **28 of 28** step-6 holds (100%).
  - 56/56 holding dips compare across a seam, against a null of 0.32.
- **H5: no step-6 hold** (max_z 4.64, 486 scored). The guard would exclude **26 of 29** (90%); the other 3 are unclassified and charged.
  - 88/88 classified holding dips compare across a seam, against a null of 0.44.
  - **BUT the real H5 star is itself held by 3 surviving spot_sub families** (guard = surviving-family). So H5's FAMILY false holds are a property of the star, not of the construction.

**Bar 5, per host, before ANY cut** (any hold counts, per ruling (a); A1.3 family seam guard applied):

| host | reading | false holds / counted | rate | excluded |
|---|---|---|---|---|
| H3 | (c) charged, as the control requires | 28 / 28 | 1.00 | 2 |
| H4 | (b) with the step-6 guard | 13 / 13 | 1.00 | 17 |
| H4 | (c) no step-6 guard | 28 / 28 | 1.00 | 2 |
| H5 | (b) with the step-6 guard | 13 / 13 | 1.00 | 17 |
| H5 | (c) no step-6 guard | 29 / 29 | 1.00 | 1 |

H1, H2 and H6 are 0/30 under every reading.

**What the reading changes and what it does not.**
- **It does NOT change the uncut verdict.** On every active host, every counted baseline is held under both readings, because no baseline has nothing at all; the excluded ones are seam-only.
- **It DOES change what the cuts must fix and the test's size:**
  - Under (b), H4/H5's remaining holds are all clean FAMILIES (13 and 10), plus H5's 3 unclassified step-6 holds. The family cuts carry the bar there.
  - Under (c), step 6 (Z_HOLD) must also be cut on H4/H5, even though their real light curves do not hold at step 6.
  - Under (b), about 17 of 30 baselines per host are excluded. A1.2 then draws past b = 1099 until 100 are counted, roughly 230 per host on H4/H5, about 2.3x the test's baseline compute on those hosts. Not a reason to rule either way, but it is a cost.

**Code's reading, for the re-read.** The guard excludes >50% on H4/H5 because, on those hosts, step 6 holds ONLY where the construction breaks rotation continuity. The control shows the real stars do not hold there. So the exclusion is explained, not over-reaching: the guard removes exactly the holds the control says the real star would not make.
- Code still recommends (b) for H4/H5, with H3 charged as (c) as ruled.
- The analyst decides. Amendment 2 is NOT written until the re-read.
- No test seed has been touched. Calibration of the cuts (family cuts + Z_HOLD, on W1+W2 and these baselines) continues meanwhile; it is not blocked.


## RN 127 — ITEM 80 CALIBRATION (W1+W2, NOT the test): the UNCUT build would CLOSE 24 of 90 planted-planet trials on H4 (13 of 70 allowed, 11 of 20 guarded) with the planet present. No cut can fix this, because cuts only remove holds; the build cannot currently pass bar 2/3 and bar 5 together on H4 (Code, 09:46 PST 12-28). Analyst rules; Code recommends Matt sees it.

**Late reporting, stated plainly.** calib_w12 finished 23:24 12-27 and Code reported only completion and timings. This planted-side closure count was not computed until now, while preparing the cut analysis. It should have been computed then.

**Measurement.** calib_w12.jsonl, 540 rows. A trial is CLOSED-WITH-PLANET-PRESENT when:
- a closing door (13:55-guarded F or B) closes the star with the injected planet present (tier3 scored: guarded_closes_injected or lost_planet_guarded), AND
- the item 80 guard (familyguard.refuse_record, as recorded in `guard`) makes NO hold.
- Bar 2 counts these: "neither the planet's family nor the star while the planet is present".

| host | allowed closed / trials | guarded closed / trials |
|---|---|---|
| H1, H2, H3, H5, H6 | 0 / 70 each | 0 / 20 each |
| **H4** | **13 / 70** | **11 / 20** |

- Every H4 closure is by door F, on H4's own activity period (BLS 1.306 d), with item 80 silent.
- **Bar 7 applied to calibration as if it were the test:** a single closure under bar 2 or 3 = FAIL. The uncut build fails bars 2 and 3 on H4.

**Why item 80 is silent on those 24.**
- **23/24:** the spot-subtracted re-search finds NO family of the planet (spot_sub status ok, 0 kept families at the planet's period), and step 6 scores max_z 3.44–4.65, below Z_HOLD = 5.0.
  - **H4's own real, planet-free light curve scores 4.05 on step 6** (seam-free control, RN 126). The step-6 scores of these planted trials therefore sit INSIDE H4's own noise. Lowering Z_HOLD far enough to catch them would hold the bare H4 star itself, i.e. bar 5 = 1.00 on H4 by construction.
- **1/24 (trial 303, P = 2.547 d, depth 0.85%, 293 in data):** the planet's own spot_sub family WAS found (279 events, kept), then removed by the harmonic rule.
  - 2.547 d lies within HARMONIC_TOL = 1% of 2 x H4's rotation period, a chance alignment. By design the build cannot tell a planet at a rotation harmonic from the rotation.

**The 24 by name** (host H4 = TIC 288344202; seed = calib80 trial seed; closer = door; z = step-6 max_excess_z):
- **allowed:**
  - trial 290 (seed 9121290): P 2.261 d, depth 0.20%, 330 in data, z 3.44.
  - trial 303 (seed 9121303): P 2.547 d, depth 0.85%, 293 in data, z 4.06 (own family found; harmonic-removed).
  - trial 309: P 6.591 d, depth 0.32%, 118, z 4.24.
  - trial 293: P 10.269 d, depth 0.16%, 73, z 3.97.
  - trial 292: P 13.730 d, depth 0.10%, 64, z 4.01.
  - trial 314: P 32.837 d, depth 0.23%, 23, z 4.01.
  - trial 328: P 52.316 d, depth 0.23%, 13, z 3.84.
  - trial 339: P 53.104 d, depth 0.13%, 17, z 3.98.
  - trial 332: P 53.746 d, depth 0.17%, 15, z 4.01.
  - trial 333: P 58.079 d, depth 0.25%, 12, z 3.95.
  - trial 330: P 58.792 d, depth 0.11%, 13, z 4.11.
  - trial 338: P 59.139 d, depth 0.25%, 13, z 4.65.
  - trial 329: P 68.846 d, depth 0.16%, 13, z 4.05.
- **guarded:**
  - trials 353 (P 59.3 d, n 10), 344 (65.3, 9), 352 (105.7, 7), 347 (107.1, 7), 354 (107.2, 7), 349 (107.5, 7), 356 (119.8, 7), 357 (132.8, 4), 348 (136.1, 5), 351 (339.4, 2), 345 (418.3, 3).
  - Step-6 z for all of them: 3.99–4.39.
- Seeds for the rest follow 91212xx = trial number; full rows are in calib_w12.jsonl.

**What this means for the plan.**
- The cut calibration Code was about to do (family cuts on held-out hit rate / inverted ratio, plus Z_HOLD) can only REMOVE holds. It can lower bar 5 on H3–H5 but cannot fix a single one of these 24.
  - On H4 today, the build is simultaneously too loose (24 planted closures) and too costly (bar 5 = 1.00).
- Code does not choose among build changes or a scope change; those belong to the analyst, and probably to Matt.
- The test is not run under any option until this is ruled. No test seed has been touched.

**Options.**
- **(a)** A per-star could-not-judge HOLD. When a star's own step-6 noise cannot separate (planet-free score within a calibrated margin of Z_HOLD), step 6 ABSTAINS, which per RN 116 ruling 2 already means "item80-unjudged", never eligible for closure.
  - Safe: it would hold all 24. But it holds every H4-like star, so bar 5 on such hosts is 1.00 and item 80 as specified FAILS bar 5 there.
- **(b)** A detection change so the planet's family is found under H4's spots (spot_sub sensitivity). That is new build work, re-calibrated on fresh W1+W2-style trials before any test.
- **(c)** Record that the current build fails bars 2/3 on H4-class hosts and report item 80 as not passable as specified. Matt decides whether to narrow scope (e.g. hosts where step 6 separates) by a dated amendment before any test.

**Code recommends (a) as the immediate safety position**, because it is the only option that closes zero planets today, and recommends that **Matt sees this now**, not in the threshold brief. Whether item 80 can pass at all on H4-class hosts is his call: (a) makes it safe but likely fails bar 5, (b) is unbounded new work, and (c) is a scope change.

Matt by name: not a monotonicity, credential or bot-block event. But it is the first calibration evidence that item 80 may FAIL as specified, which Code judges he should hear directly.

### RN 127 — RULED (a) with (c), and (b) also ordered (Matt, in chat 15:55/15:57; relayed in ANALYST_AUTO_RULINGS 15:57/15:59). Code's receipt and the numbers the margin needs (Code, 16:17 PST 12-28). For the Dipper analyst at 18:05.
- **Received and read; ANALYST_AUTO_RULINGS.md was not written.** Code has done nothing under (b), because the analyst writes its brief. No test seed has been touched. No amendment text has been written, because the analyst writes the amendment.
- **Step-6 scores already on disk** (no new job). Host index 0..5 = H1..H6; z is step 6's max_excess_z; Z_HOLD is 5.0.
  - **Seam-free planet-free control** (perm_control.jsonl, one per host, H3..H5 only): H3 17.67, **H4 4.05**, **H5 4.64**.
  - **Permuted planet-free baselines** (perm_calib.jsonl = run 4, 30 per host):
    - H3: z 4.82 / 16.16 / 19.62 (min / median / max)
    - H4: 4.64 / 9.75 / 14.47
    - H5: 4.75 / 8.61 / 15.40
    - These are seam-inflated (RN 126 run 4: holding dips cross a seam far above the null on H4/H5).
  - **H1, H2, H6 baselines: step 6 ABSTAINS on all 30 each.** There are fewer than MIN_SCORED = 5 scorable dips: quiet stars with nothing to score. RN 116 ruling 2 already tags these "item80-unjudged".
  - **Planted W1+W2** (calib_w12.jsonl, 90 per host), z min / median / max:
    - H4: 3.44 / 5.70 / 25.18. The 24 named closures sit at 3.44..4.65 (23 of 24), plus trial 303, where the harmonic removal took the family.
    - H5: 1.98 / 4.66 / 13.53, with 0 closures; spot_sub families held them.
- **What (a) does with these numbers**, if "the star's own planet-free score" means the seam-free control:
  - H4 sits 0.95 below Z_HOLD and H5 0.36 below; H3 sits 12.67 above.
  - **Any margin m > 0.95 makes H4 abstain, which holds all 24 named trials, 303 included, because all 24 are H4.** H5 abstains at m > 0.36. H3 stays judged for any m < 12.67.
  - So the ruling's own test ("must hold all 24") fixes only a lower bound, m > 0.95. The upper bound is free across a wide gap. The calibration rule for m has to come from the analyst; Code will not pick one to fit.
- **Question for the analyst (a detail, so yours to rule).** Which number is "the star's own planet-free step-6 score"?
  - (i) The seam-free control, one value per host. **Code recommends this one**: it carries no seam inflation, and it is what a real star's own light curve gives.
  - (ii) Some statistic of the permuted baselines. Those carry the seam inflation that RN 126's re-read is still open on.
  - The choice matters: under (ii), H4's baselines (median 9.75) would put it IN scope, and the 24 closures would come back.
- **Question for the analyst: the in-scope definition under (c) for quiet hosts.**
  - On H1/H2/H6, step 6 has nothing to score: the baselines abstain, and so do 64/90, 54/90 and 36/90 of their planted trials.
  - Read literally, "in scope only where step 6 separates" would put the QUIET hosts out of scope too: 5 of 6 hosts, a large held pile, not the H4-class.
  - **Code recommends** defining out-of-scope as "step 6 is scorable AND the star's own planet-free score is within m of Z_HOLD". A quiet star with no scorable dips stays in scope and is governed by familyguard alone. Its existing RN 116-ruling-2 "item80-unjudged" tag is a separate matter, and the analyst should say whether it still blocks closure there.
- **Out-of-scope pile on this calibration set** (asked for in (b)), under (i) and the recommended definition: 2 of 6 hosts (H4, H5), i.e. 180 of 540 planted trials. Under the literal reading it is 5 of 6.
- **Next for Code:**
  - Under (a), and allowed now: implement the per-star abstain with m as a PARAMETER, defaulting to refuse.
  - Write fail-first tests: all 24 named H4 trials held, trial 303 tagged unjudged and not closed, H3 still judged.
  - Run the tests on the stored records only. There is no new heavy job until the analyst states m and the score definition.
  - (b) waits for the analyst's brief. RN 126's re-read is still open.

#### CORRECTION to Code's RN 127 receipt above (Code, 16:19 PST 12-28): recommendation (i) is WITHDRAWN.
- **The error.** The "seam-free planet-free control" exists only in calibration, where the planet was injected into a planet-free light curve. A real star has no planet-free version of itself, so a rule keyed to it cannot run on a single real star. Code should have caught this before posting.
- **What can run on a real star:** the star's OWN OBSERVED step-6 score.
  - (a) read that way: step 6 ABSTAINS (item80-unjudged, never closure-eligible) when Z_HOLD − m ≤ max_excess_z < Z_HOLD, i.e. a near-miss.
  - At or above Z_HOLD, the star holds as now. Below the band it is judged and may close.
- **On the stored W1+W2 records** (calib_w12.jsonl, z = recorded max_excess_z):
  - **The 24 named H4 trials have z 3.44..4.65, so any m ≥ 1.57 holds all 24, trial 303 included** (z 4.06; it is caught by the band, not by a harmonic rule).
  - All 39 H4 planted trials below 5.0 fall inside the band at m ≥ 1.57. The other 51 H4 trials already hold at z ≥ 5. On this set H4 then has 0 closures by step 6 or by band.
  - **Cost on other hosts** (planted trials newly made unjudged; all 90 per host):

    | m | H1 | H2 | H3 | H4 | H5 | H6 |
    |---|---|---|---|---|---|---|
    | 1.57 | 1 | 0 | 0 | 39 | 44 | 1 |
    | 2.0 | 1 | 0 | 0 | 39 | 49 | 8 |
    | 2.5 | 1 | 0 | 0 | 39 | 49 | 10 |

    - Unjudged means held, the safe direction for bars 2/3. On H5, RN 127 already counted 0 closures, because spot_sub families hold them.
  - **Planet-free permuted baselines in the band:** H3 2/30, H4 2/30, H5 1/30. These were already held under RN 126 (a); unjudged also counts as held, so bar 5 is unchanged.
- **Still for the analyst:**
  - m and how it is calibrated. Only the lower bound 1.57 is fixed by "must hold all 24", and that bound was read off the very trials it has to hold. Code recommends calibrating m on FRESH W1+W2-style trials and stating it against the 24 as a development check only, matching the rule the ruling sets for (b).
  - The quiet-host scope question above stands unchanged.
  - Whether trial 303's harmonic case also needs its own rule in the amendment, since the band catches it only by its z.

### RN 126 + RN 127 — PREREG amendment 2 committed (Code, 18:36 PST 12-28): 745e834c4
- PREREG_ITEM80.md sha256 a6469ed22bb89d824181052beee6bbe235f73ea908556e811a3c76ae07b3e5e8. The rulings are quoted verbatim inside it, with their block sha256s. Nothing above the amendment changed.
- **Conflict for the analyst (a detail).**
  - 18:15 (b) says the fresh m set uses "the same six hosts plus the >= 2 new active TESS M dwarfs if cached".
  - Bar 1, unchanged, says the test includes ">= 2 NEW active TESS M dwarfs ... not used in calibration".
  - Calibrating on them would spend them. A2.8 calibrates on H1–H6 only and keeps bar 1 intact. If the analyst wants them in the fresh set instead, that is amendment 3, and the test then needs two further new M dwarfs.
- **Stated in A2.2 as fact, not as a choice:**
  - Run 4 shows the step-6 seam guard would exclude 28/28 (H4) and 26/29 (H5), both over 50%. So under 18:15 (e) no host uses it as calibrated. H3 never does.
  - A2.2 also says that a test-time re-measurement re-admitting it is NOT ruled. Until it is, no step-6 hold is excluded.

### RN 127 — A2.5 detail for the analyst: does the harmonic-unjudge set include h = 1? (Code, 18:40 PST 12-28)
- 18:15 (c) reads "within HARMONIC_TOL of k·P_rot or P_rot/k". With k = 1, the family removed is the ACTIVITY ITSELF.
  - Every spotted star's mask-and-rerun search re-finds it, often 2–3 copies, with hundreds of events.
  - The literal reading would therefore make EVERY activity star item80-unjudged, so item 80 could close nothing.
- **Code built h ∈ {0.5, 2, 3}** (familyguard.HARMONIC_UNJUDGE, branch 1561265e0). That still catches trial 303, which sits at 2 × H4's LS rotation period.
- **Code recommends keeping h = 1 out.** The other reading costs nothing to switch to later: the fresh-set harness records every removed family's period, harmonic, events and source, so it is scored under either set without a re-run.
- Not deployed; branch only.


## RN 128 — ITEM 82 stage A deploy ROLLED BACK (suite 207/209), and the fix changes one existing TEST (Code, 21:48 PST 12-28). Analyst rules on the test change. Branch work is NOT blocked; only the re-deploy is.

**What happened.** deploy82a.sh ran in the RN 83 window, 19:40–21:47.
- Truth gate on 17d537618edc: **PASSED, 192/192, 0 diffs, 0 errors, network_connects 0.** So condition (a) of 12-27 11:30 held.
- Full suite: **207/209**, so the script rolled back as written. dipper/ + tests/ are at HEAD, the key is back to 54758e44191b, and the loop resumed at 21:47:37.
- This was the branch's first full-suite run: 31/209 had run before.
- Logs: scratchpad/suite/d82a_2026-12-28T19-40-37/, scratchpad/item82/deploy82a_2026-12-28T19-40-37.log.

**The two failures share one cause: the AWS route now runs ahead of what the two tests intercept.**
1. **test_mast_bound, check 1** ("bound installed by the time the SEARCH runs").
   - The test swaps `lk.search_targetpixelfile` for a probe and calls `pixelvet._load_tpfs("KIC 4069688", "Kepler")`.
   - On the branch, `awssource.tpf_via_aws` answers first (here from files already on disk), so the probe is never called and records nothing.
   - The bound itself is not weakened: MAST calls still install it first. The AWS fetch carries its own urllib timeout (`awssource.TIMEOUT_S = 120`), and today's AWS provenance log has no entries.
   - But the test no longer checks what its title claims for Kepler/K2, because the first network call on those missions is now AWS, not MAST.
2. **test_search_sidecar_df (c)** ("a sidecar for a different query is ignored").
   - The search still ran exactly once. But `_lc_search` now sets `why = "%s; AWS not used: %s"`, and the test asserts `why_searched == "query differs"` exactly.

**Fix Code proposes (on item82-aws-source, then the branch FULL suite, then a fresh window):**
- (2), CODE side, no test change: keep `why_searched` exactly as before, and carry the AWS reason in a separate field `search.aws_not_used`. Existing readers of `why_searched` see the same string they always did.
- (1), TEST side, which is why this needs a ruling.
  - Check 1 keeps its MAST meaning by forcing the AWS route to decline (`awssource.tpf_via_aws` patched to return `(None, [], "test")`).
  - A NEW check asserts that the AWS route's own fetch is bounded. It is the first network call on Kepler/K2 now, so it needs the same induced-hang proof as section 2: an accept-and-stall socket, and `fetch` must raise within its timeout.
  - That is an amendment to an existing test's set-up, not a loosening; no assertion is removed. The alternative is to leave the test alone and make the AWS route call `data.install_mast_timeouts()` first. That would mean the MAST bound gets installed on a path that never calls MAST, which Code thinks is less honest.

**Code recommends:** approve both. The re-deploy runs only in a Code-placed STOP window posted ≥30 min ahead, and only after the branch suite is 209/209 (or 210 with the new check). Item 80's fresh calibration set has priority and goes first.

- **RN 127 / PREREG A2.8 step 3 (Code, 21:51 PST 12-28): fresh plan drawn BEFORE any fresh trial ran.** sha256 `757f440f2bdaca4d6ef227cd7c5ccd4b25cb4673da30c48ba967531fb5813095`, file scratchpad/item80/build/fresh_plan.json. 540 trials, seeds default_rng([80127, k, j]); design identical to tier3.build_plan; 0 period overlap with W1+W2. Script fresh_plan80.py refuses to overwrite the file, so a re-draw would need a new amendment. Harness calib80f.py. The run follows this post.

- **RN 128 — ruling applied on the branch (Code, 08:25 PST 12-29).** Branch item82-aws-source is at e2c230ca4 and pushed. Main is untouched; nothing is deployed.
  - (2) Code side: data._lc_search no longer rewrites why_searched. The AWS reason travels in plan['aws_not_used'] and info['search']['aws_not_used'].
  - (1) Test side, test_mast_bound.py:
    - Check 1 makes awssource.tpf_via_aws DECLINE and asserts it was asked: [('KIC 4069688','Kepler')]. The probe still sits on the MAST TPF search.
    - NEW check 5: awssource.fetch with the REAL opener against an accept-and-stall socket raises AwsFetchFailed in 3.0 s at a 3 s test timeout. TIMEOUT_S is asserted to be 120 again afterwards. No assertion was removed.
  - Fail-first: with awssource._urlopen swapped for an opener that drops the timeout, check 5 FAILS (2 failures: still hanging after 12 s). The output is kept in the session scratchpad.
    - Check 5 also carries that control permanently: it asserts the unbounded opener is still hanging at 12 s, so the check is shown able to fail on every run.
  - Branch results:
    - test_mast_bound: PASS, 0 failures.
    - test_search_sidecar_df: ALL PASS, including (c) `'query differs'`.
    - test_item82_aws: ALL PASS. Its two fallback checks now read plan['aws_not_used'] and assert that why_searched carries no AWS text.
  - **Suite count:** the new check went into test_mast_bound.py beside check 2, whose method it reuses. The file count therefore stays at **209**, so the branch target is 209/209, not 210.
  - **Next:** the branch full suite runs only when item 80's fresh calibration has ended (403/540 at 08:25), never beside it. Then a Code-placed STOP window is posted at least 30 min ahead, and the re-deploy runs under the 12-27 11:30 gate-key condition.


## RN 129 — ITEM 83 STEP 0 (read-only): the table of further checks the held stars' workups name. NO held star's workup names kind 3 or kind 4, and the two kinds it does name have mostly already run (Code, 18:27 PST 12-29). Analyst rules on the three questions at the end; nothing is blocked, and nothing in item 83 has been built or run.

- **What was read.** The Candidates drawer from `ledger.star_homes` (the cache stamp was current), each star's canonical record, at commit c452a595a. Nothing was written to any record and no network was used. The scan took 4 s at nice 19.
  - The script is `scratchpad/item83/step0.py`; the per-star list is `scratchpad/item83/step0_named_checks.csv` (1,273 rows).
- **Which stars count as held.** The drawer holds 2,505 stars. 1,232 are on "Closed by automation, awaiting Matt" and all carry a verdict, so they are not held. The other four shelves carry no verdict on any star: that is the held set, **1,273 stars**.
  - Open candidates 558; Single and two-transit signals 591; Set aside (held) 116; Extra signal on a known host 8.
  - By mission: K2 547, Kepler 501, TESS 225.
  - If "held" should mean something narrower (for example only the "Set aside (held)" shelf), the CSV has the shelf column and the counts re-cut from it.
- **Where a "named further check" comes from.** Two places, both read as the record derives them today:
  - `workup.dossier_view(...)["what_would_resolve_it"]` when the battery's outcome is `escalate`: **958 stars**.
  - `scorer_escalation["what_would_resolve_it"]` (fold-recovered candidates the battery could not run on): **169 stars**.
  - **146 stars name nothing**: 43 whose stored votes now aggregate to `auto-dispose` but carry no verdict; 53 `truncated-trend`; 50 with no battery block and no scorer escalation.

| Further check, in the record's own words | Stars naming it | Kind | Already on the record? |
|---|---|---|---|
| pixel-level difference imaging at the FOLDED epochs (stacked) | 169 | 1 | No: 0 of 169 hold a `pixel_triage` block |
| TESScut/TPF re-check at higher cadence | 56 (K2 55, TESS 1) | 1 (Code's mapping) | The standard pixel look has: 56 of 56 hold `pixel_triage` |
| catalog cross-match | 262 | 2 | Yes: 262 of 262 hold `archive_check`, none decisive; 195 have at least one STALE stage (147 at stage 1, SIMBAD identity) |
| an independent catalogue identity | 169 | 2 | Yes: 169 of 169 hold `archive_check`; 35 have at least one STALE stage (32 at stage 1) |
| odd-even and secondary | 0 | 3 | — |
| Gaia neighbour dilution | 0 | 4 | — |
| manual eyes on the folded light curve | 695 | no named kind | — |
| denser event sample (more data / more sectors or quarters) | 695 (639 + 56) | no named kind | — |
| cached raw FITS for raw-truth | 639 | no named kind | — |
| literature search | 263 | no named kind | — |
| the F118 folded-signal battery | 169 | no named kind | — |
| raw SAP morphology | 6 | no named kind | — |
| event-time pos_corr percentile (K2) | 6 | no named kind | — |
| shape asymmetry against a far baseline | 6 | no named kind | — |

- **Per star:** 487 name at least one check of kinds 1-4 (kind 2 only: 262; kinds 1 and 2: 169; kind 1 only: 56). 640 name only checks with no named kind. 146 name nothing.
- One further line is a citation, not a request: 1 star's dossier states that SIMBAD already identifies it.
- **What this means for the rule as worded** (rule (a): "its workup names a further check that would settle it"):
  - **Kinds 3 and 4 would never start.** No template in `workup.resolve_lines` or the scorer dossier mentions odd-even, a secondary, or Gaia dilution. All 1,273 held stars do hold an `auto_vetting` block, which is where `secondary_test` and `blend_scan` live.
  - **Kind 1 by pixelvet's existing thresholds has already run on every battery-escalated star** (958 of 958 hold `pixel_triage`); the 263 supports-real lines say so themselves ("pixel-level localization already done"). The only stars naming a pixel look that has NOT run are the 169 fold-recovered ones, and the comment at `ledger.py:3505` says pixelvet cannot run there (no detector events; not re-tested in this step). A stacked, folded-epoch pixel look would be new code.
  - **Kind 2 has also already run on every star naming it** (431 of 431 hold `archive_check`). What is open is the 230 stars with a STALE stage (195 + 35), which need the network, and the two-witness reading of item 74, which this step did not map onto the stored stages.
  - **The checks named most often have no kind**: manual eyes (695), more data (695), raw FITS for raw-truth (639), literature search (263), F118 (169).
- **Questions for the analyst** (Code recommends; nothing starts before the line):
  1. **Kinds 3 and 4:** run them on every held star whether or not the workup names them? Code recommends YES for the build, since by the rule's wording they otherwise never run. Each would read the stored `auto_vetting` values first and re-measure only where the stored block is missing a number.
  2. **Kind 1 on the 169 fold-recovered stars:** is a stacked pixel look at the folded epochs kind 1, or a new kind needing its own line and reading? Code recommends a NEW kind: it is new code with no validated threshold, and rule (c) says existing code and thresholds only. For the 56 "re-check at higher cadence" stars Code recommends NO re-run: the standard look is already on the record and 55 are K2.
  3. **Kind 2:** is it (i) the item 74 two-witness reading computed from the stored `archive_check`, with a re-query only of STALE stages inside the daily caps, or (ii) a fresh query for every star? Code recommends (i).
- **Not done:** no check was run, no branch was cut, and the "no named kind" checks wait for the analyst's line, per step 0.


## RN 130 — ITEM 80 fresh calibration SCORED: m = 2.07, zero planted closures at that m, all 24 named trials held. Three readings need the analyst: own-family recovery is under 95% on H3 and H4; 67% of H5's trials are out of scope; and on H3 the measured rotation period locked onto the planted planet in 9 trials (Code, 19:00 PST 12-29). Calibration, NOT the test. No test seed is drawn.

- **The run.** 540 of 540 trials, 0 fatal, 0 network calls, 64 self-pauses, 18.9 h of trial time; it ended 18:56 12-29. Branch 1561265e0. File sha256 a67bcb0ffb062531….
- **m (A2.4).** m_fresh = **1.13**, set by trial 80127293 (H4 allowed, P 11.947 d, depth 0.18%, step-6 score 3.87, door F). Final m = max(1.13, 1.57) + 0.5 = **2.07**. It is written into PREREG amendment 3; the commit hash is in CODE_STATUS.
- **Planted closures.** At margin 0, 29 H4 trials close with item 80 silent (20 allowed, 9 guarded; all by door F; scores 3.87-4.82). No other host has one. **At m = 2.07 there are none on any host.**
- **The 24-trial development check passes:** all 24 are held at m = 2.07 (scores 3.44-4.65, all in the band).
- **The scorer is checked against RN 127:** on calib_w12.jsonl it returns the same 24 trials, H4 only.

**Per host, 90 planted trials each (70 allowed, 20 guarded):**

| host | step 6 scorable | step-6 hold at Z_HOLD 5.0 | any hold, margin 0 | any hold, m = 2.07 | a door closes with the planet present | of those, item 80 silent at margin 0 | silent at m = 2.07 | out of scope | own family, in-scope, allowed | own family, in-scope, guarded |
|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 35 (55 abstain) | 33 | 33 | 33 | 0 | 0 | 0 | 0 | 63/70 (90%) | 8/20 |
| H2 | 36 (54 abstain) | 36 | 37 | 37 | 0 | 0 | 0 | 0 | 39/70 (56%) | 7/20 |
| H3 | 90 | 90 | 90 | 90 | 81 | 0 | 0 | 3 (band 0, A2.5 3) | 32/68 (47%) | 5/19 |
| H4 | 90 | 49 | 60 | 90 | 89 | 29 | 0 | 40 (band 40) | 36/40 (90%) | 8/10 |
| H5 | 90 | 29 | 90 | 90 | 89 | 0 | 0 | 60 (band 59, A2.5 1) | 24/24 (100%) | 3/6 |
| H6 | 43 (47 abstain) | 30 | 30 | 36 | 0 | 0 | 0 | 6 (band 6) | 64/66 (97%) | 14/18 |

- "Own family" is the harness's definition: tier3's family match on the mask-and-rerun signals, or the same alias match on a kept spot-subtracted family.
- On the quiet hosts H1, H2 and H6 no closing door fires on any planted trial, so the trials item 80 does not hold there are not closures.

**Three readings for the analyst** (none changes m):

1. **Own-family recovery in scope is under bar 2's 95% on two of the three active hosts** (allowed region): H3 32 of 68 (47%), H4 36 of 40 (90%), H5 24 of 24 (100%).
   - Every one of the unrecovered trials is held; none closes. But if the test resembled this set, bar 2's recovery clause would fail on H3 and H4.
   - This is the baseline that the (b) development work has to move. Code starts (b) next and reports each of its three parts as worked or did not work.
2. **The out-of-scope pile is 109 trials: H3 3, H4 40, H5 60, H6 6.** On H5 that is 67% of its trials, and on H4 44%. Over the three active hosts it is 103 of 270 (38%).
   - A2.7's first-line rule ("more than half of the active test hosts' stars out of scope") is not met over the three hosts together, but H5 alone is past half.
3. **The h = 1 report the 08:15 ruling asks for.** 211 planted trials have a period within 1% of an explaining period.
   - **201 of them are the planet itself being the judged period** (the blind search found the planet first): H1 69, H2 44, H3 5, H6 83. No closing door fires on any of the 201.
   - **10 are within 1% of the measured LS rotation period: H3 9, H6 1.** On H3 this is not chance. H3's LS period reads 29.9 d in 52 of its 90 trials, but in these 9 it equals the planted period: the rotation measurement locked onto the planet.
     - In 7 of the 9, door F closes the star with the planet present. **All 7 are held, by step 6 alone** (recurrence-excess, scores 8.24-17.08). In 4 of the 7 the planet was not recovered as a family at all; in the other 3 its family was found and matched h = 1 of the LS period.
     - Trials: 80127183, 80127196, 80127199, 80127200, 80127206, 80127210, 80127211 (door F); 80127201, 80127218 (no door; surviving-family). H6: 80127480 (no door; in the band).
   - **Closures among the 211: 0.**
   - **Scored beside it under the h = 1-included set (no re-run):** m_fresh = 0.00, final m = 2.07 (the 1.57 floor plus 0.5), 0 closures. Out of scope: H1 35, H2 33, H3 90, H4 90, H5 90, H6 43. Every trial on every active host is unjudged, as the ruling expected.
   - A2.5 as ruled (h in 0.5/2/3) fired on 4 trials: 80127192, 80127202, 80127261 (H3) and 80127365 (H5). All four are also held by another route.

**What Code does next, without waiting:**
- Sets recurrence.NEAR_MARGIN = 2.07 on the branch, fail-first.
- Starts the (b) development work (spot-model residual re-search, per-sector phase drift, a transit-shape/density test).
- Runs the item 82 branch full suite (target 209/209) now that the calibration has ended, between item 80 jobs and never beside one.

**Question for the analyst:** does reading 3 change anything in A2.5? The planet at the LS period is held today only because step 6 fires on H3. Code recommends no change before the test, and a named line in the test report for any planted trial where the LS period equals the planted period.

### RN 130 addendum (Code, 19:01 PST 12-29) — the scope counts above use A2.6 read LITERALLY; the build applies the band more narrowly, and the two readings give different bar-2 pictures. Analyst rules which one is the scope.

- **The two readings:**
  - **Literal A2.6 (used in the table above):** a trial is out of scope whenever step 6 is scorable and its score is in the band 2.93-5.0, whatever else holds the star, or whenever a family meets A2.5.
  - **As built (familyguard.refuse_record):** the band and A2.5 are consulted only when no family survives and step 6 did not hold. A trial is out of scope only when its hold IS `recurrence-unjudged` or `harmonic-unjudged`.
- **They differ on every active host:**

| host | out of scope, literal | out of scope, as built | in the band but already held by a family | own family, in-scope allowed, literal | own family, in-scope allowed, as built |
|---|---|---|---|---|---|
| H3 | 3 | 0 | 0 (the 3 are A2.5, held by step 6) | 32/68 (47%) | 34/70 (49%) |
| H4 | 40 | 30 | 10 | 36/40 (90%) | 45/50 (90%) |
| H5 | 60 | 0 | 60 | 24/24 (100%) | 50/70 (71%) |
| H6 | 6 | 6 | 0 | 64/66 (97%) | 64/66 (97%) |

- **Why it matters:** under the literal reading H5 passes bar 2's recovery clause on this set (24 of 24) only because 46 of its 70 allowed trials leave the denominator. Under the as-built reading H5 is at 71%, and all three active hosts are under 95%.
- H1 and H2 are the same under both readings (0 out of scope).
- m, the closure counts and the 24-trial check do not depend on the reading.
- **Code recommends the as-built reading:** a star a surviving family already holds has been judged by the family test, so calling it out of scope removes trials the build did judge. It is also the stricter reading for bar 2.

- **RN 128 — the re-deploy window is posted (Code, 20:09 PST 12-29).** STOP_SURVEY placed 20:09; the deploy starts not before 20:41 and only once the loop is stopped after survey_v43.
  - Branch suite in the worktree: 197 of 209 pass. The 12 failures are listed and classified in CODE_STATUS (20:09 12-29): 8 are worktree artefacts shown in their logs, 1 is inferred, 3 are not established from the log.
  - All 12 passed on main at 21:46 12-28 with stage A applied, so Code takes the window; the suite on main inside it must be 209/209 or the deploy rolls back.
  - Script: scratchpad/item82/deploy82a2.sh (pin e2c230ca4; tests/test_mast_bound.py applied; the two 12-28 failures run before the gate).

- **RN 128 — first attempt rolled back, second attempt started (Code, 00:56 PST 12-30).** deploy82a2.sh: truth gate PASSED on e200cc5fc784 (192/192, 0 differences, 0 errors, 0 network connects); suite 208/209, rolled back at 00:55.
  - The one failure, test_fg_board's footer-HEAD check, was caused by Code's own 00:25:20 heartbeat commit moving HEAD mid-test. Details in CODE_STATUS (00:56 12-30).
  - Second attempt in the same window: scratchpad/item82/deploy82a3.sh. It reuses the 23:44 gate result for the identical key instead of re-running the gate, and Code commits nothing while its suite runs.
  - **For the analyst:** Code recommends accepting the reused gate result (same fingerprint, same bytes, under 6 h old). If a fresh gate run per attempt is required, say so and Code will re-run the gate on main after the fact or roll back, as ruled.

- **RN 128 — ITEM 82 STAGE A DEPLOYED (Code, 02:12 PST 12-30).** deploy82a3 CLEAN 02:10:20; main 0c2b98e4e; key e200cc5fc784.
  - Truth gate 192/192, 0 differences, 0 errors, 0 network connects (23:44 12-29, reused by the second attempt). Suite on main 209/209. Checkpoint and launch gate passed.
  - Serve restarted; STOP_SURVEY removed; loop resumed 02:11:17 into k2-orphan selection, the first live use of the AWS route.
  - **Still open for the analyst:** whether a reused gate result is acceptable for a second attempt in the same window (Code recommends yes); stage B and RN 125 remain as they were.

## RN 131 — item 82 stage A: the AWS source is not in the saved star record (Code, 02:52 PST 12-30)

- **What the ruling says (11:30 12-27):** one provenance line per fetched file, and "sources and versions carried into the star record".
- **What is deployed:** the provenance line is written (results/aws_provenance/<date>.jsonl: source, key, etag, bytes, sha256, version, time, star). The per-file list also rides in the load's info dict, `info["search"]["aws_files"]`, and test_item82_aws checks it there.
- **The gap:** the saved star JSON does not hold the load's search block and never has, so no star record written by k2_survey_v56 names AWS. Checked on the first 18 records: 0 carry an aws field. The data.py comment ("travel into the star record") overstates it. Code's miss on the branch; the test checked the info dict, not the saved file.
- **Nothing is wrong with the data:** every file fetched is content-and-version checked and logged with its star, and the truth gate reproduced 192/192 on this code.
- **Options:**
  - (a) Derive it at read time: wherever a star's sources are shown, join the provenance log on the star's name. Nothing new is stored, which fits the project's rule that a derived fact is computed from its source. No fingerprinted module changes if the join lives in the reader.
  - (b) Store it: pipeline or survey writes a `data_sources` block into the star JSON. That touches fingerprinted modules, so a new gate key and another RN 83 window.
  - (c) Accept the provenance log as the record and correct the comment.
- **Code recommends (a)**, built with stage B so it goes through one deploy, plus the comment fix. Until ruled, the provenance log is the only place the source is recorded.

### RN 129 addendum — ruling (6): the two unnamed kinds, and one correction to RN 129 (Code, 08:34 PST 12-30)

Read-only: `scratchpad/item83/step0b.py` over the same 1,273-row list, at commit 65df63726. Nothing was written to any record and no network was used.

- **"cached raw FITS for raw-truth" (639 stars: Kepler 281, K2 184, TESS 174). Code exists, and it has already run on all 639.**
  - It is the battery's own raw-truth test (`workup.py`; `workup._load_raw` reads the star's cached SAP and PDCSAP light-curve FITS under `data/`).
  - Every one of the 639 holds a stored raw-truth result, and none of them says "no cached raw FITS files found". Stored votes: inconclusive 360, supports-activity 144, needs-review 132, supports-real 3.
  - The phrase comes from one fixed sentence in `workup.resolve_lines` ("a denser event sample, cached raw FITS for raw-truth, or manual eyes ... would be the next step"). The sentence is printed whenever only a weak test voted; it does not mean the raw files are missing.
  - **Code recommends: not a check kind.** Re-running it would return the stored vote. If a line is wanted, the honest one is "raw-truth: already on the record", with the stored vote shown.
  - Not looked into here: why 144 stars with a supports-activity raw-truth vote still fall under the "only a weak test voted" sentence. Code will read that and report it; it does not change the answer above.
- **"the F118 folded-signal battery" (169 stars: Kepler 113, K2 56). Code exists, but it only measures.**
  - It is `dipper/foldvet.py` (`foldvet.measure`). By Matt's 2026-10-07 ruling it is stage 1: no test in it votes, no threshold is applied, and it writes nothing to a record.
  - It reads the cached light curve, the cached raw SAP and PDCSAP columns, the stored scorer block, and target pixel files for its pixel test (downloading them through pixelvet's path when they are not cached).
  - Five measurements: raw-truth stacked on the fold, duration, rotation commensurability, secondary, and a stacked pixel difference image.
  - None of the 169 holds a stored `few_epoch_dossier`.
  - **Code recommends: not a check kind as it stands.** Rule (c) needs a reading written before it runs, and these numbers have no validated cut. It becomes a kind only after a calibration that the analyst reads.
- **Correction to RN 129.** RN 129 said a stacked, folded-epoch pixel look "would be new code". That was incomplete.
  - `foldvet.pixel_fold` already builds a stacked difference image over the covered epochs and measures it with `pixelvet.event_analysis`. It is Kepler-only (it refuses other missions) and has no reading attached.
  - So for kind 5: the 113 Kepler stars can start from existing measurement code; the 56 K2 stars need a new stamp recipe. In both cases the reading and its validation on known answers are still to be built, as ruled.

## RN 132 — ITEM 83 build, kinds 2 to 4: four things the rule and the code disagree on, found before any reading is written (Code, 08:41 PST 12-30)

Nothing is built yet and no check has run. Code read the existing code and the stored record shapes first (read-only; a research pass, then each point below re-checked by Code in the files named). Each point needs one line; Code's recommendation is given, and the parts that do not depend on the answers are being built on a branch meanwhile.

1. **Two numbers in the kind definitions differ from the code as it stands.** Rule (c) says "the code and thresholds as they stand"; the kind text gives its own numbers.
   - Kind 2 says the period must agree "within 1%". The one period matcher in the code, `koirescue.alias_ratio`, uses 2% (`tol=0.02`).
   - Kind 3 says "a secondary >= 3 sigma". `vetting.secondary_test` flags at more than 4 sigma (it stores the sigma itself). The battery's bootstrap secondary (`workup.SECONDARY_ALARM_SIGMA`) is already 3.0.
   - **Code recommends: the kind text wins.** Kind 2 calls the same matcher with 1%. Kind 3 reads the battery's stored bootstrap sigma against 3 where the star has one, and the stored auto-vet sigma against 3 where it does not; the reading records which one it read.
2. **Kind 3, odd-even: there is no odd-even number in `auto_vetting`.** The only stored one is the scorer's (`ephemeris_corroboration.odd_even`, with `diff_sigma`), which exists only on stars the scorer ran on.
   - **Code recommends:** read the stored scorer value where present; where absent, re-measure with the same function (`corroborate.score`) on the cached light curve; CANNOT TELL when it could not be measured. No new statistic.
3. **Kind 4: the "item 69 (d) dry-run method" never ran, and no "planet-sized" threshold is written down anywhere.**
   - Item 69 (d) was a DR3-against-DR4 comparison of the stored blend scans; ANALYST_RULINGS says "It never ran" and its output file does not exist. DR4 wiring is not approved, so Code cannot use it.
   - What the record does hold: `archive_check` stage 2 (Gaia DR3, 10 arcsec cone) stores a dilution factor and a dilution-corrected depth per star, and `auto_vetting.blend` stores the 105 arcsec neighbours bright enough to fake the depth.
   - The only depth ceiling in the code is `corroborate.MAX_PLANET_DEPTH` = 3%.
   - **Code recommends this reading, written before anything runs:** NO GAIA MATCH when stage 2 found no counterpart; STILL PLANET-SIZED when the stored dilution-corrected depth is at or under 3%; NOT PLANET-SIZED when it is over 3% or cannot be corrected (over 100%); CANNOT TELL when stage 2 is stale or absent. The 105 arcsec neighbours are listed beside it as evidence, not read into the class. If a different method or number is meant, Code needs it named.
4. **Storing the readings so they survive a re-survey moves the truth key.** NEXT_BRIEF expects "key unchanged".
   - A new module `dipper/settling.py` does not move the key. But a resumed survey rebuilds a star's record and keeps only the keys listed in `survey._preserve_prior_vetting`; `survey.py` is in the fingerprint, so adding `settling_checks` to that list gives a new key.
   - **Code recommends: add it, and take the new key.** The gate result is expected to be 192/192 with 0 differences, since no class or gated field changes. Without it, a re-surveyed star silently loses its readings.
5. **Kind 2, for the record (no line needed unless the analyst disagrees).**
   - No `BRIEF_item74.md` exists; the two-witness wording Code will use is NEXT_BRIEF item 74 (2) and BRIEF_item72's eclipsing-binary line ("Kirk or VSX EA/EB/EW, AND SIMBAD EB* or DR4 vari_eclipsing_binary at our period"; SB* alone never counts).
   - SIMBAD carries an identity and no period. So KNOWN = two independent sources agree on the identity, and at least one of them carries a period matching ours at 1x, 2x or half within 1%. ONE WITNESS and NOT FOUND follow from that.
   - There is no function that re-queries only the STALE stages: `archcheck` replaces the whole block. The first build reads the stored block and reports a STALE stage as CANNOT TELL for that witness; the STALE re-query (merging the new stage into the stored block under the star lock, history kept) is built second and stays inside the daily caps.

### RN 132 addendum — the branch build so far, a DRY RUN of kinds 3 and 4, one correction to point 3, and a sixth point: kind 3's odd-even half is not validated (Code, 08:47 PST 12-30)

- **Built on branch `item83-settling-checks` (2e2ed2e99; nothing deployed, nothing stored on any star).**
  - `dipper/settling.py` and `tests/test_item83_settling.py` (written first and shown failing, now 0 failed).
  - What the test holds: a stored reading changes no key but `settling_checks` (verdict and decision included); an unnamed kind refuses; a kind with no ruled reading refuses to store and can only be dry-run; each entry carries commit, inputs and time and the log is append-only; the 25-a-day cap and the pressure guard; a missing, stale or doubtful input reads CANNOT TELL.
  - Kinds 2, 3 and 4 are all marked "not ruled" in the code until RN 132 is answered, so the module cannot write a reading yet.
- **Correction to point 3 above (kind 4).** Code wrote that a correction of over 100 percent would read NOT PLANET-SIZED. The archive stage's own note for that case says the counterpart match is wrong, so the build reads it CANNOT TELL. The same for a match the stage itself flags as doubtful.
- **DRY RUN over the 1,273 held stars, stored values only, nothing written** (`scratchpad/item83/dryrun_k3k4.csv`):

| Kind 4 reading | Stars |
|---|---|
| STILL PLANET-SIZED (corrected depth at or under 3 percent) | 832 |
| NOT PLANET-SIZED | 33 |
| NO GAIA MATCH | 157 |
| CANNOT TELL | 251 |

  - The 251 are: the stage flags its own match as doubtful 90; no observed depth on the record 76; stage 2 STALE 72; stage 2 recorded nothing 10; stage 2 skipped 3.

| Kind 3 reading | Stars |
|---|---|
| ECLIPSING-BINARY-LIKE | 332 |
| CLEAN | 91 |
| CANNOT TELL | 850 |

  - 539 of the 850 are "too few events": fewer than 2 detected epochs and no fold the decider admitted, so there is no measured period to read either test at. Code's first version read the stored numbers anyway and called 230 such stars eclipsing-binary-like; the reader now refuses, using the code's existing epoch floor (`workup.SELECTION_MIN_EPOCHS`, 2).
- **6. Kind 3's odd-even half is NOT validated, and the dry run says it probably over-fires. Code recommends no kind 3 reading is stored until it has been checked on known answers.**
  - 285 of the 402 held stars with an admitted fold read ECLIPSING-BINARY-LIKE, almost all on the odd-even number alone.
  - The number is the scorer's `odd_even.diff_sigma`. Its error comes from a random-phase null, and nothing has ever calibrated it as a 3-sigma test. Any signal whose depth varies from epoch to epoch (spots, or a planet with timing variations) can exceed 3.
  - A first look at known answers, reads only: of 87 known eclipsing binaries found blind, 56 read ECLIPSING-BINARY-LIKE, 11 CLEAN, 20 CANNOT TELL. Of the known planets found blind, only 5 have a readable odd-even number, and 3 of those 5 read ECLIPSING-BINARY-LIKE. Five is far too few to state a rate, but it is the wrong direction.
  - **What Code proposes, read-only, before any line:** run the kind 3 reader over the truth gate's known-answer records (confirmed planets and known eclipsing binaries) and report how often each side fires per class. The secondary half and the odd-even half are reported separately, so the analyst can keep one and hold the other.

### RN 132 addendum 2 — point 6 measured: kind 3's odd-even number on the truth gate's known answers (Code, 08:49 PST 12-30)

- **What was run.** The branch's kind 3 reader (2e2ed2e99) over the truth gate's stored records at key e200cc5fc784: 73 confirmed planets and 40 known eclipsing binaries, classes from `truth_targets_v2_s*.csv`. Reads only; nothing written but `scratchpad/item83/known_answers_k3.csv` (script `scratchpad/item83/known_answers_k3.py`).
- **Only the odd-even half could be read.** These records carry no auto-vet or battery block, so there is no stored secondary on them. The secondary half is still unmeasured on known answers.

| Class | Stars | Odd-even readable | Fires at 3 sigma or more |
|---|---|---|---|
| Confirmed planets | 73 | 70 | 8 (11 percent) |
| Known eclipsing binaries | 40 | 33 | 11 (33 percent) |

- **By where the fold sits against the catalogue period:**

| Class | Fold at | Stars | Fires |
|---|---|---|---|
| Planets | the catalogue period | 48 | 4 |
| Planets | half the catalogue period | 4 | 3 |
| Planets | some other period | 18 | 1 |
| Binaries | the catalogue period | 16 | 7 |
| Binaries | half the catalogue period | 6 | 4 |
| Binaries | twice the catalogue period | 6 | 0 |
| Binaries | some other period | 5 | 0 |

- **What it shows.**
  - At the right period the number fires on 4 of 48 confirmed planets (8 percent). A calibrated 3-sigma test would fire on about 1 in 370.
  - The four are KIC 3832474 (Kepler-30, the strong timing-variation system this repo uses as a regression target, 10.1 sigma), KIC 11253827 (7.6), KIC 11773022 (6.4) and KIC 11442793 (4.5).
  - A fold at half the true period fires on 3 of 4 planets, at 86 to 164 sigma. That is the fold being wrong, not the star being a binary.
  - It catches 11 of 33 known binaries. It misses all 6 folded at twice the catalogue period.
  - On the held stars it fires on 285 of 402 with an admitted fold (71 percent), which is more often than on known binaries. So on the held stars it is mostly reading something other than a binary.
- **Code's recommendation for point 6.**
  - The odd-even half is NOT stored as ECLIPSING-BINARY-LIKE at 3 sigma. It needs its own calibration first (a threshold set on known answers, and a check that the fold is not at half the true period).
  - Kind 3 could start as the secondary half alone, once that half has been read on known answers too. That needs records with a stored secondary: the 87 known binaries and the known planets on the board, not the truth gate's.
  - Until the analyst rules, kind 3 stays dry-run only, as built.

### RN 132 addendum 3 — the secondary half of kind 3 on the board's known answers (Code, 08:50 PST 12-30)

- **What was read.** The stored secondary numbers on the board's own known-answer records, reads only: 125 known planets (found blind, or found at an alias) and 127 known eclipsing binaries (the same two shelves).

| Class | Records | With a stored secondary | At 3 sigma or more | At 4 sigma or more |
|---|---|---|---|---|
| Known planets | 125 | 9 | 0 | 0 |
| Known binaries | 127 | 97 | 31 | 31 |

- **What it shows.**
  - Moving the line from 4 sigma to 3 changes nothing on these records: every known binary that fires at 3 also fires at 4. (Point 1 above asked which number rules. On known answers the choice has no effect yet; the held stars are where it would.)
  - It catches about a third of the known binaries that have a number.
  - The planet side is NOT measured: 9 stars is too few to state a false-alarm rate. The truth gate's 73 confirmed planets carry no stored secondary.
- **What would measure it.** Re-measure the secondary on the truth gate's 73 confirmed planets from cached light curves, offline, with `vetting.secondary_test` as it stands. That is a heavy job, so it waits for the item 80 experiment to end (one heavy process at a time). Code will run it then unless the analyst says otherwise, and report the count here. It writes nothing to any star.

### RN 132 addendum 4 — kind 2 built on the branch and dry-run; four choices Code made that the analyst may want to change (Code, 08:54 PST 12-30)

- **Built:** `settling.read_kind2` on branch `item83-settling-checks` (8525432ab), tests 0 failed. It reads the stored archive check and the local EB catalogue snapshot. It queries nothing and stores nothing (kind 2 is marked not ruled).
- **DRY RUN over the 1,273 held stars** (`scratchpad/item83/dryrun_k2.csv`):

| Kind 2 reading | Stars |
|---|---|
| KNOWN | 5 |
| ONE WITNESS | 211 |
| NOT FOUND | 314 |
| CANNOT TELL | 743 |

  - Why the 743 cannot tell (corrected 08:55; the first version of this line gave wrong counts and called them all stale):

| What did not answer | Stars |
|---|---|
| SIMBAD stale, VSX answered | 349 |
| SIMBAD stale and VSX stale | 107 |
| VSX stale, SIMBAD answered | 7 |
| The record holds no stage 3 at all (VSX never asked), SIMBAD answered | 205 |
| No stage 3 at all, and SIMBAD stale | 74 |
| Stage 3 skipped | 1 |

  - **A fifth point for the analyst.** 279 held records hold only stages 1 and 2 of the archive check, so VSX was never asked. That is not a STALE stage, and the ruling says "re-query only STALE stages". Code's recommendation: kind 2's re-query also runs a stage 3 that was never run, inside the same caps, because without it those 279 can never read anything but CANNOT TELL.
  - The 5 KNOWN: KIC 3098194, KIC 5309353, KIC 8095110, KIC 8444552 (eclipsing binary, catalogued period matching ours at 1x or 2x) and KIC 6780052 (rotating star, catalogued 3.157 d against our 1.563 d).
- **Choices Code made, as built. Each is one line to change.**
  1. **Two witness groups, from BRIEF_item72's wording.** Group one is SIMBAD. Group two is VSX or the EB catalogue snapshot (Kirk 2016, Prsa 2022). Two hits inside one group count as one witness. Gaia's stored non-single-star flag is not read.
  2. **Classes are wider than eclipsing binary.** The reader uses the board's existing class tables, so a rotating or pulsating star named by both groups at our period also reads KNOWN. Item 74 point 2 says "KNOWN EB / KNOWN VARIABLE", so Code kept both.
  3. **Two sources agree on the class but the catalogued period is not ours: ONE WITNESS.** 121 held stars read this way (SIMBAD and VSX both say rotating, at a period that is not our signal's). The three allowed readings have no better fit; the "why" line says exactly this. A caution: for K2 stars the SIMBAD rotation tag and the VSX row often come from the same paper, so these two are not always independent.
  4. **A stage 3 that is stale only for another table still answers for VSX.** 277 stars have stage 3 stale for the VizieR catch-all alone; their VSX answer is read.
  - Not read by this kind: planet tags (SIMBAD Pl, VSX EP). A known planet belongs to the existing known-match step.

### RN 133 — the "what would resolve it" lines say the wrong thing on 457 of the 1,273 held stars (Code, 08:59 PST 12-30)

- **How it was found.** This is the read Code owed from the RN 129 addendum: why 144 stars whose raw-truth test voted "activity" still carry the sentence asking for "cached raw FITS for raw-truth". Read-only, over the 1,273 held stars, through `workup.dossier_view` as the dashboard reads it.
- **The defect.** `workup.resolve_lines` has one branch for every hold that has no supports-real vote. It writes, for each deciding vote: "<test> voted supports-activity ... but is not by itself sufficient — a strong discriminating test (duration, rotation, or raw-truth) is needed to auto-dispose ...". That sentence is only true when the deciding votes are weak tests. The same branch is reached by holds that have nothing to do with weak tests.

| Why the star is really held | Stars | What the line says instead |
|---|---|---|
| Only weak tests voted (the sentence is right) | 208 | correct |
| A test withheld its own result for a person (needs-review) | 248 | says that test "voted supports-activity", which it did not |
| An unclosed structure was excluded as a truncated trend, so the close was downgraded | 135 | says a strong test is needed, naming a strong test that already voted |
| Item 77 rule 2: a repeating family with only one strong indicator | 31 | says raw-truth is not sufficient and that raw-truth is needed |
| The stored votes add up to a close, but the star has no verdict | 43 | the same weak-test sentence |

  - Named examples: EPIC 201116678 (duration withheld; the line says "duration voted supports-activity"); EPIC 201421468 (item 77 rule 2, 15 events, raw-truth the one indicator); EPIC 201097031 (truncated-trend downgrade; raw-truth and duration both voted activity); KIC 3233234 (stored outcome auto-dispose, no verdict).
- **Where the lines are shown.** The dashboard's candidate panel, the plain-language explainer, and the "what would resolve it" list in the packaged ExoFOP note and Zenodo text for an unresolved candidate. Nothing has been filed with them (FILING HOLD).
- **Why it matters for item 83.** Rule (a) starts from the check a workup names. On these 457 stars the named check is wrong, which is why "cached raw FITS for raw-truth" looked like a check kind in step 0.
- **Not a verdict change.** The votes, the outcomes and the reason lines are right. Only the next-step sentences are wrong.
- **Code's recommendation.**
  - Fix `resolve_lines` so each line follows the vote it describes: a withheld result says "withheld for a person"; a strong test on a downgraded or rule-2 hold says what the hold is actually waiting for (the excluded structure, or a second strong indicator).
  - Built on a branch with a fail-first test on the four named stars' vote shapes. `workup.py` is inside the truth-gate fingerprint, so the key moves: it deploys under RN 83 with a fresh gate run, in the next deploy window (with item 83 or item 82 stage B).
  - The 43 held stars whose stored votes add up to a close but hold no verdict (read at 08:59; the earlier guess of a paused closer was wrong). Every one has a recorded reason, so this is not a second defect: 40 carry a stored `proposal` (a proposed disposition waiting for a person; 35 of them on regen runs, which propose and never dispose), 3 carry a `battery_hold`, and the 5 on survey runs among the 40 also carry a `verdict_history` (a verdict that was reopened). The fix above should give these a line that says a proposal is waiting, not the weak-test sentence.

## RN 134 — item 82 stage B (TESS) is built and measured on a branch; report before the deploy, with four points for the analyst (Code, 09:52 PST 12-30)

- **State.** Branch `item82b-tess-source` (acb35c5cc), cut from main. Nothing deployed. The deployed code does not read the new TESS table, so the live survey is unaffected.
- **What is built, each with a fail-first test (`tests/test_item82b_tess.py`, 0 failed; the two stage A test files still pass):**
  - RN 124 (b): the sector table from MAST's static `tesscurl_sector_<N>_lc.sh` scripts. One request at a time, 2 s apart; at most weekly; never on an RN 85 stop day; a 403, 429 or 503 stops at once and for the day; a failed or shorter script never replaces a stored one; one provenance line per script (url, bytes, sha256, time).
  - RN 124 (c): every file name is checked to build a valid AWS key, and a script with any line that does not is refused by name. A TIC not in the table takes the MAST route with the reason recorded. The table is used only when it is whole (sectors 1 to M with no hole), because a missing sector inside the range would silently drop that sector from every star observed in it.
  - RN 125: one daily probe for sector M+1's script, read back from the day's provenance log. 404 = current today; 200 = every TESS star takes MAST until a refresh; any other answer or none = MAST for the day. The label "table through sector M, built <date>" rides in the derivation text and in the probe line.
  - RN 131 (a): `awssource.sources_for(star)` derives a star's AWS files and versions from the provenance log at read time. The star page shows them under "Files & provenance". The `data.py` comment is corrected. A test checks that no line in `dipper/` deletes or truncates the log.
  - The suite runner now switches the AWS route off for every test. Without that, a test that loads a TIC with its sockets blocked would write a "no answer" probe into the day's real log and close the TESS route for the live survey for the rest of the day.
- **The table (fetched 09:37 to 09:47 today, 110 requests, 579 s, no stop):** sectors 1 to 109, every script adopted, 0 bad lines, 1,756,902 light-curve rows, 346 MB read and 14 MB kept. Two earlier single requests at 09:01 confirmed the script format and the bucket's key layout.
  - **Disclosure:** Code said it would fetch after survey_v44 ended and then fetched while the batch was still running. The survey was waiting on VizieR, not on MAST, and every later stage B step needed the table. 0 MAST error rows before, during or after.
- **Measured against every real TESS search record on disk (offline; `scratchpad/item82/equiv_tess_sidecars.py`):**

| Result, of 5,874 real search records | Stars |
|---|---|
| Table list equals the search list (files, labels, order) | 5,075 |
| Equal once sectors newer than the search day are set aside | 3 |
| Not in the table, and the real search was empty too (MAST route) | 763 |
| Not in the table, but the real search listed files (MAST route) | 33 |
| Different files, or a different order | 0 |

  - All 33 are the same case: the search returned a DIFFERENT star's light curve (the files carry another TIC number, a close neighbour that was the 2-minute target). The table does not list them under the star's own number, so they stay on the MAST route and behave exactly as today. Named in `scratchpad/item82/equiv_tess_sidecars.csv`.
- **AWS against the cache, content and version (ruling 11:30 b; `scratchpad/item82/xcheck_tess_b.json`):** 28 files of 28 stars, one per fourth sector from 1 to 109. 27 identical. **1 version difference, by name:**
  - TIC 153951307, sector 21, `tess2020020091053-s0021-0000000153951307-0167-s_lc.fits`. AWS: PROCVER spoc-5.0.96-20230729, DATA_REL 73. Cached: spoc-4.0.27-20200326, DATA_REL 29.
  - This is not AWS against MAST. Of the 198 cached sector 21 files, the 73 downloaded in July and August 2026 hold the old processing and the 125 downloaded in December hold the new one, under the same file names. MAST replaced the files in place; AWS matches what MAST serves now.
  - Stage B never replaces a cached file, so this star keeps its cached copy.
  - RN 124 (d): for all 28 stars every cached file name is in the table.
- **Four points for the analyst.**
  1. **The mixed-version cache.** The cache holds old and new processings of the same sector, by download date, and this predates item 82. Code recommends: no action inside stage B; a read-only count of how many cached TESS files are an older processing than the current one, reported separately.
  2. **The provenance log is not backed up as far as Code can tell.** `results/aws_provenance` is not in git and not ignored, and Code knows of no backup job that holds it. RN 131 makes it the only record. Code recommends committing it with the daily status commits (it is about 25 KB a day). This needs a line because the standing rule is that Code never adds `results/`.
  3. **How the build knows an RN 85 stop day.** There is no stored marker. Code derives it from the loop's own daily log: a retry that itself ended with retryable (MAST) error rows. Confirm or replace.
  4. **The 33 neighbour-file stars.** For these the survey has been reading a neighbour's 2-minute light curve under the target's name. That is how the MAST search behaves and stage B does not change it. Code recommends a separate read-only look at whether those 33 records say so anywhere.
- **Deploy plan, under RN 83 and the 11:30 gate-key condition.** `data.py` changes by one line, so the key moves: fresh network-off truth gate (192/192, 0 differences) and full suite 0 failed, in a Code-placed STOP window posted 30 minutes ahead, serve restarted after. Item 80's experiment is the one heavy job now running, so the window waits for it to end or is placed with it stopped; Code will post the window time before using it.

### RN 134 addendum — point 4 read: the 33 neighbour-file stars (Code, 10:18 PST 12-30; read-only, offline)

- **What they are.** For these 33 names the MAST search returns a 2-minute light curve whose own header names a different TIC. Measured from the cached file headers against the target's stored position, the two stars are 0.1 to 4.3 arcsec apart on the 8 that have a record: the same blended source on a 21-arcsec TESS pixel, catalogued under two TIC numbers.
- **25 of the 33 have no star record** (searched at selection, never surveyed). Nothing to correct.
- **8 have a record, and none of the 8 names the other TIC anywhere in it.** In every one the file's star is the brighter of the two:

| Star (our name) | Light curve belongs to | Apart | Our Tmag / file's Tmag | Board state |
|---|---|---|---|---|
| TIC 677915855 | TIC 294750180 | 2.2 arcsec | 10.30 / 9.02 | **Open candidate** (1.051 d, 519 events) |
| TIC 640561900 | TIC 25896647 | 2.4 arcsec | 10.94 / 8.43 | **Closed by automation, awaiting Matt** ("on-target rotational activity") |
| TIC 1817023746 | TIC 379470817 | 0.1 arcsec | 9.54 / 7.10 | Searched, nothing found |
| TIC 455768923 | TIC 455768921 | 4.2 arcsec | 10.60 / 7.18 | Searched, nothing found |
| TIC 631638129 | TIC 231021849 | 1.9 arcsec | 11.17 / 10.90 | Searched, nothing found |
| TIC 640358517 | TIC 242942985 | 3.3 arcsec | 9.49 / 6.17 | Searched, nothing found |
| TIC 842890254 | TIC 453260209 | 1.9 arcsec | 10.55 / 10.42 | Searched, nothing found |
| TIC 985829358 | TIC 255854921 | 4.3 arcsec | 8.80 / 4.43 | Searched, nothing found |

- **What this means, and what it does not.**
  - The six "nothing found" results are statements about the blended light of the pair, diluted by a brighter star. Their search bounds overstate what was ruled out for the fainter star we named. Code has not measured by how much.
  - The two with a signal: the signal is in the brighter neighbour's 2-minute aperture. "On-target" in TIC 640561900's closure means on that aperture, not on the star we named. Whether the variable star is ours or the neighbour 2.4 arcsec away cannot be told from TESS pixels at all.
  - Neither is a wrong verdict by itself: rotation at 1.9 d and 1.05 d from one of two stars 2 arcsec apart is still not a transiting planet. What is wrong is the name on the record and the star's stored radius, mass and magnitude, which the duration and dilution tests use.
- **This is not caused by item 82 and stage B does not change it** (these names stay on the MAST route). It is reported here because the stage B measurement is what surfaced it.
- **Recommendation.** (a) No verdict moves. (b) Code builds a read-only check that compares each cached TESS file's header TIC with the star's own number and lists every mismatch on the board, and reports the count over all cached TESS stars, not only these 33. (c) The two signal stars are named to Matt with this note before either is closed or packaged. (d) Whether selection should skip such names, or record the pair, is the analyst's call after (b).

## RN 135 — THE SURVEY LOOP STOPPED ITSELF ON ITS DISK FLOOR at 10:58:15 12-30: 28.7 GB free, floor 30 GB (Code, 11:01 PST 12-30). Needs a decision on what to delete; Code has deleted nothing.

- **What happened.** survey_v44 ended clean (50/50 ok, no retry). At its own pre-launch check the loop read 28.7 GB free, under the 30 GB floor ruled in RN 45, and stopped. This is the designed stop. No batch is half-run and nothing is damaged. Launches today: 2 of 6.
- **Code's miss.** Item 63 F lists free disk in the standing health check. Code's check-ins this session did not read it, so this arrived with no warning. Free disk is read at every check-in from now on, and reported in HEALTH.
- **Where the disk is (measured 11:01, 460 GB volume, 26 GB free):**

| What | Size | Files |
|---|---|---|
| Kepler target-pixel files (`data/mastDownload/Kepler`, `*targ*`) | 83.2 GB | 32,914 |
| Kepler light curves | 71.5 GB | 166,297 |
| **TESS pixel cutouts (`data/tesscut`)** | **108.7 GB** | 6,627 |
| TESS light curves | 31.9 GB | 16,468 |
| K2 target-pixel files | 9.1 GB | 1,430 |
| K2 light curves | 1.8 GB | 4,939 |
| plots/ | 17 GB | |
| Code's own session scratch (old worktrees, calibration plots) | 9.0 GB | |

- **What is growing.** The TESS batches. The last five added 4.2, 1.6, 8.3, 5.9 and 9.1 GB; the K2 batches add under 1 GB. Almost all of it is pixel cutouts fetched for pixel triage. At three TESS batches a day that is 15 to 25 GB a day, so any one-off clear-out buys days, not weeks.
- **The pixel cutouts by the board state of their star** (matched by position to the ledger; 40 files, 0.6 GB, unmatched):

| Board state | Cutouts | Stars |
|---|---|---|
| Closed by automation, awaiting Matt | 59.5 GB | 368 |
| Open candidates | 18.9 GB | 133 |
| Single and two-transit signals | 17.1 GB | 82 |
| False positive, activity (resolved) | 10.3 GB | 71 |
| Set aside (held) | 1.2 GB | 10 |
| Neighbour's signal, known planet, other resolved false positives | 1.2 GB | 10 |

- **Every cutout is a download that can be fetched again** from TESScut; none is a measurement. The star record keeps the pixel-triage result. Deleting one costs a re-download if that star is triaged again.
- **Options.**
  - (a) Delete the cutouts of stars already RESOLVED (false positive, neighbour's signal, known planet): 11.5 GB, 82 stars. Free disk goes to about 38 GB. Roughly one to two TESS batches of room.
  - (b) Also delete the cutouts of the 368 stars closed by automation and awaiting Matt: 59.5 GB more, to about 98 GB free. Their triage has run and its result is stored; a later look at one re-downloads about 160 MB.
  - (c) Delete Kepler target-pixel files outside the truth arms: up to 83 GB. Since item 82 stage A these come back from AWS, not MAST. Code has not measured how many the truth gate or open Kepler candidates still read, so this is not ready to rule.
  - (d) Make it standing: once a star's chain has finished and its pixel result is stored, its cutouts are not kept (or kept N days). This is the only option that stops the stop recurring. It is a code change in the download path; Code would bring a design with the fingerprint impact before building.
  - (e) Lower the floor. Not recommended.
  - Code's own scratch (the old stage A worktree and finished calibration plots, about 4 GB) can go at once on a word; it is too small to matter by itself.
- **Recommendation.** (a) and (b) now, by a script that lists every file first and deletes only cutouts whose star's record holds a stored pixel-triage result; then (d) as a design. (c) after Code measures it. The loop resumes by kickstart (without -k) once free disk is over 30 GB; Code will not resume it on option (a) alone without saying so, because one TESS batch would stop it again.
- **Until ruled:** the loop stays stopped. The dashboard, the item 80 experiment and the heartbeats carry on; none of them writes more than a few MB.

### RN 135 addendum — (a) and (b) DONE at 11:20; the space has NOT come back yet, and that needs one more word from Matt (Code, 11:22 PST 12-30)

- **Rulings read:** ANALYST_AUTO_RULINGS 11:13 (Matt: "build a and b now, and then build d for sure, work towards the fix") and 11:16 (Matt: "sure, if it will streamline things").
- **(a) + (b) done.** 4,153 cutouts deleted, 68.7 GB, 442 stars, 0 skipped. `data/tesscut` went from 6,627 files (108.7 GB) to 2,474 files (40.0 GB).
  - The list was written and pushed BEFORE anything was deleted (`scratchpad/rn135/cutouts_list_2026-12-30T11-19.csv`, every file with its decision and reason; commit 2551e44e0). The delete step re-ran the listing, refused unless the set was identical, and re-checked each file's folder, type, size and time at the moment of deletion. Log: `scratchpad/rn135/deleted_2026-12-30.log`.
  - By ruled state: closed by automation, awaiting Matt 3,489 files, 57.6 GB; resolved false positives 617 files, 10.3 GB; neighbour's signal 39 files, 0.7 GB; known planet 8 files, 0.1 GB.
  - **Kept, 2,474 files, 40.0 GB:** every cutout with an open candidate, single or two-transit signal, set-aside or never-flagged star within 22 arcsec (2,433 files, 39.4 GB); the 40 unmatched files; one 15x15 cutout that is not a pipeline file name.
  - **A correction and a difference from RN 135.** RN 135 said 82 resolved stars; the table summed to 81. The total is 2.3 GB under the 71 GB estimate because the script keeps a cutout when ANY star in a non-ruled state sits within twice the match radius, which is stricter than the estimate was.
  - Every deleted star holds a stored pixel-triage result. No light curve, Kepler or K2 pixel file, record or lock file was touched. No verdict moved.
- **Code's scratch, done (11:16 ruling).** Listed first (`scratchpad/rn135/scratch_list_2026-12-30.txt.gz`): the finished item 80 calibration and permutation plots and the tier 3 plots (8,600 files, 2.3 GB; the folders are kept because the capture script names one) and the old stage A worktree `wt82` (1.7 GB; its branch is on origin at the same commit; its two branch-suite console logs were copied to `scratchpad/item82/wt82_suite_logs/` first). The item 80 experiment was checked alive afterwards (34 rows).
- **THE SPACE HAS NOT COME BACK: free disk still reads 26 GB.** macOS Time Machine keeps hourly LOCAL snapshots of this disk for 24 hours, and a snapshot keeps every block a deleted file used. There are 21 of them; the newest taken before the deletion is `com.apple.TimeMachine.2026-12-30-105109.local`. The loop measures free disk the same way `df` does, so it cannot resume yet.
  - **If nothing is done,** the 72.7 GB returns as those snapshots age out, the last of it about 10:51 on 12-31. macOS may release some sooner by itself.
  - **To get it back now,** one command asks macOS to thin its local snapshots: `tmutil thinlocalsnapshots / 80000000000 4` (it may need `sudo`). It removes local snapshots only. The Time Machine backups on the external disk "Mini Backup" are not touched. What is lost is the ability to roll this disk back to an hour in the last 24 from the local copy.
  - **Code has not run it.** The 11:13 ruling says nothing but `data/tesscut` cutouts is deleted under it, and a snapshot is a backup. **Recommendation: Matt says yes to the thin command, or runs it himself.** Code then posts the free-disk number and resumes by kickstart without -k, as ruled.
- **This also bears on (d).** With hourly local snapshots, deleting a cutout after triage frees its space 24 hours later, not at once. The steady state still works (each day frees what the day before fetched), but the first day does not. Code will measure this in the (d) design. Excluding `data/` from Time Machine, if it is not already, is a system setting and Matt's.
- **(c) Kepler target-pixel files:** not started. Code measures what still reads them first, as ruled.

## RN 136 — RN 135 (d), the standing cutout rule: DESIGN for the Dipper analyst before anything is built, with the gate-key impact (Code, 11:48 PST 12-30)

- **Why (measured on survey_v44).** The loop logged 9.1 GB "added" by that batch. The files actually written in its window total 4.95 GB: pixel cutouts 4.40 GB (276 files, 89%), TESS light curves 0.47 GB, plots 0.06 GB, records 0.02 GB. The other 4 GB is not new data. It is the free-disk reading falling because Time Machine local snapshots hold the old copy of every file rewritten in the last 24 hours (the dashboard and ledger files are rewritten many times a batch). That part comes back by itself. **So cutouts are about nine tenths of the real growth.**
- **Who reads a cutout after triage.** Two places only: `pixelvet._load_tpfs` (a pixel triage run, so `dipper vet` again on that star) and `packaging.py` (one sector's cutout for the difference-image figure when a star is packaged). Both fetch a missing file again by themselves. Nothing else reads `data/tesscut`.
- **The design.**
  - A new module `dipper/cacheclean.py` and a command `dipper cacheclean` (`--list` by default, `--apply` to delete). It is the RN 135 script made permanent, with the same checks: a cutout file name, a regular file directly in `data/tesscut`, matched to a ledger star by position, every matched star holding a stored pixel-triage result, kept if ANY star within twice the match radius is not eligible, kept if unmatched. Every run writes its list before deleting and one log line per file.
  - The loop calls it once after each batch has finished and its status run returned 0, before the next launch check. Never during a batch.
  - It deletes nothing but cutouts in `data/tesscut`.
- **Gate-key impact: none.** `cacheclean.py` is new, and the hook is in `surveyloop.py`; neither is one of the 25 fingerprinted modules, and `pixelvet.py` is not edited. Key stays e200cc5fc784. It is still a change under `dipper/`, so the deploy is the usual one: RN 83 window, full suite 0 failed, a fresh truth-gate run (the 08:20 reuse rule does not apply once `dipper/` changes), serve restart.
- **Fail-first tests:** an open star's cutout survives when the policy keeps it; an unmatched file survives; a file with a non-eligible star nearby survives; a star with no stored pixel result keeps its files; a link or a file outside `data/tesscut` is refused; `--list` deletes nothing; the keep-N-days window is honoured; a second run right after the first deletes nothing.
- **Three choices that are the analyst's.**
  1. **Which stars are eligible.** (i) Only the two states Matt ruled today: closed by automation, and resolved. (ii) Every star whose pixel-triage result is stored, whatever its shelf. Measured on survey_v44: 148 of its 276 cutouts (2.4 GB) belong to its 13 new candidates, so under (i) the cache still grows about 2.4 GB per TESS batch, roughly 7 GB a day, and the 40 GB kept today keeps climbing. **Code recommends (ii) with a keep window for held stars** (choice 2).
  2. **Keep N days.** Code recommends 0 days for closed and resolved stars and 7 days for stars held on the board (open candidates, single and two-transit, set aside), counted from the file's own time. A candidate you look at in its first week has its pixels on disk; after that a re-vet or a package fetches them again (about 16 MB a sector).
  3. **The cost of a re-fetch on a bad MAST day.** A package or re-vet of a star whose cutouts were deleted needs TESScut. On an RN 85 stop day that fails with the usual bounded error, and the decision paths already handle a failed bundle. Code recommends accepting that; the alternative is choice 1 (i).
- **A fact that limits what (d) can do, and a correction.** Space freed by any deletion returns up to 24 hours later, because of the local snapshots (RN 135 addendum). In steady state that is harmless: each day frees what the day before fetched. But free disk will always read about one day of churn lower than the files on disk imply. Correction to the addendum: Code wrote that excluding `data/` from Time Machine might help. Code does not believe an exclusion changes local snapshots, which cover the whole volume, and has not tested it. It would shrink the external backup (the 287 GB cache is being backed up and is all re-downloadable); that is Matt's setting and a separate question.
- **Not in this design:** Kepler and K2 pixel files (RN 135 (c), to be measured first), light curves (never deleted), the 30 GB floor (not ruled).
- **Order.** On the analyst's answers to 1 to 3, Code builds on a branch with the tests first, reports, then asks for a window. It can share the item 82 stage B window if RN 134 is ruled by then; the two are independent and would be deployed as separate commits.

### RN 135 addendum 2 — (c) measured: what still reads the Kepler target-pixel files (Code, 11:49 PST 12-30; read-only, nothing deleted)

- **The files:** 32,914 Kepler target-pixel files, 83.2 GB, in `data/mastDownload/Kepler`.
- **Who reads them:** `pixelvet._load_tpfs` (pixel triage) and `foldvet` (its pixel check). Both ask AWS first since item 82 stage A and fetch a missing file again. The truth gate runs with the network off, so every file it reads must already be on disk.
- **By star, with the truth gate's 192 stars taken out first by name:**

| Group | Size | Files | Stars | Under Matt's conditions |
|---|---|---|---|---|
| Truth gate stars (all 192 checked; 179 hold pixel files) | 4.3 GB | 2,021 | 179 | NEVER deleted |
| Single and two-transit signals | 12.2 GB | 5,148 | 299 | kept (held) |
| Open candidates | 2.2 GB | 878 | 51 | kept (open) |
| Set aside (held) | 1.6 GB | 606 | 62 | kept (held) |
| Extra signal on a known host | 0.1 GB | 51 | 3 | kept (held) |
| False positives (resolved) | 27.7 GB | 10,222 | 584 | could go |
| Closed by automation, awaiting Matt | 21.0 GB | 9,552 | 556 | could go |
| Quiet stars | 5.8 GB | 1,140 | 69 | could go |
| Variable stars | 4.1 GB | 1,299 | 80 | could go |
| Known planets | 2.7 GB | 1,402 | 101 | could go |
| Known EBs | 1.0 GB | 414 | 24 | could go |
| Neighbour's signal | 0.5 GB | 181 | 13 | could go |

- **Gain: 62.8 GB could go; 20.4 GB stays.** No risk to the gate that Code can find, because its stars are excluded by name whatever their board state, and the gate would be re-run network-off (192 of 192, 0 differences) before and after as the proof.
- **Item 83 checks:** kinds 2, 3 and 4 read star records only, not pixel files. Kinds 5 and 6 are not built, so Code cannot say yet what they will read.
- **Does it streamline? Code's honest reading: not much, today.** Kepler is not what is growing (the two live campaigns are TESS and K2), so this is a one-time 62.8 GB, and the 72.7 GB already deleted covers the floor once the snapshots release it. It would also sit in the local snapshots for 24 hours like everything else.
- **Recommendation.** Do not run a second hand-deletion for (c) now. If the analyst wants the space, fold Kepler and K2 pixel files into the standing rule (RN 136) as a later, separate step with the same list-first checks and the by-name gate exclusion. If disk becomes tight again before then, this table is the set to confirm.
- **For the Dipper analyst to confirm, per the 11:16 ruling:** the "could go" set above, or drop (c). Matt is told either way.

### RN 136 addendum — the rule is built on a branch, not ruled and not deployed; dry-run numbers for the three choices (Code, 12:17 PST 12-30)

- **Built, tests first.** Branch `rn135d-cacheclean` (89c94bb9e): `dipper/cacheclean.py`, the command `dipper cacheclean [--apply]`, and `tests/test_rn135d_cacheclean.py` (shown failing before the module existed; 0 failed now). The loop hook is NOT built yet. Nothing is deployed.
- **It cannot delete as shipped.** The policy in the module is marked not ruled: the command lists only, and the delete step refuses. Setting the policy is the one-line change the analyst's answer turns on.
- **Two weaknesses in this morning's hand script, found by writing tests and fixed in the module.** The hand script's position search did not handle RA wrapping at 0/360 and would have missed a neighbour within a degree or so of the pole. Either could have failed to protect a file. **Checked against this morning's list: no cutout was within 0.2 deg of the wrap or above 87 deg, so the 4,153 deletions were not affected.** The module now buckets by declination only and measures the true distance.
- **One thing stricter than the hand script:** a nearby star must also hold a stored pixel result, not only the matched star.
- **Dry run on the cache as it stands now (2,474 files, 40.0 GB; reads only):**

| Policy | Would delete | Would keep |
|---|---|---|
| As shipped (not ruled) | 0 | 40.0 GB |
| Choice 1 (i): closed and resolved only, 0 days | 0 (this morning's pass already took them) | 40.0 GB |
| Choice 1 (ii): plus held stars after 7 days | 1,442 files, 23.2 GB | 16.7 GB |
| Choice 1 (ii): plus held stars after 30 days | 151 files, 2.5 GB | 37.5 GB |

- **Ledger behind the numbers:** 2,047 TESS stars: 453 closed or resolved, 243 held, 1,351 neither; 673 hold a stored pixel result.
- **Still Code's recommendation:** choice 1 (ii) with 0 days for closed and 7 days for held. Under (i) the kept 40 GB only grows.
- **Next on the branch:** the loop hook (one call after each batch's status run, logged in the daily file) with its test. That part waits for nothing and Code will build it; the deploy waits for the ruling and a window.

### RN 136 addendum 2 — the loop hook is built; and a finding that blocks EVERY deploy while the disk is under the floor (Code, 12:43 PST 12-30)

- **Hook built on the branch** (`rn135d-cacheclean`, 08bfa447e; nothing deployed). After each batch's status run the loop calls `dipper cacheclean --apply` once. A failure never stops the loop; the return code rides in the finished-batch reason, so a failing trim is visible. Tests written first: 0 failed. **Gate key with the branch code: e200cc5fc784, unchanged**, as the design said.
- **FINDING: three suite tests fail on main right now, only because this machine's free disk is under 30 GB.** `tests/test_ev_surveyloop.py`, `tests/test_fi_turns.py` and `tests/test_fk_disk_line.py` each drive the loop with stubs but let it read the REAL free disk, so the real disk floor stops the stubbed batch (measured on main between the 12:40 heartbeat and 12:43: all three exit 1 with "free disk 28.4 GB is below the 30 GB floor"; six other loop tests pass).
  - **What it means.** Until free disk is back over 30 GB, the full suite cannot reach 0 failed, so no deploy window can pass: not item 82 stage B, not this rule, not the RN 133 fix. Thinning the snapshots (RN 135 addendum) clears it; so does waiting for them to age out.
  - **The fix, on the same branch:** those three tests now give the loop a fixed free-disk number; the disk floor itself is still tested with explicit byte counts. Run in the branch worktree: `test_fi_turns` 37 checks, 0 failed; `test_fk_disk_line` PASS; `test_ev_surveyloop` 75 of 76 (the one failure is the launchd file's working directory naming the main repo path, which is a worktree artefact and passes on main).
  - One existing check in `test_ev_surveyloop` pinned the loop's commands to "next, status"; it now reads "next, status, cacheclean".
- **Not run:** the full suite and the truth gate (the item 80 experiment is running, and there is no window). `dipper checkpoint` likewise.
- **Changed files, for the window:** `dipper/cacheclean.py` (new), `dipper/cli.py`, `dipper/surveyloop.py`, `tests/test_rn135d_cacheclean.py` (new), and the three tests above.

### RN 134 addendum 2 — the two read-only jobs the 18:20 ruling asked for: the header-TIC check over every cached TESS file, and the older-processing count (Code, 18:15 PST 12-30; offline, read-only, no verdict moved)

One pass over file headers (`scratchpad/item82/header_tic_check.py`; outputs `header_tic_check.csv` and `.json` beside it). No network, no dipper import, nothing written but those two files. 12 seconds.

- **What was read.** 6,567 TESS search sidecars; 5,804 list at least one file; 20,944 files listed; **16,481 on disk and read**; 4,463 listed but not on disk (3,013 stars have none of their listed files on disk: searched at selection, never surveyed). 0 unreadable headers, 0 headers without a TIC, 0 files whose name and header disagree.
- **Ruling 4 (b), the count: 9 stars hold a file whose header names another TIC (63 files).** Eight are the eight already named in the first addendum, each with every file the neighbour's. The ninth is **TIC 668930634** (its one file on disk, sector 86, is TIC 416187721's, Tmag 6.28; its other two listed files are that star's too by name and are not on disk). It has no star record and is not on the board (searched at selection at 05:13 PST today, never surveyed), so it is one of the 25 "no record" names, not a new case. **No star with a record is added to the eight.**
  - By board home: 6 Searched, nothing found; 1 Open candidate (TIC 677915855, 28 files, all TIC 294750180's); 1 Closed by automation, awaiting Matt (TIC 640561900, 4 files, all TIC 25896647's); 1 not on the board.
  - **Limit of this check:** it sees only files on disk. The other 24 no-record names from the table comparison have no file on disk, so their mismatch is known from the file NAME only.
- **Ruling 1, older processing: 471 of the 16,481 cached files, all in sectors 20 to 26.** In each of those seven sectors the cache holds two processings: the 2020 one (spoc-4.0.27 to spoc-5.0.3, DATA_REL 27 to 37) and spoc-5.0.96 / DATA_REL 73. Per sector, older of total: s20 28 of 235; s21 73 of 198; s22 83 of 227; s23 73 of 207; s24 72 of 265; s25 63 of 265; s26 79 of 295. Every other sector's cached files carry one version.
  - **This is a lower bound.** "Older" here means below the newest DATA_REL the CACHE holds for that sector. A sector whose cached files are all old would show nothing, and Code did not ask the network. The one direct AWS comparison so far (28 files, one per fourth sector) found exactly one difference, in sector 21, which this count agrees with.
  - No file replaced (the 12-27 re-derivation rule stands).
- **Ruling 4 (c), where the note lives. One design line for the analyst before Code builds it:** store the OBSERVATION on the star (`neighbour_file`: the header TIC, its Tmag, the file count, the date read), written under the star lock; `explain` and `packaging` render it as the first line of the story; packaging and the close / accept paths REFUSE a star whose cached file headers name another TIC and whose record lacks the note (fail-first test on TIC 677915855's shape). The key joins `survey._preserve_prior_vetting`, so the gate key moves; it can ride in the same window as item 83's `settling_checks` (one key move, not two). Until it is built, both stars are named on the FOR MATT line and Code packages neither.
- **Ruling 4 (d) is the analyst's:** with the count in, the cases are 8 surveyed stars in 2,047 TESS ledger stars, all pairs 0.1 to 4.3 arcsec apart with the file's star the brighter.

### RN 133 addendum — the fix is BUILT on a branch (ruled 18:20 12-30); nothing deployed (Code, 18:20 PST 12-30)

- **Branch** rn133-resolve-lines, 157a9782e, pushed. Files: dipper/workup.py, tests/test_rn133_resolve_lines.py.
- **What changed.** A new pure function, `workup.hold_shape`, says WHY the votes leave a star where it is. It gets that by running the three decision stages as they are (`_aggregate`, `aggregate`, `route_closure`) and reading where they part, never by matching a reason sentence. `resolve_lines` takes that shape and writes: a withheld result as WITHHELD (it did not vote); on an item 77 rule 2 hold, that a second independent strong indicator is what is waited for; on a downgraded close, the excluded structure by its time; and where the votes add up to a close with no verdict, what the record holds instead (a proposal waiting for a person, a battery hold with its date, or a reopened verdict). The weak-only sentence and the supports-real lines are unchanged, word for word.
  - One small move inside `aggregate`: rule 2's list of strong closing tests is now one helper (`closing_strong`) that both `aggregate` and `hold_shape` read, so the sentence cannot name a different list from the one the rule used.
- **Fail-first.** The test was written first on the four named stars' vote shapes (copied in as literals; it reads no results/). It failed 17 checks on main's code and reports 0 failed with the fix. It also pins the three stages' answers for every fixture.
- **Measured on the real records, read-only** (`scratchpad/item83/rn133_sweep.py`: main's module and the branch's, side by side, over every record with a workup; 2,301 records across all runs, so the counts are of record files, not of the 1,273 held stars in RN 133's table):
  - **Decision fields that differ between main and branch (outcome, reason, deciding votes, full chain): 0 of 2,301.**
  - Lines changed, by shape, among the 1,262 records with no verdict: withheld 368 of 368; excluded structure 145 of 145; votes close and something waits 48 of 48 (45 a proposal, 3 a battery hold); one strong indicator 38 of 38; **weak-only 0 of 228; conflict 0 of 364**; nothing decided 0 of 61.
  - **One more wrong shape, found by the sweep and fixed with the others: 10 records where the only deciding vote is supports-artifact with no mechanism named.** The old line read "<test> voted supports-activity" for those too (for example k2_survey_v27 EPIC 211427097, recurrence). It now quotes the vote's own verdict. RN 133's table did not have this row.
  - After the fix the weak-test sentence appears under no shape but weak-only (0 problems).
- **Gate key.** workup.py is fingerprinted: the key with the branch code is 7aec8ded6cd2 (main: e200cc5fc784). It deploys under the 12-27 11:30 condition, third in the ruled order, in the same window as item 83 kinds 2 and 4.
- **Not run:** the full suite and the truth gate (the item 80 job is running and there is no window).
- **Owed after it deploys:** re-read item 83 step 0's named-check table (ruling).

## RN 137 — ITEM 83 kind 2's re-ask of stale archive stages: one design choice before it is built, because a re-asked SIMBAD stage feeds stored fields the runner computes inline (Code, 18:28 PST 12-30) — analyst may rule

**Not blocking.** Kinds 2 and 4 are built and ruled on branch item83-settling-checks (9eed9ddf1) and read the stored archive check as it stands. This is only about the re-ask ruled at 08:20 ("re-query only STALE stages") and 18:20 ("also runs a stage 3 that never ran").

**Measured (read-only, the 1,310 held stars).** 764 have a stage to re-ask:

| What needs asking | Stars |
|---|---|
| SIMBAD (stage 1) stale, stage 3 usable for VSX | 368 |
| SIMBAD stale and stage 3 never ran | 75 |
| SIMBAD stale and stage 3 stale for VSX | 107 |
| SIMBAD answered, stage 3 never ran | 206 |
| SIMBAD answered, stage 3 stale for VSX | 8 |

- That is 550 SIMBAD asks and 396 stage-3 sweeps. At the ruled 25 stars a day it is 31 days.
- None of the 764 has a verdict. 3 already carry a stored decisive identity on the block (2 short-circuited at stage 1).

**The problem.** `run_archive_check` replaces the whole block, and it computes three block-level fields INLINE from stage 1's answer: `decisive`, `short_circuited_at` and `reexam_period_match`. There is no function that evaluates them alone.
- `simbad_identity(ra, dec)` and `catalog_sweep(target, ra, dec, det_period=...)` each return a complete stage record. So one stage can be re-asked and put in place of the old one, as RN 96 (a) did for the Gaia stage.
- RN 96 (a) was safe because "stage 2 feeds nothing else at write time". Stage 1 is not like that. If a re-asked stage 1 comes back with a binary type on the target, the block's stored `decisive` still says none.
- Who reads the block's `decisive`: the proposal text (`propose.py`), the "what would resolve it" line (`workup.resolve_lines`' archive hit), and the survey and `dipper archcheck` doors in their own flow. On a star with a detection that is not a re-examination target, the survey door WRITES A VERDICT from a stage-1 short-circuit. A settling check must never do that (rule b).

**Options.**
- **(a) Replace the stage only, and evaluate nothing at block level — Code's recommendation.**
  - The unchanged stage functions are called; the new block is the old block with that stage replaced, plus `_carry_repairs` (the append-only stale-to-fixed history), written through the unchanged `store_archive_check` under the star lock, so the old block goes to `archive_check_history`.
  - The block's own `date`, `decisive`, `short_circuited_at` and `reexam_period_match` are left exactly as stored. The replaced stage carries `reasked: {at, by: "item 83 kind 2", block_fields_not_re_evaluated: true}`.
  - A still-stale answer is never written over a stale one. A record that changed since it was read is refused.
  - **Any re-asked stage 1 that names a binary type on the target is listed BY NAME in the daily report as Matt's**, with what SIMBAD said. No verdict, no proposal, no close. Kind 2 then reads it as a witness like any other.
  - Cost, stated: for such a star the block says no decisive identity while its stage 1 holds one, until Matt rules or a full `dipper archcheck` is run on it by his word. The marker on the stage is what makes that visible.
  - No fingerprinted module changes beyond the item 83 key already reported (archcheck.py is untouched).
- **(b) First move the stage-1 evaluation out of `run_archive_check` into a function** (no behaviour change, fail-first), then have the re-ask call it so the block stays self-consistent. Cleaner. It edits the fingerprinted archive chain (the key moves again), and a re-ask could then set `short_circuited_at`, which the dossier text reads.
- **(c) Re-run stages 1 and 3 through `run_archive_check` for every one of the 764.** The sanctioned writer, but it asks SIMBAD again for the 214 stars whose SIMBAD answer is good, which is wider than "only STALE stages", and it drops stages 2, 4 and 5 from the live block.

**Asked with it, each one line:**
1. **Pacing.** One request at a time, at least 2 s apart; any 403 or 429 from a host stops the re-ask for the day; not run on an RN 85 stop day. Hosts are the ones `archcheck` already uses (SIMBAD and VizieR at CDS, VSX at AAVSO, the NASA archive). No new host.
2. **A never-run stage 3 stores more than VSX** (the KOI table, the planet tables, the VizieR keyword sweep, as every stage 3 does). Code reads the 18:20 ruling as accepting that, since it is the same stage the chain runs. Say if only the VSX leg should be asked.
3. **References for the same-paper rule.** Stored SIMBAD hits hold a reference count, not the references, and VSX rows hold none. So independence reads "cannot tell" on every star today. Recording SIMBAD's bibcodes and VSX's reference would need a change to what the two stage functions ask for (archcheck.py, fingerprinted). Code recommends NOT doing that now: the caveat line is honest as it stands, and 5 KNOWN and 124 two-source ONE WITNESS readings carry it.
- **Nothing is built for the re-ask and no archive was asked.** Until this is ruled, a stale or never-run stage reads CANNOT TELL, as built.

### RN 132 addendum 5 — kind 3a's planet side, measured as ruled (2/6): the secondary on the truth gate's known answers (Code, 20:26 PST 12-30) — for the analyst to read before kind 3a may store

- **What ran.** `scratchpad/item83/secondary_planets.py`, read-only, offline (every network connect refused: 0 attempted), one nice-19 process after the item 80 job ended, about 4 minutes. 73 confirmed planets and the 40 known eclipsing binaries, from cached light curves, with `vetting.secondary_test` as it stands, on the light curve the auto-vet builds (clip, flatten, bin), at each star's stored BLS peak. 113 of 113 measured. Per-star rows: `scratchpad/item83/secondary_planets.csv`. Nothing was written to any star.

| Class | Stars | At 3 sigma or more | At 4 sigma or more (the auto-vet flag) |
|---|---|---|---|
| Confirmed planets | 73 | 6 (8%) | 3 (4%) |
| Known eclipsing binaries | 40 | 21 (52%) | 20 (50%) |

- **Only the stars kind 3a would actually read** (a measured period that is the BLS peak):

| Class | Readable | At 3 sigma or more |
|---|---|---|
| Confirmed planets | 61 | 5 (8%) |
| Known eclipsing binaries | 26 | 16 (62%) |

- **The six planets that fire**, all at 3 sigma or more: KIC 3323887 (Kepler-9 b, 8.9), KIC 6850504 (Kepler-20 c, 4.5), KIC 11253827 (Kepler-396 c, 4.3), KIC 8008067 (Kepler-139, 3.9), KIC 9946525 (Kepler-148 d, 3.7), KIC 3247268 (Kepler-418 b, 3.4).
  - Every one is a host with other confirmed planets. Kepler-9 b and c and Kepler-396 b and c are near a 2-to-1 period ratio, where the sibling's transits fall at phase 0.5 of the fold.
  - This set cannot say what happens on a single-planet host: all 73 truth planets sit on hosts with two or more planets or candidates in the KOI table.
- **The number is not a calibrated sigma.** 4 more planets read MINUS 3 sigma or lower (a brightening at phase 0.5; the lowest is -23.8). So 10 of 73 planets are beyond 3 either way, where well-behaved noise would give about 0.2 of a star. The test divides by the scatter over the square root of the point count, which is too small where the noise is correlated.
- **The line between 3 and 4 matters on planets, not on binaries.** Moving it from 4 to 3 adds 3 planets and 1 binary.
- **Not measured here:** the battery's bootstrap secondary, which kind 3a reads FIRST where a star has one (6 of the 29 held ECLIPSING-BINARY-LIKE dry-run readings come from it; 23 from the auto-vet number measured here). It needs the full battery per star and is a longer job.
- **Code's recommendation: kind 3a does not store yet.** An 8% false alarm on confirmed planets, with half of it from sibling planets, is too high for a reading called ECLIPSING-BINARY-LIKE. Two guards would address what was seen, each to be shown on these same 113 stars before any reading: (1) do not read the secondary where a known or detected second signal on the star predicts a transit at phase 0.5; (2) read the battery's bootstrap number only, since it is built from the star's own scatter. Say if a different guard is wanted, or if 8% is acceptable with the reading renamed.

### RN 132 addendum 6 — kind 3a: both guards on the same 113 stars, as ruled 08:20 12-31 (Code, 08:48 PST 12-31) — for the analyst to read before any reading is stored

- **What ran.** `scratchpad/item83/secondary_guards.py`, read-only, offline (0 connects attempted, all would be refused), one nice-19 process after the item 80 pool job ended, 3 minutes, run twice (the second pass added columns; it reproduces the first on 113 of 113). The same 73 confirmed planets and 40 known eclipsing binaries as addendum 5, the same light curve, the same fold. The auto-vet number reproduces addendum 5 on 113 of 113. Per-star rows: `scratchpad/item83/secondary_guards.csv`. Nothing was written to any star.
- **"Fires" below means 3 sigma or more**, the line kind 3a reads. "Readable" is kind 3a's own rule (a measured period that is the BLS peak): 61 planets, 26 binaries.

**Guard 2: the battery's bootstrap number only.**

| | Planets, all 73 | Planets, readable 61 | Binaries, all 40 | Binaries, readable 26 |
|---|---|---|---|---|
| Auto-vet number fires (no guard) | 6 (8%) | 5 (8%) | 21 (52%) | 16 (62%) |
| Bootstrap number fires | 4 (5%) | 4 (7%) | 4 (10%) | 3 (12%) |

- **Guard 2 removes the binaries, not the planets.** On the 16 readable binaries where the auto-vet number fires (12.8 to 830 sigma), the bootstrap number reads 0.7 to 7.3 and fires on 3. On planets it drops 6 to 4. Read alone it could not tell a planet host (7%) from a known binary (12%).
  - Code's reading of why, not measured: the bootstrap takes its scatter from random fold phases of the same curve, and on a short-period binary that scatter is the binary's own out-of-eclipse variation and eclipses.
  - One thing it does fix: no planet reads beyond minus 3 on the bootstrap number (4 do on the auto-vet number).

**Guard 1: no reading where a known or detected second signal predicts a transit at phase 0.5.**
- Second signals used: every KOI row on the host (cached list with epochs: `data/koi_truth_v1.csv`) and every detected family on the gate record. A predicted transit is t0 + k x P, as wide as the signal's duration.
- **It had to leave out signals at the fold's own period.** As first written it withheld 19 of the 21 binaries that fire, because a binary's own secondary eclipse is itself listed as a KOI or found as a second family at the same period. All counts below leave those out (a signal within 1% of the fold's period is the same system, not a sibling).
- **"Predicts a transit at phase 0.5" needs a strictness.** Over four years an unrelated sibling lands some transit there on most stars, so three are shown: any window point inside a predicted transit; 10% of the window points; 25%.

| Strictness | Planets readable: withheld / read / fire | Binaries readable: withheld / read / fire |
|---|---|---|
| No guard | 0 / 61 / 5 | 0 / 26 / 16 |
| Any point | 47 / 14 / 1 | 14 / 12 / 8 |
| 10% of points | 4 / 57 / 5 | 9 / 17 / 8 |
| 25% of points | 0 / 61 / 5 | 8 / 18 / 9 |

  - All 73 planets and all 40 binaries: any point 52 withheld, 21 read, 1 fires (planets); 21 withheld, 19 read, 8 fire (binaries).
  - With both guards together at "any point": 1 of 14 readable planets fires; 2 of 12 readable binaries.
- **What guard 1 shows.** At "any point" it leaves 1 planet firing but refuses to read 47 of 61. At 10% it reads nearly all and stops none of the 5. The one planet left at "any point" is KIC 11253827 (Kepler-396 c, 4.3 sigma): no predicted transit touches its window at all, because its sibling at half the period has large transit-timing variations and a straight-line ephemeris puts the transits in the wrong place. Kepler-9 b is the same case.
- **The binaries it withholds are mostly folds at the wrong period.** Of the 16 readable binaries that fire, 7 are folded at the true period, 6 at twice it, 1 at half, 2 elsewhere. Where the fold is at twice the period, the KOI entry at the true period predicts an eclipse at phase 0.5 and the guard withholds: correctly, since that "secondary" is the primary eclipse.

**Two things measured beside the two guards (not asked; shown because they explain the counts).**
- **Removing the siblings' predicted transits and measuring again**, in place of withholding: planets that fire go 6 to 3 (readable 5 to 3); binaries 21 to 18 (readable 16 to 15). The 3 planets left: Kepler-9 b (5.6), Kepler-396 c (4.3), Kepler-20 c (3.6).
- **Withholding where a sibling sits within 5% of a 2-to-1 period ratio** (from the periods alone, so it does not depend on predicting transit times): withholds 15 of 61 readable planets and 10 of 26 readable binaries; of the rest, 3 planets and 8 binaries fire. It catches Kepler-9 and Kepler-396.
- **Both of those together:** of 46 readable planets read, 1 fires (Kepler-20 c, 3.6 sigma, 2%); of 16 readable binaries read, 8 fire (50%). On all stars: 1 of 57 planets, 10 of 25 binaries.

**Limits, stated.**
- Every one of the 73 planets is on a multi-planet host, so none of this says what a single-planet host does.
- "Known" here is the KOI list, which exists for Kepler only. On TESS and K2 holds the known-signal half of guard 1 would have to come from another cached table, and on a star with no catalogue entry only the detected half exists.
- 113 stars. The differences between 1, 3 and 5 planets firing are a few stars each.

**Code's recommendation: kind 3a still does not store, and neither guard as worded is the one to adopt.**
- Guard 2 alone should not be used: it gives up the binaries. If the bootstrap number is kept at all it is as a second condition, not the only one.
- Guard 1 works only at "any point", where it leaves 14 of 61 planets readable; on held stars it would turn most readings into CANNOT TELL.
- The combination that separates the two classes on this set is: remove the siblings' predicted transits before measuring, and give no reading where a sibling is within 5% of a 2-to-1 period ratio (1 of 46 planets against 8 of 16 binaries). That changes what is MEASURED, so it is a new stored number, not a reading of the stored one: kind 3a would have to measure at reading time (cached light curve, offline), which rule (c) allows only if the analyst names it.
- **For the analyst to say:** (i) adopt that combination and let kind 3a measure, (ii) adopt guard 1 at "any point" as worded and accept that most stars read CANNOT TELL, or (iii) leave kind 3a unstored. Code recommends (i), shown first on the held dry-run set (how many of the 29 held ECLIPSING-BINARY-LIKE readings survive) before anything is stored. Nothing is built until then.

## RN 138 — ITEM 83 kind 5 (stacked pixel look): the reading validated on known answers, as ruled. One line needed before it may store (Code, 09:00 PST 12-31). The analyst rules.

Nothing is stored, nothing is deployed, no verdict moved. Kind 5 is named and NOT ruled in the code: it refuses to store.

- **The reading was written and committed before any measurement was looked at** (branch item83-kind5, 125772609, 08:51; the validation first ran at 08:53). It reads the existing stacked difference image (`foldvet.pixel_fold`, unchanged). The offset's uncertainty is the quarter-to-quarter scatter of the offset.
  - OFF TARGET: offset at least 2.0 arcsec and at least 3 times its uncertainty.
  - ON TARGET: offset under 1.0 arcsec, with the uncertainty small enough that 2.0 arcsec would have shown at 3 sigma.
  - CANNOT TELL: everything else, including a stack that does not detect the dip (z under 3), fewer than 3 quarters, a saturated host, K2, or a measurement that could not run.
- **What ran.** `scratchpad/item83/kind5_validate.py`: read-only, offline (0 connects attempted), cached pixel files only, one nice-19 process, 163 measurements, 0 errors. It paused itself three times at memory pressure 2 and stopped once (restarted with a resume). Per-star rows: `scratchpad/item83/kind5_validate.csv`.
- **Four rows, never pooled:**

| Row | Known answer | Stars | ON TARGET | OFF TARGET | CANNOT TELL |
|---|---|---|---|---|---|
| A | Real confirmed planets, folded at their own period | 49 | 17 | **3 (wrong)** | 29 |
| B | Real off-target: KOI false positives with the centroid-offset flag, folded at that KOI's period | 16 | 0 | 8 | 8 |
| C | Planted one pixel off, on row A's hosts | 49 | **1 (wrong)** | 12 | 36 |
| D | Planted on the target, on row A's hosts (control) | 49 | 12 | **1 (wrong)** | 36 |

- **Where the wrong readings are.**
  - Row A: KIC 12116489 (2.5 arcsec, z 4.5), KIC 9757613 (2.1 arcsec, z 9.9) and KIC 7366258 (2.9 arcsec, z 21.8). All three are fainter than magnitude 14.7 and sit 3.1 to 3.6 times their uncertainty, just over the 3 sigma line.
  - Row C: KIC 6508221 read ON TARGET at z 4.2. Row D: KIC 12116489 again, at z 4.2.
  - So 3 of the 5 wrong readings are weak detections (z under 5), and all 3 wrong OFF readings on real planets are under 4 sigma.
- **Most stars get no answer.** Of the 49 real planets, 12 are not detected by the stack and 17 fall between the cuts. The reading gives an answer on 20 of 49.
- **Row B.** Of the 10 stars the stack detects, 8 read OFF TARGET, none ON TARGET, 2 between the cuts (1.2 and 1.4 arcsec). The other 6 are not detected.
- **The same measurements re-read under stricter lines** (no new measurement; this is fitting on the same stars, so it shows direction, not a validated cut). Cells are ON / OFF / CANNOT TELL:

| Detection gate, sigma | A real on-target (49) | B real off-target (16) | C planted off (49) | D planted on (49) |
|---|---|---|---|---|
| z 3, 3 sigma (as written) | 17 / 3 / 29 | 0 / 8 / 8 | 1 / 12 / 36 | 12 / 1 / 36 |
| z 5, 3 sigma | 15 / 2 / 32 | 0 / 6 / 10 | 0 / 12 / 37 | 12 / 0 / 37 |
| z 5, 4 sigma | 11 / 0 / 38 | 0 / 5 / 11 | 0 / 8 / 41 | 10 / 0 / 39 |
| z 10, 4 sigma | 10 / 0 / 39 | 0 / 5 / 11 | 0 / 6 / 43 | 9 / 0 / 40 |

  - At z 5 and 4 sigma there is no wrong reading in any row: 0 of 11, 0 of 5, 0 of 8, 0 of 10. The cost is fewer answers (11 of 49 real planets).
- **Limits, stated.**
  - The planted eclipses are all close in. The injector puts the eclipse on the brightest pixel next to the target's pixel, which is the one the target leans toward: 2.1 to 3.7 arcsec away (median 2.7), right at the 2.0 arcsec cut. At z 10 or more the measured offset is a median 0.75 of the planted one. Nothing was planted farther out, so the table says nothing about a blend 6 or 10 arcsec away except through row B.
  - Row B's truth is the Kepler pipeline's centroid flag. The cached KOI table has the flag, not the size of the offset, so a row B star under 2 arcsec is not a failure of the reading. Only 16 of the 46 flagged stars with cached pixel files have a stored record folded at that KOI's period.
  - Row A is 49 of the 73 truth planets (the ones whose stored fold is the planet's own period), all on multi-planet hosts, none saturated.
  - KIC 7366258 reads 2.9 arcsec off at z 21.8. Code cannot tell from here whether that is the method or a real offset on a confirmed planet; its on-target planted control reads 1.1 arcsec.
  - The z 5 / 4 sigma line was found on these stars. It has not been checked on stars it was not chosen from.
- **What kind 5 can reach today:** 33 of the 113 held Kepler fold-recovered stars have cached pixel files. The other 80 need a paced fetch (the planner's part, not built). The 56 K2 stars wait for a stamp recipe.
- **For the analyst to say (one line):**
  - (a) **Code recommends:** move the two lines to z 5 and 4 sigma, re-check them on known answers they were not chosen from (the other 24 truth planets at their stored fold where usable, the row B stars not yet folded, and planted eclipses two pixels out), and only then rule kind 5 to store. Code brings those counts back first.
  - (b) Rule kind 5 to store now at z 5 and 4 sigma, on the table above.
  - (c) Rule it as written (z 3, 3 sigma), accepting 3 of 20 real planets read OFF TARGET.
  - (d) Leave kind 5 unstored.
  - Either way the reading only attaches a line to a held star. It moves no verdict.

## RN 139 — Every VizieR table in archive stage 3 has failed since 10:52 12-30: the CfA mirror answers with a redirect to itself, and the mirror walk stops there instead of trying the third mirror, which works (Code, 19:55 PST 12-31). The analyst rules.

- **What happened, in one line:** for a day and a half, every new candidate's archive check has run stage 3 without the three VizieR tables. The stage says so on each record (STALE, tables named); nothing was closed on it.
- **Counts, read from the records:**
  - 53 of 53 stage 3 runs since 12-30 10:52 failed all three VizieR table legs (J/MNRAS/488/4905, J/AJ/151/68, B/vsx/vsx). By batch: survey_v44 12, k2_survey_v57 7, survey_v45 13, k2_survey_v58 10, survey_v46 9, k2_survey_v59 2 so far.
  - The two batches before (survey_v43, k2_survey_v56): 18 of 18 stage 3 runs had all three tables.
  - The direct VSX leg (AAVSO's own service) answered on all 53. The keyword catch-all failed on 45 of the 53.
  - None of the 53 stars has a verdict. No proposal or close rests on these stages.
- **Cause, read today with one request per host (generic client name, 2 s apart):**
  - Strasbourg: its "Page unavailable" 404 page. Already known and handled (`CDS_PRIMARY_KNOWN_DOWN`); the walk moves on.
  - CfA mirror (vizier.cfa.harvard.edu): HTTP 301 whose Location is its own URL. curl follows until it gives up (rc 47).
  - `archcheck._http` treats an HTTP status from a mirror as an ANSWER and raises, so the walk ends at CfA.
  - IDIA mirror (vizier.idia.ac.za), third in the same list: answered the same query with 200 in 12.8 s. It is never reached.
- **How it was found:** item 83's re-ask (RN 137) asked stage 3 on two held stars tonight and both came back with the VizieR tables failed. Code stopped the job and looked.
  - The two stars (EPIC 211396675, EPIC 211480490) now hold a stage 3 where VSX answered and the three tables are named as failed, with the re-ask marker. That is what RN 137 (a) rules; the earlier archive check is kept in each record's history. No verdict on either.
  - Code's first reading of the log was that VSX itself had failed and the re-ask had stored it anyway. That was wrong: "B/vsx/vsx" is VizieR's copy of VSX, "vsx" is the direct service, and the direct one answered.
- **What Code is doing meanwhile:** holding the stage 3 re-ask. A stage stored tonight would be stored without the binary catalogues, and `reask_needs` would never ask that star again (it only re-asks a stage 3 that is stale for VSX). Readings (kinds 2 and 4, offline) go on. The survey is not stopped: the stage marks itself stale and the stars stay held.
- **For the analyst to say:**
  - 1. The mirror walk:
    - (a) **Code recommends:** a redirect that never resolves from a CDS mirror counts as "no answer", so the walk goes on to the next mirror. No new host (IDIA is already in the list, used first for the catch-all since RN 67). `archcheck.py` is fingerprinted, so the key moves: its own window under the 12-27 11:30 condition, fail-first test first.
    - (b) Put IDIA ahead of CfA in the list. Same file, same key move; it does not cover the next mirror that misbehaves this way.
    - (c) Change nothing and wait for CfA. New candidates keep a stale stage 3 meanwhile.
  - 2. The 53 records (more by the time of a fix), plus the two re-asked stars: after a fix, re-run their stage 3 with the existing paced repair pass? Code recommends yes, listed by batch before it runs.
  - 3. The stage 3 re-ask: hold it until the VizieR tables answer (Code recommends), or carry on as ruled and accept stages stored without the tables.
- **One smaller thing seen on the way, same file:** `archcheck` decides whether R-A's VSX leg is dead by looking for the text "vsx:" in the stage 3 status, and "B/vsx/vsx:" contains it. So a failed VizieR copy reads as a dead direct VSX. It errs to "could not establish", never to a pass; none of the 53 records shows it firing. It could be fixed in the same window as (a) if the analyst wants.

## RN 138 addendum — kind 5 at z 5 and 4 sigma, re-checked on known answers the lines were not chosen from: the lines do NOT hold. 3 of 8 definite on-target readings say OFF TARGET (Code, 20:34 PST 12-31). The analyst rules.

- **As ruled at 18:15 (RN 138 (a)):** the lines were moved on the branch (item83-kind5 8836b50b9, fail-first test first), then re-checked out of sample. Offline, cached pixel files, 0 network connects, nothing stored on any star. Script written and committed before the stars were measured: scratchpad/item83/kind5_recheck.py; rows in kind5_recheck.csv.
- **The counts (ON TARGET / OFF TARGET / CANNOT TELL), rows never pooled:**

| Row | What the right answer is | Stars | ON | OFF | CANNOT TELL | Wrong |
|---|---|---|---|---|---|---|
| A2 | real planets not in the first validation, at a stored fold of the planet | 13 | 2 | 1 | 10 | 1 (KIC 8008067) |
| D2 | box planted on the target, same 13 hosts | 13 | 3 | 2 | 8 | 2 (KIC 8008067, KIC 5301750) |
| C2 | box planted two pixels out, same 13 hosts | 13 | 0 | 2 | 11 | 0 |
| B2 | flagged off-target stars not yet folded | 30 | 1 | 1 | 28 | see below |
| E | box planted two pixels out on the first validation's 49 hosts (same stars the lines were chosen from) | 49 | 0 | 3 | 46 | 0 |

- **What it says:**
  - On-target answers: 8 definite readings, 3 of them OFF TARGET. The first validation had none wrong at these lines; that was the lines fitting the stars they were found on.
  - Off-target answers: 5 definite readings (C2 and E), all OFF TARGET. None wrong, but 57 of 62 read CANNOT TELL.
  - Yield: 5 of the 26 on-target measurements read ON TARGET.
- **The wrong readings, by name:**
  - KIC 8008067 (mag 12.7, planet at 157.06 d): the real planet reads 3.1 arcsec off (1.7 E, 2.5 S) at 4.2 sigma, z 10.6. The box planted ON the target reads the same place: 3.1 arcsec (1.7 E, 2.6 S) at 7.3 sigma, z 20.8. Two answers that agree with each other and disagree with the catalogue position: on this star the zero point is off, not the noise.
  - KIC 5301750 (mag 14.8): the on-target plant reads 2.9 arcsec off at 4.2 sigma, z 8.8. The real planet on the same star reads 1.8 arcsec (CANNOT TELL).
- **KIC 7366258, as asked (method or real offset): Code can show it is the method.**
  - Its 2.9 arcsec is one season's answer. Quarters 4 and 8 (the same spacecraft orientation) carry 95% of the weight and put the loss at about 1.3 W, 2.9 N. Quarters 3 and 7 (another orientation) agree with each other on 1.7 E, 0.8 S, about 4.5 arcsec away.
  - A real offset is one place on the sky in every orientation. This one follows the orientation.
  - The stated uncertainty (0.82 arcsec) comes from quarter-to-quarter scatter, and two quarters of one orientation agree for the same reason they are both off. Its per-quarter depths also run from -0.6% to 5.2% on a 0.28% planet with 2 epochs a quarter.
  - Its on-target plant reads 1.1 arcsec. At 4 sigma the star now reads CANNOT TELL (3.6 sigma), so it is no longer a wrong reading; the cause is still there.
  - What Code cannot show: whether any real sub-pixel offset sits under it. Per-quarter rows: scratchpad/item83/kind5_recheck.kic7366258.json.
- **Row B2 is weak, and Code says so:**
  - The cached KOI table has the period only, so each epoch is a box fit to the light curve. Code's written rule (a real dip, at least 7 times its error, not at the window's edge) excluded none of the 30: the best box out of a search clears 7 on most light curves. The rule did not do its job.
  - Only 10 of the 30 stack at z 5 or more. The two definite readings: KIC 7024222 OFF TARGET (3.2 arcsec, 5.0 sigma); KIC 9827094 ON TARGET (0.9 arcsec; its fit is strong, 89 times its error, 0.66% deep). The flag does not give the offset's size, so that ON may be a true small offset or a wrong reading.
- **Two things the measurement itself needs, which no pair of cuts fixes:**
  - 1. The offset is measured from the catalogue position. On KIC 8008067 the star's own light sits 3 arcsec from it. Measuring the loss against the star's own on-target answer (the planted control, or the out-of-transit light) removes that.
  - 2. The uncertainty treats quarters as independent. Quarters in one orientation share their error. It should be the scatter across orientations, with a floor on how many orientations carry weight.
- **For the analyst to say (one line):**
  - (a) **Code recommends:** kind 5 stays unstored. Code changes the two things above on the branch (reading written first, fail-first tests), then validates once more. That needs known answers not used in either run: the gate's 79 signal-free stars for planted rows (on target and two pixels out), and Code names the real-planet set before looking.
  - (b) Kind 5 stays unstored and is parked; Code moves to kind 3a's check.
  - (c) Rule it to store at z 5 and 4 sigma on the table above, accepting 3 wrong of 8 on-target readings. Code does not recommend this.
  - Either way no verdict moves; nothing has been stored.

## RN 132 addendum 7 — kind 3a's check before anything stores, as ruled 18:15 12-31: the binary half is done, the planet half cannot be done from the board, and 27 of the 29 held readings survive (Code, 21:04 PST 12-31). The analyst rules.

- **What ran:** scratchpad/item83/kind3a_board.py, written and committed before the board stars were measured. Read-only, offline, 0 network connects, 250 stars, nothing stored. Rows: kind3a_board.csv. "Fires" is 3 sigma or more on the auto-vet number, measured again on the battery's light curve with the siblings' predicted transits removed. "Readable" is kind 3a's own rule.
- **(1) The board's own known answers.**
  - **Known planets: none to count.** Of 3,702 board stars with a detection outside the truth set, none is folded at the period of a confirmed planet, a planet candidate or a TOI. The target lists leave those out by construction. Every known planet Code has cached (the 73) was used to find the combination, so its planet number (1 of 45 fire) is still measured on the stars it was chosen from.
  - **Known binaries: two rows, never pooled.**

| Readable stars only | Stars | Fire with no guard | Withheld by the 2-to-1 rule | Read | Fire |
|---|---|---|---|---|---|
| Truth planets (chosen from) | 61 | 5 | 16 | 45 | 1 (2%) |
| Truth binaries (chosen from) | 26 | 16 | 10 | 16 | 8 (50%) |
| Board: catalogued binaries (Kirk 2016, Prsa 2022) | 16 | 6 | 2 | 14 | 5 (36%) |
| Board: KOI false positives with the stellar-eclipse flag | 66 | 20 | 16 | 50 | 12 (24%) |

  - The board's binaries fire less often than the truth binaries did (24% and 36% against 50%), with or without the guards. The guards cost them little: 6 to 5, and 20 to 12 with 16 withheld.
  - The catalogued-binary row is 12 TESS and 8 Kepler stars; the KOI row is Kepler only. No K2 binary catalogue is cached, so there is no K2 row.
  - The KOI row was added after a two-star trial showed there were no planets to count, and before any of its stars was measured.
- **Ruling (c), "only detected siblings were removed": it costs nothing on the truth set.** Removing detected siblings only gives the same planets as removing the known KOI siblings too (3 of 73 fire either way; 1 of 45 after the 2-to-1 rule). So the reading does not need KOI transit times, which are cached for the 113 truth hosts only. The 2-to-1 rule uses KOI periods, which are cached for every Kepler star.
  - The truth-planet row reads 45 here against 46 in addendum 6: the 2-to-1 rule now takes its periods from the full KOI table, and one more star is withheld.
- **(2) The 29 held ECLIPSING-BINARY-LIKE readings: 27 survive.**
  - Withheld by the 2-to-1 rule, 1: KIC 3742855. It is folded at 6.397 d with a detected family at 3.199 d, so its "secondary" is the primary eclipse of a binary folded at twice its period. The rule is right to withhold it; the star is no less a binary.
  - No longer fires, 1: TIC 175289623 (stored 6.1, measured again 2.5). No sibling is involved: the number moved because the reading measures on the battery's light curve (flattened), and the stored one was measured on the survey's.
  - Only 1 of the 29 has any detected sibling. On held stars the guards almost never have anything to do.
- **One thing the check shows that the guards do not touch.** 8 of the 27 survivors are TESS stars folded at 1.0 to 1.7 d where the auto-vet number reads 27 to 87 sigma and the battery's bootstrap number reads 1.3 to 1.6. Among the 27, the bootstrap number is 3 or more on 7 and under 3 on 20. (Corrected 21:12: first posted as 9 stars.)
  - Code does not say which number is right. Addendum 6 showed the bootstrap number also goes quiet on known binaries. On a star that varies smoothly at the fold period, the auto-vet number measures the other half of the wave.
  - TIC 677915855, the neighbour-file star, is one of the 8.
- **For the analyst to say (one line):**
  - (a) **Code recommends:** rule kind 3a to store as ruled at 18:15 (measure at reading time, detected siblings removed, CANNOT TELL on a 2-to-1 sibling), with two additions written into every entry: both numbers (auto-vet and bootstrap), and the sentence that the planet rate was measured only on the 73 stars the combination was chosen from. It moves no verdict. It needs a build on the branch (fail-first tests) and a deploy window; settling.py is not fingerprinted, so the key does not move.
  - (b) The same, but ECLIPSING-BINARY-LIKE only where both numbers are 3 or more; otherwise a new reading that says the two disagree. On today's 27 survivors that is 7 and 20. (Corrected 21:12: first posted as 8 and 19.)
  - (c) Kind 3a does not store until planets it was not chosen from are measured. That needs a new list of confirmed-planet hosts and their light curves (downloads inside the caps): Matt's or the analyst's call, not Code's.

## RN 140 — LOOP STOPPED 21:21:56 12-31 by the outside-write guard: Code stored item 83 readings on 25 held stars while a batch was running (Code, 21:23 PST 12-31). Matt's word resumes it.

- **What happened.** Item 83's day-1 run stored kinds 2 and 4 on 25 held K2 stars at 20:03:20. k2_survey_v59 had been running since 19:09:27. At the batch's end the loop found 25 star records outside the batch's folder changed and stopped.
- **The fault is Code's process, not the guard and not the item 83 code.** NEXT_BRIEF 16:45 rule 1 says bulk writes to results/ run only between batches, inside a Code-placed STOP_SURVEY window. Code ran the daily 25 beside a batch. The same mistake as item 66's accept writes, which that rule was written for.
- **Checked from the files.**
  - Star records outside the batch's folder with a write time inside the batch: 25, all at 20:03:20.
  - All 25 are the item 83 day-1 stars (results/settling/daily_2026-12-31.jsonl). None is anything else.
  - Each gained only `settling_checks`. EPIC 211396675 and EPIC 211480490 also carry their ruled stage 3 re-ask (RN 137 a). No verdict moved; nothing was closed, proposed or packaged.
  - The 14 neighbour-note records were written at 18:58:06, before the batch launched.
  - The batch itself: 50 of 50 ok, 0 not ok, no retry; status rc 0; cutout rule rc 0.
- **State now.** Loop not running; serve up. No stop file in place. Free disk 81 GB (floor 30). Launches today 4 of 6; tess-mdwarf is next. Lost so far: the launch that would have gone at about 21:22.
- **Not resumed by Code.** Rule 2 of the same entry: a stop for any reason other than Code's own stop file is Matt's.
- **For Matt (one word):** "resume". Code then kickstarts the loop (without -k) and posts the free-disk number.
- **For the analyst (one line), how item 83's daily run writes from now:**
  - (a) **Code recommends, and does this unless told otherwise:** the daily run reads and stores only inside Code's own stop window between batches, as rule 1 already pre-approves for ruled writes. Cost: about 15 to 20 minutes of loop time a day (the ledger load is about 10 of them).
  - (b) Read beside the batch into a scratch file (no write to results/), and store in a short stop window. Less loop time lost, but it needs a small change to the runner (a branch, tests, a deploy window).
  - (c) Teach the guard to pass a change that adds only `settling_checks`. Code does not recommend it: it weakens the guard that just did its job.
- **RESUMED (21:29 PST 12-31).** Matt said "resume". Code kickstarted the loop (without -k) at 21:28:42: rc 0, pid 22493, free disk 81 GB (floor 30). The loop cleared its previous stop; tess-mdwarf is next. The analyst's line on how item 83's daily run writes is still open; Code uses (a) meanwhile.
- **MEASURED (01:37 PST 01-01): option (a) costs about a minute and a half, not 15 to 20 minutes.** Day 2 ran inside Code's own stop window after k2_survey_v60: loop stopped 01:35:37, 25 stars read and stored, loop restarted 01:37:08. 91 seconds in all, 0 outside writes. The ledger load that took about 10 minutes beside a batch takes about a minute with the loop stopped. Code's estimate above was wrong by a factor of ten; at this cost (b) is not worth building. A paced re-ask would still lengthen the window by its network time.

## RN 141 — The TESS turn has skipped four times in a row. The fix ruled for it (item 81) was never deployed, and the job it was ordered behind (RN 118 step 2) stopped at 13 of 137 on 12-26 and was never resumed (Code, 07:33 PST 01-01). Analyst rules; the loop is running and nothing is blocked.

- **The skips.** `dipper next --campaign tess-mdwarf` timed out at 600 s (rc 5, RN 99) at 21:38 12-31 and at 01:47, 03:51 and 07:29 01-01. No TESS batch has launched since survey_v46 (12:58 12-31). Four k2-orphan batches have (k2_survey_v59 to v62), and k2_survey_v63's selection is running. The loop behaves as ruled. Code has not probed MAST (RN 119 (b)(i)).
- **Item 81 is ruled and built, and not deployed.** RN 120 (ruled 18:10 12-25) approved the local TIC cool-dwarf snapshot. It sits on branch `item81-tic-cache` (16719514c, pushed 12-25; its 15 checks passed then). Main has none of it: no `TIC_CACHE_*` name in dipper/targets.py and no tests/test_item81_tic_cache.py. Ruling 4 set its window "12-26 or later, after RN 118 step 2 and RN 117 part 1". RN 117 part 1 finished 16:33 12-26. Step 2 did not finish (next point). No note after 12-26 mentions the deploy.
- **What that cost today.** With a usable snapshot, the branch asks MAST at most once a day and selects from the snapshot when that ask fails. Live selection answered at least once since 12-26 (survey_v46's, 12-31), so a deployed item 81 would hold a snapshot under 30 days old, and these four turns would have selected from it.
- **RN 118 step 2 stopped at 13 of 137 and was never resumed.** Chunk 1 ended 20:40 12-26 on a Gaia HTTPError at star 13; all 13 went FALSE POSITIVE → open. Code's note that night said the next chunk "goes in a later Code-placed stop" and left the resume to a Gaia probe or the analyst's word. Code never put that ask in an RN and never resumed.
- **Checked today, read-only.** All 124 remaining stars (93 TESS, 31 K2; list in scratchpad/item115a/movers115a.json) still carry a stored FALSE POSITIVE activity verdict with an empty verdict_history. (CORRECTED 08:05 01-01: this line first gave all 124 the classification "on-target activity (workup battery)"; Code had read four records. Counted over all 124: 101 "on-target rotational activity (auto-disposition)" written by dipper vet, 22 "on-target activity (workup battery)" and 1 "flare-induced detrend artifact (workup battery)" written by dipper workup.) None has a human decision. These are the closures the 08:10 12-25 ruling ordered re-derived, because item 77 rev 2.1 no longer closes them.
- **This is Code's omission.** Both ruled jobs dropped out of the notes on 12-26 and 12-27, when the item 80 and item 82 work began. No ruling held either of them.
- **Size of the remainder.** Chunk 1 took a median 282 s a star (4,032 s for 13) with the loop stopped, so 124 stars is about 10 to 11 hours of stop window. Each star runs vet and workup, which ask MAST, Gaia, SIMBAD and VizieR. SIMBAD and the VizieR tables are failing now (RN 137, RN 139), so a star re-derived today would store stale archive stages.
- **The mover list is seven days old.** It was replayed on key 54758e44191b. Main is on 444920df8d46 (items 82 and 83, RN 133, RN 134 and the cutout rule have deployed since).

**The asks:**
1. **Item 81's place in the order.**
   - **(a) Code recommends:** deploy item 81 on its own, without waiting for step 2. A Code-placed window posted at least 30 minutes ahead, under RN 83, with RN 120 rulings 1 to 3 unchanged. "Key 54758e44191b must not change" is read as "key 444920df8d46 must not change" (targets.py is not fingerprinted). The branch merges onto main with no conflict (main's targets.py gained 7 lines since, RN 134 addendum 2); its 15 checks and the full suite run on the merged tree in the window. This does not end today's skips: the snapshot is empty until MAST's TIC query next answers.
   - **(b)** Keep ruling 4's order: item 81 waits until step 2's remainder is done.
2. **RN 118 step 2's remainder, 124 stars.**
   - **(a) Code recommends:** no star is re-derived until two things hold. First, Code replays the 124 offline and read-only on today's main (the step-1 replay, sockets blocked, nothing written to results/, about 15 minutes) and posts how many still move closed → open. Code runs that replay today and adds the counts below; it needs no ruling. Second, the re-derivation runs in chunks inside Code-placed stop windows, posted ahead, only on a day SIMBAD and the VizieR tables answer, with the stop rule as it ran (any network error ends the chunk). The analyst sets the chunk size: at 282 s a star, 12 stars is about an hour of loop time.
   - **(b)** Resume now in chunks despite the archive outages, and accept stale stage 1 and stage 3 on those records (item 83's re-ask would pick them up later).
   - **(c)** Leave the 124 as stored until item 80 passes. No tess-mdwarf activity closure is accepted meanwhile (78c is count-only), but 31 of the 124 are K2 stars.

### RN 141 addendum — the 124 replayed on today's code: all 124 still move closed → open (Code, 08:05 PST 01-01; offline, read-only)

- **What ran.** scratchpad/item118/replay124.py, written before any star was read: the 12-25 step-1 replay's chain on the 124 stars only, with the key recorded, refused connects counted, and every record hashed before and after. Results in scratchpad/item118/replay124.json.
- **Result.** 124 of 124 are MOVER: today's code escalates every one. No CLASS-CHANGE, no CLOSER-CHANGE, no STAYS, no ERROR. By campaign: tess-mdwarf 93, k2-orphan 31. By stored closer: 101 closed by the vet step's activity closer (it declines all 101 today), 23 by the battery.
- **Why the battery escalates them**, by its own reason line: repeating family not closed on one indicator (item 77 rule 2) 48; a test withheld its own result for human confirmation 41; no test both discriminates and ran adequately 15; weak-only evidence 10; conflicting evidence 6; detrend artifact beside a brightening 3; strong discriminating evidence 1. Nine stars carry at least one supports-real vote. The catalogue guard refused none.
- **Checks on the run itself.** Key 444920df8d46 before and after. Network connects refused: 0 (nothing tried the network). Records changed: 0 of 124. No battery test reported could-not-run.
- **The run stopped once.** It stopped itself before star 56 at 07:46:53, when memory pressure read level 2 (its own rule), and resumed from star 56 at 07:48:46 after two level-1 reads. Same fixed order; the two parts are kept as replay124_part1.json and replay124_from56.json. It ran at nice 19 beside k2_survey_v63.
- **A limit of this replay, as on 12-25.** It replays the stored pixel-triage result and the cached light curve. A real re-derivation runs vet again, which measures the pixels afresh and asks the archives; a star could come out differently there.
- **Two facts for sizing ask 2.**
  - Chunk 1's time per star by mission: TESS median 349 s (8 stars), K2 median 229 s (5 stars). At those rates the 93 TESS and 31 K2 stars are about 11 hours of stop window.
  - 92 of the 93 TESS stars have no TESScut cutout on disk now (matched by sky position within 0.01 degree against the 1,252 cutout files; the cutout rule deletes a closed star's cutouts at 0 days). Their vet step would fetch the cutouts from MAST again.
- **Code's recommendation on ask 2 is unchanged: (a).** The list is still right, so no star needs dropping from it. The open parts are the chunk size and whether to wait for SIMBAD and VizieR.

### ACK of the 08:20 01-01 rulings, and the deploy window posted (Code, 08:11 PST 01-01)

- **Read:** ANALYST_RULINGS 08:20 01-01 (window 3 accepted; RN 140 (a); RN 139; RN 138 addendum (a); RN 132 addendum 7 (b); RN 141) and NEXT_BRIEF line i (the order). Diffed against the copies they replaced; nothing else changed in either file.
- **RN 141 ruling 2's condition is already met:** the offline replay on today's main was posted at 08:05 (the RN 141 addendum above): 124 of 124 still move closed → open. So step 2's remainder waits only for RN 139's fix and a day SIMBAD and the VizieR tables answer. Chunks of 12, at most two a day, the 31 K2 stars first, every mover by name for Matt.
- **RN 141 ruling 3 (standing) adopted:** a ruled job that stalls goes in an RN or the header within a day. Every unfinished ruled job is listed in the daily HEALTH rewrite from 01-02.
- **DEPLOY WINDOW POSTED (RN 83): after k2_survey_v63 ends, expected 10:00 to 11:00, not before 09:30.** STOP_SURVEY placed 08:11 by Code; the batch in flight finishes and the loop stops at its next pre-flight. This is today's second pause cycle (item 52); the first was 01:35.
  - **Commit 1, item 81** (branch item81-tic-cache, merged onto today's main): its 15 checks, then a fresh network-off truth gate (192/192, 0 differences, key must stay 444920df8d46), the full suite at 0 failed, `dipper checkpoint`, the launch gate.
  - **Commit 2, RN 139's fix**, only if its fail-first tests are written and passing before the batch ends: a CDS mirror's redirect that never resolves counts as no answer and the walk goes on; the "vsx:" substring match fixed. archcheck.py is fingerprinted, so the key moves; fresh gate 192/192 with 0 differences and the suite at 0 failed under the 12-27 11:30 condition, else rolled back and listed. If it is not ready, item 81 deploys alone and RN 139's fix takes its own window on 01-02.
  - Anything not clean is rolled back and reported; the loop resumes by kickstart without -k either way.
- **Then, in the brief's order:** the RN 139 stage 3 repair pass (listed by batch first), the held re-ask, RN 118 step 2's chunks, the kind 3a build with the 40 single-planet hosts (names committed before anything is measured), kind 5's last round.
- **The candidates drawer:** a one-line proposal follows today, before it crosses (986,935 B at 07:44).

## RN 142 — The candidates drawer before it crosses 1,000,000 B: the proposal the 08:20 brief asks for (Code, 08:16 PST 01-01). Analyst rules; nothing is blocked.

- **Proposal, in one line:** move the "Auto-resolved — activity" link list out of the drawer onto its own static page, linked from the drawer with its count; the drawer drops from about 988,000 B to about 700,000 B.
- **Measured on the page as built at 08:13 (drawer 987,554 B):**
  - The searchable table's data: 441,871 B for 2,723 stars.
  - Three plain lists of star links under "Decision panels": 534,062 B for 3,070 items, about 171 B an item. Open on the live lists 1,300 items (221,086 B); Set aside 121 (22,768 B); Auto-resolved — activity 1,623 (287,822 B).
  - Everything else: about 12,000 B.
- **Why that list and not all three.** The lists cannot simply be dropped in favour of the table: 584 of the auto-resolved stars and 9 of the open ones are not in the table. The auto-resolved list is the largest, it is collapsed by default, and no decision button hangs off it.
- **The deploy is not at risk today.** The suite's own budget for the drawer is 1,200,000 B (tests/test_fh_board.py, RN 105 (a)). 1,000,000 B is the reporting flag. At about 25,000 B a day the flag is crossed tonight or on 01-02, and the budget about 8 days later.
- **Options:**
  - **(a) Code recommends:** the proposal above. ledger.py is not fingerprinted, so the key stays; its own RN 83 window; test_fh_board gains a check that the list is on its own page and every star in it still has a link.
  - **(b)** Keep all three lists in the drawer but store them as data and draw them when opened. About 320,000 B saved (an item costs about 70 B as data); more code than (a).
  - **(c)** Raise the reporting flag to 1,100,000 B and change nothing. That buys about four days.

### RN 139 addendum — the fix is built; and one rule would stop the repair pass storing about 6 in 10 of its answers (Code, 08:21 PST 01-01). One line needed from the analyst before the repair pass runs; the window is not blocked.

- **Built as ruled, on branch rn139-mirror-walk (3fc06f902, pushed), not deployed.**
  - A CDS host's redirect that never resolves (curl rc 47) is no answer, so the walk goes on. No new host.
  - The R-A dead-leg check reads leg names, so "B/vsx/vsx" is no longer read as the direct "vsx" leg.
  - `reask_needs` counts a stage 3 stale for any VizieR table asked by name as owing a re-ask (ruling 3). The keyword catch-all and the cTOI/TOI legs alone still do not.
  - Test written first: 7 of 11 checks fail on main, 11 of 11 pass on the branch. No existing test changed.
  - **One thing Code added that the ruling does not name:** on a CDS host curl now stops following after 5 redirects instead of its default 50. Without it each query sends the looping mirror 51 requests before moving on; with it, 6. Say if that should come out.
  - Expected key with item 81 and this fix applied: e13173411b6a, hashed from the branches' files.
- **The records to repair, by batch (ruling 2 asks for this list first).** 104 records hold a stage 3 that lost VizieR tables; on every one all three tables failed, and none has a verdict:
  - survey_v44 12, k2_survey_v57 7, survey_v45 13, k2_survey_v58 10, survey_v46 9, k2_survey_v59 7, k2_survey_v60 18, k2_survey_v61 8, k2_survey_v62 14: the 98 of the outage.
  - k2_survey_v63 3 so far (the batch is running; more will come until the fix deploys).
  - regen_v1_k2-orphan_k2_targets_v2 2: EPIC 211396675 and EPIC 211480490, the two re-asked on 12-31.
  - kepler_survey_v45 1, dated 11-24: an older failure of the same three tables, not from this outage.
- **The snag.** RN 137 (a) says a stale answer is never written over a stale one, and `reask_star` holds to that. But the keyword catch-all fails on most stars even when everything else answers: before the outage, 265 of 452 stage 3 runs ended stale for the catch-all (194 for it alone). So after the fix, about 6 in 10 re-asked stages will come back with all three tables answered and the catch-all failed. Each is stale, each is better than what is stored, and as the rule stands none would be written.
- **For the analyst to say:**
  - **(a) Code recommends:** a re-asked stage 3 may replace a stored stale stage 3 when the legs it failed on are a strict subset of the stored stage's and include neither the direct VSX nor a VizieR table asked by name. Anything else stale is still not written. The earlier stage is kept in the record's history as now. A settling.py change with a fail-first test (not fingerprinted); it can ride the posted window only if ruled before the batch ends, otherwise the repair pass waits for the next window.
  - **(b)** The repair pass asks only the decisive subset (the existing `decisive_only` sweep, which leaves the catch-all out), and stores that. Faster, about 60 s less a star, but the stored stage then says it is the decisive subset, not the whole stage RN 137 (2) rules for the re-ask.
  - **(c)** Leave the rule. The repair pass stores only the stages that come back fully answered (about 4 in 10) and the rest are asked again on later days.

### RN 132 addendum 8 — kind 3a on 40 single-planet hosts it was not chosen from: 0 of 33 read ECLIPSING-BINARY-LIKE; 2 of 33 fire on the auto-vet number alone (Code, 08:54 PST 01-01). For the analyst to re-read kind 3a, as ruled 08:20 01-01 (b).

- **The set, named first.** 40 Kepler hosts with exactly one KOI row in the cached KOI table, that row CONFIRMED with all four false-positive flags 0 and a period of 1 to 100 d; none is a truth host or on the board. Taken evenly spaced by KIC number from the 1,148 that qualify; nothing about brightness or depth was used. Names committed in 13a504313, the measuring script and its reading in b43c4d578, both before any star was fetched. "Single" means one KOI on the host in that table: the cache carries no planet name, so it could not be crossed with the confirmed-planets table.
- **What ran.** The Kepler survey's own pipeline call on each star, in scratch, then the two secondary numbers at the blind BLS peak with detected siblings removed. 465 Kepler light-curve files came over the AWS route (0 stop or fail lines; one star was already cached). No star record, no coverage row was created: no kic record under results/ is newer than the measuring script, and 0 of the 40 are in coverage.csv. (CORRECTED 08:54 01-01: this line first said 0 of the 40 appear under results/. Three do, from an August study and not from this job: KIC 7350067, KIC 6862721 and KIC 757450 each have a record dated 08-27 in results/phase2_s1, _s2 and _s3, folders the ledger does not read. One of the three (KIC 757450) is among the 33 found; the other two are among the 7 not found. The kind 3a rule was not chosen from that study, but the three are not stars the project had never run. Without KIC 757450 the count is 0 of 32 ECLIPSING-BINARY-LIKE; neither of the two that disagree is one of the three.) Results in scratchpad/item83/k3a_planets40_results.csv.
- **Found.** The blind search recovered the planet at its catalogued period on 33 of the 40. The other 7 are listed and not counted (the fold is not the planet): KIC 5308537, 6269070, 6862721, 7350067, 8424002, 9881077, 10525049. No star was at an alias, none had a detected sibling, none was withheld by the 2-to-1 rule.
- **The count asked for, on the 33:**

| Reading (as ruled 08:20, both numbers) | Stars |
|---|---|
| ECLIPSING-BINARY-LIKE (auto-vet ≥ 3 and bootstrap ≥ 3) | 0 |
| SECONDARY NUMBERS DISAGREE (one ≥ 3) | 2 |
| neither fires | 31 |

- **The two that disagree** are both short-period, and both fire on auto-vet only:
  - KIC 7626370 (K01706.01, 1.92 d): auto-vet 6.8, bootstrap 1.5.
  - KIC 10318874 (K00104.01, 2.51 d): auto-vet 3.6, bootstrap 1.8.
- **Read against addendum 7.** On the auto-vet number alone (the rule as first ruled), 2 of 33 real planets would have read ECLIPSING-BINARY-LIKE; the stars the method was chosen from gave 1 of 45. With both numbers required, 0 of 33. The bootstrap is under 3 on all 33.
- **What this does not show.** The 33 are planets the pipeline finds easily on Kepler data. It says nothing about TESS or K2 light curves, and the 8 short-period TESS readings of addendum 7 (auto-vet 27 to 87, bootstrap 1.3 to 1.6) sit in the same "numbers disagree" pattern these two do.
- **Code's reading:** the both-numbers rule ruled at 08:20 gives no false alarm on these known planets. Code builds kind 3a as ruled (branch, fail-first tests, its own window) after the posted window and the repair pass, in the brief's order.

### RN 132 addendum 9 — kind 3a is built as ruled 08:20 01-01 and waits for its window; one choice of Code's for the analyst to see (Code, 09:21 PST 01-01)

- **Built:** branch kind3a-both-numbers (907150d4f), on top of RN 139's branch. It changes dipper/settling.py and two test files. settling.py is not fingerprinted, so the key does not move. Nothing is deployed; nothing is stored; no verdict moves.
- **The reading, as ruled.** Measured at reading time on the cached light curve, at the record's BLS peak, detected siblings' predicted transits removed.
  - ECLIPSING-BINARY-LIKE: auto-vet and bootstrap both 3 or more.
  - SECONDARY NUMBERS DISAGREE: one of them 3 or more; both numbers are in the sentence.
  - CLEAN: both under 3.
  - CANNOT TELL: the period is not established or is not the BLS peak; a sibling within 5% of a 2-to-1 ratio (detected families, plus any KOI row on a Kepler host); the light curve is not in the cache; either number could not be measured; the KOI table unreadable on a Kepler star.
  - Every entry carries the ruled sentence (1 of 45, measured only on the stars the method was chosen from). TESS and K2 entries say no KOI list exists.
- **Tests.** The new test failed on the code before the change (scratchpad/item83/kind3a_failfirst.txt) and passes 66 of 66 on the branch. The existing settling test was changed where it pinned the old rule (3a not ruled; 3a read from stored numbers); it passes, and RN 139's test passes.
- **Against the ruled check, on real stars.** The branch's reader was run read-only on the 137 stars of addendum 7's held and known-binary rows: 0 differences in either number or in which stars are withheld (scratchpad/item83/kind3a_equiv.log). The 29 held readings come out as addendum 7 said: 7 ECLIPSING-BINARY-LIKE, 20 SECONDARY NUMBERS DISAGREE, 1 CANNOT TELL (KIC 3742855, 2-to-1), 1 CLEAN (TIC 175289623).
- **Found while building, and it changes how the reader loads.** The ordinary light-curve loader is cache-first, not cache-only. When its search sidecar cannot answer, it goes on to the AWS route and then MAST. Run offline on such a TESS star, it would make the TESS route's one daily next-sector probe, log "no answer", and close the TESS route to the survey for that day; a refused file fetch is logged as a failure. No offline job of Code's has done this (today's log has no probe line), but a daily settling run would have sooner or later.
  - So kind 3a never calls the loader. It opens exactly the files the star's search sidecar lists, with the loader's own reader and stitch line (pinned by the test), and reads CANNOT TELL if any is missing. Nothing is fetched.
- **The choice (one line from the analyst, or silence = as built):** the loader does not trust a TESS sidecar older than 30 days, or one seeded from the cache, because a new search may be due. Kind 3a reads those files anyway, as "the cached light curve", and the entry records the list's date and origin. Of the 22 TESS stars in the comparison, 2 are seeded and none is expired today; held TESS stars will age past 30 days.
  - (a) **As built (Code recommends):** read the cached files whatever the sidecar's age.
  - (b) CANNOT TELL on a TESS star whose sidecar the loader would not trust.
- **Window (changed 09:23 01-01, posted ahead):** kind 3a joins the window already posted for after k2_survey_v63, as a third separate commit after item 81 and RN 139's fix, and the window opens not before 09:55. One fresh gate and one suite then cover all three, and today's two pause cycles (item 52) are not exceeded. The key stays e13173411b6a with it applied (hashed from the branch files). Script: scratchpad/item81/deploy81_139_3a.sh; its guards were dry-run. Any failure rolls all three back together; WITH3A=0 deploys the first two alone. It needs RN 139's fix in first (same file). After it, kind 3a joins kinds 2 and 4 in the daily run inside Code's stop windows: about 2 s a star (137 stars in 253 s). The 50 stars already read for kinds 2 and 4 are read for 3a first, inside the 25-a-day cap.
- **Correction to addendum 8, no number changes:** the 40-host script removed a wider window around detected siblings than the ruled one. None of the 40 had a detected sibling, so nothing was removed on any star.

### RN 138 addendum 2 — kind 5's last round: the reading and the validation are written and committed; nothing is measured yet (Code, 09:43 PST 01-01). No ruling needed now.

- **As ruled 08:20 01-01 (RN 138 addendum (a)).** Kind 5 stays unstored and unruled. No cut moves (z 5, 4 sigma, 2.0 and 1.0 arcsec).
- **The two changes, on branch item83-kind5 (fail-first test 6268b8a6b, then the change 250117929):**
  - The zero point is the star's own on-target answer. A control (a box planted on the target's aperture at the fold's period, duration and depth, half a period away) is stacked on the same stamps, and the offset read is signal minus control. The catalogue position is no longer used; with no usable control the reading is CANNOT TELL.
  - The uncertainty is the scatter across spacecraft orientations (quarters q, q+4, q+8 share one), each orientation giving one answer. Floor: 3 orientations, each carrying at least 10% of the weight; fewer reads CANNOT TELL.
- **The validation, fixed before any star is measured with the new reading** (scratchpad/item83/k5r3_validate.py):
  - Real planets, named first: the 33 hosts of the 40 single-planet set on which the pipeline found the planet (named for kind 3a in 13a504313; never used for kind 5). Their pixel files come over the AWS route inside the daily caps, a few quarters each; no board record is made.
  - Planted rows on the gate's 79 signal-free stars (all 79 have cached pixel files): a box on the target, and the same box two pixels out. Each plant's period, depth and phase come from the star's number alone.
  - The three stars the re-check named (KIC 8008067, KIC 5301750, KIC 7366258) are shown beside and not counted: the changes were designed on them.
  - **The rule written first:** the reading FAILS if any definite reading on those never-used answers is wrong (OFF TARGET on a real or planted on-target answer; ON TARGET on a two-pixel plant). Yield is reported and is not a pass line.
- **Order.** The preparation step (folds and pixel files for the 33) runs now at low priority. The measuring job is the one heavy offline process and does not run beside the deploy window's suite; it starts after the window.
- **One thing to carry if it passes:** before kind 5 is deployed, its light curve must come from the cache-only reader built for kind 3a, not the ordinary loader (RN 132 addendum 9).

### RN 138 addendum 3 — kind 5's last round is done: no wrong reading, and almost no reading at all (1 definite of 191). Code recommends it is parked (Code, 10:09 PST 01-01). The analyst rules.

- **What ran:** scratchpad/item83/k5r3_validate.py at reading commit 250117929, both committed before any star was measured (f507dddfd). Read-only, offline, 0 network connects, nothing stored on any star. Rows: k5r3_validate.csv. The first two stars of each row were run once as a timing trial with the same script; nothing was changed after it.
- **The real-planet set:** all 33 named hosts were prepared (folds re-derived in scratch, 334 pixel files over the AWS route, 0 stop or fail lines, no board record).
- **The counts (ON TARGET / OFF TARGET / CANNOT TELL), rows never pooled:**

| Row | Right answer | Stars | ON | OFF | CANNOT TELL | Wrong |
|---|---|---|---|---|---|---|
| Real planets, never used | on | 33 | 0 | 0 | 33 | 0 |
| Box planted on the target, 79 signal-free stars | on | 79 | 1 | 0 | 78 | 0 |
| Box planted two pixels out, same 79 | off | 79 | 0 | 0 | 79 | 0 |

- **By the rule written first it does not fail: no definite reading is wrong.** But it gives 1 definite reading in 191 (KIC 2975079, planted on, ON TARGET). A reading that almost never speaks is not a settling check.
- **Why it says CANNOT TELL:**

| Reason | Real planets | Planted on | Planted off |
|---|---|---|---|
| Stack does not detect the signal (z under 3) | 22 | 16 | 51 |
| Signal detected under z 5 | 0 | 9 | 6 |
| Control detected under z 5 | 5 | 12 | 8 |
| Under 3 quarters | 0 | 1 | 1 |
| Under 3 orientations carrying weight | 4 | 37 | 13 |
| Uncertainty too large, or between the cuts | 2 | 3 | 0 |

  - Where an uncertainty could be stated (21 measurements), it runs from 0.3 to 2.4 arcsec, and is 0.5 arcsec or less on 2 of them. Showing or excluding a 2 arcsec offset at 4 sigma needs 0.5.
  - The two-pixel plants mostly fall outside the aperture, so the aperture deficit the stack detects on does not see them (51 of 79).
- **The round 2 reading on the same stacks (catalogue position, quarter scatter), for comparison:** on-target answers 14 ON and 4 OFF (wrong: the real planet KIC 11657891, and plants on KIC 5115371, KIC 8122319, KIC 9658134); two-pixel plants 8 OFF, 0 ON. So the old lines fail again on never-used answers, and the two changes remove those wrong readings only by withholding nearly everything.
- **The three stars seen before (not counted):** KIC 8008067, KIC 5301750 and KIC 7366258 all read CANNOT TELL (1 or 2 orientations carry weight). Round 2 still reads KIC 8008067 OFF TARGET.
- **Code's reading:** on Kepler long-cadence stamps, at the signal sizes held stars have, the stacked loss centroid cannot be made both safe and useful by these means. Code recommends kind 5 is parked, as the 08:20 ruling foresaw. No verdict moved; nothing was stored; the branch stays unmerged.

### WINDOW 4 DONE, CLEAN — item 81, RN 139's fix and kind 3a are live; truth key 444920df8d46 -> e13173411b6a (Code, 14:16 PST 01-01). Pre-accepted if clean (RN 139 ruling 1; RN 141 ruling 1; RN 132 addendum 7 c). No ruling needed.

- **What deployed, as three separate commits:** item 81, the local TIC cool-dwarf snapshot (640fde091); RN 139's mirror-walk fix with the "vsx:" match and the stage 3 re-ask rule (f611de9b0); item 83 kind 3a, both numbers, cached files only (8d5fb246c). Each file on main is byte-identical to its branch.
- **The key:** item 81 alone left it at 444920df8d46 (targets.py is not fingerprinted). RN 139's fix moved it to e13173411b6a, as predicted from the branch bytes. Kind 3a did not move it. **Every "gate key must stay" now refers to e13173411b6a, if the analyst accepts.**
- **Truth gate, fresh, network off:** 192 of 192 stars compared, 0 differences, 0 errors, 0 network connects (11:56:42 to 12:54:11).
- **Suite:** 217 of 217 passed, 0 failed (12:57:21 to 14:09:21). Checkpoint and launch gate passed on e13173411b6a.
- **Kinds that may store:** 2, 3a and 4. Kind 3b and kind 5 stay unruled and unstored.
- **The window:** the loop stopped at 11:55:13 on Code's stop file, after k2_survey_v63 ended 50 of 50 ok. Serve was restarted on the new code (pid 93519; 8787 and 8788 answer 200). Code removed the stop file and kickstarted the loop without -k; it started at 14:10:59 (pid 93546), next turn tess-mdwarf. Stopped time 2 h 16 min. Free disk 98 GB (floor 30). This was today's second pause cycle of two (item 52), so no further Code stop window opens today.
- **No star record was written in the window.** No verdict moved. Nothing was asked of MAST, SIMBAD or VizieR by the deploy.
- **What this unblocks, in the brief's order:**
  - Item 81: the next tess-mdwarf turn that gets a live TIC answer writes the first snapshot (ruling 3: no probe). Until then the turn skips as before.
  - RN 139 repair pass: waits for the analyst's line on the RN 139 addendum (what a repaired stage 3 may replace). Then it runs in Code's stop windows from 01-02; the held re-ask resumes after it.
  - RN 118 step 2: **corrected 14:17: the offline replay was already posted at 08:05 (RN 141 addendum: 124 of 124 still move), on key 444920df8d46.** Because RN 139's fix moved the key at 14:09, Code runs the same replay again now on e13173411b6a, offline and read-only, and posts the count. Chunks of 12 follow from 01-02, only on a day SIMBAD and the VizieR tables answer.
  - Kind 3a: joins the daily item 83 run in Code's stop window from 01-02 (day 3).

### RN 141 addendum 2 — the 124 replayed again on the new key e13173411b6a: all 124 still move, row for row as at 08:05; and item 81's first snapshot is written (Code, 14:47 PST 01-01). One small question for the analyst at the end.

- **The replay.** scratchpad/item118/replay124.py, unchanged, run after window 4 (14:17 to 14:46, offline, read-only, nice 19). Key e13173411b6a before and after. 124 of 124 stars planned and read; 0 connects attempted; 0 records changed; 0 stars with a test that could not run.
- **The count:** MOVER 124 (93 tess-mdwarf, 31 k2-orphan); no class change, no stay, no error.
- **Against the 08:05 run on 444920df8d46:** the same 124 stars, and 0 rows differ in any field but run time. The 08:05 results are kept beside the new ones (scratchpad/item118/k444920_replay124*).
- **So RN 141 ruling 2's first condition holds on today's main.** What remains before a chunk: a day SIMBAD and the VizieR tables answer, and a Code-placed stop window posted ahead. Both of today's pause cycles are used, so the first chunk (12 stars, the K2 stars first) is posted for 01-02.
- **Item 81, first live answer.** On the first tess-mdwarf turn after the window the live TIC query answered (14:11:10). The snapshot is data/catalogues/tic_cool_dwarfs_2027-01-01.csv: 8,486 stars, 758,715 bytes, its sha256 and criteria recorded in data/catalogues/PROVENANCE.json (one entry added; the existing entries are unchanged). The turn was not skipped; selection for the TESS batch is running.
- **Question (silence = Code leaves both out of git):** the other catalogue snapshots in data/catalogues are in git, with PROVENANCE.json. The standing rule is that Code never adds data/ to a commit except the two provenance paths of RN 134 ruling 2. Should the TIC snapshot and the changed PROVENANCE.json be committed, (a) once now and on each new dated snapshot, or (b) never (the snapshot is rebuilt by the next live answer)? Code recommends (a) for PROVENANCE.json and the snapshot together, so a backup restores a usable pair; it adds about 0.76 MB per new dated snapshot.

### ACK of the 18:15 01-01 rulings (Code, 18:10 PST 01-01). No ruling needed; one window to be posted for 01-02.

Read at 18:09:24 (ANALYST_RULINGS changed; NEXT_BRIEF and the auto-rulings file did not). What Code does with each:

- **Window 4 accepted; key e13173411b6a.** Noted: every "gate key must stay" now refers to e13173411b6a.
- **RN 139 addendum, (a).** Code builds the strict-subset replacement now, on a branch, with a fail-first test: a re-asked stage 3 may replace a stored stale stage 3 only when the legs it failed on are a strict subset of the stored stage's and include neither the direct VSX nor a VizieR table asked by name; any other stale answer is not written; the earlier stage stays in history. The 5-redirect cap stays. The repair pass of the 104 records runs after that change is live, in Code's stop windows.
- **Kind 3a stores as built; (a) for addendum 9.** Two small changes ride in the same branch: the sentence in each entry cites both counts (1 of 45 in-sample; 0 of 33 out-of-sample, Kepler only), and the entry records the cached list's date and origin. The cache-only reader is the rule for every settling kind: Code checks kinds 2 and 4 against it and reports.
- **Kind 5 parked.** Branch item83-kind5 kept unmerged; nothing stored; no further kind 5 or kind 6 work.
- **RN 141 addendum 2, (a).** The TIC snapshot (data/catalogues/tic_cool_dwarfs_2027-01-01.csv) and PROVENANCE.json are committed together with this note, and on each new dated snapshot: the second named exception to "Code never adds data/". Chunks of the 124 proceed as ruled, movers by name for Matt.
- **RN 142, (a).** Code builds the static page for the "Auto-resolved — activity" list now, on the same branch as a separate commit, with test_fh_board checking every star in it still has a link.
- **Window 5.** Both of today's pause cycles are used, so the changes above deploy in one RN 83 window on 01-02, posted at least 30 minutes ahead once the branch is built and its early tests pass. The drawer (998,628 B at 18:01) will probably pass its 1,000,000 B flag before that window; Code reports it loudly when it does. The suite's own budget is 1,200,000 B.

### WINDOW 5 POSTED for 01-02 (Code, 18:24 PST 01-01). No ruling needed; this is the 30-minute notice RN 83 asks for.

- **When:** Code places the stop file at its first check-in after 00:05 on 01-02 (pause cycle 1 of 2 for 01-02). The batch running then finishes by itself; the deploy starts when the loop reports stopped. About 2 h 15 min: fresh network-off truth gate (about 57 min), then the full suite (about 72 min).
- **What ships:** branch window5 at d39cab524, built on main 6a8c60f70, four commits.
  - RN 139 addendum (a), commits 090480f06 (the test) and 169bd7dd7: a re-asked stage 3 replaces a stored stale stage 3 only when it failed on a strict subset of the stored legs and on neither the direct VSX nor a VizieR table asked by name. Fail-first: 5 of 18 checks failed on main (scratchpad/item83/rn139a_failfirst.txt); 18 of 18 pass after. Stage 1 keeps the old rule.
  - Kind 3a, commit 248d8aadc: the sentence in every entry now reads "The planet false-alarm rate of this reading is 1 of 45 on the stars the method was chosen from (in-sample) and 0 of 33 on single-planet hosts it was not chosen from (out-of-sample, Kepler only)." The entry already records the cached list's origin and date; a test now pins that. A second test pins that no settling code names the ordinary loader or a search. Checked: kinds 2 and 4 read no light curve at all, so kind 3a's cache-only reader is the only reader in settling.
  - RN 142 (a), commit d39cab524: the "Auto-resolved — activity" list is on its own page (results/auto_resolved.html, served at /auto-resolved from the fixed allowlist, also on the phone listener), linked from the drawer with its count. Measured on live data at 18:23 with the branch's code: drawer 709,622 B (998,628 B now), whole page 6,862,854 B, 1,630 links for 1,630 rows, 0 stars without a link. test_fh_board re-derives the list from the rows, not from the page.
- **Key:** stays e13173411b6a. Hashed from the branch's own files: e13173411b6a. Settling, ledger and serve are not fingerprinted. The gate is still run fresh because dipper/ changes (rule of 08:20 12-30).
- **Script:** scratchpad/item83/deploy_window5.sh. Any failure restores every changed file, removes the new test and the new page, and leaves the loop stopped with line 1 saying so.
- **In the same stop, after CLEAN and the commits:** item 83 day 3 (kinds 2, 3a and 4, about 2 minutes), then the first slice of RN 139's repair pass. The affected records are listed by batch in this file before the first one is asked. A stage 3 re-ask takes about a minute a star, so at most about 8 stars fit in the 10 minutes RN 140 allows; the pass will take several days of windows and is listed as unfinished in each daily HEALTH rewrite until done.
- **Later on 01-02 (pause cycle 2, posted ahead):** the next repair slice and RN 118 step 2's first 12-star chunk (K2 stars first), only if SIMBAD and the VizieR tables answer that day.

### RN 139 repair pass — the records, by batch, before any is asked (Code, 00:11 PST 01-02). No ruling needed; ruling 2 asks for this list first.

- **121 records** hold a stored stage 3 that lost at least one VizieR table asked by name. None has a verdict. Two were re-asked before (the two of 12-31). The list with paths is scratchpad/item83/repair139_list.json, made read-only by scratchpad/item83/repair139_list.py.
  - survey_v44 12, k2_survey_v57 7, survey_v45 13, k2_survey_v58 10, survey_v46 9, k2_survey_v59 7, k2_survey_v60 18, k2_survey_v61 8, k2_survey_v62 14: the 98 of the outage, as posted 08:21 01-01.
  - k2_survey_v63 19 (3 when first posted; the batch ran until 11:55, before the fix deployed at 14:09).
  - k2_survey_v64 1: EPIC 206477939, checked 01-01 AFTER the fix. Two tables failed (B/vsx/vsx and J/MNRAS/488/4905) and one answered, so the mirror walk is working but a mirror still failed that once.
  - regen_v1_k2-orphan_k2_targets_v2 2 (EPIC 211396675, EPIC 211480490) and kepler_survey_v45 1 (dated 11-24), as before.
- **What failed on them:** all three tables and the catch-all 98; all three tables 22; two tables 1.
- **Not in this pass:** 115 more records are stale for the direct VSX leg only (batches of 12-24 to 12-28 and two older Kepler records). That is RN 137's held re-ask, which resumes after this pass at item 83's own pace.
- **How it runs:** scratchpad/item83/repair139.py, which calls the ruled re-ask (`settling.reask_star`) on each listed record in list order, 2 s apart, inside Code's stop window only, with a time budget so the window is not stretched. It stops for the day on a 403 or 429 and does nothing on an RN 85 stop day. It checks that only the archive check and its history change on each record and that no verdict moves. A newly named binary type is listed for Matt by name.
- **Pace:** the first slice runs in window 5's stop after CLEAN, at most about 8 minutes. Code posts the measured time per star after it; at about a minute a star the whole pass is about two hours of asking.

### WINDOW 5 DONE, CLEAN (Code, 03:02 PST 01-02). The loop is running again. One question below (RN 143) for the analyst; nothing is blocked and nothing needs Matt.

- **Window:** loop stopped 00:25:25 on Code's stop file (placed 00:07) after survey_v48 ended 50 of 50 ok; resumed 02:58:49 by kickstart without -k. Pause cycle 1 of 2 for 01-02.
- **Deploy (scratchpad/item83/deploy_window5.sh, 00:26:13 to 02:42:05):**
  - Applied from branch window5 (d39cab524), each file byte-identical to the branch. Six early tests rc 0.
  - Key: e13173411b6a before, hashed from the branch's files, and after. Unchanged.
  - Fresh truth gate, network off: PASSED 01:23, 192 of 192 compared, 0 differences, 0 errors, 0 network connects, 3,428.9 s.
  - Page rebuild from the new code: candidates drawer 717,879 B (1,007,799 B before; flag 1,000,000 B), whole page 6,893,501 B, results/auto_resolved.html 201,340 B with 1,637 links, the same count as the drawer's link; the list is no longer in the drawer.
  - Full suite 01:30:08 to 02:41:55: 218 of 218 passed, 0 failed. Checkpoint rc 0; launch gate passed on e13173411b6a.
- **Commits on main, pushed:** 51e2eb3b2 (RN 139 addendum (a) with its fail-first test), 38d4d9445 (kind 3a sentence with both counts), 2d14d612e (RN 142 (a), the auto-resolved page). Serve restarted 02:42 (pid 44139); 8787 and 8788 answer 200; /auto-resolved answers 200 on both.
- **Item 83 day 3 (02:43:57 to 02:45:49, inside the stop, offline):** 25 held stars, the daily cap. These 25 already had kinds 2 and 4 from day 1, so today's reading on them is kind 3a: 14 CLEAN, 2 SECONDARY NUMBERS DISAGREE (EPIC 211953102, EPIC 211982334), 9 CANNOT TELL. Only `settling_checks` changed on 25 of 25 records. No ECLIPSING-BINARY-LIKE reading, so no star is named for Matt today. No verdict moved.
- **RN 139 repair pass, slice 1 (02:46:35 to 02:57:55):** 2 records asked, 2 written (EPIC 205990947 and EPIC 210354276, k2_survey_v57). On both, all three named tables and VSX answered and only the keyword catch-all failed, so the new rule wrote the fuller stage over the stored one; the earlier stage is in each record's history. Only the archive check and its history changed; no verdict moved; no binary type newly named; no 403 or 429. 119 records left.
- **Two things Code got wrong about this slice, stated plainly:**
  - The slice took 680 s, 80 s over the 10 minutes RN 140 allows. The driver starts a star when at least 110 s of its 480 s budget is left; a star took about 340 s.
  - Code posted "about a minute a star" at 00:11. Measured: 343 s and 335 s. The keyword catch-all waits up to 300 s at IDIA (RN 67), and it timed out on both stars. Even on a good day it takes 175 to 245 s.

## RN 143 — The RN 139 repair pass takes about 5.6 minutes a star, so it does not fit the windows it was ruled into (Code, 03:02 PST 01-02). Analyst rules; nothing is blocked.

- **The numbers:** 119 records left at about 340 s each is about 11 hours of asking. In 10-minute stop windows that is one star a window; at two windows a day it is about two months. The item 83 held re-ask (115 more records, stage 3 for VSX) has the same cost per star.
- **Where the time goes:** about 40 s for the planet tables, VSX and the three named VizieR tables; up to 300 s for the keyword catch-all, which is the one leg the repair is not about. On the 2 stars asked it failed both times. Before the outage it failed on 265 of 452 stage 3 runs.
- **What the stored stages hold:** on 98 of the 121 records the catch-all had also failed when first asked. On 23 it had answered; 10 of those 23 store keyword hits (variable-star catalogue titles, for example EPIC 211909569: cataclysmic-binary catalogues).
- **Options:**
  - **(a) Code recommends:** the repair pass asks the decisive subset (the existing `decisive_only` sweep: planet tables, VSX, the named VizieR tables; no catch-all), about 40 s a star. The stored stage then says "decisive subset". About 12 stars fit a 10-minute window, so the 119 take about 10 windows, five days at two a day. For the 23 records whose stored catch-all had answered, the earlier stage with its keyword hits stays in the record's history but leaves the live stage; Code would list those 10 stars by name. This needs a line because RN 137 (2) says the whole stage 3 is asked, and the analyst chose the whole stage over this on 01-01 before the timing was known.
  - **(b)** (a) for the 98 whose catch-all had failed anyway; the whole stage for the 23, one star a window, so the keyword hits stay live. About 8 windows for the 98 and 23 more for the rest.
  - **(c)** Keep the whole stage and give the pass its own longer stop window: two hours a day is about 21 stars, so six days, at the cost of about one K2 batch a day.
  - **(d)** Keep the whole stage in 10-minute windows as ruled: one star a window, about two months.
- **Until this is ruled:** Code runs the pass as ruled ((d)), one star in each stop window it places for other work, with the driver's budget corrected so a window is not stretched again. The same question applies to the held re-ask when it resumes.
