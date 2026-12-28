# Interconnection layout and labels

**Audience:** LLM using [sysml-outputs](../SKILL.md).

---

## Layer bands (flowchart TB)

Typical top-to-bottom separation — use **`subgraph`** so control room, cabinet and stations do not collapse into one cluster:

| Band | Examples | Notes |
|------|----------|-------|
| **Control room** | `dataServer`, `operatorPc` | Server as hub; spokes inside subgraph |
| **Cabinet uplink** | Controller to server | Declare **last**; only `rank_span > 1` |
| **Stations** | Power chain, fan, sensor | One intent per figure when possible |

**Directed edges:** `-->` for power chains and controller fan-out; `---` for symmetric bus attachment when direction does not matter.

---

## Canvas vs legend

| On canvas | In legend / Connections table |
|-----------|--------------------------------|
| `P1`, `P2`, `eth1`, `24 V`, `HDMI` | Full `linkControllerToServerEth1`, port paths |
| Part usage id (`controller`) | Optional type / de-facto in caption |
| `bind` | Dotted edge `-.->` + note in table |

**Parser safety:** no `\n`, `→`, `—` inside `\|edge labels\|`.

---

## One diagram ≈ one question

| Figure scope | Example |
|--------------|---------|
| Cabinet network + HMI | `<site>-cabinet-ethernet` |
| Station power + fan | `<site>-station-power` |
| PCBA internal | `<site>-fan-driver-internal` |
| Whole system network | `<site>-ethernet-interconnection` |
| Scale-out overview only | Server + N cabinets — omit per-station wiring |

Split when: mixed `typedBy` families, `|nodes| > 6`, or `max(degree) > 6`.

---

## Nested PCBA

| Layer | Source | In diagram |
|-------|--------|------------|
| Deploy boundary | `deploy-*.sysml` composite | Harness, PSU, fan field links |
| On-board | `part def ExampleFanDriverPcba` | Gate-drive path inside `subgraph` |

Do not merge deploy `linkControllerToFanHarness` with internal `linkMcuToGateDriver` without showing the PCBA boundary.

---

## Manual `.md` vs script IBD

| | Manual Mermaid in `outputs/*.md` | `visualize.py` IBD HTML |
|--|----------------------------------|-------------------------|
| Layout | Placement-by-degree, curated layers | `ibd_subgraphs` from config |
| Edges | `-->` where readable | Often `<-->` grouped |
| When | Operator report, split intents | Auto-sync after deploy |

Both must agree on **who connects to whom** and **which port**.

---

## Optional styling

- `classDef` for control room / cabinet / station (semantics still in model)
- `%%{init: ...}%%` for `fontSize`, `nodeSpacing`, `rankSpacing` — match project siblings
- Themed SVG export: any theming tool, **after** `mmdc` pass

---

## Preview vs export

Nested subgraphs and current Mermaid syntax may fail in **old embedded previews** but pass **`mmdc`**. Do not flatten topology for preview alone; validate with CLI.
