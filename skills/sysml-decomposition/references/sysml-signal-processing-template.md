---
title: Signal Processing Pipeline - Template Code
description: Full SysML code templates for thread state machines, port definitions, stage part defs, and top-level container (moved from SKILL.md for token efficiency).
---

# Signal Processing Pipeline - Template Code

## Full Thread State Machine

```sysml
state def ProcessingThreadLifecycle {
  doc /* State machine for processing task */
  
  state idle;          // Not started or suspended
  state armed {        // Ready; resource initialized
    doc /* Ready to start; hardware configured */
  }
  state processing {   // Actively executing (sampling / extracting / classifying)
    doc /* Processing samples or data; main loop active */
  }
  state paused {       // Suspended (power down or wait condition)
    doc /* Thread suspended; can resume to armed state */
  }
  state error {        // Fault condition
    doc /* Error detected; logs to telemetry; requires reset */
  }
  
  // Transitions
  transition t1 (idle -> armed) {
    trigger event /* init_request */;
  }
  transition t2 (armed -> processing) {
    trigger event /* start_signal_or_interrupt */;
  }
  transition t3 (processing -> paused) {
    trigger event /* pause_or_powerdown_request */;
  }
  transition t4 (paused -> armed) {
    trigger event /* resume_request */;
  }
  transition t5 (processing -> error) {
    trigger event /* hardware_fault or timeout */;
  }
  transition t6 (error -> armed) {
    trigger event /* error_recovery */;
  }
}
```

## Full Port Definitions

```sysml
port def SampleWindowPort {
  doc /* One window of raw samples for one axis */
  out samples : Integer[512];
}

port def FeaturePort {
  doc /* Features computed from one window */
  out rms : Real;
  out peak : Real;
  out crestFactor : Real;
}

port def HealthStatePort {
  doc /* Classification result */
  out state : String;       // ok, warn, alarm
  out worstAxis : String;
  out timestamp : Integer;
}
```

## Full Acquisition Stage Part Def

```sysml
part def AcquisitionStage {
  doc /*
    Stage 1: Continuous data acquisition.
    Role: read each accelerometer axis at the specified sample rate.
    Hardware: sensor bus, DMA.
    Execution: DMA-based; continuous, non-blocking.
    Output: sample windows to the feature stage.
  */
  attribute sampleRateHz : FrequencyValue = 8000 [SI::Hz];
  attribute windowSamples : Integer = 512;
  attribute axisCount : Integer = 3;

  port x_out : SampleWindowPort;
  port y_out : SampleWindowPort;
  port z_out : SampleWindowPort;
}
```

## Full Processing Stage Part Def

```sysml
part def FeatureStage {
  doc /*
    Stage 2: Reduce each sample window to a few features.
    Execution: one pass per window.
    Output: features to the classification stage.
  */
  attribute featureCount : Integer = 3;

  port x_in : SampleWindowPort;
  port y_in : SampleWindowPort;
  port z_in : SampleWindowPort;

  port x_out : FeaturePort;
  port y_out : FeaturePort;
  port z_out : FeaturePort;
}
```

## Full Top-Level Container

```sysml
part def SignalProcessingPipeline {
  doc /*
    Top-level container orchestrating all processing stages.
    Stages: (1) Acquisition, (2) Features, (3) Classification, (4) Reporting.
    Latency budget: <100 ms from the first sample of a window to the status message.
  */

  part acquisitionStage : AcquisitionStage;
  part featureStage : FeatureStage;
  part classificationStage : ClassificationStage;
  part reportingStage : ReportingStage;

  attribute systemLatencyTargetMs : Integer = 100;

  port finalOutput : SoftwareDataOutPort;

  connection linkAcqToFeature_X : SoftwareDataFlow {
    end port source ::> acquisitionStage.x_out;
    end port sink ::> featureStage.x_in;
  }
  // ... repeat for Y and Z

  connection linkFeatureToClass_X : SoftwareDataFlow {
    end port source ::> featureStage.x_out;
    end port sink ::> classificationStage.x_in;
  }
  // ... repeat for Y and Z

  connection linkClassToReport : SoftwareDataFlow {
    end port source ::> classificationStage.output;
    end port sink ::> reportingStage.input;
  }

  connection linkReportToFinal : SoftwareDataFlow {
    end port source ::> reportingStage.output;
    end port sink ::> finalOutput;
  }
}
```

## Synchronization Point Example

```sysml
part def ClassificationStage {
  doc /*
    Synchronization: waits for the features of all three axes (X, Y, Z).
    Blocking condition: holds until all three FeaturePort outputs are ready.
  */
  attribute synchronizationMode : String = "wait_all_axes";
  attribute maxWaitTimeMs : Integer = 5;
}
```

## Latency Budget Template

```sysml
attribute windowFillMs : Integer = 64;          // 512 samples at 8 kSa/s
attribute featureLatencyMs : Integer = 6;
attribute classificationLatencyMs : Integer = 2;
attribute reportLatencyMs : Integer = 3;
attribute totalLatencyMs : Integer = 75;        // < 100 ms target
```

**Verification:** Ensure `totalLatencyMs < systemLatencyTargetMs`.
