# Mermaid for system / interconnection views (`outputs/*.md`)

**Canonical skill:** [sysml-outputs](../../sysml-outputs/SKILL.md) — full pipeline (`DiagramPlan`, placement, materialise, `mmdc`).

This file retains **layout and label** quick reference.

Use when updating **deployment-aligned** diagrams: part tree companions, **flowchart** IBD-style views, or scale-out “fabric only” figures. For narrow previews or PCBA detail, split into several figures. **Layers / legend detail:** [sysml-outputs/references/layout-and-labels.md](../../sysml-outputs/references/layout-and-labels.md).

## Core principles

1. **Model is the label source** — Before drawing, load **[sysml-outputs](../../sysml-outputs/SKILL.md)** and inventory its connections; build a placement graph ordered by node degree (`config.yaml` → `deployment_part` → `rg connection link` in deploy; Markdown `DiagramPlan`). Node titles = **part usage names**; canvas edge labels = short tokens; full `link*` in legend.

2. **Layer by topology** — Typical **top-to-bottom** bands:
   - **Control room** — server and operator workstation.
   - **Cabinet** — controller, power supply and the uplink to the control room.
   - **Stations** — sensor and actuator chains, one per controller port.

   Separating layers stops control room, cabinet and station I/O from visually collapsing into one undifferentiated cluster.

3. **Short on the canvas, long in the legend** — Edge labels: **one SysML link id** or short token per edge (`linkPsuToController24V`, `UART`, `Ethernet`). No `\n` or Unicode (`→`) inside `\|edge labels\|`. Bind notes, uart map, and `5V/12V` detail go in caption or connections table.
   - Prefer parser-safe ASCII; use the legend for port lists and wildcards (`linkControllerToSensor*`).

4. **One diagram ≈ one question** — Example split:
   - Full **single-station** deploy: control room, cabinet and one station chain.
   - **Scale-out** overview only: server, N workstations and N cabinets — **omit** per-station wiring to avoid clutter.

5. **Optional `classDef`** — Color **control room / cabinet / station** nodes for quick scanning; keep semantics in the model, not only in color.

6. **Directed edges where they help** — From the cabinet controller **down** to each station, `-->` can read clearer than bidirectional `<-->` for “fan-out.” Script-generated IBD HTML may still use `<-->` for grouped SysML edges; **semantics** stay the same.

7. **Title comment** — First line `%% <Project> – <deploymentPart> (<scope>)` so exports and diffs stay identifiable.

8. **Regenerate script IBD when appropriate** — If the project has `visualize.py` + `ibd_html_path` in `config.yaml`, regenerate HTML after deploy changes so **SysML-driven** Mermaid stays in sync; **manual** figures in `outputs/*.md` are still updated by hand for layout and annotations.

## Preview compatibility (Cursor / GitHub / older Mermaid)

Some **embedded** Markdown previews ship an **older Mermaid** build. **Nested subgraphs** (e.g. a station region containing sensor and actuator columns) and **Unicode** in labels are valid in current Mermaid and pass **`mmdc`**, but a preview may still error.

**Prefer keeping** the nested structure when it matches the topology; do not flatten solely for the preview.

If the preview fails: render with **`mmdc`** or open **script-generated** `visualize.py` HTML (often newer Mermaid), or update the preview extension / IDE Mermaid version.

The open repo's own Mermaid rules still apply.

## Checklist (before marking doc sync done)

- [ ] **[sysml-outputs](../../sysml-outputs/SKILL.md)** pipeline followed; Markdown `DiagramPlan` before fenced block
- [ ] Part names / ports match **deploy** (grep `connection` / `part` lines).
- [ ] Spare ports and **site convention** bullets in part **doc** match if you cite them.
- [ ] Legend or **Connections** table lists SysML **link** names where operators need traceability.
- [ ] Edge labels: single-line ASCII, no `\n` / `→` in `\|...\|`.
- [ ] `mmdc` validation if the project renders diagrams in CI or the user asked for PNG/SVG export (`mermaid` / `mmdc`).

## Contrasts

| Concern | Manual Mermaid in `outputs/*.md` | `visualize.py --diagram ibd --format html` |
|--------|-------------------------------------|--------------------------------------------|
| Layout | Curated layers, optional `classDef` | Subgraphs from `config.yaml` `ibd_subgraphs` |
| Edges | May use `-->` for readability | Typically `<-->` grouped by part-pair |
| Source | Editor | Extracted from deployment composite |

Both should agree on **who connects to whom** and **which physical port** when the model fixes it.
