---
name: sysml-ecad-alignment
description: >-
  Load when aligning a SysML model with ECAD data: consolidating an EAGLE/KiCad netlist into SysML signal and connection defs (de facto connectivity), or tracing an electronics footprint or manufacturer part to a SysML part def in the common library.
metadata:
  domain: sysml-v2
  version: "2.1"
license: Apache-2.0
---

# ECAD to SysML alignment

Pick the mode that matches the request:

| Mode | When |
|------|------|
| **Netlist alignment** | Netlist is the connectivity SSOT; make SysML match it |
| **Footprint trace** | Footprint / MPN to SysML `part def` traceability |

## Mode: Netlist alignment

Bridge PCB netlist reality into SysML port definitions with explicit, auditable traceability.
Use this skill when a model must reflect the actual board wiring, not the nominal design intent.

### When To Use

- A PCBA has connectors, jumpers, or resistor networks that must be modeled in SysML
- CubeMX configuration and PCB routing must be reconciled
- A port block is missing signals that exist in the netlist
- You need de facto connector mapping, not abstract interface names
- You need model comments that point back to netlist evidence

### Workflow

1. Inventory all connectors and signals from the EAGLE `.pl` and `.scr` files.
2. Trace each signal through resistors, jumpers, and fanout paths.
3. Cross-reference the current CubeMX `.ioc` configuration.
4. Build SysML port definitions with complete doc blocks and explicit pin mapping.
5. Validate the model with SysML v2 MCP and a de facto alignment checklist.

### Required Outputs

- Connector pinout inventory
- Signal-to-resistor matrix
- MCU peripheral mapping from CubeMX
- SysML port definitions with full traceability in `doc` blocks
- Mismatch report for any netlist, CubeMX, or model disagreement

### Rules

- Treat the netlist as the source of truth for actual connectivity.
- Model the current jumper configuration, not all possible jumper states.
- Document resistor values and signal-conditioning purpose whenever known.
- Record exact signal names and, when available, netlist line references.
- Do not invent ports for hidden or internal-only interfaces without evidence.
- For large `.sch` files, search with `rg` or `grep` instead of reading the entire file.

### Checklist

- Every external connector in `.pl` appears in the SysML model
- Every active signal in `.scr` traces to a MCU pin or deliberate internal sink
- Every jumper and resistor on a connector path is documented
- CubeMX peripheral mode matches the PCB implementation
- SysML port comments include the actual connector, pin, and evidence trail
- Validation passes without unresolved imports or syntax errors

### Reference Guide

Naming, comment and analysis-document conventions:
[netlist-consolidation-guidelines.md](references/netlist-consolidation-guidelines.md).

## Mode: Footprint trace

**Status:** Open issue (schema and pilot exist; no general automation yet).

**Full narrative (skill SSOT):** [references/traceability-footprint-to-sysml-issue.md](references/traceability-footprint-to-sysml-issue.md).

### When to use

- User asks how a KiCad / JLCPCB / SamacSys footprint maps to a SysML part def.
- Adding or auditing `footprintRef` / `partNumber` on common-lib parts.
- PCBA work that must keep ECAD land-pattern ids aligned with SysML (e.g. a `pcba-libs/footprints` catalog).

**Not for:** SysML requirement/allocate traceability ([sysml-traceability](../sysml-traceability/SKILL.md)); KiCad MCP board operations; a distributor part search alone.

### Working schema (in use)

On SysML part defs (generic or concrete):

| Attribute | Role |
|-----------|------|
| `partNumber` | MPN, or the house part number for in-house parts (see your organisation's part-numbering rule) |
| `footprintRef` | KiCad / pcba-libs land-pattern id (identity only; no pad geometry in SysML) |
| `productCategory` | DigiKey-style or inventory-system category string |
| `estimatedCostUsd` | Optional |

Resolution path: ECAD README or distributor MPN → SysML part name → `footprintRef` / datasheet in part `doc`.

### Workspace paths

This skill is installed outside the project repo. Do **not** rely on `../../../docs/...` relative links from here.

When the open workspace is a system repo:

| Need | Typical path |
|------|----------------|
| Parts workflow | `sysml-models/libs/common/parts/README.md` |
| Footprint catalog | `pcba-libs/footprints/README.md` when present |
| Custom PCBA layout | The repo's PCBA workflow, if it has one |
| Naming | `sysml-common-library` |
| Part scaffolding | [sysml-hardware](../sysml-hardware/SKILL.md) |

If a copy of `docs/TRACEABILITY_FOOTPRINT_TO_SYSML_ISSUE.md` exists at the repo root, treat it as a mirror of the skill reference; prefer the skill `references/` file when they diverge.
