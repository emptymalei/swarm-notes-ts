---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Information Content of Network Dynamics across Scales"
description: "The paper addresses the gap that network renormalization typically ignores the dynamical processes supported by networks, and proposes a pipeline combining coarse-graining with information-theoretic measures to probe multivariate systems across scales. Applied to empirical neural activity data and several models of processes on networks, coarse-grained descriptions of modular systems exhibit emergent behaviors such as causal decoupling and downward causation, indicating intrinsic scales. The authors identify a trade-off in which coarser scales yield more predictable dynamics but degrade inference of network topology from time series, and analytical calculations for Gaussian processes show coarse-graining acts as a noise filter that explains the information gain. They further compare structure-driven coarse-graining, which uses the true wiring, against dynamics-driven coarse-graining, which uses only observed time series and is more broadly applicable."
resource: "https://arxiv.org/abs/2612.18667"
tags:
  - "complex-systems"
  - "dynamics-modeling"
  - "causal-inference"
  - "information-theory"
  - "gaussian-processes"
  - "network-analysis"
  - "multi-scale"
  - "neural-networks"
  - "statistical-modeling"
  - "time-series-dynamics"
timestamp: "2026-12-14T04:20:52Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Cosimo Agostinelli"
  - literal: "Bernardo Pereira"
  - literal: "Alain Barrat"
  - literal: "Giovanni Petri"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18667"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "network-inference-resolution-limits"
    description: "How the scale or resolution at which a system is observed affects the intrinsic limitations of reconstructing its network from dynamics, given a trade-off where coarser scales improve predictability but degrade topology reconstruction."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:20:52Z"
created_at: "2026-12-14T04:20:52Z"
---

# The Information Content of Network Dynamics across Scales

**Authors**: Cosimo Agostinelli, Bernardo Pereira, Alain Barrat, Giovanni Petri
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18667](https://arxiv.org/abs/2612.18667)

## Summary

The paper addresses the gap that network renormalization typically ignores the dynamical processes supported by networks, and proposes a pipeline combining coarse-graining with information-theoretic measures to probe multivariate systems across scales. Applied to empirical neural activity data and several models of processes on networks, coarse-grained descriptions of modular systems exhibit emergent behaviors such as causal decoupling and downward causation, indicating intrinsic scales. The authors identify a trade-off in which coarser scales yield more predictable dynamics but degrade inference of network topology from time series, and analytical calculations for Gaussian processes show coarse-graining acts as a noise filter that explains the information gain. They further compare structure-driven coarse-graining, which uses the true wiring, against dynamics-driven coarse-graining, which uses only observed time series and is more broadly applicable.

## Key Contributions

- A pipeline combining network coarse-graining with information-theoretic analysis to detect emergent phenomena such as causal decoupling and downward causation across scales in modular systems
- Empirical and model-based demonstration on neural activity and network process models that coarser scales increase predictability while reducing topology reconstruction accuracy from dynamics
- Analytical Gaussian-process results showing coarse-graining functions as a noise filter that explains the observed information gain
- Comparison of structure-driven versus dynamics-driven coarse-graining, showing the latter is applicable using only observed time series

## Open Questions & Future Work

- [[network-inference-resolution-limits]]

## Archivist Review

Approval standard was strict: concepts were rejected because the paper's ideas (coarse-graining, causal decoupling, downward causation) are either paper-local framing or better served by existing vault entries such as regimes-of-scale and causal-insight. One open question was approved because it exposes a substantial, reusable bottleneck (resolution limits of dynamics-based network inference) beyond this paper. The second open question was rejected as a near-duplicate of existing latent-state and macroscopic modeling questions, and no datasets were named standalone resources.

### Approved Open Questions
- Network inference resolution limits: Network inference from dynamics is a widely encountered bottleneck where wiring is unknown, and the predictability-reconstruction trade-off suggests scale is a key factor.

### Rejected Candidates
- [open_question] Latent variables versus coarse-grained macroscopic signals (`latent-variables-vs-macroscopic-signals`) - duplicate_existing: Overlaps substantially with existing vault questions on latent dynamics and macroscopic descriptors, and is largely specific to this paper's neural-population framing.

## Links

- [Abstract](https://arxiv.org/abs/2612.18667)
- [PDF](https://arxiv.org/pdf/2612.18667)

