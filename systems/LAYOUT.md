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
