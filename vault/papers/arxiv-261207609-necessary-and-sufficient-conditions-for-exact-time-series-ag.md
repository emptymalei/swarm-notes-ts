---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Necessary and Sufficient Conditions for Exact Time Series Aggregation with Storage Constraints"
description: "This letter addresses the computational burden of time series aggregation (TSA) in power system optimization by extending exact TSA theory from linear problems with independent time steps to economic dispatch problems with intertemporal energy storage. The authors derive and prove necessary and sufficient conditions under which consecutive time steps can be merged without changing the optimal objective value, expressed in terms of constant power-balance and storage-transition dual variables. Notably, the conditions do not require identical sets of active constraints across the aggregated steps. Numerical examples illustrate that these conditions can reduce temporal resolution while preserving accuracy, providing a theoretical foundation for exact TSA in storage-constrained power system models."
resource: "https://arxiv.org/abs/2612.07609"
tags:
  - "time-series-aggregation"
  - "energy-management"
  - "energy-systems"
  - "optimization"
  - "stochastic-optimization"
  - "temporal-modeling"
  - "computational-efficiency"
timestamp: "2026-12-07T04:21:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sonja Wogrin"
  - literal: "Luca Santosuosso"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07609"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "ex-ante-dual-aware-block-selection"
    description: "Exact aggregation of consecutive periods in linear economic dispatch with storage holds if and only if an optimal full-model dual solution has power-balance and storage-transition multipliers that are constant within each block. Determining block boundaries that satisfy this condition without first solving the full-scale model, using only input data or cheap surrogate models, remains unresolved. Practical methods must approximate the dual information through aggregated or submodel solutions, which provides error bounds but not guaranteed exactness."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:21:22Z"
created_at: "2026-12-07T04:21:22Z"
---

# Necessary and Sufficient Conditions for Exact Time Series Aggregation with Storage Constraints

**Authors**: Sonja Wogrin, Luca Santosuosso
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07609](https://arxiv.org/abs/2612.07609)

## Summary

This letter addresses the computational burden of time series aggregation (TSA) in power system optimization by extending exact TSA theory from linear problems with independent time steps to economic dispatch problems with intertemporal energy storage. The authors derive and prove necessary and sufficient conditions under which consecutive time steps can be merged without changing the optimal objective value, expressed in terms of constant power-balance and storage-transition dual variables. Notably, the conditions do not require identical sets of active constraints across the aggregated steps. Numerical examples illustrate that these conditions can reduce temporal resolution while preserving accuracy, providing a theoretical foundation for exact TSA in storage-constrained power system models.

## Key Contributions

- Derives necessary and sufficient conditions for aggregating consecutive time steps in an economic dispatch problem with energy storage without changing the optimal objective value.
- Formulates the conditions via constant power-balance and storage-transition dual variables, removing the requirement of identical active constraint sets across aggregated steps.
- Provides numerical examples showing the conditions can reduce temporal resolution of power system optimization models without loss of accuracy.

## Open Questions & Future Work

- [[ex-ante-dual-aware-block-selection]]

## Archivist Review

The approval standard was strict: concepts must be reusable mechanisms distinct from this paper's local theorem, and none qualified since the named ideas are specific to this storage-constrained dispatch result. The open question on ex-ante dual-consistent block selection was approved because it describes an unresolved bottleneck in time series aggregation that extends beyond this paper and aligns with the vault's optimal-selection questions. No datasets were present in the candidates, so none were approved.

### Approved Open Questions
- Ex-ante dual-consistent block selection: Exactness criteria are only useful in practice if block boundaries can be identified before solving the expensive full model; closing this gap would turn the theoretical characterization into an actionable aggregation method.

## Links

- [Abstract](https://arxiv.org/abs/2612.07609)
- [PDF](https://arxiv.org/pdf/2612.07609)

