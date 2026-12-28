# Decomposition worked examples

Loaded on demand from [sysml-decomposition](../SKILL.md). The firmware and its numbers are invented for illustration.

## Step 5 detail: refactor monolithic attributes

Move stage-specific attributes from container to respective nested part defs.

**Before:**
```sysml
part def VibrationMonitorFirmware {
  attribute sampleRateHz : FrequencyValue = 8000 [SI::Hz];
  attribute windowSamples : Integer = 512;
  attribute warnRmsG : Real = 0.8;
  // ... many more attributes
}
```

**After:**
```sysml
part def SensorAcquisitionStage {
  attribute sampleRateHz : FrequencyValue = 8000 [SI::Hz];
}
part def FeatureExtractionStage {
  attribute windowSamples : Integer = 512;
}
part def HealthClassificationStage {
  attribute warnRmsG : Real = 0.8;
}
part def VibrationMonitorFirmware {
  // Container-level only
  attribute systemLatencyTargetMs : Integer = 100;
  // ... nested stages
}
```

**Rationale:** Clearer separation of concerns; easier to reason about stage-specific vs. system-level parameters.

## Example: VibrationMonitorFirmware decomposition

**Before:** Monolithic part with 60+ lines of doc covering 4 stages at once.

**After:**
```
VibrationMonitorFirmware (container)
├── SensorAcquisitionStage (input: 3-axis accelerometer; output: SampleWindowPort ×3)
├── FeatureExtractionStage (input: SampleWindowPort ×3; output: FeaturePort ×3)
├── HealthClassificationStage (input: FeaturePort ×3; output: HealthStatePort)
└── ReportingStage (input: HealthStatePort + FeaturePort ×3; output: status message)
```

Each stage is now **discoverable, reusable, and traceable**.

# Worked example: signal-processing pipeline

## When to use it

Use it to model **multi-stage signal processing architectures** in SysML v2 where:

- **Acquisition tasks** read hardware (ADC, sensors, serial buses)
- **Processing stages** (filtering, windowing, feature extraction, classification) transform data
- **Synchronization points** exist (e.g., classification waits for all 3 axes)
- **Latency budget** matters (end-to-end timing from input to output)
- **Task lifecycle** includes states (idle, armed, processing, paused, error)
- **Behavior flows** document per-sample vs. per-window processing

**Example:** A pump vibration monitor:
- 3 accelerometer axes sampled @ 8 kSa/s each
- 512-sample windows (64 ms), one feature set per window (15.625 per second)
- RMS, peak and crest factor per axis
- Classification waits for all 3 axes, then a status message goes out

## Quick Pattern: 7 Steps

1. **Define task state machine** (idle → armed → processing → paused → error)
2. **Create typed inter-stage ports** (SampleWindowPort, FeaturePort, HealthStatePort)
3. **Define nested part defs** (acquisition, feature, classification, reporting stages)
4. **Nest instances + connect** (stage1 → stage2 → stage3 data flows)
5. **Document synchronization** (e.g., "classification waits for all 3 axes")
6. **Verify latency budget** (sum per-stage latencies < target)
7. **Add behavior flow doc** (per-window processing activity pseudocode)

## Architecture Pattern

```
Container (top-level)
├── SensorAcquisitionStage (3 axes, DMA)
│   └── Output: SampleWindowPort (512 samples per axis)
├── FeatureExtractionStage (RMS, peak, crest factor)
│   └── Output: FeaturePort per axis
├── HealthClassificationStage (waits for all 3 axes)
│   └── Output: HealthStatePort (state, worst axis, timestamp)
└── ReportingStage (packages the status message)
    └── Output: SoftwareDataOutPort
```

## Step 1: Define Task State Machine

Model the processing task lifecycle: `idle` → `armed` → `processing` → `paused`/`error` → recovery.

## Step 2: Define Typed Inter-Stage Ports

Create port defs for data flowing between stages (avoid generic `SoftwareDataPort` for cross-stage flow):

- `SampleWindowPort`: window of raw samples
- `FeaturePort`: rms, peak, crestFactor
- `HealthStatePort`: state, worstAxis, timestamp

**Rationale:** Typed ports enable traceability ("Who consumes the features?") and type-safe connections.

## Step 3: Define Processing Stage Part Defs

For each stage, create a part def with:
- **doc**: role, hardware resources, execution model (rates, latency)
- **attributes**: stage-specific parameters (rates, window size, thresholds)
- **ports**: input/output using typed port defs

## Step 4: Create Top-Level Container with Nested Stages

Nest all stages and connect them with explicit data flows.

```sysml
part def Pipeline {
  part stage1 : AcquisitionStage;
  part stage2 : FeatureStage;
  part stage3 : ClassificationStage;

  connection link12 : SoftwareDataFlow {
    end port source ::> stage1.output;
    end port sink ::> stage2.input;
  }
  // ... repeat for other connections
}
```

**Rationale:** Explicit nesting + connections enable end-to-end traceability and latency verification.

## Step 5: Document Synchronization Points

```sysml
attribute synchronizationMode : String = "wait_all_axes";
attribute maxWaitTimeMs : Integer = 5;
```

**Rationale:** Explicit sync docs enable race condition and deadlock checks.

## Step 6: Verify Latency Budget

```sysml
attribute windowFillMs : Integer = 64;          // 512 samples at 8 kSa/s
attribute featureLatencyMs : Integer = 6;
attribute classificationLatencyMs : Integer = 2;
attribute reportLatencyMs : Integer = 3;
attribute totalLatencyMs : Integer = 75;        // < 100 ms target
```

## Step 7: Add Behavior Flow Documentation

Document per-window processing activity in interconnection markdown (not in SysML).

```
Per window (every 64 ms):
  1. DMA complete → swap sample buffers
  2. Remove mean per axis
  3. Compute RMS, peak, crest factor per axis
  4. When all 3 axes are done: classify health state
  5. Send status message
```

**Rationale:** Behavior flow (separate from structure) clarifies parallelism and synchronization.

## Validation Checklist

- [ ] Task state machine defined with all transitions
- [ ] Typed ports created (not generic `SoftwareDataPort`)
- [ ] Each stage part def has role, attributes, input/output ports
- [ ] Container nests all stages with explicit connections
- [ ] Synchronization and latency documented per stage
- [ ] SysML MCP validation: 0 errors
- [ ] Traceability test: "Who consumes stage N output?" → returns consumers

## References

Full code templates: [sysml-signal-processing-template.md](sysml-signal-processing-template.md).

**Next steps:**
1. Use **[sysml-behaviour-generator](../../sysml-behaviour-generator/SKILL.md)** for activity diagrams
2. Use **[sysml-connections](../../sysml-connections/SKILL.md)** to verify inter-stage data flows
