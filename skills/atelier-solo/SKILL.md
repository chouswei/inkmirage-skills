---
name: atelier-solo
description: Use when delegating one bounded task (one file or one clear step) to a single worker run of your coding agent and tracking it with one brief row on an Atelier session.
version: 1.0.0
---
# Atelier solo

Run one bounded job through one worker run of your coding agent, tracked on an Atelier session (`https://atelier.inkmirage.xyz/mcp`). A job with two or more parts, parallel work, or more than one file area is a symphony: use `atelier-symphony`. For connecting, sessions, rows, tickets and `handOver`, see the `atelier` skill.

## Steps

### 1. Check the live playbook and pick the session
1. Call `guide` with `name: "solo"` and follow the served playbook wherever it differs from this skill.
2. Use one standing session for your solo jobs, or the job's own session if the job already has one. Call `create` for a new session, or `mySessions` to find an existing one.

### 2. Write one brief row
Call `write` to create one row of kind `task` (never kind `brief`, which makes no card on the live panel), with no `part-of` link. If the job began with an `ask` row, link the brief `cites` to the ask.
- First line: `brief | solo: <slug> | <goal>`
- Then eight short sections: role, goal, context, constraints, inputs, procedure, output, done-when.
- Add source-of-truth pointers so the worker reads exact inputs instead of guessing, for example `ssot: files <repo>@<commit> <paths>` or `ssot: sysmledge <projectId>@<rev.sha> stale: <rev.stale>`.
- Name only the files the run needs; no repository-wide reads.

### 3. Issue a scoped ticket and launch the worker
1. Call `createTicket` (`access: "readwrite"`, short expiry) for the worker run. If the brief points to a separate memory session, issue a `read` ticket for that session too.
2. Give the worker the session name, its ticket and the brief row handle (`h`) through its private prompt or config: never on a command line, and never in rows, commits, pull requests or reports. No creator credential or account key goes to the worker.
3. The worker works on its own branch, runs the checks named in the brief, commits and pushes, keeps a progress note current (kind `note`, linked `part-of` the brief, first line `progress | solo: <slug> | <status>`, listing what passed, what was ruled out, what is left and the last pushed commit), and ends with one `done` or `blocker` row linked to the brief. If the served playbook says so, it then calls `finish`.

### 4. Read the result, clean up and hand off
1. Read the worker's `done` or `blocker` row (`changes` or `read`), then call `projection` and confirm the job shows finished or blocked.
2. Call `disableTicket` on every temporary ticket issued for the run.
3. A `done` row with a branch or pull request goes to a human for review and merge. A `blocker` row is resolved, or escalated to a human.

## Resuming and follow-ups

- An interrupted run resumes from its last pushed commit and its progress note, never from scratch. The resumed brief names that commit.
- The same failure twice in a row is a blocker: record the step, both tries and how each failed, then stop.
- Never edit a brief to close a job; the end row closes it. A follow-up is a new brief linked `replaces` to the old one.
- A job that outgrows solo moves to `atelier-symphony`.

## Checks

- The brief is kind `task` and states clear done-when criteria and source pointers.
- The worker stayed on a non-default branch and never merged or force-pushed.
- Every temporary ticket is disabled after the run ends.
- No account key or ticket value appears in rows, commits, pull requests or reports.

## Done when

The brief has a linked `done` row (or a resolved `blocker` row), temporary tickets are disabled, and the branch or pull request and the row handles are reported for human review and merge.
