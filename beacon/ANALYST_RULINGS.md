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
