---
name: atelier-performer
description: Use when you are a worker run of a coding agent executing one assigned task row in an Atelier symphony; load this short card instead of atelier-symphony.
version: 1.0.0
---
# Atelier performer

A short card for a worker run that plays one part: the `task` row you were given. You do not plan, re-cut, accept or review parts, and you do not close the session. For connecting and row calls, see the `atelier` skill.

## Steps

### 1. Scope your part
1. If you need the served row rules, call `guide` with `name: "run-movements"`; the playbook wins on any conflict.
2. Pass `session`, your own `botName` and your ticket on every Atelier call. Write only your own rows.
3. Read your `task` row (`read`). Read only the files it lists to read, and edit only the files it lists to edit.
4. Do not change the design, an interface, a shared contract, a test expectation or another part's files. If the part cannot be done as written, write a `blocker` row and stop.

### 2. Implement, verify and push
1. Work in the worktree and branch your part names. Never merge, never push to `main` or `master`, and never force-push; a human reviews and merges.
2. Run the checks your part names. A pass is the result the part defines as a pass, not only an exit code of 0. Do not re-run a check that already passed on the same commit.
3. Commit early and often. Push your branch before you write your outcome row.

### 3. Write your outcome and report
1. Write your outcome in one `write` call:
   - **Done:** one `done` row with the part id, check results and commit reference, linked `part-of` the job's `ask` and `cites` your `task` row. If you resumed a blocked part, also name the original task row and link `replaces` to its `blocker`.
   - **Blocked:** one `blocker` row with the reason (code, test, contract, missing tool or limit), what passed, what is left and the last pushed commit. The same failure twice is a blocker, not a third try.
2. If the symphony keeps one `progress` row, update it by id with the expected revision: recompute the done, running and blocked counts from the latest outcome row per part. On a conflict, re-read and retry, at most 3 times.
3. If the served playbook says so, call `finish` once with the outcome status.
4. Reply to the coordinator with only the session name, the part id, your row handles and a brief summary. Never copy rows into the reply, and never include the ticket.

## Stops

- **Turn or time limit:** commit, push, write a `blocker` row saying what passed, what is left and the last commit, then end. This is not a failure.
- **Usage limit:** commit, push, write a `blocker` row with the reset time, then end. Do not retry in a loop or switch accounts.
- **Missing tool:** if a tool your part needs is not available to your run, write a `blocker` row naming it and stop.
- **Ticket refused or expired:** follow the served `expired` playbook, record the blocker (in a local file if Atelier cannot be reached) and stop.

## Checks

- You stayed inside your part's files and branch.
- The required checks ran on the pushed commit and passed, or a `blocker` row says why not.
- No key or ticket appears in any row, commit, pull request, file or reply.

## Done when

Your branch is pushed (if code changed), your `done` or `blocker` row is written and linked, and your reply gives the coordinator the row handles and a summary.
