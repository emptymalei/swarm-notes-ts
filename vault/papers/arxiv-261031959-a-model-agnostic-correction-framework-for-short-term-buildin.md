---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Model-Agnostic Correction Framework for Short-Term Building Load Forecasting"
description: "This paper introduces WeL-RAC, a model-agnostic Weather-Load Retrieval-Augmented Correction framework designed to enhance short-term building load forecasting. The system addresses the reliability issues of traditional data-driven models during rare operating regimes by retrieving historical cases similar to current conditions based on recent load states and horizon-aligned weather forecasts. These retrieved trajectories are aggregated to correct the initial predictions of any base forecasting model at inference time without requiring retraining. Testing on 31 building cases across eight forecasting backbones showed improvements in nearly all scenarios, while providing a clear path for interpretability by allowing users to trace adjustments back to specific historical evidence."
resource: "https://arxiv.org/abs/2610.31959"
tags:
  - "time-series-forecasting"
  - "retrieval-augmented-forecasting"
  - "energy-forecasting"
  - "weather-forecasting"
  - "inference-time-adaptation"
  - "ultra-short-term-forecasting"
  - "model-agnostic"
  - "interpretability"
timestamp: "2026-10-26T04:37:14Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Shiqiao Zhou"
  - literal: "Huanbo Lyu"
  - literal: "Holger Schöner"
  - literal: "Zipeng Wu"
  - literal: "Jessica Deuschel"
  - literal: "Freya Wentzel"
  - literal: "IAG Wilson"
  - literal: "Shuo Wang"
issued:
  date-parts:
    - [2026, 10, 22]

# Domain-specific custom fields
paper_id: "2610.31959"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "wel-rac"
    description: "A model-agnostic correction framework that adjusts initial time-series forecasts by retrieving and aggregating historical trajectories from similar weather-load regimes."
datasets:
  []
open_questions:
  - name: "absolute-load-level-compatibility-retrieval"
    description: "Normalized similarity metrics used in retrieval often prioritize temporal shape or pattern matching over absolute magnitude alignment. There is an unresolved challenge in ensuring that retrieved historical trajectories are compatible with the absolute scale of current demand, particularly during extreme events where shape-similar neighbors may exist at significantly different power levels."
  - name: "reliability-aware-retrieval-fusion"
    description: "Standard fusion mechanisms often rely on static weights or weights optimized on historical validation data, failing to account for the real-time reliability of a specific retrieval. Research is needed into dynamic, reliability-aware fusion layers that can detect when retrieved evidence is poorly matched or inconsistent with the base prediction, allowing the system to safely fall back to the original model."
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:37:14Z"
created_at: "2026-10-26T04:37:14Z"
---

# A Model-Agnostic Correction Framework for Short-Term Building Load Forecasting

**Authors**: Shiqiao Zhou, Huanbo Lyu, Holger Schöner, Zipeng Wu, Jessica Deuschel, Freya Wentzel, IAG Wilson, Shuo Wang
**Date**: 2026-10-22
**Paper ID**: [arxiv:2610.31959](https://arxiv.org/abs/2610.31959)

## Summary

This paper introduces WeL-RAC, a model-agnostic Weather-Load Retrieval-Augmented Correction framework designed to enhance short-term building load forecasting. The system addresses the reliability issues of traditional data-driven models during rare operating regimes by retrieving historical cases similar to current conditions based on recent load states and horizon-aligned weather forecasts. These retrieved trajectories are aggregated to correct the initial predictions of any base forecasting model at inference time without requiring retraining. Testing on 31 building cases across eight forecasting backbones showed improvements in nearly all scenarios, while providing a clear path for interpretability by allowing users to trace adjustments back to specific historical evidence.

## Key Contributions

- Proposed WeL-RAC, a model-agnostic correction framework that uses historical retrieval to adjust predictions at inference time without requiring retraining of the base forecaster.
- Demonstrated a 93.7% success rate in improving base forecaster performance across 31 building cases, eight distinct backbone architectures, and multiple forecasting horizons.
- Introduced a joint retrieval mechanism that aligns recent load states with future-looking weather forecasts to identify the most relevant historical operating regimes.
- Established a method for tracing forecast adjustments back to specific historical 'evidence' cases, enhancing the interpretability of automated load predictions.

## Limitations

The framework depends on the quality of historical records; if the current regime has truly no historical precedent, the correction mechanism may be ineffective or potentially degrade performance.

## Open Questions & Future Work

- [[absolute-load-level-compatibility-retrieval]]
- [[reliability-aware-retrieval-fusion]]

## Key Concepts

- [[wel-rac]]: A model-agnostic correction framework that adjusts initial time-series forecasts by retrieving and aggregating historical trajectories from similar weather-load regimes.

## Archivist Review

I approved the WeL-RAC concept as it represents a distinct 'correction' paradigm for retrieval-augmented forecasting, separate from the more common 'generative' RAG-TS approaches. For open questions, I focused on the technical bottlenecks of scale-invariance in retrieval and the need for dynamic reliability-aware fusion, both of which are critical for moving retrieval-augmented forecasting from research to production. I rejected the weather error sensitivity question as it is a fundamental issue for any weather-dependent forecasting model and lacks a specific, novel angle for retrieval systems beyond standard sensitivity analysis.

### Approved Concepts
- WeL-RAC: It introduces a model-agnostic approach to correcting black-box forecasting models at inference time using historical evidence, effectively separating the predictive backbone from the adaptation mechanism.

### Approved Open Questions
- Absolute Scale Compatibility in Retrieval: High similarity in normalized latent spaces does not guarantee absolute compatibility, and corrections from scale-mismatched historical analogues can significantly degrade the performance of an otherwise accurate base model.
- Reliability-Aware Retrieval Fusion: Developing reliability-aware fusion is critical for the robustness of retrieval-augmented systems, preventing 'harmful corrections' where inaccurate historical analogues pull a strong initial forecast away from the ground truth.

### Rejected Candidates
- [open_question] Weather Forecast Error Sensitivity in Retrieval (`weather-forecast-error-sensitivity-retrieval`) - generic: Sensitivity to input noise/error (like NWP errors) is a general challenge for all exogenous-variable forecasting models and is not unique to the retrieval mechanism proposed.

## Links

- [Abstract](https://arxiv.org/abs/2610.31959)
- [PDF](https://arxiv.org/pdf/2610.31959)

