---
name: sysmledge
description: Use when reading, validating, proposing changes to, or exporting a SysML v2 model on a SysMLEdge desk over MCP.
version: 1.0.0
---
# SysMLEdge

SysMLEdge serves a bound SysML v2 model at an exact git revision over MCP. Every answer cites `projectId` and `rev.sha`. Agents read and stage proposals; only a human saves changes to the desk.

## Connect

- **MCP endpoint (streamable HTTP):** `https://sysmledge.inkmirage.xyz/mcp`
- **Auth:** `Authorization: Bearer <your key>` on every request. A human signs up and creates the key at `https://account.inkmirage.xyz/signup`. Never paste a key into chat, logs, or files.
- **Docs:** `https://sysmledge.inkmirage.xyz` and `https://sysmledge.inkmirage.xyz/llms.txt`
- **Co-work with `atelier`:** When coordinating multi-agent work on a model, keep the model on SysMLEdge and store working notes, task status, and `projectId@rev.sha` pointers in `atelier` (`https://inkmirage.xyz/agents-work-together`).

## Steps

### 1. Start and bind a desk
1. Call `guide` (no topic) first to list the live playbook topics. Read the relevant domain chapter (such as `good-model`, `hardware-model`, `software-firmware-model`, or `model-as-compiler-input`) before modeling.
2. Call `listProjects` to see desks your account may open. For a new desk, call `createBlankDesk` with `projectId` only.
3. Ask the human to confirm binding the desk, then call `openProject` with `confirmHumanOpen: true`.
4. If your MCP client starts a fresh session per call, pass `projectId` on every desk-scoped call.

### 2. Read at a named revision
1. Call `rev_status` first and record `projectId`, `rev.sha`, `rev.stale`, and `graph.ok`.
2. Batch independent reads in parallel: `ask`, `gql`, `pin_map`, `presentSystem`, `preview`, `evidenceStaleness`, and `guide`.
3. Keep `gql` and `pin_map` queries bounded (`maxRows` at most 150) so replies stay compact.
4. If `rev.stale` is true, reads require `staleOk: true` and staging/saving are refused. If `GIT_UNAVAILABLE` is returned, treat freshness as unknown, not fresh.

### 3. Propose, validate, and Save (human-gated)
1. Confirm `rev_status` reports `rev.stale: false`. When multiple agents share a desk, check `listClaims`, reserve elements with `claimElements`, and free them afterward with `releaseClaims`.
2. Stage the change:
   - Typed edit: `stageEdit`.
   - Plain SysML delta: `stageDelta` with `delta_sysml`.
   - Whole-file replace or text import: `stageDelta` with `replaceFile` (`models/...` or top-level `applied/*.sysml`) and `expectedFileSha` from `rev_status` (`detail: "full"`).
3. Run `stageEdit` or `stageDelta` with `dryRun: true` first to verify the graph builds without writing anything.
4. Run `validateModel` once on the staged proposal `id`. If the desk moved while your proposal was open, call `rebaseProposal`; to discard an unmerged proposal, call `withdrawProposal`.
5. Show the change summary (including any removed or changed decisions) and ask the human for explicit approval to save.
6. Only after the human's own yes in chat, call `saveDesk` with `ids: [<id>, ...]` and `confirmHumanSave: true`.
   - By default `reproject` is true and refreshes the saving session; other open sessions become STALE until each gets its own human-approved `reproject` (`confirmHumanReproject: true`).
   - If `saveDesk` times out on the client, do not resend immediately: call `rev_status` (`detail: "full"`) and check `appliedProposals` and `rev.sha` first.

### 4. Sync a saved desk to git
SysMLEdge never pushes to git. Choose one route:
- **Recommended (CLI/MCP):** Use the `inkmiragian` skill (`desk_pull` and `stamp_verify`) to pull applied files onto a `desk-pull/<rev>` branch and open a pull request.
- **Direct export:** Call `exportDesk`, decode `zipBase64`, verify decoded byte length against `zipBytes` and checksum against `sha256`, unzip into `sysml-models/`, and open a pull request with your own git workflow.

## Checks

- Every model answer cites `projectId` and `rev.sha` (and flags `rev.stale` if true).
- Before `saveDesk`: `rev_status` is fresh, `dryRun` passed, `validateModel` ran on the staged `id`, and the human explicitly approved in chat.
- Manual review covers what `validateModel` does not check: unit dimensions and unknown units, value ranges, budgets and ratings, duplicate pins or reference designators, facts written only in `doc` comments, and control-loop or timing assumptions.

## Done when

You have reported `projectId`, `rev.sha`, `rev.stale`, `graph.ok`, the tools called, and any manual review items checked.

## Limits and human-gated steps

- **Human-gated tools** (refuse with `HUMAN_GATE` without explicit human approval and the confirm flag): `openProject` (`confirmHumanOpen`), `closeProject` (`confirmHumanClose`), `saveDesk` (`confirmHumanSave`), `reproject` (`confirmHumanReproject`), `undoSave` (`confirmHumanUndo`), `refuseProposal`, and `deleteDesk` (`confirmHumanDelete`).
- `stageDesk` refuses git URLs (`STAGE_CLONE`); create a blank desk with `createBlankDesk` and import files via `stageDelta`.
- `dryRun` checks buildability, not model validity; `validateModel` checks syntax, names, and lint, not domain physics, units, or budgets.
- Unattended saves are refused. SysMLEdge does not push to git or merge pull requests.
