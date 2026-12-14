---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "PoSE: Complementary Predictive and Structural Energies for Time Series Anomaly Detection"
description: "The paper observes that when a persistent anomaly enters a forecaster's input context, the forecast can adapt to follow it, which shrinks the prediction error normally used for anomaly detection. The authors introduce Point and Shape Evidence (PoSE), a source-fitted detector that combines predictive energy with deviations in multiscale window statistics. They characterize how much predictive energy can survive bounded forecast adaptation and identify a structural component that forecast changes cannot cancel. Evaluated with three frozen forecasting foundation models, PoSE raises PR-VUS on TSB-AD-U from 0.29-0.30 to 0.38-0.39 and average precision on EasyTSAD from 0.18-0.20 to about 0.34 relative to plain forecast error, and with Chronos-2 it beats a forecaster-free structural baseline by 0.062 AP on EasyTSAD. Multivariate results are mixed and the method requires a clean target history for normalization."
resource: "https://arxiv.org/abs/2612.18552"
tags:
  - "time-series-anomaly-detection"
  - "forecasting"
  - "foundation-models"
  - "anomaly-detection"
  - "multivariate-time-series"
timestamp: "2026-12-14T04:21:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Manikandan Ravikiran"
  - literal: "Aditi Gautam"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18552"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "label-free-normalization-for-anomaly-scoring"
    description: "Detectors that rely on a fixed, clean target reference for channel-wise normalization lose substantial accuracy when that reference is replaced by rolling, past-only normalization, and they cannot be deployed where no representative normal history is available. An open question is how to normalize scores or inputs in a way that is robust to contaminated or unavailable reference histories while remaining causal and without degrading detection quality."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:21:41Z"
created_at: "2026-12-14T04:21:41Z"
---

# PoSE: Complementary Predictive and Structural Energies for Time Series Anomaly Detection

**Authors**: Manikandan Ravikiran, Aditi Gautam
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18552](https://arxiv.org/abs/2612.18552)

## Summary

The paper observes that when a persistent anomaly enters a forecaster's input context, the forecast can adapt to follow it, which shrinks the prediction error normally used for anomaly detection. The authors introduce Point and Shape Evidence (PoSE), a source-fitted detector that combines predictive energy with deviations in multiscale window statistics. They characterize how much predictive energy can survive bounded forecast adaptation and identify a structural component that forecast changes cannot cancel. Evaluated with three frozen forecasting foundation models, PoSE raises PR-VUS on TSB-AD-U from 0.29-0.30 to 0.38-0.39 and average precision on EasyTSAD from 0.18-0.20 to about 0.34 relative to plain forecast error, and with Chronos-2 it beats a forecaster-free structural baseline by 0.062 AP on EasyTSAD. Multivariate results are mixed and the method requires a clean target history for normalization.

## Key Contributions

- PoSE combines predictive energy with multiscale window-statistic deviations for time series anomaly detection using frozen forecasting foundation models.
- Raises PR-VUS on TSB-AD-U from 0.29-0.30 to 0.38-0.39 relative to plain forecast error across three frozen forecasters.
- Raises average precision on EasyTSAD from 0.18-0.20 to approximately 0.34 and improves over a forecaster-free structural baseline by 0.062 AP with Chronos-2.
- Provides a characterization of how much predictive energy survives bounded forecast adaptation and identifies a structural component that forecast changes cannot cancel.
- Reports that multivariate results are mixed and that PoSE requires a clean target history for normalization.

## Limitations

Multivariate results are mixed and PoSE requires a clean target history for normalization.

## Open Questions & Future Work

- [[label-free-normalization-for-anomaly-scoring]]

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved or rejected. The single open question was approved because it names a substantive deployment bottleneck (dependence on clean reference histories for normalization) that extends beyond this paper's method. It does not duplicate existing vault open questions, which address different normalization or evaluation issues.

### Approved Open Questions
- Normalization Without Clean References: Many deployed monitoring settings lack a verified anomaly-free reference, so reliance on one limits practical use of source-fitted detectors; the reported accuracy drop under rolling normalization shows the dependency is not incidental.

## Links

- [Abstract](https://arxiv.org/abs/2612.18552)
- [PDF](https://arxiv.org/pdf/2612.18552)

