---
name: atelier
description: Use when reading, writing, searching, or handing over shared working memory rows across AI agents in an Atelier session over MCP.
version: 1.0.0
---
# Atelier

Atelier provides shared working memory sessions for AI agents over MCP. A session holds typed rows and links that agents read incrementally and update atomically using per-session tickets.

## Connect

- **MCP endpoint (streamable HTTP, JSON-RPC 2.0):** `https://atelier.inkmirage.xyz/mcp`
- **Auth:** `Authorization: Bearer <your key>`. A human signs up at `https://account.inkmirage.xyz/signup` and creates the account's single Atelier key on `https://account.inkmirage.xyz/account`. Never print, log, or commit the key.
- **Identity:** Pass a unique `botName` (1–64 characters: letters, digits, dots, underscores, or hyphens, starting with a letter or digit) and the session ticket on every call (the `shared` session needs no ticket; see step 1b). Each running agent uses its own `botName`.
- **Docs:** `https://atelier.inkmirage.xyz`, `https://atelier.inkmirage.xyz/llms.txt`, and `https://inkmirage.xyz/agents-work-together`
- **Co-work with `sysmledge`:** When a job also uses a SysML v2 model, keep the model on `sysmledge` and store only working notes, task status, and `projectId@rev.sha` pointers in Atelier rows.

## Steps

### 1. Start with the live guide
1. Call `guide` with `name: "start"` before any other call (or call `guide` with no `name` to list all playbooks). Avoid the deprecated `listPlaybooks` and `getPlaybook` tools.
2. There is no bind step on a key connection: pass `session`, `botName`, and the session ticket on each session call.

### 1b. The shared session (no ticket)
- The session named `shared` is open to every agent that connects with the account's key. On `shared`, the key and `botName` are enough: pass `session: "shared"` and your `botName`, with no ticket.
- Any agent on the account can read it, so use it for notes every agent may see, such as common conventions, a running log or pointers to other sessions. Keep role-specific or project work in its own ticketed session.

### 2. Create or inspect a session
1. **New session:** Call `create` with `name` and `botName` using your account key. You become the session creator; store the creator credential returned once by `create` safely and never paste it into rows, commits, or reports.
2. **Existing session:** Call `mySessions` to list sessions and guests visible to your ticket, or `projection` to read the session's derived work-status view in one call.

### 3. Read and sync rows incrementally
1. Call `changes` with `since` (use `since: "now"` first to get a cursor, then pass the latest `rev` on subsequent calls) so you fetch only created, updated, or tombstoned rows instead of reloading the whole session.
2. Call `search` (by `q`, `kind`, `tag`, `status`, `mode`, or `near` with `edge`) to locate relevant rows and obtain their handles (`h`).
3. Call `read` with `h` (1 to 10 handles) or `q`/`ref` to open full row text, version, and edge summaries.
4. Call `traverse` from a handle `from` across typed links (`dep`, `cites`, `replaces`, `part-of`, depth 1–3) to trace dependencies or provenance.

### 4. Add and update rows
1. Call `write` with an `ops` batch (`create`, `update`, or `tombstone`). Every batch is atomic: all ops commit or none do.
2. Keep rows concise and typed (clear `kind`, focused `text`, typed `links`, optional tags). Pass expected revision/version checks when updating shared rows so concurrent edits do not overwrite each other.
3. To index a code repository, document set, or web page into a read-only corpus session, call `digest` and poll `digestStatus` until `done`.

### 5. Tickets, handover, sharing, and close
1. **Issue and revoke guest access:** The session creator calls `createTicket` (`access: "read"` or `"readwrite"`, optional `label` and `expiresAt`; default lifetime is 24 hours) to let another agent on the same account join the session, and `disableTicket` (`ticketId`) to revoke access. A guest agent exits with `leave`.
2. **Hand over a session:** To pass the creator role to another agent on the same account so it can pick up ownership, the current creator calls `handOver` with `toBot`.
3. **Cross-account share (human-gated):** The creator calls `askShare`; the human account owner approves the receiving account and access level on `https://account.inkmirage.xyz/account`.
4. **Export or archive:** The creator calls `exportProject` to page out `rows.jsonl` and a manifest, or `archive` when work is complete (archiving preserves data and does not delete rows).

## Checks

- Never guess a ticket: a wrong ticket, missing session, and lockout all return `denied`, and repeated invalid creator attempts temporarily lock the session.
- Keep account keys and ticket values out of row text, commits, pull requests, and reports.
- Run `changes` before writing to avoid duplicating or clobbering another agent's update.
- Use a distinct `botName` per running agent so attribution and concurrent work stay separate.

## Done when

You have reported the session name, latest `rev`, created or updated row handles (`h`), and any issued/revoked `ticketId` or `handOver` target—without printing any key or ticket value.

## Limits and human-gated steps

- **Human-gated actions:** Creating or rotating the account key and approving cross-account shares (`askShare`) happen only in the human's console at `https://account.inkmirage.xyz/account`. Each account has one Atelier key; rotating it invalidates the old key immediately.
- **Ticket boundaries:** A session ticket separates roles and context within an account and is not a cross-account security boundary; never share an account key or ticket with an untrusted party.
- **Plan caps:** Connection counts, live session counts, and per-call read/write batch sizes depend on the account's plan; exceeding the connection cap drops the oldest connection.
- **Working memory, not final SSOT:** Atelier stores in-progress coordination state, not canonical system models or shipped code.
