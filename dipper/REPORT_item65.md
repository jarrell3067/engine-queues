# REPORT — item 65: Matt's 09:35 rulings on RN 78b–e

Built on the Mini, 11-23. Everything below is read-only except where a step says "applied".

| sub-item | state | where |
|---|---|---|
| a. 78b — revised by Matt 11:56 (RN 79): KIC 7024511 → blend; KIC 7024222 unchanged | **APPLIED (KIC 7024511 → blend; routing slip at 12:24 corrected after 12:46). KIC 7024222 left unchanged, as ruled.** | `scratchpad/item65/dry79.py` → `dry79_out.txt`; `apply79.sh` → `apply79_out.txt`; correction `fix79.py` + `apply79b.sh` → `apply79b_out.txt` |
| b. 78c — 5 random auto-closes per campaign | **Built, awaiting Matt's marks.** 30 rows: 26 AGREE (4 of them AGREE*), 4 DOUBT. | `scratchpad/item65/SHEET_78c.md` |
| c. 78d — `dipper propose` on 10 of the 74 | **STOPPED: the key is not set on the Mini's `zsh -ic` (11:52), so $0 was spent. RN 80.** The prompts are sized and ready to run. | `scratchpad/item65/pick78d.json`, §c below |
| d. 78e — rank every human-review prompt | **Built; not walked today** (Matt: after SHEET_02). | `scratchpad/item65/SHEET_78e_top10.md` |

## a. 78b — the dry-run, and why it stopped there

The apply path is the gated writer pair, run per star: `dipper supersede` (the current verdict is appended to `verdict_history`, never deleted) and then `dipper resolve --disposition eclipsing-binary`. `dry78b.py` ran step 1 on TEMP COPIES (`scratchpad/item65/dry78b/`) and mirrored step 2's verdict dict. The live JSONs were verified byte-unchanged after the run.

The diff (verdict fields; the full output is in `dry78b_out.txt`):

| star | before | after (would be) | identity flag |
|---|---|---|---|
| KIC 7024222 | FALSE POSITIVE — on-target rotational activity (auto-disposition), 2026-11-12; standing final (item 60, Matt SHEET_01 ACCEPT 11-17) | FALSE POSITIVE — **on-target eclipsing binary (manual review)**, 2026-11-23, disposition eclipsing-binary; prior verdict moves to verdict_history | present → cleared |
| KIC 7024511 | FALSE POSITIVE — off-target signal (pixel-level flux-loss centroid away from target): median 3.1 px (13″), vector mean 2.7 px, 8 events | FALSE POSITIVE — **on-target eclipsing binary (manual review)** | present → cleared |

**Why it is held:** the dry-run measured the separation of each SIMBAD row, and neither EB\* is the target:

- **KIC 7024222.** The target is KOI-309, SIMBAD type Er\* (eruptive variable), at 0.07″. The EB\* is 2MASS J19151820+4232437, 12.3″ away. Our pixels are on-target.
- **KIC 7024511.** The target is LEDA 2200781, a galaxy, at 0.28″. The EB\* is KOI-3922, 12.7″ away. Our pixels are decisively off-target at 3.1 px = 13″, which points at the same EB.

