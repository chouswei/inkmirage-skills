# InkMirage Public Agent Skills

Public agent skills for InkMirage products and workflows. Each skill is client-agnostic and works with any MCP-capable agent client (such as Claude Code or Cursor).

## Product skills

| Skill | Path | When to use |
|-------|------|-------------|
| `sysmledge` | `skills/sysmledge/SKILL.md` | Reading, validating, proposing changes to, or exporting a SysML v2 model on a SysMLEdge desk over MCP. |
| `datumleaf` | `skills/datumleaf/SKILL.md` | Looking up cited electronic part specifications, comparing parts, tracing part relationships, or submitting signed updates on Datumleaf over MCP. |
| `endleaf` | `skills/endleaf/SKILL.md` | Rendering Markdown or LaTeX (TikZ, circuits, P&ID, plots, chemistry, SysML figures) to PDF/HTML/DOCX, or editing a persisted document in Endleaf over MCP. |
| `inkmiragian` | `skills/inkmiragian/SKILL.md` | Linking a local git repo to online InkMirage desks (SysMLEdge and read-only Datumleaf) to check status, diff, pull files into a PR, verify stamps, or relay read-only calls. |
| `atelier` | `skills/atelier/SKILL.md` | Reading, writing, searching, or handing over shared working memory rows across AI agents in an Atelier session over MCP. |

## Atelier workflow skills

| Skill | Path | When to use |
|-------|------|-------------|
| `atelier-solo` | `skills/atelier-solo/SKILL.md` | Delegating a single bounded task to one worker agent run with one brief row on an Atelier session. |
| `atelier-symphony` | `skills/atelier-symphony/SKILL.md` | Coordinating a multi-part or parallel job across multiple worker agent runs using movements, checks, and independent review. |
| `atelier-performer` | `skills/atelier-performer/SKILL.md` | Worker agent card for executing one assigned `task` row in an Atelier symphony (load instead of `atelier-symphony`). |
| `sysmledge-atelier-cowork` | `skills/sysmledge-atelier-cowork/SKILL.md` | Combining a SysMLEdge model desk and an Atelier session while keeping model truth, working memory, credentials, and human gates separate. |

## SysML method skills

Client-agnostic methods for working with SysML v2 models and graph queries.

| Skill | Path | When to use |
|-------|------|-------------|
| `sysml-routing` | `skills/sysml-routing/SKILL.md` | The SysML task is unclear and you need to pick one specialist skill. |
| `sysml-v2-llm-authoring` | `skills/sysml-v2-llm-authoring/SKILL.md` | Writing SysML v2 textual notation from a natural-language specification. |
| `sysml-v2-configuration-ready` | `skills/sysml-v2-configuration-ready/SKILL.md` | Judging or building whether a modular SysML v2 model is configuration-ready (variation points, variants, configurations). |
| `sysml-software-handover` | `skills/sysml-software-handover/SKILL.md` | Handing a SysML system model over to software (UML or code) with traceability. |
| `ssot-lock-gap-review` | `skills/ssot-lock-gap-review/SKILL.md` | Reviewing live code against a locked SysML source of truth: covered, gap or contradict. |
| `runtime-vs-sysml-soft-recheck` | `skills/runtime-vs-sysml-soft-recheck/SKILL.md` | Re-checking only the soft nits left by an earlier gap review after a follow-up PR. |
| `graph-query-language` | `skills/graph-query-language/SKILL.md` | Writing or reviewing ISO GQL or property-graph queries. |
| `gql-path-patterns` | `skills/gql-path-patterns/SKILL.md` | Building or debugging variable-length, reachability or shortest-path queries in GQL/Cypher-like languages. |

## SysML modelling pack

Specialist skills for textual SysML v2 modelling. Start with `sysml-routing` or `sysml-modeling-workflow`.

| Skill | Path | When to use |
|-------|------|-------------|
| `sysml-modeling-workflow` | `skills/sysml-modeling-workflow/SKILL.md` | Starting any SysML v2 modelling session in a model-based repo. |
| `sysml-new-project` | `skills/sysml-new-project/SKILL.md` | Creating a SysML v2 project tree, or fixing its root file, load order or import errors. |
| `sysml-requirements` | `skills/sysml-requirements/SKILL.md` | Writing or extending requirement definitions, nested requirements, stakeholders and use cases. |
| `sysml-traceability` | `skills/sysml-traceability/SKILL.md` | Adding or auditing satisfy and allocate links and requirement coverage. |
| `sysml-connections` | `skills/sysml-connections/SKILL.md` | Adding, removing or retargeting connections between parts, or asking who connects to what. |
| `sysml-decomposition` | `skills/sysml-decomposition/SKILL.md` | Splitting an overgrown part def into nested stages with typed ports and connections. |
| `sysml-behaviour-generator` | `skills/sysml-behaviour-generator/SKILL.md` | Writing state machines, actions and lifecycle patterns in behaviour packages. |
| `sysml-software` | `skills/sysml-software/SKILL.md` | Adding or changing software part defs, software ports and flow items. |
| `sysml-hardware` | `skills/sysml-hardware/SKILL.md` | Adding or changing hardware part defs and multi-pin connector port defs. |
| `sysml-common-library` | `skills/sysml-common-library/SKILL.md` | Adding or changing reusable types in a shared common library, or splitting a large library file. |
| `sysml-ecad-alignment` | `skills/sysml-ecad-alignment/SKILL.md` | Aligning a SysML model with ECAD netlists, footprints and part numbers. |
| `sysml-refactorer` | `skills/sysml-refactorer/SKILL.md` | Renames and other changes that span several SysML files. |
| `sysml-part-reviewer` | `skills/sysml-part-reviewer/SKILL.md` | Reviewing a change to an existing or shared part def before editing it. |
| `sysml-outputs` | `skills/sysml-outputs/SKILL.md` | Syncing report Markdown and interconnection figures from the model. |
| `sysml-reference` | `skills/sysml-reference/SKILL.md` | Looking up SysML v2 grammar, the OMG release libraries or the sysml-v2 LSP MCP server, on explicit request. |
| `oosem-workflow` | `skills/oosem-workflow/SKILL.md` | Running an Object-Oriented Systems Engineering Method (OOSEM) cycle on SysML work. |
| `system-nesting` | `skills/system-nesting/SKILL.md` | Clarifying an architecture by treating every part as a system. |
| `agent-prose-audit` | `skills/agent-prose-audit/SKILL.md` | Replacing agent-facing prose with checks and SysML models, and testing what text still earns its place. |

## License

This repository is licensed under the [MIT License](LICENSE), except for the 26 SysML skills listed under "SysML method skills" and "SysML modelling pack" above. Those skills, and the files in their folders, are licensed under the [Apache License, Version 2.0](LICENSES/Apache-2.0.txt). They come from a public SysML skills pack under Apache-2.0 and were edited here to make examples and references generic. See [NOTICE](NOTICE) for the list.

## Install

Copy one or more `skills/<name>/` folders into your agent client's skills directory:

- **Claude Code:** `~/.claude/skills/`
- **Cursor:** `~/.cursor/skills/`

Example:

```bash
cp -r skills/* ~/.claude/skills/
```

## Support

Operator: InkMirage — `support@inkmirage.xyz`  
Product overview and bot setup: `https://inkmirage.xyz/for-bots`
