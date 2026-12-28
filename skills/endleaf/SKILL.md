---
name: endleaf
description: Use when rendering Markdown or LaTeX (including TikZ, circuits, P&ID, plots, chemistry, or SysML figures) to PDF, HTML, or DOCX, or when editing a persisted multi-revision document in Endleaf over MCP.
version: 1.0.0
---
# Endleaf

Endleaf renders Markdown or LaTeX bodies to PDF, HTML, or DOCX over MCP, and can keep a persisted document as a graph of typed parts edited in checked revisions.

## Connect

- **MCP endpoint (streamable HTTP):** `https://endleaf.inkmirage.xyz/mcp`
- **Auth:** `Authorization: Bearer <your key>`. A human signs up and creates the key at `https://account.inkmirage.xyz/signup`. Never paste a key into chat, logs, or files.
- **Docs:** `https://endleaf.inkmirage.xyz` and `https://endleaf.inkmirage.xyz/llms.txt`

## Steps

### 1. Check the live guide and quota
1. Call `guide` with topic `getting-started`, then read the playbook for the kind you plan to render (for example `document-shell`, `fulldoc`, `plots`, `circuits`, `pidcircuit`, `chemistry`, `gantt`, `floorplan`, or `sysml`). Reading `guide` does not spend a job.
2. Call `getQuota` (free) to check remaining daily jobs, per-minute rate limits, and max input size. Stop and report if quota is exhausted.

### 2. One-off render
1. Author only the body (Markdown for `document-shell`, or LaTeX body/picture for a named playbook). Do not include `\documentclass`, `\usepackage`, `\RequirePackage`, or `\begin{document}`—Endleaf owns the preamble.
2. For large local sources, upload first with `uploadSource` (or `uploadFromPath` on a local stdio client) and pass `sourceId`.
3. Call `renderDocument` with `templateId`, `source` (or `sourceId`), explicit `orientation` (`portrait` or `landscape`), and `outputFormat` (default `pdf`; `fulldoc` accepts `pdf` only).
4. If `renderDocument` times out on the client, call `getQuota` first to check whether the job already counted before retrying. Retry a failed render at most once, and never resend an unchanged failing body.

### 3. Persisted document workflow (checked revisions)
1. **Import (two-step):** Call `importDocument` with `dryRun: true` (from a LaTeX body or starter template) to preview lifted parts and checks and obtain a `dryRunId`. Show the summary to the human; after approval, call `importDocument` with `dryRun: false`, `dryRunId`, a fresh `idempotencyKey`, and a one-line `reason` to create `rev-1`.
2. **Read and inspect:** Call `readDocument` for a structure summary, a grammar `MATCH` read, a text search (`CONTAINS`), or the page-by-page layout view of the last render (what sits on each page, page fullness, and lines overflowing text width).
3. **Edit and apply (two-step):** Call `checkDocument` with `ops` (grammar `INSERT` or `MATCH ... SET` statements) to run preflight/reference checks and preview the diff without modifying the document. Show the diff to the human; after approval, call `applyChange` with `dryRunId`, a new `idempotencyKey`, and `reason` to create the next revision. If the base moved (`stale_base`), re-run `checkDocument` and re-confirm.
4. **Compare, tag, render, delete:**
   - `diffDocument`: text redline between any two revisions, labels, editions, or a `dryRunId`.
   - `createEdition`: name a revision as a stable edition.
   - `renderDocument`: pass `documentId` and `revision` to render that revision to PDF.
   - `deleteDocument`: permanently deletes the document and every revision; call only when the human explicitly asks.

## Checks

- Never send a LaTeX preamble, Mermaid fences, or D2 fences (Endleaf refuses them).
- Pass `orientation` explicitly on every `renderDocument` call.
- A clean compile is not a visual pass: inspect rendered page previews (or `readDocument` page-view overflow metrics) for colliding labels, clipped text, or overfull boxes. Never load raw PDF bytes or base64 into model context.
- Confirm diagram labels match the source specification or model before accepting the render.

## Done when

The requested artifact is rendered (or the document revision is applied), visual/layout checks pass, and you have reported the `templateId`, output format/path, and (for persisted documents) `documentId` and revision.

## Limits and human-gated steps

- **Human confirmation before persistent writes:** Always show the `importDocument` (`dryRun: true`) summary and `checkDocument` diff and get the human's yes before calling `importDocument` (`dryRun: false`) or `applyChange`. Never call `deleteDocument` without an explicit human request (deletion is irreversible).
- **Retention:** Inline sources are not stored; uploaded sources expire after 24 hours. Persisted documents remain until deleted.
- **Quotas and formats:** Limits depend on the key's plan—always read them live from `getQuota`. `fulldoc` renders `pdf` only (HTML and DOCX are refused without spending a job). Failed, timed-out, busy, or refused renders do not spend a job.
