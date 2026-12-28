---
title: Nested Structure Modeling - Reference Examples
description: Full SysML code and decomposition examples for nested structure refactoring (moved from SKILL.md for token efficiency).
---

# Nested Structure Modeling - Reference Examples

## Full Stage Part Definition Template

```sysml
part def Stage2Processing {
  doc /*
    Stage 2: Process data from Stage 1, prepare for Stage 3.
    
    Role: Apply algorithms A, B, C to transform input.
    Execution: [Interrupt-driven / DMA-based / threaded / polled]
    Synchronization: [Waits for all inputs / Per-sample / Per-batch]
    Latency: <X µs per input
  */
  
  attribute processingRateHz : FrequencyValue = 1000.0 [SI::Hz];
  attribute algorithmCount : Integer = 3;
  
  port input1_in : PortType;        // from Stage 1
  port input2_in : PortType;
  
  port output1_out : OutputPortType; // to Stage 3
  port output2_out : OutputPortType;
}
```

## Full Top-Level Container Template

```sysml
part def PipelineContainer {
  doc /*
    Top-level processing pipeline orchestrating all stages.
    
    Data flow: [Describe the overall flow]
    Synchronization: [Global sync mechanism, if any]
    Latency budget: <X µs end-to-end
    
    Stages:
    (1) Stage1 — Role
    (2) Stage2 — Role
    (3) Stage3 — Role
  */
  
  // Nested instances
  part stage1 : Stage1Processing;
  part stage2 : Stage2Processing;
  part stage3 : Stage3Processing;
  
  // Pipeline attributes
  attribute systemLatencyTargetUs : Integer = 500;
  
  // Top-level output port
  port systemOutput : TopLevelOutputPort;
  
  // Inter-stage connections
  connection link12 : DataFlow {
    end port source ::> stage1.output;
    end port sink ::> stage2.input;
  }
  connection link23 : DataFlow {
    end port source ::> stage2.output;
    end port sink ::> stage3.input;
  }
  connection link3Out : DataFlow {
    end port source ::> stage3.output;
    end port sink ::> systemOutput;
  }
}
```

## Refactoring Example: Before and After

### Before Decomposition (Monolithic)

```sysml
part def VibrationMonitorFirmware {
  doc /*
    Firmware on a pump vibration monitor:

    Stage 1: Acquire 3 accelerometer axes at 8 kSa/s
    Stage 2: Extract RMS, peak and crest factor per 512-sample window
    Stage 3: Classify pump health from all 3 axes
    Stage 4: Send a status message

    ... 60+ lines of detailed processing description ...
  */

  // All attributes mixed together
  attribute sampleRateHz : FrequencyValue = 8000 [SI::Hz];
  attribute adcBitsPerSample : Integer = 12;
  attribute windowSamples : Integer = 512;
  attribute featureCount : Integer = 3;
  attribute warnRmsG : Real = 0.8;
  attribute alarmRmsG : Real = 1.6;
  attribute systemLatencyTargetMs : Integer = 100;
}
```

### After Decomposition (Modular)

**Step 1: Create nested part defs for each stage**

```sysml
part def SensorAcquisitionStage {
  doc /* Stage 1: DMA acquisition of 3 axes; emits one window per axis. */
  attribute sampleRateHz : FrequencyValue = 8000 [SI::Hz];
  attribute adcBitsPerSample : Integer = 12;
  attribute windowSamples : Integer = 512;

  port x_out : SampleWindowPort;
  port y_out : SampleWindowPort;
  port z_out : SampleWindowPort;
}

part def FeatureExtractionStage {
  doc /* Stage 2: RMS, peak and crest factor per window and axis. */
  attribute featureCount : Integer = 3;

  port x_in : ~SampleWindowPort;
  port y_in : ~SampleWindowPort;
  port z_in : ~SampleWindowPort;

  port x_out : FeaturePort;
  port y_out : FeaturePort;
  port z_out : FeaturePort;
}

part def HealthClassificationStage {
  doc /* Stage 3: waits for all 3 axes, then classifies ok / warn / alarm. */
  attribute warnRmsG : Real = 0.8;
  attribute alarmRmsG : Real = 1.6;

  port x_in : ~FeaturePort;
  port y_in : ~FeaturePort;
  port z_in : ~FeaturePort;

  port health_out : HealthStatePort;
}

part def ReportingStage {
  doc /* Stage 4: package health state and features into a status message. */

  port health_in : ~HealthStatePort;
  port x_features_in : ~FeaturePort;
  port y_features_in : ~FeaturePort;
  port z_features_in : ~FeaturePort;

  port status_out : SoftwareDataOutPort;
}
```

