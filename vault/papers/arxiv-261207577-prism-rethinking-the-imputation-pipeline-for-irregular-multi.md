---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "PRISM: Rethinking the Imputation Pipeline for Irregular Multivariate Time Series Forecasting"
description: "PRISM addresses forecasting on irregular multivariate time series, where observations are non-uniformly spaced and variables are frequently missing, by moving imputation from value space into latent space. It uses a Temporal Point Process-based Missingness Sampler with learnable cross-variable conditional intensity functions to generate training views that better reflect structured real-world missingness than random MCAR masks. A Multi-Scale Latent-State Imputer then aggregates irregular evidence across temporal scales via locality-aware cross-attention with adaptive gating and outputs regular-grid latent states directly, avoiding the decode-then-re-encode bottleneck. Dual-view consistency and temporal coherence constraints regularize these latents, and experiments on four real-world datasets report consistent improvements in downstream forecasting over the evaluated imputation baselines."
resource: "https://arxiv.org/abs/2612.07577"
tags:
  - "time-series-forecasting"
  - "irregular-time-series"
  - "imputation"
  - "latent-state-modeling"
  - "temporal-modeling"
  - "multivariate-time-series"
  - "missing-data"
  - "attention-mechanism"
  - "uncertainty-aware"
timestamp: "2026-12-07T04:21:55Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Longjun Qian"
  - literal: "Yulong Wang"
  - literal: "Danda Pani Paudel"
  - literal: "Kai Wang"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07577"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:21:55Z"
created_at: "2026-12-07T04:21:55Z"
---

# PRISM: Rethinking the Imputation Pipeline for Irregular Multivariate Time Series Forecasting

**Authors**: Longjun Qian, Yulong Wang, Danda Pani Paudel, Kai Wang
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07577](https://arxiv.org/abs/2612.07577)

## Summary

PRISM addresses forecasting on irregular multivariate time series, where observations are non-uniformly spaced and variables are frequently missing, by moving imputation from value space into latent space. It uses a Temporal Point Process-based Missingness Sampler with learnable cross-variable conditional intensity functions to generate training views that better reflect structured real-world missingness than random MCAR masks. A Multi-Scale Latent-State Imputer then aggregates irregular evidence across temporal scales via locality-aware cross-attention with adaptive gating and outputs regular-grid latent states directly, avoiding the decode-then-re-encode bottleneck. Dual-view consistency and temporal coherence constraints regularize these latents, and experiments on four real-world datasets report consistent improvements in downstream forecasting over the evaluated imputation baselines.

## Key Contributions

- Temporal Point Process-based Missingness Sampler that models each irregular observation as an event with learnable cross-variable conditional intensities to generate structured masking views instead of random MCAR masks
- Multi-Scale Latent-State Imputer using locality-aware cross-attention with adaptive gating that directly outputs regular-grid latent states, bypassing the value-space decode-then-re-encode bottleneck
- Dual-view consistency and temporal coherence regularizers on latent representations to improve robustness
- Consistent downstream forecasting gains over evaluated imputation methods across four real-world irregular multivariate time series datasets

## Archivist Review

No concept or dataset candidates were supplied in the analysis, so none could be approved. Both open-question candidates were checked against the vault: the training-mask question overlaps existing irregular-sampling and missingness augmentation questions, and the calibration question overlaps existing uncertainty-calibration questions and mainly asks for stratified evaluation rather than a substantial unresolved bottleneck. The standard applied was to approve only substantial, reusable bottlenecks that are not already covered by vault entries.

### Rejected Candidates
- [open_question] Observation-process-aware training masks (`observation-process-distribution-shift`) - duplicate_existing: Substantially overlaps existing vault questions on irregular time series augmentation robustness and leveraging informative missingness over time.
- [open_question] Calibrated uncertainty under observation sparsity (`uncertainty-calibration-under-sparsity`) - low_impact: Largely a request for stratified empirical calibration checks on one imputer, overlapping existing calibration-driver and uncertainty-calibration questions rather than posing a distinct unresolved bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.07577)
- [PDF](https://arxiv.org/pdf/2612.07577)

