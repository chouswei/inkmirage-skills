---
name: sysmledge-atelier-cowork
description: Use when one job uses both a SysMLEdge model desk and an Atelier session, to keep model truth, working memory, credentials and human gates separate.
version: 1.0.0
---
# SysMLEdge and Atelier co-work

Keep what is true about the system apart from who is doing what right now when a job uses both SysMLEdge (`https://sysmledge.inkmirage.xyz/mcp`) and Atelier (`https://atelier.inkmirage.xyz/mcp`); see `https://inkmirage.xyz/agents-work-together`. For product details, see the `sysmledge`, `atelier` and `inkmiragian` skills; for running the job, see `atelier-solo` or `atelier-symphony`.

## Where each thing lives
- **SysMLEdge desk:** the bound SysML v2 model at a named revision (`projectId@rev.sha`). It changes only through staged proposals and a human-approved `saveDesk`.
- **Atelier session:** working memory only: asks, plans, tasks, done notes, blockers and reviews. Never store model files, proposal bodies or whole SysML text in rows.
- **Git repository:** what shipped: code, tests, and the synced model copy under `sysml-models/`, updated by pull requests a human reviews and merges.
- **One working store per job:** while a job's Atelier session is open, its working notes go only there.

## Steps

### 1. Pin the model revision on the board
1. Call `rev_status` on the desk. Plan or stage only when `rev.stale` is `false`; `null` (`GIT_UNAVAILABLE`) means unknown, not fresh.
2. Record `desk: <projectId>@<rev.sha> stale: <rev.stale>` in the `ask` row and in the `plan` row.
3. Put only pointers in rows: element qualified names, requirement ids, pull request links, and a few model facts each cited to `projectId@rev.sha`.

### 2. Coordinate model changes
1. Only the run coordinating the job stages model changes. Worker runs get read access to the desk, with `projectId` and `rev.sha`, only when their part needs to read the model, and they use read tools only.
2. A design change is a part of its own and a named boundary. Stage it (`stageEdit` or `stageDelta` with `dryRun: true`, then `validateModel` once), and record the proposal id in an Atelier row for a fresh independent review.
3. Right before asking a human to save, re-run `rev_status` and `dryRun` on the current revision.
4. Only after the human's own yes in chat, call `saveDesk` with `confirmHumanSave: true`. A yes relayed by another agent does not count.
5. After the save, re-pin open `task` rows to the new `rev.sha`. Other open desk sessions stay stale until each gets its own human-approved `reproject`. Workers then play their parts from the saved revision.

### 3. Sync to git and close
1. Sync the saved desk into the repository's `sysml-models/` folder with `inkmiragian` (`desk_pull`, then `stamp_verify`) or with `exportDesk`, and open a pull request for a human to review and merge.
2. Between a save and the merge of that pull request, the repository lags the desk; say so whenever you cite either.
3. Disable temporary worker tickets (`disableTicket`), write the `close` row, and archive the session only when a human asks.

## Checks

- SysMLEdge keys and Atelier keys and tickets are separate and never interchangeable. Keep keys out of prompts, rows, commits, pull requests and logs, and tickets out of rows, commits, pull requests and reports.
- `rev.stale` is `false` before planning, staging or saving.
- Human gates are respected: a human's own yes for `openProject`, `saveDesk`, `reproject` and `undoSave`, and a human merges every pull request and decides archiving.

## Done when

The desk revision is saved (if it changed) and synced by pull request, open Atelier rows cite the final `projectId@rev.sha`, temporary tickets are disabled, and the Atelier board is closed.
