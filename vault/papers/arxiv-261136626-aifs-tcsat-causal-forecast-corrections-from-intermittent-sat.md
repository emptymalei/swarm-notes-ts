---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "AIFS--TCSAT: Causal Forecast Corrections from Intermittent Satellite Observations"
description: "Tropical-cyclone intensity forecasts can be improved by assimilating satellite observations such as GEO, PMW, SAR, and operational fixes, but these arrive at different times and retrospective use can leak information unavailable at issue time. The authors propose AIFS-TCSAT, an event-driven extension of the AIFS-TC intensity correction that issues an initial forecast from currently available information and then emits immutable revisions as each observation arrives. This design enforces a causal availability constraint during evaluation. In a storm-disjoint retrospective test on 30 North Atlantic and eastern North Pacific cyclones from 2023, the full multimodal correction lowers storm-balanced wind MAE by 6.3% relative to the AIFS-TC baseline and 5.2% relative to fix-only correction."
resource: "https://arxiv.org/abs/2611.36626"
tags:
  - "tropical-cyclones"
  - "weather-forecasting"
  - "causal-inference"
  - "real-time-modeling"
  - "remote-sensing"
  - "operational-forecasting"
  - "forecast-reconciliation"
timestamp: "2026-11-30T04:17:26Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Pritthijit Nath"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36626"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "modality-attribution-nonrandom-sensing"
    description: "How to causally attribute forecast improvements to individual asynchronous observation modalities (e.g., geostationary imagery, passive microwave, SAR winds, operational fixes) when sensor availability is non-random and modalities are trained jointly. Modality-removal retraining and controlled sampling designs are needed to separate each modality's contribution from confounding by observing-system coverage."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T04:17:26Z"
created_at: "2026-11-30T04:17:26Z"
---

# AIFS--TCSAT: Causal Forecast Corrections from Intermittent Satellite Observations

**Authors**: Pritthijit Nath
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36626](https://arxiv.org/abs/2611.36626)

## Summary

Tropical-cyclone intensity forecasts can be improved by assimilating satellite observations such as GEO, PMW, SAR, and operational fixes, but these arrive at different times and retrospective use can leak information unavailable at issue time. The authors propose AIFS-TCSAT, an event-driven extension of the AIFS-TC intensity correction that issues an initial forecast from currently available information and then emits immutable revisions as each observation arrives. This design enforces a causal availability constraint during evaluation. In a storm-disjoint retrospective test on 30 North Atlantic and eastern North Pacific cyclones from 2023, the full multimodal correction lowers storm-balanced wind MAE by 6.3% relative to the AIFS-TC baseline and 5.2% relative to fix-only correction.

## Key Contributions

- Event-driven AIFS-TCSAT framework that issues immutable forecast revisions as GEO, PMW, SAR, and operational-fix observations arrive, preserving causal availability at issue time
- Multimodal satellite correction that reduces storm-balanced wind MAE by 6.3% relative to the AIFS-TC baseline on 30 storm-disjoint 2023 North Atlantic and eastern North Pacific cyclones
- Demonstrates a 5.2% wind MAE reduction over fix-only correction, showing added value from non-fix satellite observations

## Open Questions & Future Work

- [[modality-attribution-nonrandom-sensing]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. The single open question on attributing gains across non-randomly available sensor modalities was approved because it names a general causal-attribution bottleneck for multimodal, asynchronous sensing that extends beyond this paper. The timestamp-replay question was rejected because it overlaps with existing real-time and retrospective evaluation questions and is mainly a data-engineering limitation.

### Approved Open Questions
- Attributing Gains Across Intermittent Sensor Modalities: Without attribution, claims about which observing system drives forecast gains cannot be made, limiting guidance on which sensors to invest in for event-driven forecast correction.

### Rejected Candidates
- [open_question] Measured Data Availability Timestamps for Replay (`measured-data-availability-timestamps`) - duplicate_existing: It largely overlaps with existing real-time versus retrospective and information-timing questions in the vault and is mostly a data-recording limitation specific to this paper's replay setup.

## Links

- [Abstract](https://arxiv.org/abs/2611.36626)
- [PDF](https://arxiv.org/pdf/2611.36626)

