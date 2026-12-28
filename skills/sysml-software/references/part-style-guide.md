# Software part definition style guide

## Purpose

Software part definitions (threads, state machines, services, composites) in SysML v2 deploy/behaviour packages. Define port and connection types first (**sysml-software**, Mode: Software port); Mode: Software part then produces the part defs that use them.

## Naming

- **Part defs:** PascalCase, no suffix (e.g. `LoggerThread`, `SensorThread`, `ApplicationStateMachine`, `ControlSoftware`)
- **Member parts:** camelCase (e.g. `loggerThread`, `dataStore`)
- **Ports:** camelCase (e.g. `temperatureOut`, `dataIn`, `stateCommandOut`)
- **Attributes:** camelCase (e.g. `logRateHz`, `sampleRateHz`)

See common-library-naming-detailed.md (skill `sysml-common-library`) §4, §5.

## Structure (simple part)

```
part def XxxThread {
  doc /* Role, rate, inputs/outputs. */
  attribute rateHz : FrequencyValue = N [SI::Hz];   // optional
  port outPort : XxxOutPort;
  port inPort : XxxInPort;
}
```

## Structure (composite part)

```
part def XxxSoftware {
  doc /* Aggregation of sub-components. */
  part subPart1 : SubPart1;
  part subPart2 : SubPart2;
  connection linkX : XxxFlow {
    end port source ::> subPart1.outPort;
    end port sink ::> subPart2.inPort;
  }
}
```

## Common attribute types

| Attribute | Type | Example |
|-----------|------|---------|
| Rate (Hz) | FrequencyValue | `30 [SI::Hz]`, `10000 [SI::Hz]` |
| Baud | Integer | `921600` |
| Imports | ScalarValues, ISQ, SI | For Integer, FrequencyValue |

## Doc strings

- Use `doc /* ... */` — describe role, update rate, data flow, state handling
- No semicolon after doc block

## Output location

- **Project-specific:** Part defs in project deploy or behaviour package (e.g. `deploy-<project>.sysml`)
- Define port and connection types in the same package (or use sysml-software first)

## Examples (reference)

- **LoggerThread** — log rate 1 Hz; recordOut
- **SensorThread** — sample rate 10 Hz; temperatureOut, humidityOut
- **FanControlThread** — control loop 1 Hz; temperatureIn, fanSpeedOut
- **GreenhouseSoftware** — composite: OsAndDrivers, threads, DataStore, connections