**Step 2: Create top-level container with nested instances**

```sysml
part def VibrationMonitorFirmware {
  doc /*
    Top-level vibration monitoring pipeline.
    Data flow: sample windows, features, health state, status message.
    Synchronization: classification waits for all 3 axes.
    Latency budget: <100 ms from the first sample of a window to the status message.
  */

  // Container-level attributes only
  attribute systemLatencyTargetMs : Integer = 100;

  // Nested stage instances
  part acqStage : SensorAcquisitionStage;
  part featureStage : FeatureExtractionStage;
  part classStage : HealthClassificationStage;
  part reportStage : ReportingStage;

  // Top-level output port
  port statusOut : SoftwareDataOutPort;

  // Inter-stage connections
  connection linkAcqToFeature_X : SoftwareDataFlow {
    end port source ::> acqStage.x_out;
    end port sink ::> featureStage.x_in;
  }
  connection linkAcqToFeature_Y : SoftwareDataFlow {
    end port source ::> acqStage.y_out;
    end port sink ::> featureStage.y_in;
  }
  connection linkAcqToFeature_Z : SoftwareDataFlow {
    end port source ::> acqStage.z_out;
    end port sink ::> featureStage.z_in;
  }
  connection linkFeatureToClass_X : SoftwareDataFlow {
    end port source ::> featureStage.x_out;
    end port sink ::> classStage.x_in;
  }
  connection linkFeatureToClass_Y : SoftwareDataFlow {
    end port source ::> featureStage.y_out;
    end port sink ::> classStage.y_in;
  }
  connection linkFeatureToClass_Z : SoftwareDataFlow {
    end port source ::> featureStage.z_out;
    end port sink ::> classStage.z_in;
  }
  connection linkClassToReport : SoftwareDataFlow {
    end port source ::> classStage.health_out;
    end port sink ::> reportStage.health_in;
  }
  connection linkFeatureToReport_X : SoftwareDataFlow {
    end port source ::> featureStage.x_out;
    end port sink ::> reportStage.x_features_in;
  }
  connection linkFeatureToReport_Y : SoftwareDataFlow {
    end port source ::> featureStage.y_out;
    end port sink ::> reportStage.y_features_in;
  }
  connection linkFeatureToReport_Z : SoftwareDataFlow {
    end port source ::> featureStage.z_out;
    end port sink ::> reportStage.z_features_in;
  }
  connection linkReportToOutput : SoftwareDataFlow {
    end port source ::> reportStage.status_out;
    end port sink ::> statusOut;
  }
}
```

## Traceability Verification

After decomposition, test these queries in SysML MCP:

```
// Query 1: Where is FeaturePort defined?
getDefinition(name="FeaturePort")

// Query 2: Who uses FeaturePort?
getReferences(name="FeaturePort")
→ Returns: feature, classification and reporting stages

// Query 3: What is the full part hierarchy?
getHierarchy(name="VibrationMonitorFirmware")
→ Returns: VibrationMonitorFirmware { acqStage, featureStage, classStage, reportStage }

// Query 4: What connects to HealthClassificationStage?
getReferences(name="HealthClassificationStage")
```
