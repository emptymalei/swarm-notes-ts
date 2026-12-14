---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Recovering Variable-Level Sensitivities in Controlled Koopman Models"
description: "The paper constructs a bilinear Koopman predictor for controlled dynamical systems in which each measured variable at each time lag is lifted through its own block of random features, with all subsequent stages linear. This structure yields closed-form readouts of variable-to-output sensitivities, actuator sensitivities, and actuator-state mixed terms directly from trained weights, without backpropagation or finite differencing. The authors prove that deletion cost is estimable at the prediction rate, that the structured-ridge sup-norm rate for signed sensitivities is strictly better than the L2 prediction rate, and that on block-additive Hölder classes derivative recovery at the prediction rate is impossible. Empirically, the structured-ridge estimator shows faster deletion-cost error decay than sensitivity error across ten runs, and the closed-form actuator sensitivities beat an EDMDc baseline on a reactor with analytic Jacobians and on the Tennessee Eastman process."
resource: "https://arxiv.org/abs/2612.17788"
tags:
  - "dynamical-systems"
  - "data-driven-control"
  - "sensitivity-analysis"
  - "control-systems"
  - "model-interpretability"
  - "nonlinear-systems"
  - "statistical-modeling"
  - "model-evaluation"
timestamp: "2026-12-14T04:26:49Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Amirhossein Ravari"
  - literal: "Yuchen Hou"
  - literal: "Mohsen Imani"
  - literal: "Seyede Fatemeh Ghoreishi"
  - literal: "Nathaniel D. Bastian"
  - literal: "Tian Lan"
  - literal: "Mahdi Imani"
issued:
  date-parts:
    - [2026, 12, 10]

# Domain-specific custom fields
paper_id: "2612.17788"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  - name: "Tennessee Eastman process"
    description: "Chemical process benchmark used to evaluate whether the trained Koopman model's closed-form actuator sensitivities have lower error than an EDMDc baseline in every repeated run; a reusable process-monitoring testbed central to the evaluation claims."
open_questions:
  - name: "recovery-guarantees-trained-low-rank-models"
    description: "Extending sensitivity-recovery rates from the convex structured-ridge surrogate to the trained low-rank factorization, including rank, optimization, and approximation error terms, remains unresolved; recovery by the trained low-rank model is currently supported only by empirical evidence rather than a proven rate."
  - name: "sensitivity-estimation-under-dependent-inputs"
    description: "Characterizing and removing dependence-induced leakage in derivative estimates for additive or block-structured models under general dependent covariates, beyond the special Gaussian-pair and independent cases, is unresolved."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:26:49Z"
created_at: "2026-12-14T04:26:49Z"
---

# Recovering Variable-Level Sensitivities in Controlled Koopman Models

**Authors**: Amirhossein Ravari, Yuchen Hou, Mohsen Imani, Seyede Fatemeh Ghoreishi, Nathaniel D. Bastian, Tian Lan, Mahdi Imani
**Date**: 2026-12-10
**Paper ID**: [arxiv:2612.17788](https://arxiv.org/abs/2612.17788)

## Summary

The paper constructs a bilinear Koopman predictor for controlled dynamical systems in which each measured variable at each time lag is lifted through its own block of random features, with all subsequent stages linear. This structure yields closed-form readouts of variable-to-output sensitivities, actuator sensitivities, and actuator-state mixed terms directly from trained weights, without backpropagation or finite differencing. The authors prove that deletion cost is estimable at the prediction rate, that the structured-ridge sup-norm rate for signed sensitivities is strictly better than the L2 prediction rate, and that on block-additive Hölder classes derivative recovery at the prediction rate is impossible. Empirically, the structured-ridge estimator shows faster deletion-cost error decay than sensitivity error across ten runs, and the closed-form actuator sensitivities beat an EDMDc baseline on a reactor with analytic Jacobians and on the Tennessee Eastman process.

## Key Contributions

- Bilinear Koopman predictor with per-variable, per-lag random feature lifting that yields closed-form variable and actuator sensitivities from trained weights
- Theoretical result that deletion cost is estimable at the prediction rate while signed sensitivity sup-norm rates have a strictly smaller exponent than L2 prediction bounds
- Lower bound showing no estimator recovers the derivative at the prediction rate on block-additive Hölder classes
- Empirical finding that closed-form actuator sensitivities have lower error than EDMDc on a reactor with analytic Jacobians and on the Tennessee Eastman process in every repeated run

## Open Questions & Future Work

- [[recovery-guarantees-trained-low-rank-models]]
- [[sensitivity-estimation-under-dependent-inputs]]

## Archivist Review

No concept candidates were supplied, so none could be approved. Open questions were approved only where they name a substantive theory-practice gap (trained nonconvex low-rank models) and a dependence-induced bias in derivative estimation that extend beyond this paper. The Tennessee Eastman process was approved as the single named dataset central to the evaluation claims, and the dataset count stayed well under the cap.

### Approved Open Questions
- Recovery Guarantees for Trained Low-Rank Models: Practitioners deploy the nonconvex low-rank model, so a guarantee for that object would connect theory to attribution results actually used in practice.
- Sensitivity Estimation Under Dependent Inputs: Closed-loop plant records have strongly correlated variables, so whether sensitivities are sound under dependence determines whether attribution is trustworthy in process monitoring.

## Datasets

- [[Tennessee Eastman process]]

## Links

- [Abstract](https://arxiv.org/abs/2612.17788)
- [PDF](https://arxiv.org/pdf/2612.17788)