`eclipsing-binary` writes "**on-target**", which contradicts both records. The recommendation in RN 79a is:
- KIC 7024511 → `blend` (still an eclipsing binary, now a neighbour's).
- KIC 7024222 → keep its verdict plus a note.
- Code-fix: give `archcheck.identity_contradiction` a ~2″ separation test, which clears both banners without moving any record.

**Waiting on Matt by name** (monotonicity).

### a2. Matt's 11:56 revision (RN 79) — applied

This supersedes the 09:35 ruling. That ruling rested on the reading that the EB\* identity was the target, when it is the neighbour (see §a above).

**KIC 7024511 (`kepler_survey_v24`) → `blend`.** Dry-run first (`dry79.py`), on a temp copy; the live sha was unchanged at 6ddb1fb5. Then applied through the gated writers:
1. `dipper supersede --reason <Matt 11:56 ruling>`. The prior verdict was appended to `verdict_history` verbatim, including its item-60 standing (Matt SHEET_01 ACCEPT 11-17).
2. `dipper resolve --disposition blend --note <the evidence>`.

| | verdict |
|---|---|
| before | FALSE POSITIVE — off-target signal (pixel-level flux-loss centroid away from target), `dipper vet` 2026-11-12, standing final |
| after | FALSE POSITIVE — **blended eclipsing binary (manual review)**, disposition `blend`, 2026-11-23, `dipper resolve (cli)` |

- **Still a false positive.** Only the mechanism label changed. The evidence is unchanged: centroid 3.1 px (13″), vector mean 2.7 px, 8 events, pointing at KOI-3922 (EB\*) 12.7″ away.
- **Identity banner** for this star after the apply: **cleared (identity_contradiction = None)**. The board's identity-contradiction count goes 2 → 1 on the next rebuild.
- **Bundle:** archive/false_positives/kic7024511 (10 files).
- **Routing slip, and its correction (Code's error).** The first apply (12:24) put the word "KOI-3922" and "supersedes" in the verdict text, which made `evidence.public_record_match` True, so `dipper resolve` routed the archive bundle to `submissions/kic7024511` — the filed public record — instead of `archive/false_positives/`. This is the documented KOI-1120 routing trap. Nothing was filed, committed or published (results/public is gitignored). Corrected by the same gated writers: a second `dipper supersede` (reason: routing correction, no change to the finding); the KOI attribution recorded in `vetting.known_match` as an AGREED false positive (`fix79.py`, under the star lock); the stray folder MOVED, not deleted, to `scratchpad/item65/misrouted/submissions_kic7024511_1246`; then `dipper resolve --disposition blend` whose note no longer says "supersedes"; the KOI name stays in the note, and with known_match naming it a FALSE POSITIVE, `public_record_match` routes the bundle to the archive (the KOI-1120 escape hatch). After: public_record_match = **False**; `verdict_history` holds **2** entries (the original off-target verdict and the 12:24 blend verdict), so nothing is lost.

**KIC 7024222 → unchanged**, as ruled. It stays on-target rotational activity, and its file sha was unchanged before and after (9f656680). Its banner (a 2MASS EB\* 12.3″ away) still shows. Clearing it needs the code fix proposed in RN 79a: a ~2″ separation test in `archcheck.identity_contradiction`. That fix is not ruled, and fingerprinted code is not edited mid-batch.

## b. 78c — sampled auto-closes

Seed 20261123; `random.Random("20261123:<campaign>").sample(rows, 5)`.

**Population:** 604 `auto-closed-pending` rows in coverage.csv (sha256 a68ac3a8eb908a78…, mtime 2026-11-23 05:53:56):

| campaign | rows |
|---|---|
| k2-orphan | 47 |
| kepler-active | 256 |
| kepler-duotransit | 217 |
| kepler-ttv | 15 |
| koi-fp-rescue | 12 |
| tess-mdwarf | 57 |

**Results:** 26 AGREE, of which 4 are AGREE\* (a stale calibration, but the deciding vote clears its cut by ≥ 3x), and 4 DOUBT:

| star | doubt |
|---|---|
| KIC 10736868 | Margin: duration 1.3x; rotation chance probability 0.627. |
| KIC 4994506 | Mechanism: 565 dips at P = 2.95 d — a periodic signal, not activity. |
| KIC 5354827 | The sole strong vote is duration at ~1.6x, which has been recalibrated since. |
| KIC 8505670 | Same as KIC 5354827. |

The k2-orphan section carries the standing caveat: no motion test exists. **No acceptance until Matt marks the sheet.**

## c. 78d — the 10 picked (population 83 propose rows on the 10:26 board; RN said 74)

| # | star | run | campaign | note |
|---|---|---|---|---|
| 1 | KIC 11243821 | `regen_v1_kepler-active_kepler_active_targets_v1` | kepler-active | periodic |
| 2 | KIC 2438264 | `regen_v1_kepler-ttv_kepler_ttv_targets_v1` | kepler-ttv | duotransit+orphan |
| 3 | KIC 6949607 | `regen_v2_kepler-ttv_kepler_ttv_targets_v2` | kepler-ttv | periodic |
| 4 | TIC 206327797 | `regen_v2_tess-mdwarf_targets_v8` | tess-mdwarf | periodic |
| 5 | TIC 415008568 | `regen_v2_tess-mdwarf_targets_v5` | tess-mdwarf | orphan |
| 6 | EPIC 246030736 | `regen_v2_k2-orphan_k2_targets_v13` | k2-orphan | periodic+orphan |
| 7 | EPIC 212744376 | `regen_v2_k2-orphan_k2_targets` | k2-orphan | periodic+orphan |
| 8 | KIC 5357718 | `kepler_survey_v36` | kepler-duotransit | periodic |
| 9 | KIC 7282956 | `kepler_survey_v21` | kepler-duotransit | orphan |
| 10 | KIC 5553323 | `regen_v1_kepler-duotransit_kepler_targets_v14` | kepler-duotransit | periodic+orphan |

API spend is approved for these 10 only, and proposals stay proposals. The key is used only via `zsh -ic` on the Mini; it is never printed or copied. Tokens and $ per proposal go below when run.

**STOPPED — the key is not available on the Mini (11:52, per Matt's ruling).** `zsh -ic '[ -n "$ANTHROPIC_API_KEY" ]'` on the Mini answered **unset**; the test is yes/no only and no value was printed. Nothing was sent to the API, no proposal was written, $0 spent. Credentials were not moved or copied. The MacBook is frozen, so it is not a fallback either. **RN 80** asks Matt to make the key available to the Mini's interactive zsh (Matt-only).

**Ready to run the moment the key is there.** A read-only sizing pass (`scratchpad/item65/dry78d.py` → `dry78d_out.txt`) built each prompt exactly as `dipper propose` would, with no API call and no record write:

| star | run | prompt chars | ~input tok | already has a proposal |
|---|---|---|---|---|
| KIC 11243821 | regen_v1_kepler-active_kepler_active_targets_v1 | 16,501 | 4,125 | no |
| KIC 2438264 | regen_v1_kepler-ttv_kepler_ttv_targets_v1 | 18,994 | 4,748 | no |
| KIC 6949607 | regen_v2_kepler-ttv_kepler_ttv_targets_v2 | 7,937 | 1,984 | yes |
| TIC 206327797 | regen_v2_tess-mdwarf_targets_v8 | 22,702 | 5,675 | yes |
| TIC 415008568 | regen_v2_tess-mdwarf_targets_v5 | 17,624 | 4,406 | yes |
| EPIC 246030736 | regen_v2_k2-orphan_k2_targets_v13 | 18,099 | 4,524 | yes |
| EPIC 212744376 | regen_v2_k2-orphan_k2_targets | 14,845 | 3,711 | yes |
| KIC 5357718 | kepler_survey_v36 | 16,955 | 4,238 | no |
| KIC 7282956 | kepler_survey_v21 | 7,770 | 1,942 | no |
| KIC 5553323 | regen_v1_kepler-duotransit_kepler_targets_v14 | 21,989 | 5,497 | no |

Population: 10 picks from the live `propose.candidates()` at 11:53.

- **One row per star.** Each slug matches exactly one candidate row, so `dipper propose "<star>"` makes exactly one call. The slug-only match cannot fan out to a second run here.
- **Five stars already carry a proposal.** `dipper propose` skips a star whose basis and prompt are unchanged unless `--force` is passed. Running all ten fresh therefore needs `--force` on those five; whether to do that is Matt's call in RN 80.
- **Cost estimate** (an estimate, not a measurement). Pricing is claude-opus-5 (`propose.MODEL`) at $5 in / $25 out per MTok, from the Anthropic pricing table cached 2026-11-03. Input is about 41k tokens, roughly $0.20 (characters ÷ 4 is a crude token count). Output is capped at 8,000 tokens per call.

  | output case | output tokens | output cost | total |
  |---|---|---|---|
  | realistic | ~1.5k per call | ~$0.38 | ~$0.6 |
  | ceiling (every call hits the cap) | 80k | $2.00 | ≤ $2.30 |

- **Token accounting caveat for the real run.** `propose_one` replaces the usage with the second call's when it re-asks on an enum miss (`usage = usage2`). So a re-asked star under-reports its tokens; the run will flag any re-ask rather than quote its tokens as complete.

## d. 78e — the review prompts, ranked

94 prompts on the 10:26 board: 57 escalation dossiers, 34 FOLD-RECOVERED, 3 HUMAN RUNG. The RN said 92; v37–v39 moved the count.

**Rule:** one additive score from stored fields only, higher first:
- +2 per supports-real vote; −1 per STRONG activity/artifact vote
- + min(3, mes_epoch ÷ floor)
- +2 on-target pixels; −3 off-target pixels
- +1 for ≥ 2 epochs
- −2 if already closed as FP on another run
- −3 for an eclipsing SIMBAD type or a KOI FP match

**Top of the list:** EPIC 247223593, KIC 12157366, KIC 7109675, KIC 8479655, … Not walked today.

Since the board snapshot, KIC 12169787 (RN 78a, 11:14) joined the prompts as a fold-recovered escalation.
