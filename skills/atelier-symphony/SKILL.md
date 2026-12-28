---
name: atelier-symphony
description: Use when planning or running a multi-part or parallel job as movements of coding-agent runs on an Atelier session, with a task graph, scheduling layers, route checks, independent reviews and a close. A worker run loads atelier-performer instead.
version: 1.0.0
---
# Atelier symphony

Coordinate a job of two or more parts, parallel work, or more than one file area across several runs of your coding agent, on one Atelier session (`https://atelier.inkmirage.xyz/mcp`). One file or one clear step is solo: use `atelier-solo`. For connecting, sessions, rows, tickets, `handOver`, `digest` and `digestStatus`, see the `atelier` skill. If the job also uses a SysMLEdge desk, read `sysmledge-atelier-cowork` first.

## Terms
- **Board:** the Atelier session holding the job's rows.
- **Part:** one atomic `task` row for one worker run.
- **Movement:** one scheduling layer: the parts whose dependencies are all done and that can run in parallel.
- **Named boundary:** a point where an artifact becomes something other parts rely on, or where risk concentrates, and that gets an independent review before its consumers proceed.

## Roles
The served playbooks may use other names for these roles; match them by what each role does.
- **Coordinator:** creates the board, issues and disables worker tickets, schedules movements, accepts each movement, and reports to the human.
- **Planner:** cuts the job into parts, dependencies, movements and named boundaries, and writes each part's `task` row. It never checks its own plan.
- **Check-writer:** writes each part's checks before the workers run.
- **Worker:** plays one `task` row with the `atelier-performer` card.
- **Independent reviewer:** a fresh run that did not plan or write the artifact. It checks the plan before work, reviews each named boundary, and runs the final combined review.
- **Human:** approves high-impact steps, reviews and merges pull requests, and decides when to archive a session.

## Steps

### 1. Open the board and plan
1. Call `guide` with `name: "run-job"` and `name: "run-movements"`; the served playbooks govern on any conflict.
2. Open or reuse a job session (`create`). Write the `ask` row: the claim (what must be true when the job is done), a short job label, who asked, and the source revision the work builds on. Right after it, write one `progress` row linked `part-of` the ask, and keep it updated through planning.
3. The planner cuts by the claim: split it into sub-claims that together are enough, drop any the claim survives without, and cut along interfaces. A part is atomic when it touches one file, changes no existing interface and has its check. Draw "needs output from" edges only where a part needs another's output; the graph has no cycles, and parts that touch the same file are joined by a path.
4. Group the graph into movements. Two parts share a movement only if neither needs the other's output, their files are disjoint, neither changes an interface the other reads, and their inputs already exist. The longest chain of edges sets the movement count.
5. Name each boundary with its basis (integration seam, architecture, interface, access or security risk), the evidence to review, and the parts held until it passes. Every architecture, interface, access or security change is a named boundary.
6. Write one `task` row per part, complete enough to run with no other context: goal, files it may edit, files it may read, interface, check command and what counts as a pass, done condition, and what to do when stuck. Write one `plan` row with the movement list and the boundary lines. Every row links `part-of` the ask.

### 2. Check the plan and write the checks
1. A fresh independent reviewer checks the plan before any check is written or any worker runs: every part is in exactly one movement, movements follow the edges, boundaries are named, and each `task` row could be finished from its text alone. A failed plan goes back to the planner. The report is a `review` row.
2. The check-writer writes each part's checks for the next movement, failing first where the route uses test-first work, and a separate run confirms they fail before the change. A wrong check goes to a fresh check-writer, not to the planner.

### 3. Run movements in order
1. Before launching, check the graph: no cycles, every edge resolves, every part is linked to the ask, and same-file parts are ordered.
2. Issue one `createTicket` (`access: "readwrite"`, short expiry) per worker run. Launch the parallel runs in the background, each in its own worktree, giving each the session name, its ticket, one `task` row and the `atelier-performer` card. Pass tickets privately, never on a command line.
3. Follow progress with `changes` and `projection`. Judge a movement from the board and git, not from a tool call that was cut off. Set one follow-up check per movement for runs that die without writing a row.
4. Combine the movement on one branch and run the full suite plus each part's check. Join a worker's branch only if its changed files stay within its part.
5. Coordinator acceptance: every part has a `done` row with a passed check, the combine checks are green, changed files stay in scope, and the `progress` counts match. Record the acceptance in a row for the movement. This is a scheduling check, not an independent review.
6. Disable each worker's ticket when its run ends.
7. If the movement completes a named boundary, a fresh independent reviewer reviews it before held parts start. Otherwise continue with the next movement.

### 4. Review, fix and close
1. After the last movement is accepted and every boundary review has passed, a fresh independent reviewer reviews the combined result: the full diff, the combine checks and the boundary reports. The pull request stays a draft while any must-fix item is open.
2. Ordinary fixes stay local: fix, rerun the affected checks, and recheck the finding, the change and what depends on it. Re-plan (a new `plan` row linked `replaces` to the old one) only when the claim, a contract or a dependency is invalidated.
3. Open one pull request for the job; a human reviews and merges it.
4. Write a `close` row linked to the ask (`symphony | <slug> | PR | pending, merged or killed | result`), then call `projection` to confirm the board shows finished. Update `pending` after the human decides. Archive the session only when a human asks.

## Blockers, resumes and stops

- The same failure twice in a row: stop, write a `blocker` row naming the step and both tries, and escalate to a human.
- A resumed blocked part ends with a `done` row that names the original task row and replaces its blocker, so the part does not stay shown as blocked.
- An interrupted run resumes from its last pushed commit and its latest row.
- Stop and ask a human when re-plans reach the cap set in the plan, a blocker changes the claim, combining fails twice, or more than half of a movement's parts are blocked.

## Checks

- Every part is atomic, has disjoint files from its parallel neighbours, names its checks, and runs with its own scoped ticket.
- No run reviews its own plan or code; boundary and final reviews are fresh runs. The coordinator's acceptance never replaces them.
- All worker tickets are disabled after their runs; no key or ticket appears in rows, commits, pull requests or reports.

## Done when

All parts are accepted (or unresolved blockers are escalated), the final independent review has no must-fix items, the pull request is ready for human review and merge, worker tickets are disabled, and the `close` row is confirmed in `projection`.
