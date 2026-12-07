---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Barycentric DeepONet for Regression with Functional Predictors and Metric-Space-Valued Functional Responses"
description: "The paper addresses regression from functional predictors to metric-space-valued functional responses, such as distribution-valued fields, networks, and symmetric positive-definite matrix trajectories. It introduces Barycentric DeepONet (BDON), which combines predictor and query encoders to produce weights over a shared dictionary of complete response trajectories, and outputs the weighted Fréchet mean so predictions lie in the response space without post-hoc projection. The authors prove continuity of predicted trajectories and uniform universal approximation of continuous regression operators, and bound approximation errors in terms of the maximum distance from a target trajectory to its nearest dictionary element, with almost-sure convergence as dictionaries grow. In simulations and on aerosol size distribution forecasting and output-voltage covariance prediction, BDON yields lower prediction error than query-concatenated end-to-end metric regression (E2M) with shared dictionaries and decoders."
resource: "https://arxiv.org/abs/2612.07111"
tags:
  - "functional data analysis"
  - "regression"
  - "neural-networks"
  - "neural-operators"
  - "forecasting"
  - "probabilistic-modeling"
  - "time-series"
timestamp: "2026-12-07T04:24:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Wenhao Yuan"
  - literal: "Yin Xia"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07111"
paper_source: "arxiv"
architectures:
  - "DeepONet"
concepts:
  - name: "barycentric-deeponet"
    description: "A DeepONet variant that predicts responses as weighted Fréchet means over a shared dictionary of response trajectories, keeping outputs within a metric response space."
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:24:47Z"
created_at: "2026-12-07T04:24:47Z"
---

# Barycentric DeepONet for Regression with Functional Predictors and Metric-Space-Valued Functional Responses

**Authors**: Wenhao Yuan, Yin Xia
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07111](https://arxiv.org/abs/2612.07111)

## Summary

The paper addresses regression from functional predictors to metric-space-valued functional responses, such as distribution-valued fields, networks, and symmetric positive-definite matrix trajectories. It introduces Barycentric DeepONet (BDON), which combines predictor and query encoders to produce weights over a shared dictionary of complete response trajectories, and outputs the weighted Fréchet mean so predictions lie in the response space without post-hoc projection. The authors prove continuity of predicted trajectories and uniform universal approximation of continuous regression operators, and bound approximation errors in terms of the maximum distance from a target trajectory to its nearest dictionary element, with almost-sure convergence as dictionaries grow. In simulations and on aerosol size distribution forecasting and output-voltage covariance prediction, BDON yields lower prediction error than query-concatenated end-to-end metric regression (E2M) with shared dictionaries and decoders.

## Key Contributions

- Introduces Barycentric DeepONet, which outputs weighted Fréchet means over a shared dictionary of response trajectories so predictions stay in non-Euclidean response spaces without projection.
- Establishes continuity of predicted trajectories and uniform universal approximation of continuous regression operators under suitable conditions.
- Bounds uniform and integrated squared prediction errors for fixed dictionaries via the maximum distance to the nearest dictionary trajectory, and shows almost-sure arbitrarily small approximation error as independently sampled dictionaries grow.
- Reports lower mean prediction error than E2M with shared dictionaries and decoders on distribution-valued and positive-definite-covariance trajectory simulations.

## Key Concepts

- [[barycentric-deeponet]]: A DeepONet variant that predicts responses as weighted Fréchet means over a shared dictionary of response trajectories, keeping outputs within a metric response space.

## Archivist Review

Approval required a reusable forecasting mechanism that is central to the paper's contribution and distinct enough for its own note. Barycentric DeepONet meets this bar as a new operator-learning architecture for metric-valued functional responses. The three open questions are paper-specific theoretical extensions (Hadamard-geometry barycenters, dictionary selection, finite-sample error decomposition) that do not expose the time-series bottlenecks the vault prioritizes, so none were approved. No datasets were named as standalone critical benchmarks.

### Approved Concepts
- Barycentric DeepONet: The paper's central architectural contribution, enabling non-Euclidean functional response prediction without post-hoc projection.

### Rejected Candidates
- [open_question] Barycentric decoding beyond Hadamard spaces (`differentiable-barycenter-non-hadamard-geometry`) - not_reusable: The question is specific to barycenter differentiability in non-Hadamard metric spaces and does not address a time-series bottleneck that recurs beyond this paper.
- [open_question] Adaptive dictionary selection for trajectories (`adaptive-dictionary-selection-reconstruction-cost`) - low_impact: Adaptive dictionary selection is a paper-specific future direction for this architecture and is not a substantial unresolved forecasting bottleneck.
- [open_question] Finite-sample and optimization error decomposition (`finite-data-optimization-error-decomposition`) - generic: Extending error decomposition to finite data and optimization error is generic learning-theory future work rather than a specific unresolved mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2612.07111)
- [PDF](https://arxiv.org/pdf/2612.07111)

