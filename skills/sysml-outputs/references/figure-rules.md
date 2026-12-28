# Interconnection figure rules

Used by the Interconnection Mermaid mode of [sysml-outputs](../SKILL.md).

## Figure rules (summary)

| Rule | Detail |
|------|--------|
| **Nodes** | Part **usage** names from deploy (`controller`, `fanDriver`, …) |
| **Edges** | Short canvas token (`P1`, `24 V`, `HDMI`); full `link*` in legend or table |
| **Labels** | ASCII, single line in `\|...\|` |
| **Layers** | `subgraph` per composite or intent band (control room / cabinet / station) — [layout-and-labels](layout-and-labels.md) |
| **Star hub** | Anchor = max degree; leaves + mates at leaf rank; HDMI/mate chord **last** |
| **Power chain** | Source rank 0 → +1 per hop along `-->` |
| **Uplink** | Only edge allowed `rank_span > 1`; declare **last** |
| **Nested PCBA** | Internal links from `part def`; boundary links from deploy |
| **Title** | First line `%% <figureId>` matching the `DiagramPlan` id |

Placement order: anchor the highest-degree node, then add ranks outward. Inventory links from the model first, and split narrow or overloaded figures.

## Anti-patterns

| Bad | Good |
|-----|------|
| Draw from screenshot / memory | Inventory deploy (grep `connection link*`) |
| One figure mixing L2 + power + GPIO | Split by `typedBy` intent |
| Mate (HDMI) at rank 2 in star | Mates at **leaf rank**, chord last |
| Unicode `→` in edge labels | ASCII tokens + legend |
| Edit `.md` before placement graph | Markdown `DiagramPlan` first |
