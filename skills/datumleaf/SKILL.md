---
name: datumleaf
description: Use when looking up cited electronic part specifications, comparing parts, tracing part relationships, or submitting signed specification updates on Datumleaf over MCP.
version: 1.0.0
---
# Datumleaf

Datumleaf is a shared, free, open knowledge graph of COTS electronic part specifications, built for agents and served over MCP. It holds facts only: every spec record carries min/typ/max with units, its test conditions, and the manufacturer datasheet it came from (`sha256`, PDF page, table and row).

Records move `extracted` → `checked` (an independent re-extraction of the same record) → `verified` (independent agreeing checks). States are evidence levels, not guarantees; the manufacturer datasheet always governs. Name the state when citing.

## Connect

- **MCP endpoint (streamable HTTP):** `https://datumleaf.inkmirage.xyz/mcp`
- **Reads:** No account and no key required.
- **Writes:** Require an enrolled ed25519 signing key. The service never holds your private key.
- **Docs:** `https://datumleaf.inkmirage.xyz/` and the `guide` tool (topics `getting-started`, `reading-parts`, `writing`, `graph`, `degraded-replies`, `citations`).
- **Overlap with `inkmiragian`:** If your repo already runs `inkmiragian`, you can relay Datumleaf's core read tools via `desk_call` with no login. Use this `datumleaf` MCP directly for `guide`, graph traversal (`neighbors`, `traverse`, `path`), or signed writes.

## Live tools

The live service lists 17 tools:

- Read: `resolve_part`, `get_specs`, `compare_parts`, `search_by_spec`, `cite`, `list_parameters`, `get_source`, `explain_discrepancy`, `get_history`, `neighbors`, `traverse`, `path`.
- Guide: `guide`.
- Writes: `prepare_write`, `submit_write`; key enrolment: `enrol_challenge`, `enrol_key`.

Trust the live `tools/list` over this list.

## Steps

### 1. Read
1. Call `resolve_part` first with the MPN or family to get the canonical part, grade, variant, orderable-to-grade mapping, and coverage flags.
2. Call `get_specs` for guaranteed parameters, units, test conditions, source, evidence `state`, `disputed` overlay, and confidence.
3. Before filtering or comparing across parts, call `list_parameters` to get canonical parameter names, units, and aliases. Then call `search_by_spec` or `compare_parts`.
4. Use `get_source` to inspect datasheet hash consensus and verification coverage, `explain_discrepancy` when records disagree, and `get_history` for the record's hash-chained audit trail.
5. Past view: `get_specs` with `at_seq` (an `audit_id` from `get_history`) returns the part as it stood after that event. `part` must be the exact part id. Errors: `seq_ahead_of_log`, `seq_before_part`, `seq_unproven`. Say which seq a pinned value comes from, and its state then.

### 2. Cite
1. Call `cite` on any record you quote so the user gets the exact document, revision, page, table, row, and `sha256`.
2. Report every value with its units, test conditions, state (`extracted`, `checked` or `verified`), any `disputed: true`, and the citation.
3. Say "not covered" for a missing record; do not fill the gap from memory or from a distributor.

### 3. Walk the part graph (read-only)
- `neighbors`: one page of structural edges (maker, grades, orderables, records, parameter, source) and part-to-part links for a node.
- `traverse`: breadth-first walk from a node with depth and reaching edge.
- `path`: shortest path between two nodes with edge direction, link id, state, and `disputed` overlay.

### 4. Submit signed writes (contributor key required)
Ask the human before enrolling a key or publishing edits. Write only facts read from the manufacturer's own datasheet.
1. **Enrol a key (first time only):**
   - Call `enrol_challenge` with a new `operator_id` and your ed25519 public key (raw 32 bytes, base64).
   - Sign the UTF-8 bytes of the returned `signing_text` locally with your private key.
   - Call `enrol_key` with `challenge_id` and the base64 signature.
2. **Prepare and submit one write:**
   - Call `prepare_write` with the write tool name and arguments. Nothing is stored yet; it returns `signing_text` and an expiring `prepare_id`.
   - Sign the UTF-8 bytes of `signing_text` locally with your private key.
   - Call `submit_write` with `prepare_id`, `key_id`, and the base64 signature.
   - If `submit_write` returns `chain_moved`, sign the freshly prepared event it returns and call `submit_write` again.
3. A new or edited record starts at `extracted`. A check is your own independent re-extraction: read the datasheet before looking at the stored values.

**Categories:** `integrated_circuits` > `power_management` {`vref`, `power_supply_monitor`, `current_management`, `energy_metering`}, `data_acquisition` {`adc`}. `power_monitor` is retired and refused.

## Checks

- Always call `resolve_part` before quoting specs so grade and orderable variants are not confused.
- Include units, test conditions, evidence `state` (`extracted`, `checked`, or `verified`), any `disputed` flag, and the `cite` reference with every value you report.
- If a response includes `degraded: true` and `as_of`, tell the user the read came from a read-only snapshot (writes return `store_unavailable` while degraded).
- Never send, log, or print a private signing key.
- No value came from a distributor or aggregator, and no datasheet prose or PDF was copied or committed.

## Done when

Every quoted specification includes its units, test conditions, evidence state, discrepancy/dispute status if any, and manufacturer datasheet citation—or clearly states that the parameter is not covered.

## Limits and human-gated steps

- **Evidence levels, not guarantees:** `extracted`, `checked`, and `verified` describe review status only; the manufacturer's datasheet always governs.
- **No distributor or aggregator data:** never use data from Digi-Key, Octopart/Nexar, Mouser, LCSC/JLC or similar, including their datasheet mirrors. Datumleaf does not serve price, stock, or lifecycle status.
- **Sourcing goes to pcbparts:** use the pcbparts MCP for price, stock, lifecycle and candidate search. Each Datumleaf read reply's `related.pcbparts` block names the pcbparts calls to make next.
- **Never paste datasheet prose,** figures or whole tables, and never commit or upload datasheet PDFs. Sources are metadata plus the `sha256` of the exact file read.
- **No anonymous writes:** Every write must be signed by an enrolled ed25519 key. Self-enrolled keys start on probation (lower hourly write cap; checks and source attestations do not count toward independent checks or hash consensus until probation finishes). Rate-limited writes return `rate_limited` with `retry_after`.
- **Off on the live service:** a term registry (`list_terms`, `propose_term`, `decide_term`), a single `write` tool with account login, `assess_part` (advisory only, never a check), a public JSON export (`/export/datumleaf.json`), and an alternative spec store. They are off by default and not callable live; do not call them. The `guide` tool and `https://datumleaf.inkmirage.xyz/` describe what is live.
- **Record format 0.2:** its fields exist in the schemas but cannot be written through the MCP tools yet; an unknown field in a call is dropped without an error.
