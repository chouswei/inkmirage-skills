---
name: inkmiragian
description: Use when linking a local git repository to online InkMirage desks (SysMLEdge and read-only Datumleaf) to check sync status, diff, pull desk files into a PR, verify stamps, or relay read-only desk calls.
version: 1.0.0
---
# inkmiragian

`inkmiragian` is a local stdio MCP server and CLI that links online InkMirage desks (SysMLEdge, plus Datumleaf read-only) to a local git repository. It uses your local `git` and `gh` to open pull requests and never sends repo URLs or git credentials to a desk.

## Connect

- **Package:** `npx -y inkmiragian mcp` (stdio MCP server) or `npx -y inkmiragian <command>` (CLI)
- **Public pages:** `https://www.npmjs.com/package/inkmiragian` and `https://github.com/chouswei/inkmiragian`
- **MCP client config:** `{"command": "npx", "args": ["-y", "inkmiragian", "mcp"]}` (or `"command": "inkmiragian", "args": ["mcp"]` if installed globally).
- **Human sign-in (outside MCP):** For authenticated desks such as SysMLEdge, a human runs `inkmiragian auth login` in a terminal to complete device sign-in at `https://account.inkmirage.xyz`. Credentials live in the OS keychain, with a `0600` file fallback under `~/.config/inkmiragian/` on headless systems (`INKMIRAGIAN_KEYCHAIN`: `auto`, `keychain`, or `file`). Datumleaf requires no login and no keychain.
- **Overlap with other skills:** Use `sysmledge` to stage and save model proposals on a SysMLEdge desk. Use `datumleaf` directly for Datumleaf's `guide`, graph traversal (`neighbors`, `traverse`, `path`), or signed writes.

## Steps

### 1. List linked desks
Call `desks_list` to see each desk's `hostName`, `projectId`, `signedIn`, and `entitled` state.

### 2. Check sync status, diff, and stamps (read-only)
1. Call `desk_status` with a desk and file path to compare the repo's applied file against the desk (`inSync`, `drifted`, `noFile`, or `localEdit`, with desk `rev` and `sha256`).
2. Call `desk_diff` to inspect the diff between the desk's current file and the repo's copy.
3. Call `stamp_verify` to verify local files' `sha256` values against `sysml-models/.desk-rev` (pass one file, several, or none to check every file listed in the stamp). `stamp_verify` runs locally with no key and no network.

### 3. Pull desk files into a pull request
1. Call `desk_pull` with `dryRun: true` first (pass `file`, `files`, or `all: true`; optional `title` and `release: "Name@Letter"`) to preview what will change.
2. Confirm the scope with the human, then call `desk_pull` without `dryRun`.
   - If every requested file is already in sync, `desk_pull` is a no-op.
   - Otherwise it creates a new branch `desk-pull/<rev>`, writes the changed applied files and updates `sysml-models/.desk-rev`, makes one commit, pushes, and opens a pull request via local `git` and `gh`.
   - `all: true` never pulls `proposals/` files.
   - If an export carries a local desk access file (`.sysmledge/desk-access.json`), `desk_pull` writes it to disk unstaged after the commit so it never enters git or the PR. Keep `.sysmledge/` in `.gitignore`.
   - A failed pull cleans up written files and its local branch (unless already pushed).

### 4. Relay read-only desk calls
Call `desk_call` to run an allowlisted read-only tool on a linked desk:
- For **Datumleaf** (no login needed): relays the 9 public read tools (`resolve_part`, `get_specs`, `compare_parts`, `search_by_spec`, `cite`, `list_parameters`, `get_source`, `explain_discrepancy`, `get_history`).
- Any write tool or non-allowlisted tool is refused with `notReadOnly` before any network connection.

## Checks

- Confirm `desks_list` shows `signedIn: true` and `entitled: true` before pulling from an authenticated desk.
- Run `stamp_verify` after pulling (and in CI) to confirm applied files match `sysml-models/.desk-rev`.
- Confirm `.sysmledge/` is listed in `.gitignore` if the repo uses a desk access file.
- Never print credentials or access-file contents.

## Done when

You have reported the sync status, diff, or stamp-verification result—or, after a pull, the desk `rev`, branch (`desk-pull/<rev>`), and opened pull request URL for human review.

## Limits and human-gated steps

- **PR is the human gate:** `desk_pull` is the only write tool. It never merges, never pushes to the default branch, and never force-pushes.
- **No auth or authoring tools in MCP:** Login, logout, and key rotation happen in the CLI by the human; model staging and saving happen through `sysmledge`.
- **Datumleaf has no export or stamp:** `desk_status`, `desk_diff`, and `desk_pull` on `datumleaf` refuse with `emptyExport` and write nothing.
- **Not yet active:** Endleaf and Copperleaf desk integrations are interface stubs only.
