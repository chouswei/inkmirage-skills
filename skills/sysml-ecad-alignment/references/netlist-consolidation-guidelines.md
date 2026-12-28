# EAGLE Netlist Consolidation Guidelines

## Signal Categorization

### Power Rails
Define `item def` for each voltage domain:
```sysml
item def PowerSupply5V {
  doc /* Main acquisition MCU supply. */
  attribute voltage : Real = 5.0;
  attribute unit : String = "V";
}
```

**Include:** Rails that appear in multiple places (connectors, decoupling capacitors).
**Skip:** Very local voltages (e.g., bootstraps) unless they affect traceability.

### Ground Planes
Document all ground domains separately:
```sysml
item def GroundSignal {
  doc /* Primary ground plane. */
}

item def GroundIsolated {
  doc /* Secondary/isolated ground. */
  attribute isolationLevel : String;
}
```

**Why:** Grounding architecture is critical for power integrity, EMI, and analog signal quality.

### Control Signals
Define primitives for single-pin signals:
```sysml
item def StartSignal {
  doc /* Acquisition trigger/frame sync. */
}

item def ResetSignal {
  doc /* Active-low reset. */
}
```

**Include:** Any signal that appears on multiple connectors or has functional significance (not just GPIO).
**Skip:** GPIO that appears once unless explicitly important.

### Multi-Pin Channels
Use composite item defs for buses:
```sysml
item def SpiChannel {
  doc /* 4-signal SPI group. */
  part cs : SpiChipSelect;
  part sclk : SpiClock;
  part sdi : SpiDataIn;
  part sdo : SpiDataOut;
}
```

**Include:** SPI (multiple instances), SAI (data + clock), UART pairs.
**Pattern:** One composite per functional unit, not per signal line.

## Connector Port Definitions

### Naming Convention
```
port def <ProductName><ConnectorLabel>Port {
  // Signal ports matching netlist names
}
```

**Examples:**
- `ExampleMcuHatP1McuPort` — connector P1 on the MCU HAT
- `ExampleMcuHatJSensorPort` — connector J_SENSOR
- `ExampleMcuHatJAuxPort` — connector J_AUX

### Signal Mapping in Comments
Include **resistor network** and **EAGLE net** references:

```sysml
port def ExampleMcuHatP1McuPort {
  port spi1 : HardwarePorts::SpiFourPinPort {
    port cs : HardwarePorts::GpioExpansionPort;   // EX_CS_N (R1)
    port mosi : HardwarePorts::GpioExpansionPort; // EX_MOSI (R2)
    port sclk : HardwarePorts::GpioExpansionPort; // EX_SCK (R3)
    port miso : HardwarePorts::GpioExpansionPort; // EX_MISO (R4)
  }
}
```

**Format:** `// <netlist-signal-name> (<EAGLE-ref>)`

### Documentation String
Reference the EAGLE connector type, pin count, and J-label:

```sysml
doc /* 
  J_EX (8-pin connector) — one SPI sensor.
  Pins 1-4 = signals, pins 5-8 = power and ground.
  See <board-id> netlist for full pin assignments.
*/
```

## Analysis Document Structure

**File:** `<design-code>-ANALYSIS.md`

### Sections
1. **Overview** — what the PCB does, key ICs, design status
2. **Component Summary** — BOM by category (microcontroller, analog, connectors, passives)
3. **Connector Signal Maps** — one subsection per external connector with pin table
4. **Power Distribution Network** — rails, buck converters, decoupling strategy
5. **Key Signal Connections** — MCU pins, clock routes, cross-domain paths
6. **Layout & Assembly Notes** — EMI filtering, multi-layer grounding, jumper config

### Example: connector table (invented)
| Signal | Net | J_EX pin | Series resistor |
|--------|-----|----------|-----------------|
| Chip select | EX_CS_N | 1 | R1 |
| Clock | EX_SCK | 2 | R3 |

## Design Attributes for `part def`

When updating an existing hardware part, add:

```sysml
attribute designRevisionCode : String = "<board-id>";
attribute designStatus : String = "under-design";  // or "proven-design", "COTS"
attribute eagleVersion : String = "<version>";
attribute designDate : String = "<date>";
```

These allow:
- **Traceability** — model ↔ EAGLE design version
- **Maturity tracking** — under-design can change; COTS is locked
- **Audit trail** — when netlist was last updated

## Cross-Referencing

In SysML files, use **doc comments** to link:

```sysml
doc /*
  Real PCB design (under design): <board-id> (EAGLE <version>, <date>)
  - U1: microcontroller
  - U2: temperature sensor
  - SPI sensor interface via J_EX (8-pin connector)
  
  See hardware/<board-id>-ANALYSIS.md for netlist details and signal mapping.
*/
```

In analysis docs, reference SysML:

```markdown
**SysML Integration:** `ExampleSystem::ExampleMcuHat` in `mcu-hat.sysml`
- Port definitions tied to the connectors below
- Signal items defined in `signals-<board-id>.sysml`
```

## When to Create Separate Versions

If the design has multiple significant revisions (rev A, rev B), consider:

1. **Same signals file, versioned EAGLE files:**
   ```
   hardware/<board-id>-revA.{pl,scr}
   hardware/<board-id>-revB.{pl,scr}
   sysml-models/.../signals-<board-id>.sysml  (references all revisions)
   ```

2. **Or, separate signals files per version** (if connectors changed):
   ```
   sysml-models/.../signals-<board-id>-revA.sysml
   sysml-models/.../signals-<board-id>-revB.sysml
   config.yaml: (selects active version)
   ```

**Recommendation:** Use version 1 (separate EAGLE, unified signals) unless connectors fundamentally changed.
