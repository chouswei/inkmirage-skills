---
name: sysml-traceability
description: >-
  Load when adding satisfy or allocate links (requirements to parts, software to hardware), when checking or auditing requirement coverage and hierarchy without rewriting outputs, or when updating the requirements traceability section of outputs from the model.
metadata:
  domain: sysml-v2
  version: "2.2"
license: Apache-2.0
---

# SysML traceability (add and audit)

2.1 (2026-12-08) follows SysMLEdge good-model 2.6.0 requirement rules: no v2 `derive`/`refine`/`trace` keywords, and satisfy is a design claim that still needs a verify.

Pick the mode that matches the request:

| Mode | When |
|------|------|
| **Add** (traceability) | Add satisfy / allocate, close gaps, sync the traceability section |
| **Add: allocate** | `allocate <software> to <hardware>;` in the deployment part |
| **Audit** | Read-only picture of requirements vs nested usages, satisfy, allocate; no edits unless asked |

Audit first when the user wants a picture; add mode when they want links changed.

## Requirement rules (SysMLEdge good-model 2.6.0)

Source: the SysMLEdge `good-model` playbook 2.6.0, section 7 (worked example there).

- **No v2 keywords `derive`, `refine` or `trace`.** Map them like this:
  - v1 `«deriveReqt»`: prefer specialisation (`requirement def B :> A;`) or nested requirement usages. The `#derivation connection` of the Requirement Derivation library (spec 9.6) is the fallback.
  - v1 `«refine»`: a `dependency` annotated with the library's `Refinement` metadata (short name `refinement`, spec 9.3.2.2.3). The prefix form `#refinement dependency from <a> to <b>;` is not shown in the spec examples, so parse-check it. A more precise requirement is `:>` or nesting.
  - v1 `«trace»`: a plain `dependency from <source> to <target>;`.
- **One claim per requirement.** "and", "or" or "unless" in the text means split it into nested subrequirements.
- **Every requirement declares a `subject`**, the part it is about. A nested one shares its parent's.
- **Text and logic:** the shall text goes in `doc`, the reason in a second `doc` line, never inside the shall text. Conditions go in `assume constraint`, obligations in `require constraint`.
- **House ID:** `attribute requirementId = "..."`, not a short name. This departs from the spec on purpose, because the product reads that attribute.
- **Verification is planned with the requirement:** a `verification def` with `objective { verify X; }` and `metadata VerificationMethod` (`inspect`, `analyze`, `demo` or `test`). A check is never written as a requirement.
- **`satisfy` is a design claim** that still needs a verify. It never means built; leave build state unset until there is evidence.
- **Boilerplate once:** state a repeated line in one requirement and cite its id; never repeat it.

## Mode: Add (traceability)

Rules:

- Before renaming linked requirements or part defs, use **Grep / Read** on live `.sysml`, then the **sysml-v2 MCP** if connected (else Grep/Read) (`getSymbols`, `getDefinition`, `getReferences`, `parse`, `validate`) on the file or code just loaded. Do not treat an MCP workspace URI index as model SSOT.
- After edits: validate; update .md only as second step (model first).
- Load references/traceability-patterns.md when auditing.
- De facto vs nominal ports: [references/de-facto-modeling.md](references/de-facto-modeling.md).
- Sync `outputs/**/10-requirements-traceability.md` (or pack section) with **nested** requirementIds and satisfy rows; wiki summarises (MUST NOT paste novels).
- SysML v2 has no refine/derive keywords; nested usage or `:>` is the hierarchy, `#derivation` a fallback (see Requirement rules).
- **Trace manifest:** Follow input contract in [references/trace-manifest.md](references/trace-manifest.md).

**When:** Establishing or checking **links** between requirements (including **nested usages**), structure (deploy), software allocation, and documentation.

### Pipeline

1. **Inventory** — List **`requirement def`** / **`requirementId`**, **nested requirement usages**, **`:>`** specialisations, **`#derivation`** connections (if any), and **`satisfy`** / **`allocate`** in deploy. State hierarchy form: nested usage, `:>` or `#derivation`.

2. **Hierarchy gap** — Parent themes without nested children where behaviour/setup needs them; orphans with no parent and no satisfy; broken hierarchy links. Nested usages or `:>` express the tree.

3. **Satisfy gap** — Requirements without any **`satisfy`** candidate -> flag; design claims without requirement -> optional **`doc`** or new / nested requirement (**sysml-requirements**).
   - **Parent-only vs path satisfy:** When only the parent usage is satisfied (e.g. `rPump` / `rPump.motor`) and nested grandchildren (`...-FLOW` / `-NOISE` / `-MECH` / `-PWR` / `-AN`) have no path satisfy, MUST either (a) add **`satisfy rParent.nestedUsage`** on the implementing part when path-level coverage is wanted (peer pattern), or (b) document parent-only satisfy as **deliberate** (analysis-only children such as `-AN` often stay without path satisfy). Ask the user when asymmetry vs peer subsystems matters.

4. **Add satisfy** — A satisfy is a design claim that still needs a verify; it never means built. Check that a `verification def` covers the requirement. On implementing element: **`satisfy RequirementName;`** or path **`satisfy rParent.nestedChild;`** (import requirements package). Prefer matching the project's existing satisfy grain.

5. **Add allocate** — **`allocate softwarePart to hardwarePart;`** (see Mode: Add: allocate).

6. **Cross-file rename** — Grep / Read live `.sysml`, then use the **sysml-v2 MCP** if connected (else Grep/Read) on the loaded file or code (`getSymbols`, `getDefinition`, `getReferences`, `parse`, `validate`) before renaming linked elements.

