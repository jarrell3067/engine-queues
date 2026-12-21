# BRIEF item 72 — "earned autonomy": let Dipper auto-classify one class at a time, once its record earns it

Written by Code on the Mini, 2026-12-11 11:53 PST, measured READ-ONLY. **Nothing is built and no verdict was written.** Matt approved the direction at 11:39 12-11.
Measured at git HEAD f85b5562d. `results/` is not in git, so every ledger number also gives the coverage.csv sha: **884a65bc2289aaaa** (mtime 10:26:22 12-11). Scripts and outputs are in `scratchpad/item72/`.

## For Matt, in plain language

- **The engine's automatic "this is just a spotty star" closures almost always agree with you.** On the main survey you or the analyst ruled on 1,246 of them, and 1,244 stayed false positives (99.8%). Only 2 were kept open: EPIC 248440739 and EPIC 210994089, both K2 stars now set aside. Statistically, at least 99.4% of these closures are right.
- **One finding blocks auto-closing today.** On the truth and test runs, the same automatic closer shut **14 real, known planets** at the planet's own period as "activity". That is about 8% of the planet signals that reached it.
  - Known planets are now protected by a catalogue check that refuses to close a star with a catalogued planet at that period.
  - A *new* planet has no catalogue entry, so nothing would protect it.
  - So no class may auto-close until the truth arm is re-run through the current closer and closes **zero** planets.
- **Most of your "agreement" is bulk.**
  - 1,104 of the 1,246 rulings were whole-campaign acceptances made after checking a 30-row sample (RN 78c).
  - 103 were rows you ruled one by one.
  - The bulk acceptances are evidence, but weaker evidence than the by-name rulings.
- **The SIMBAD eclipsing-binary short-cut was wrong all 18 times you ruled on it** on the main survey: every one was really a spotty star. It was right 55 of 55 times on the truth arm's catalogued EBs. The difference is that it fired on "spectroscopic binary", which is not "eclipsing".
- **The workable first step is auto-promote, not auto-close.**
  - Let the engine sort and pre-fill the parked piles (618 rows) with a second outside witness attached.
  - You then accept a whole block at a time, as you did for 78c.
  - Auto-close comes later, per class, only after the planet test passes and a shadow period runs clean.
- **Throughput:** the limit today is the 6-batch daily cap.
  - The loop sits idle about 6.8 h a day.
  - The machine could do about 8.5 batches a day, at the same hourly MAST rate.
  - Raising the cap is a MAST load change, so Beacon needs 30 min notice (section 7).

## 1. Ground truth we already hold

"Independent" means the label did not come from Dipper's own vetting logic.

