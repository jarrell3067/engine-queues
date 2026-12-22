# BRIEF item 73 — RN 100 follow-up (Code, 12-21, written between batches; brief only, nothing built)

Spec: ANALYST_RULINGS 2026-12-21 13:45 "RN 100 TIER 2 RESULT" point 2 and NEXT_BRIEF ITEM 73.

**Status in one line:** all three parts were overtaken within the hour by Matt's 13:42 rulings. This brief says where each part now lives and measures the one thing still worth knowing: how the original 73(i) rule compares with the guard that replaced it.

## For Matt, in plain language
- The safety rule asked for here ("few transits AND long period → never auto-close") was replaced at 13:55 by a stricter one: "fewer than 12 transits OR longer than 80 days → never auto-close".
- **The stricter one matters.** The original rule would never have fired on a K2 star, because K2 never searches beyond 40 days. And it would have let through 281 parked findings with few transits at short periods, a region the injection test never checked.
- The other two parts (checking the pixel test's model, and testing on more stars) are now ITEM 75 and the pre-registered fresh test.

## (i) Few-transit safeguard — now the 13:55 GUARD (n < 12 OR P > 80 d)
Measured read-only on the held pile (dry66 11:04, 459 rows; 422 are F/B activity closures; scratchpad/item100/count_guard.json) and on the tier-2 closures (REPORT_A_D.md):

| | 73(i) as written: escalate if n < 10 AND P > 90 d | 13:55 guard: hold if n < 12 OR P > 80 d |
|---|---|---|
| held activity rows it holds / escalates | **22** (all tess-mdwarf; **0 K2**, whose BLS stops at 40 d) | **312** |
| rows with n < 10 at P ≤ 90 d | **281 pass through** | held |
| tier-2 closures it would have saved (truth arm) | 8 of 8 (all have P ≥ 116 d and n ≤ 6) | 8 of 8 |
| cost: auto-closed-pending rows moved to escalate | 22 | 312 (35 still qualify, per the D count) |

- **Why the AND rule is not enough.** Tier 2 put every closure at long P with few transits, so both rules catch all 8. But TOI-4600's coverage never produced a short-period, few-transit injected planet, so tier 2 is silent there, and that is exactly where 281 held rows sit.
- **On K2,** a single ~75-d campaign makes few transits normal at P > ~6 d. Under the AND rule, a K2 activity closure could never escalate.
- The guard closes that gap. The fresh pre-registered test (PREREG_TIER3.md, K2 and TESS hosts, plus the guarded-region arm) is what measures it.
- Built: nothing. The guard is in memory for the tier-3 re-test only; any deploy waits for Matt by name (ruling E).

## (ii) Pixel-injection model validation — SUPERSEDED by ITEM 75 (Matt 13:50)
ITEM 75 asks the same question (is the 2.1 px injected vs 0.3 px real centroid gap the model or the stamps?) with a fuller design: a PRF-placed control, ≥ 5 known-planet hosts injected vs real, and a pre-registered pass bar. It is queued behind the RN 100 re-test. Its step 5 count is already posted: 14 held rows rest on classify, and only 1 would also pass the guarded closer.

## (iii) Wider injection set — now the PREREG_TIER3 host list
Six hosts, none of them TOI-4600 (committed 1fde39a6c):
- 2 K2 held-pile stars;
- 2 TESS held-pile stars;
- 1 visibly ACTIVE star (TIC 359313701, raw amplitude 2.11%);
- 1 Kepler host (KIC 10005499), the only one reaching P 49–80 d at ≥ 12 transits.

"Active host" clustering can be read per host from its records. **Open: RN 111.** The pre-registered own-signal mask deletes the three TESS hosts' data. The analyst rules before the plan is built.

## What this brief does NOT change
- 78c stays paused for all classes (Matt 13:42: "until I rule by name").
- The item 72 ladder still waits on a deployed guard plus a re-run that closes zero planets with P > 90 d (ruling 13:45 point 3).
- FILING HOLD untouched.