7. **Docs** — Update **`outputs/**/10-requirements-traceability.md`** (and related pack / wiki sections) **from** the model: nested requirementIds, satisfy, allocate. Wiki / outputs MUST **summarise** and list nested ids; MUST NOT paste parent or child novels. Model first; markdown second. Prefer outputs path from open-repo **AGENTS.md** / **`sysml-models/outputs/`**.

8. **De facto check** — [references/de-facto-modeling.md](references/de-facto-modeling.md): deploy **`connection`** paths match outputs and part **`doc`** conventions.

9. **Trace manifest** — Produce a projection input table (kind, qname, target) per [references/trace-manifest.md](references/trace-manifest.md). This manifest is the contract for external board sync; it MUST NOT contain board-specific IDs.

**Patterns:** [references/traceability-patterns.md](references/traceability-patterns.md)

## Mode: Add: allocate

Rules:

- Both usages must exist in the same deployment composite (or clarify scope).
- Validate after adding allocate; match part def types to allocation intent.

**When:** **`allocate`** software/firmware parts **to** hardware parts in a **deployment** block.

### Pipeline

1. **Ask first** — Software **part usage** name(s), hardware **part usage** name(s), one-to-one mapping.

2. **Locate** — **`part def`** deployment composite in **`deploy-<project>.sysml`**; find existing **`allocate`** lines for pattern.

3. **Generate** — Fill [assets/allocate-stub.sysml](assets/allocate-stub.sysml). For each pair:
   ```text
   allocate <softwareUsage> to <hardwareUsage>;
   ```
   Use exact SysML usage names as declared under the deployment **part**.

4. **Imports** — No extra import usually; same package.

5. **Verify** — **sysml-v2 MCP validate** if connected (else Grep/Read review).

**Example:** `allocate controlSoftware to compute;` in a deploy model.

## Mode: Audit

Rules:

- **Scope:** Audit and report; do not bulk-add satisfy / allocate unless the user asks to fix gaps (then hand off to sysml-traceability or sysml-requirements).
- Use **Grep / Read** on live `requirements-*.sysml` and `deploy-*.sysml`; then use the **sysml-v2 MCP** if connected (else Grep/Read) (`parse` / `validate` / `getSymbols` / `getDefinition` / `getReferences`) on the file or code just loaded. Do not treat an MCP workspace URI index as model SSOT.
- MUST walk nested requirement usages (parent -> child -> grandchild), not only top-level defs.
- MUST report whether hierarchy is nested usage, `:>` specialisation or a `#derivation` connection (do not conflate).
- After user requests fixes: sysml-traceability for satisfy/allocate/docs; sysml-requirements for new or nested requirement defs.
- The repo's model check script for requirement consistency, when it has one.

**When:** A **structured picture** of requirements vs **nested usages** / **`:>`** / **`#derivation`** / **satisfy** (and optionally **allocate**) **without** a full traceability pass or rewriting **`outputs/*.md`**.

**Not for:** Full **traceability** implementation or **de facto** port audits (out of scope for this mode); **view-doc sync** -> **sysml-outputs**.

### Pipeline

1. **Locate** — Project **`requirements-*.sysml`**, **`deploy-*.sysml`** (and **`behaviour-*.sysml`** if it references reqs). Confirm **`config.yaml`** load order includes requirements before deploy. Prefer paths from open-repo **AGENTS.md** (house default `sysml-models/models/`).

2. **Inventory defs** — Grep **`requirement def`** and **`requirementId`**; table: **id**, short **doc** / title.

3. **Inventory hierarchy** — MUST walk **nested requirement usages** (parent -> child -> grandchild) and separately Grep **`:>`** and **`#derivation`**. Report which form the tree uses. Also flag a requirement with no `subject`, a `satisfy` with no `verification def`, and a boilerplate line repeated across requirements. Flag: theme parents with no children when behaviour docs imply nested obligations; children with missing/broken parent links; prose "refines" with no model edge (nested usage is still valid hierarchy).

4. **Inventory usages** — Grep **`requirement`** usages and **`satisfy`**: map **usage path** -> requirement def type (include nested paths such as `rParent.nestedChild`).

5. **Gaps** — No satisfy; broken satisfy refs; **duplicate** ids; **flat peers** that should nest under one parent; hierarchy orphans. **MUST** flag:
   - **Parent-only satisfy** when nested children / grandchildren have no path satisfy, especially when peer subsystems (e.g. other drive subsystems) use path-level satisfy -- report the asymmetry; do not auto-fix.
   - **Analysis-only children** (e.g. `-AN`) that still contain normative **SHALL** (warn: analysis vs binding).
   - **Parent `doc` still long** vs **sysml-requirements** v1.5 gate (short parent + nested children; not a labelled novel).
   - **Parent duplicating a child SHALL** once the child owns that topic.
   - Mutually exclusive requirement or action docs on one subject; new satisfy that leaves sibling requirements unsatisfied or still pointing at a superseded action.
   - Domain smells when present: a quantity mislabelled (for example drive current called output); a control bus treated as an instrument bus; invented supply-rail SHALLs.

6. **Optional allocate** — If user asks: shallow list of software→hardware pairs.

7. **Output** — [references/audit-output-template.md](references/audit-output-template.md): counts, tables, hierarchy form (nested usage, `:>` or `#derivation`), satisfy asymmetry notes, **next skill** (**sysml-traceability**, **sysml-requirements**, **sysml-outputs**). Note if **`10-requirements-traceability.md`** is stale vs model (do not rewrite unless asked).

8. **Verify** — sysml-v2 MCP validate if connected (else Grep/Read review) **only if** edits were requested.

**Repo:** [sysml-modeling-workflow](../sysml-modeling-workflow/SKILL.md) · [sysml-traceability/references/de-facto-modeling.md](../sysml-traceability/references/de-facto-modeling.md)

**Detail:** [references/audit-output-template.md](references/audit-output-template.md)
