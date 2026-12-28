---
name: sysml-routing
description: >-
  Use first when the SysML task is unclear: scaffold a house tree, operate a
  SysMLEdge desk, hand a model to software, write SysML v2 text from a spec,
  judge configuration readiness, review code against a lock, draw
  interconnection figures, or map a P&ID graph into SysML. Pick one specialist
  after this skill. Diagram format (Mermaid vs D2 vs P&ID) is out of
  scope for this skill.
metadata:
  pattern: pipeline
  version: 1.2.3
---
# SysML routing (v1.2.3)

1.2.3: adds the agent-prose-audit row (audit agent-facing text, with the MODEL bin that moves design facts into a SysML v2 model).

1.2.0 (2026-12-08) follows SysMLEdge good-model 2.6.0: the traceability row no longer lists `refine` as v2 file syntax.

Pick one path, then open that skill. Do not invent a third host or a second SSOT. Each repo declares its SSOT mode in its repo skills: repo-SSOT (repo SysML canonical, desk a projection) or SysMLEdge (hosted graph is the working truth, repo SysML the backup). No mode declared: ask the owner (sysmledge).

Diagram format choice (Mermaid vs D2 vs pyDEXPI / SFILES / TikZ) is out of scope for this skill.

Product skills (SysMLEdge) stay labeled and separate. Shared skills stay generic.

House-tree scaffolding lives in [sysml-new-project](../sysml-new-project/SKILL.md); desk work lives in [sysmledge](../sysmledge/SKILL.md).

## Choose

| Signal | Skill | Kind |
|--------|--------|------|
| New house tree under `sysml-models/` | [sysml-new-project](../sysml-new-project/SKILL.md) | generic |
| SysMLEdge desk day loop, STALE, backup export | [sysmledge](../sysmledge/SKILL.md) | product (SysMLEdge) |
| Bind, stage or Save on a SysMLEdge desk | [sysmledge](../sysmledge/SKILL.md) | product (SysMLEdge) |
| Hand the model to software / UML / traces | [sysml-software-handover](../sysml-software-handover/SKILL.md) | generic |
| Modular family configuration-ready (variation points, variants, configs) | [sysml-v2-configuration-ready](../sysml-v2-configuration-ready/SKILL.md) | generic |
| Write SysML v2 textual notation from a spec (template skeleton, then parse) | [sysml-v2-llm-authoring](../sysml-v2-llm-authoring/SKILL.md) | generic |
| Live code vs a locked model | [ssot-lock-gap-review](../ssot-lock-gap-review/SKILL.md) | generic |
| Recheck leftover softs after a follow-up PR | [runtime-vs-sysml-soft-recheck](../runtime-vs-sysml-soft-recheck/SKILL.md) | generic |
| IBD / wiring figure in a report | [sysml-outputs](../sysml-outputs/SKILL.md) (Interconnection Mermaid mode) | generic |
| Audit agent-facing text (skills, rules, root instructions) and move design facts into a SysML v2 model | [agent-prose-audit](../agent-prose-audit/SKILL.md) | generic |
| v2 `satisfy` / `allocate` / nested requirement usage file syntax in a house model (v2 has no `refine` keyword) | [sysml-traceability](../sysml-traceability/SKILL.md) | generic |

## Defaults

1. Task unclear → this skill, then one specialist.
2. Desk work → sysmledge; new `sysml-models/` scaffold → sysml-new-project.
3. Handover, configuration readiness, writing v2 text from a spec, or code-vs-lock → the matching generic skill.
4. Interconnection figures → sysml-outputs.
