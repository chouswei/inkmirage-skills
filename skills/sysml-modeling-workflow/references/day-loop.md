# SysMLEdge day loop: stale revisions and staging

Load this file when you need the handling of a stale desk or the reject list. Keep [../SKILL.md](../SKILL.md) as the loop; the [sysmledge](../../sysmledge/SKILL.md) skill gives the tool steps.

## Revision identity

Every read that returns structure carries `rev.sha` and `rev.stale`. Cite both. If the projection cannot name a revision, treat freshness as unknown, not fresh.

## Stale desk

| Actor | MUST |
|------|------|
| Any reader | Say the result is stale. |
| Reads | Use `staleOk: true`, for read-only work. |
| Staging and saving | Stop. Ask the human to approve `reproject`, then read again. |

## Staged changes

- `stageEdit` and `stageDelta` create a proposal on the desk. Run with `dryRun: true` first.
- `delta_sysml` is SysML text only, never a graph query.
- If the desk moved while a proposal was open, call `rebaseProposal`; drop an unwanted one with `withdrawProposal`.
- The desk changes only through a human-approved `saveDesk`.

## Reject list

1. Writing query results back as the source of truth.
2. Full-tree dump as the only merge story for agents.
3. Queries or summaries that invent parts, ports, connections or ids that are not in the model at `rev.sha`.
