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
