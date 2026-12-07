---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "IRMA: Irregular Multivariate Time Series Forecasting and Classification with Transformers"
description: "IRMA tests whether a standard decoder-only Transformer, without irregularity-specific modules, can handle irregular multivariate time series purely through its input sequence. Observation tokens encode time, value, and channel, while forecast request tokens specify target channels and future times, and both forecasting and classification are jointly trained with self-supervised reconstruction of masked observation values. Across four forecasting datasets spanning healthcare, climate, and human activity, IRMA achieves 0.9% lower MSE and 7.0% lower MAE than the strongest of 23 baselines while training 1.9x and 3.0x faster. On three clinical classification tasks against 16 baselines, it is within 0.2 and 0.7 percentage points of the best AUROC and nAUPRC while training 3.4x faster."
resource: "https://arxiv.org/abs/2612.07212"
tags:
  - "irregular-time-series"
  - "multivariate-time-series"
  - "time-series-forecasting"
  - "time-series-classification"
  - "self-supervised-learning"
  - "transformer"
timestamp: "2026-12-07T04:24:07Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Clément Targe"
  - literal: "Sophie de Seigneux"
  - literal: "Christian Lovis"
  - literal: "François Fleuret"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07212"
paper_source: "arxiv"
architectures:
  - "Transformer"
concepts:
  - name: "irregular-observation-tokens"
    description: "A sequence representation that encodes each observation as a token carrying its time, value, and channel so that irregular sampling is handled directly through the input sequence."
datasets:
  []
open_questions:
  - name: "transformer-calibration-forecast-uncertainty"
    description: "The reliability of predicted value-bin distributions, including calibration and prediction-interval coverage, is not assessed for these forecasting models; only point accuracy is measured. Establishing whether such distributional outputs are well calibrated in irregular clinical and sensor settings is an open problem."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:24:07Z"
created_at: "2026-12-07T04:24:07Z"
---

# IRMA: Irregular Multivariate Time Series Forecasting and Classification with Transformers

**Authors**: Clément Targe, Sophie de Seigneux, Christian Lovis, François Fleuret
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07212](https://arxiv.org/abs/2612.07212)

## Summary

IRMA tests whether a standard decoder-only Transformer, without irregularity-specific modules, can handle irregular multivariate time series purely through its input sequence. Observation tokens encode time, value, and channel, while forecast request tokens specify target channels and future times, and both forecasting and classification are jointly trained with self-supervised reconstruction of masked observation values. Across four forecasting datasets spanning healthcare, climate, and human activity, IRMA achieves 0.9% lower MSE and 7.0% lower MAE than the strongest of 23 baselines while training 1.9x and 3.0x faster. On three clinical classification tasks against 16 baselines, it is within 0.2 and 0.7 percentage points of the best AUROC and nAUPRC while training 3.4x faster.

## Key Contributions

- Introduces IRMA, a decoder-only Transformer that handles irregular multivariate series via observation tokens (time, value, channel) and forecast request tokens, without imputation or irregularity-specific modules.
- Achieves mean MSE 0.9% lower and MAE 7.0% lower than the strongest of 23 forecasting baselines across four datasets, with 1.9x and 3.0x faster training.
- Reaches mean AUROC and nAUPRC within 0.2 and 0.7 percentage points of the strongest of 16 baselines on three clinical classification tasks, with 3.4x faster training.
- Uses joint self-supervised reconstruction of masked observation values to train both forecasting and classification tasks.

## Open Questions & Future Work

- [[transformer-calibration-forecast-uncertainty]]

## Key Concepts

- [[irregular-observation-tokens]]: A sequence representation that encodes each observation as a token carrying its time, value, and channel so that irregular sampling is handled directly through the input sequence.

## Archivist Review

The approval standard required reusable mechanisms, unresolved bottlenecks that persist beyond this paper, and named datasets central to evaluation. I approved the observation-token representation as the paper's core reusable idea and the calibration question as a distinct uncertainty bottleneck for irregular forecasting. I rejected the regular-grid generalization question as a narrower, paper-local extension and the unnamed or routine items as generic.

### Approved Concepts
- Irregular Observation Tokens: The paper's central claim is that irregularity can be handled through the input sequence rather than through imputation or specialized architectures.

### Approved Open Questions
- Calibration of Value-Bin Forecast Distributions: Calibrated uncertainty is essential before forecasts of irregular clinical measurements could inform decisions, and evaluating it is distinct from improving accuracy.

### Rejected Candidates
- [open_question] Irregular Tokenization Beyond Regular Series (`irregular-series-regular-grid-generalization`) - low_impact: Testing whether the tokenization transfers to regular series is a narrower extension of this paper's design rather than a substantial unresolved bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.07212)
- [PDF](https://arxiv.org/pdf/2612.07212)

