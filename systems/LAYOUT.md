# engine-queues — who writes what (one writer per file)

| Path | Writer | What |
|---|---|---|
| `dipper/*` | Mini #1 (queuesync, every 5 min) | Dipper's scratchpad/queue files: status, open questions, briefs |
| `coordination/*` | Mini #1 (queuesync) | The coordination folder: health board, outboxes, protocol |
| `beacon/*` | Mini #2 (queuesync, every 5 min) | Beacon's scratchpad/queue files |
| `dipper/ANALYST_AUTO_RULINGS.md`, `beacon/ANALYST_AUTO_RULINGS.md` | Systems analyst chat only | Routine rulings; each Mini copies its file down into the engine's queue folder |
| `systems/*` | Systems analyst chat only | Systems log and this file |

The Minis never upload a rulings file; the analyst never edits a Mini's file.
STOP files and `*.lock` files are never copied. Nothing here is deleted by the sync.
Script and settings: `mac-mini-migration/queuesync/` (sources on the MacBook, installed on both Minis).

## From queuesync v2 (agreed 2026-12-11; in force once installed on both Minis)

Analyst-owned files (written in the repo, copied DOWN to the Mini, never uploaded by it):

| Path | Writer |
|---|---|
| `dipper/ANALYST_RULINGS.md`, `dipper/ANALYST_STATUS.md`, `dipper/PROTOCOL.md`, `coordination/DIPPER_OUTBOX.md` | Dipper analyst |
| `beacon/ANALYST_RULINGS.md`, `beacon/ANALYST_STATUS.md`, `beacon/MAST_GATE.json`, `beacon/analyst/*`, `coordination/BEACON_OUTBOX.md` | Beacon analyst |
| `dipper/NEXT_BRIEF.md`, `beacon/NEXT_BRIEF.md` | Still the Mini's (PHASE 2: the engine analyst, once Code confirms it no longer edits the file) |

`RULING_NEEDED.md` is Code-only (questions). Precedence of rulings: Matt, then the engine analyst's
`ANALYST_RULINGS.md`, then the systems analyst's `ANALYST_AUTO_RULINGS.md`; within one question the earlier ruling wins.
Write rule for analysts: pull, append, push; on a rejected push, pull and retry; never touch a Mini-owned file.