| source | size | where | independent of the engine? |
|---|---|---|---|
| Matt / analyst rulings, by name | 21 RN sections; 36 "RULED" lines; 1 auto-analyst ruling | scratchpad/queue/RULING_NEEDED.md, ANALYST_AUTO_RULINGS.md | yes (a human), but most rulings are about process, not per-star labels |
| SHEETs with per-row marks | SHEET_78c (30 sample rows), SHEET_02a/b/c (77 rows / 57 stars), SHEET_66c (103 rows), SHEET_01 (7 resolves), SHEET_open91, briefDS proposal sheets | scratchpad/item65, item59, queue/SHEET_66c.md, briefFL, briefEZ, briefDS | yes for rows marked by name; the 78c campaign acceptance is a rule over a sample |
| Auto verdicts a human ruling made standing | 1,222 records: 78c 446 · RN 39a concurrence(2) 398+12 · item 60 212 · SHEET_66c by name 95 · RN 81 analyst 51 · item 59 RN 75 8 | `verdict.standing_by` in star JSONs | partly: the human ACCEPTED an engine label; only 103 were by name |
| Human-written verdicts | about 200 records: `dipper resolve (cli)` 146, manual reviews about 25, SHEET_01 7, pass-3 adjudication 2, other 20 | `verdict.by` | yes |
| Auto verdicts a human later revised | 60 distinct (star, run, label) after de-duplication | `verdict_superseded`, `verdict_withdrawn`, `prior_verdict` | yes: these are the engine's recorded misses |
| Human decisions | set-aside 116 stars (121 rows); submitted 0 | `decision`, /status | yes (attention, not science) |
| Truth gate | 192 stars (truth 113 + signal-free 79), key 36d8c5365648 | results/gate/36d8c5365648 | yes. It compares detection fields only; `verdict.disposition` is in GATE_UNTESTED, so the gate does NOT test the vet chain |
| Known planets | 1,726 catalogued planets; drawer 958 stars (409 found blind, 33 found blind at an alias, 2 couldn't test, 200 not searched by design, 314 not yet checked) | ledger.known_planets(); star_homes | yes (Exoplanet Archive / KOI) |
| Known EBs | 178 stars homed (89 found blind, 43 at an alias, 29 missed, 17 couldn't test); Kirk+2016 table 3,454 lines | star_homes; scratchpad/truthsurvey/kepler_eb_kirk2016.tsv | yes (Kirk+2016, VSX) |
| DR25 KOI dispositions | archcheck stage 3 `cumulative` rows on 118 records; full table via targets/pools queries | archive_check stage 3 | yes (Kepler team), but the vetting is Robovetter-based |
| Injection-recovery | 14 maps, 3,050 trials (largest: TIC 232608943 300+300, Kepler-30 ×5, K2 EPIC 246655458 360) | results/*_injections.csv | yes for detection; says nothing about vetting |
| Withdrawn planet findings (F310) | 13 known planets flagged "an automated closer labelled the star wrongly" | ledger.known_planets() `flag` | yes: the engine's planet misses |

Overlaps:
- The truth arm's 113 stars, the Known-planets drawer and the 13 F310 flags overlap: those are the same planet hosts.
- Kirk EBs and SIMBAD EB* overlap heavily on Kepler.
- **SIMBAD "Ro\*" on Kepler stars mostly comes from rotation catalogues built from the same Kepler light curves.** It is independent of Dipper's code, but not of the photometry, so it is a weaker witness than a spectroscopic or astrometric one.

## 2. Replay score

This asks: what did the engine say, and did it match the final human ruling? Scripts: scratchpad/item72/replay.py and scan4.py.

### Main survey (auto label that a human or analyst ruling settled)

Each row is the engine's auto label. Correct means the star ended up in the same class.

| auto label | rulings | correct | still FP at all | class precision, Wilson 95% LB |
|---|---|---|---|---|
| on-target activity (vet auto-disposition + workup battery) | 1,246 | 1,237 | 1,244 | 0.986 for class, **0.994 for close-as-FP** |
| EB (archcheck stage-1 SIMBAD short-cut) | 18 | 0 | 18 | 0.0 (17 became activity, 1 a blend; all were SB\*) |
| blend / neighbour (`dipper vet` off-target) | 15 | 15 | 15 | 0.796 (too few rulings) |
| instrumental | 0 auto | none | none | no auto closer exists; all 70-odd are human |
| known planet | catalogue lookup, not a vote | none | none | none |
| candidate-worthy (auto-promote) | 0 human promotions ever (submitted 0) | none | none | cannot be measured yet |

Confusion matrix (auto → final):
- activity→activity 1,237
- activity→EB 3
- activity→instrumental 3
- activity→blend 1
- activity→kept open 2
- EB→activity 17
- EB→blend 1
- blend→blend 15

Ruling kind:
- activity: 1,104 bulk-rule, 103 by name;
- blend: 15 bulk-rule.

**Every case where the engine would have CLOSED a star the human kept open or promoted:**
- **EPIC 248440739** (k2_survey_v7), workup "flare-induced detrend artifact". Withdrawn by F187: the flare vote was measuring something else on K2. Now set aside.
- **EPIC 210994089** (k2_survey_v11), workup "on-target activity". Withdrawn by the F106 event-construction fix. Now set aside.
- Plus the truth-arm planets below. No human has ever *promoted* a star the engine closed, because Submit has never been used.

### Truth and study arms (known answers)

Truth/study runs are truth_v1–v3, quiet1_s0–s3 and kepler_blind_v1.

- Auto FP closures there:
  - EB short-cut: 55, all on Known-EB stars (55/55, LB 0.935);
  - activity: 36, of which **21 records = 14 distinct known planets closed at the planet's own period**;
  - blend: 1.
- **The 14 planets:** KIC 10264660 (K00098.01), 10265898 (K00732.01), 10271806 (K00733.01), 10670119 (K02179.01), 10723750 (K00209.01), 10864531 (K02080.01), 3749365 (K01176.01), 6932987 (K01366.01), 7515679 (K03728.01), 7825899 (K00896.01), 8950568 (K02038.01), 9480189 (K00941.01), 9886255 (K01846.01 at 1:2), 9909735 (K01779.01).
  - 13 of them already carry F310 "withdrawn planet finding" flags.
  - Verdict dates: 2026-08-15 to 2026-09-24.
- Rate against planet detections that reached vetting:
  - truth_v3 6 of 76 (7.9%);
  - truth_v2 7 of 76;
  - quiet1 6 of 51;
  - truth_v1 1 of 36.
- Planet detections that stayed OPEN (correctly escalated): truth_v3 70 of 76 (0.92, LB 0.84).
- **Main survey, the same check:** 4 auto-FP records sit on known-planet hosts at a planet period. All 4 are kepler-ttv residual searches, where the planets are masked by design and the closed signal is the residual, so they are not planet closures (KIC 9839821's P 547.8 d is a 3:1 coincidence with K02012.02's 180.9 d).
  - Since 2026-10-28 (commit c4d291dd7), `catalogues.catalogue_planet_at_period` refuses any auto-close at a catalogued planet's 1:1 period.
  - 0 records carry `auto_close_refused`, so it has not fired on the board yet.
  - All 14 truth-arm planet closures PRE-DATE this guard.

- **A second, independent measure says the same** (printed by today's `dipper checkpoint --truth`, results/gate output, SENSITIVITY block, F44): on injection trials into ONE TESS host (TIC 232608943), the battery auto-disposed **25 of 250 injected planets (10.0%) as activity**. That number is STALE (measured 2026-08-08, 835 commits ago), so it must be re-measured on current code along with the truth-arm replay.

**The lesson:** close-as-FP precision on the board is high (0.994) only because real planets are rare on the board. The truth arm shows the activity closer CAN close a planet. The ladder must test that directly, not infer it from board precision.

## 3. Two-witness rule: outside sources per class

Measured per board FP record from the stored archcheck stages. Script: scratchpad/item72/witness.py.

| class | outside sources that can confirm it | measured agreement with the engine's label |
|---|---|---|
| on-target activity | SIMBAD Ro\*/BY\*/RS\*; VSX ROT/BY/RS; later Gaia DR4 vari_rotation (not in item 69) | SIMBAD: 1,327 rotational vs **15 EB\*** (1.1% contradiction) on records with a typed object; 403 have an object but no class type; 73 not run/stale. VSX (stage 3 ran on few: 1,758 auto records have no stage 3): ROT 40, other 9, none 17. |
| EB on target | Kirk+2016 (Kepler), VSX EA/EB/EW, SIMBAD EB\* (**never SB\* alone**), DR25 fpflag_ss, Gaia DR4 vari_eclipsing_binary + nss_two_body_orbit (item 69 b/a) | auto EB records: SIMBAD EB/SB 86, VSX EB 58, KOI FALSE POSITIVE 69. Truth arm: 55/55 on Kirk EBs. Board: the 18 SB\*-only short-cuts were all wrong. |
| blend / neighbour | Gaia DR3 neighbours (stage 2, blend_scan), DR4 nss_resolved_pair, pixel difference imaging | pixel imaging IS the deciding test, so the outside witness is Gaia only: 15/15 rulings agree |
| instrumental | none outside; the witness is the pixel / raw-flux test (raw-truth, pixel triage) | n/a: no auto closer |
| known planet | Exoplanet Archive pscomppars, KOI cumulative CONFIRMED/CANDIDATE, TOI/cTOI, Gaia DR4 vari_planetary_transit (item 69 c) | the catalogue check is a lookup, already one home (`catalogue_planet_at_period`) |
| candidate-worthy | absence of all of the above, plus DR4 NSS (no binary at our period) | n/a |

- **Contradiction = never auto.** These board stars carry an identity contradiction against their engine label:
  - KIC 8364115, KIC 9774400, KIC 8075755, KIC 6066403, KIC 11714337, KIC 7729041, KIC 9025922;
  - plus KIC 7024222, which is on the /status integrity list but not in the pending pile.
  - They go to a human whatever the class's record.
- **DR4 (item 69, running now):**
  - (a) nss_two_body_orbit / nss_acceleration_astro can confirm **EB** (orbit at our period) and caution **candidate** (a binary host).
  - (b) vari_eclipsing_binary can confirm **EB** on TESS/K2, where Kirk is silent.
  - (c) vari_planetary_transit can confirm **known planet / candidate**, and contradict an FP closure.
  - **Measured 14:14 12-11 (scratchpad/item69/):**
    - nss_two_body_orbit agreed with our period on **0 of 48** orbit hosts. 40 have an unrelated orbit, which is a dilution caution for candidates, and 29 are acceleration-only.
    - vari_eclipsing_binary returned **1 row across 2,053 DR4 ids** (KIC 10920813: EB class agrees, period does not). Recall is far too low for its silence to count as a witness, though it can still contradict.
    - vari_planetary_transit: 6 overlapping hosts, all kepler-ttv known planets; period within 3% for 1 of 6.
    - **So DR4 adds almost no second witnesses for our classes today.** The two-witness rule rests on SIMBAD/VSX/Kirk/KOI, plus DR4 only as a contradiction source.

## 4. Proposed ladder (per class; nothing here is built)

Stages per class: **OFF → SHADOW → AUTO-PROMOTE → AUTO-CLOSE**. Auto-promote earns trust first: it only moves a star to where a human looks sooner, which is reversible.

The bars, as asked:

| step | bar |
|---|---|
| enter SHADOW | the class has a closed-vocabulary label and a stored deciding test with its margin (AUTOMATION_CHARTER A3) |
| AUTO-PROMOTE (to candidate, or pre-filled for block acceptance) | ≥ 188 by-name human rulings with **zero** misses (Wilson LB ≥ 0.98), or more rulings at the same LB; shadow ≥ 14 survey days; every promoted row shows its second witness |
| AUTO-CLOSE as FP | ≥ 757 rulings with zero serious misses (LB ≥ 0.995) **and ZERO real-planet closures in a replay of the truth arm through the CURRENT closer**; a second independent witness on each closed star; shadow ≥ 30 survey days |
| audit | a 5% random sample of every auto call goes on a sheet for Matt (fixed seed recorded), every week |
| demotion | one serious miss (a planet closed, a human-kept-open star closed, a contradicted identity closed) drops the class to SHADOW at once, automatically; it re-earns from zero |

Where each class stands today:
- **activity:** the board record qualifies on numbers: 1,246 rulings, close-as-FP LB 0.994. But it **fails the planet bar** (14 truth-arm planets), and 1,104 of its rulings are bulk.
  - Step 1 is to re-run the truth arm's planet stratum through the current vet + workup, offline on cached data. The result must be 0 planets closed.
  - Until then it stays SHADOW / auto-promote-for-block-review only.
- **EB:** auto-close only with two witnesses (Kirk or VSX EA/EB/EW, AND SIMBAD EB\* or DR4 vari_eclipsing_binary at our period). The SIMBAD-only short-cut stays demoted (0/18).
- **blend / neighbour:** 15 rulings is far short. SHADOW.
- **instrumental:** no auto closer. OFF.
- **known planet:** a lookup, already automatic. No change.
- **candidate-worthy:** no human promotions to score. Start SHADOW now so the record exists.

## 5. First workload: the parked piles

Re-classified read-only today with the unchanged 78c classifier: scratchpad/item72/dry66_now.py (output dry66_now_out.json, piles.json).
- The pile is **604 auto-closed-pending rows / 600 stars** (analyst's figures: "490" and "139").
- The 78c standing passes stopped at v78 (11-29). Everything from v79 on has not been through a 78c pass.

| pile | rows | 78c rule says | 2nd outside witness (SIMBAD rot / VSX rot) | engine only | contradicts (EB type) |
|---|---|---|---|---|---|
| STRONG, v79+ (post-pass), clear of integrity lists | 218 | ACCEPT | 162 | 56 | 0 |
| STRONG, v79+, stale archive stages | 123 | ACCEPT once stages refresh | 48 | 75 | 0 |
| STRONG ≤ v78 (the "held" list: stale archive / Gaia) | 143 | ACCEPT once stages refresh | 108 | 35 | 0 |
| STRONG with an identity contradiction | 6 | ACCEPT by rule, but **never auto** | 0 | 0 | 6 (KIC 8364115 v42, 9774400 v56, 8075755 v57, 6066403 v73, 11714337 v73, 7729041 v128) |
| PERIODIC (≥50 dips, P < 10 d) | 19 | ACCEPT as "EB/blend not excluded" | 11 | 8 | 0 |
| MARGINAL / re-run (SHEET_66c successors) | 48 | not accepted; cached-data re-run | 37 | 10 | 1 (KIC 9025922 v46) |
| SHEET_02 D rows (Matt 12:40 11-23: stay pending) | 47 | HOLD | 29 | 18 | 0 |

What that means:
- **Could clear on a two-witness block acceptance now:** 162 + 4 = 166 rows (STRONG or PERIODIC, clear lists, rotational second witness).
- **After the archive stages refresh:** 108 + 48 + 7 = 163 more.
- **Still need a human:**
  - 174 engine-only rows (one witness: 166 STRONG + 8 PERIODIC);
  - 7 identity contradictions;
  - 48 MARGINAL;
  - 47 D.
- SHEET_66c itself: Matt accepted 95 of its 103 by name on 11-29 (95 records show standing "SHEET_66c ruling"). Its 8 leftovers are inside the MARGINAL row above.
- **Open candidates (457 on /status at 11:52):** no auto rule applies; they are the promote side. 381 are kepler-duotransit.

## 6. Never automatic

These stay with a human whatever the record says:
- monotonicity events, meaning any graded verdict move (Matt by name);
- anything toward filing (FILING HOLD stands);
- credentials;
- bot blocks;
- **any archive contradiction** (SIMBAD/VSX/Kirk/DR4 type against the engine's label);
- a star on a known-planet host at a planet alias;
- a could-not-run deciding test (P2: a skip is never a pass).

## 7. Throughput

Full write-up with sources: scratchpad/item72/throughput.md (from results/surveyloop/state.jsonl, daily_*.jsonl and logs, 11-27 to 12-10).

- **The binding limit is the daily cap, not speed.**
  - 6.0 batches / 300 stars a day.
  - The loop runs 14.3 h, spends 2.0 h in `dipper next`, and **idles on the cap 6.8 h/day (28%)**.
  - A batch is a median 2.29 h (about 165 s/star: about 100 s compute, 14 s downloading about 16 files, 13 s search). CPU is about 1.9 of 8 cores.
  - One serial loop tops out at about **8.5 batches / 424 stars a day**.
- **MAST bursts:**
  - 13 of 84 batches (15%) needed the RN 66 retry; 40 stars, all cleared; 5.4 h in total.
  - The failures are at the MAST *search* step (300 s timeouts), not the download.
  - Total MAST-fault cost is about 0.84 h/day, absorbed by the idle hours today.
- **MAST load:**
  - About 840 files (365 MB) and about 230 search calls per batch, so about 5,040 files and 2.2 GB a day.
  - Beacon makes about 600 requests/day against Dipper's about 1,000, so Dipper is about 60% of the combined load.
- **Options:**
  - cap 8 → about 380–400 stars/day (+30%), MAST hours 16.5 → about 21–22/day at an unchanged hourly rate;
  - cap 12 → about 424 (the speed limit);
  - two campaigns in parallel → about 600/day but about **2× the hourly MAST rate** (searches are uncapped), plus a code change and unmeasured memory.
  - Every option is a MAST load change: 30-min notice to Beacon first (COORDINATION.md §3).
- **Review is the science bottleneck.** Each batch adds about 2.7 open candidates and 5.9 auto-closes. No per-candidate human decision has been dated after 2026-08-22. That is why item 72 matters more than the cap.
- **Not measured yet:** TESS/K2 per-star time under the new rotation (RN 98), requests inside each search call, and the shared-IP question.

## Asks (Matt / analyst)

1. Approve **step 1**: an offline replay of the truth arm's planet stratum through the CURRENT vet + workup on cached data (no MAST). It is a read-only report, and the planet bar depends on it.
2. Approve **shadow mode for all classes** now: the engine records its would-be call beside each new row and writes no verdict. The record starts accruing.
3. Choose the first block acceptance to offer you: the **166 STRONG/PERIODIC rows that are clear AND have a rotational second witness**, on a sheet, with a 5% audit sample shown row by row.

---

## AMENDMENT A — the held-out witness (NEXT_BRIEF ITEM 72 AMENDMENT A; added by Code 12-21; brief only, nothing built)

**Rule.** A source that was EVER used to tune, threshold or select anything in the engine cannot be the confirming witness for an automatic call in the class it tuned. This covers:
- deciders: vetting, workup, pixelvet, periodic_decider, prot_gate, dip_gate, duotransit;
- the 78c cuts;
- archcheck stage rules, including the SIMBAD short-cut;
- truth-gate and truth-arm selection;
- injection grids;
- survey target pools.

This is the held-out test from the TESS TNO-2 confirmation: the image that confirmed the orbit was never used to fit it.

Being read as evidence at decision time ("B") does NOT disqualify a source; being used to set or choose something ("A") does.

**Audit (12-21, read-only).** Done by a research agent; Code re-checked the load-bearing citations itself (marked ✓ below).

| source | A — ever used to tune / threshold / select? | B — read at decision time | classes |
|---|---|---|---|
| SIMBAD types | **YES.** ✓ archcheck.py:69-83: the SB\*-only short-cut was re-chosen from SIMBAD outcomes ("13 of the 17 stars ever resolved by this short-circuit carried ['SB*']"), and El\* was demoted (archcheck.py:95-121). ✓ archcheck.py:136-155: TARGET_MATCH_ARCSEC = 2.0 was derived from 1,496 stored SIMBAD stage-1 blocks. Indirect for Ro\*: the kepler-active pool is McQuillan+2014 rotators (pools.py:93-130), and §1 already notes that SIMBAD Ro\* on Kepler mostly comes from the same light curves. | stage 1; the 78c archive veto; concurrence C2 | activity, EB |
| VSX | **No use found.** ✓ No VSX reference in vetting, workup, pixelvet, targets, pools or corroborate (grep 12-21). One rule (R-A) was written around one case that cites a VSX period (archcheck.py:3160-3166); it set no number. | stage 3; a VSX hit is decisive (archcheck.py:1362-1376) | activity, EB |
| Kirk+2016 EBs | **YES.** It drew the truth survey's EB arm. It excluded EBs from the signal-free arm, which priced the Kepler thresholds and is a truth-gate roster (checkpoint.py:503-519). Two Kirk EBs closed as activity drove the KOI-decisive rule changes (archcheck.py:1286-1325). | stage 3 (VizieR J/AJ/151/68), decisive | EB, candidate-worthy |
| Exoplanet Archive pscomppars | **YES.** Target-pool exclusions (pools.py, targets.py); the TESS planet arm and the signal-free exclusion that priced the TESS thresholds | stage 3; the catalogue guard; the ranking cross-match | known planet, candidate-worthy |
| KOI cumulative / DR25 / TCE | **YES, heavily.** The koi-fp-rescue pool is ranked on the DR25 FP flags, fpflag_ss included (targets.py:114-139). The truth planet arm is `koi_disposition='CONFIRMED'`. KOI and TCE exclusions define the signal-free arm. `DECLINED_CEILING_D` came from 40 declined runs on catalogued KOIs (vetting.py:182-187). | stage 3 `koi_decisive`; the catalogue guard; C1 | EB (fpflag_ss), known planet, candidate-worthy |
| TOI table | **YES.** TESS pool and signal-free exclusions. TOI-4600 b/c are "real" calibration stars for raw-truth and flare-artifact (workup.py:191-244). TOI-4600 hosts the tier-2 injections behind the 12/80 guard. | stage 3; the guard (CP/KP) | known planet, candidate-worthy, activity |
| ExoFOP cTOI | **No use found** (medium confidence: not every scratchpad study was read). Its one effect was that the cTOI cross-match was ADDED. | stage 3; ExoFOP context ("never a claim, never a decision") | known planet |
| Gaia DR3 | **YES.** ✓ The 105″ blend radius came from TIC 231279823's DR3 neighbour at 70.5″. ✓ vetting.py:1075-1097: `BLEND_MAG_MARGIN = 2.0` was derived over 577 stored Gaia blend records. The stage-1 2.0″ radius reuses stage 2's DR3 counterpart convention. | stage 2; blend_scan; pixelvet dilution | blend/neighbour |
| Gaia DR4 tables | **No (engine).** Dry runs only; the wiring is NOT approved. Caution: scratchpad/item69/companions.md proposes tuning the NSS period-match rule on board stars; adopting that would make NSS a tuned source. vari_rotation and nss_resolved_pair were never queried. | none today | EB, blend, known planet, candidate-worthy |
| Human rulings / SHEETs | **YES, pervasively.** The workup.CALIBRATIONS reference stars, the SB\*/El\* demotions, DECLINED_CEILING_D, the 78c sample rule, the 12/80 guard | by-name verdicts | all |

**Held-out witnesses per class, and what that leaves.**
- **On-target activity: VSX ROT/BY/RS** is held out and wired (stage 3). SIMBAD Ro\*/BY\*/RS\* is **not** held out under a strict reading: no threshold, but the shared identity radius and the McQuillan pool selection link it to the engine. DR4 vari_rotation would be held out but has never been queried.
- **EB on target: VSX EA/EB/EW** is held out and wired. Kirk, SIMBAD EB\* and KOI fpflag_ss are all disqualified (truth-arm / signal-free selection, short-cut re-selection, pool ranking). DR4 vari_eclipsing_binary and nss_two_body_orbit are held out but not wired, and recall was 1 row in 2,053.
- **Blend / neighbour: NO held-out witness is wired.** Gaia DR3 tuned the radius and the magnitude margin. DR4 nss_resolved_pair is held out but not queried. So no blend class can auto-close under this rule today, which matches 78c's existing hold on off-target/blend closures.
- **Known planet: cTOI** is held out (medium confidence). pscomppars, KOI and TOI are disqualified. The catalogue guard is a LOOKUP that can only HOLD, never close, so the rule as written (a confirming witness for an automatic CALL) does not bind it.
- **Candidate-worthy:** only cTOI, VSX and DR4 NSS are held out. Every planet and signal-free arm was selected with KOI/TCE/Kirk or pscomppars/TOI.

**Agreement rate against the held-out source, separately from the overall rate.** This is what the amendment asks for, and it is the next measurement. It is not in this brief because it needs the stage-3 VSX answer per record, and stage 3 ran on only ~66 of the auto records (§3: 1,758 have no stage 3). What exists today:
- VSX on activity: ROT 40, other 9, none 17. So 40 of 49 typed records agree (82%). That falls short of the §4 ladder's AUTO-CLOSE bar by orders of magnitude in sample size.
- VSX on EB: 58 typed EB records, but the per-record VSX-type vs engine-label agreement has not been tabulated.
- The ITEM 74 known-answer score is where both get measured properly, held-out column first.

**Unclear (stated rather than guessed):**
- which catalogues selected the dip gate's "82 signal-free actives" (detect.py:174);
- whether the workup calibration labels for TOI-4600 and Kepler-30 c came from pscomppars or the literature;
- where the stage-2 RV-scatter cut (3 km/s, ≥ 5 transits) came from.

**Unchanged:** the 22:05 12-11 ruling stays in force. No class auto-closes until the truth arm, re-run through the current closer, closes ZERO planets (reported by name).
