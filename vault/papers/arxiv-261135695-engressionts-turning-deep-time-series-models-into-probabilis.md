---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "EngressionTS: Turning Deep Time Series Models into Probabilistic Forecasters"
description: "Deep time series forecasting models often produce only point predictions and do not naturally quantify predictive uncertainty. Existing probabilistic approaches rely on parametric likelihoods, quantile regression, or post-hoc conformal calibration, each with drawbacks such as distributional misspecification or an extra calibration stage. The paper introduces EngressionTS, a framework that integrates engression, a distributional learning method, with standard deep time series architectures so that they directly output probabilistic intervals. Engression is formulated as a model-intrinsic yet architecture-agnostic approach, and the engression-augmented models are compared against established probabilistic techniques on three standard multivariate benchmarks. A plug-and-play Python package is also released to support training and inference."
resource: "https://arxiv.org/abs/2611.35695"
tags:
  - "time-series-forecasting"
  - "probabilistic-forecasting"
  - "uncertainty-quantification"
  - "deep-learning"
  - "conformal-prediction"
  - "multivariate-time-series"
  - "quantile-forecasting"
  - "model-agnostic"
timestamp: "2026-11-30T04:23:14Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Anusha Tomar"
  - literal: "Rajdeep Pathak"
  - literal: "Tanujit Chakraborty"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35695"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "engression"
    description: "A distributional learning method that trains a generative model to produce samples from the conditional predictive distribution using an energy-score-style objective, here used to make deep TS models probabilistic."
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:23:14Z"
created_at: "2026-11-30T04:23:14Z"
---

# EngressionTS: Turning Deep Time Series Models into Probabilistic Forecasters

**Authors**: Anusha Tomar, Rajdeep Pathak, Tanujit Chakraborty
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35695](https://arxiv.org/abs/2611.35695)

## Summary

Deep time series forecasting models often produce only point predictions and do not naturally quantify predictive uncertainty. Existing probabilistic approaches rely on parametric likelihoods, quantile regression, or post-hoc conformal calibration, each with drawbacks such as distributional misspecification or an extra calibration stage. The paper introduces EngressionTS, a framework that integrates engression, a distributional learning method, with standard deep time series architectures so that they directly output probabilistic intervals. Engression is formulated as a model-intrinsic yet architecture-agnostic approach, and the engression-augmented models are compared against established probabilistic techniques on three standard multivariate benchmarks. A plug-and-play Python package is also released to support training and inference.

## Key Contributions

- Introduces EngressionTS, an architecture-agnostic framework that adds engression-based distributional learning to deep time series models without a separate calibration stage.
- Enables standard deep forecasting models to directly output probabilistic prediction intervals rather than only point forecasts.
- Empirically benchmarks engression-augmented models against parametric, quantile-based, and conformal probabilistic baselines on three standard multivariate forecasting benchmarks.
- Releases an open-source Python package supporting plug-and-play training and inference of probabilistic deep forecasters.

## Key Concepts

- [[engression]]: A distributional learning method that trains a generative model to produce samples from the conditional predictive distribution using an energy-score-style objective, here used to make deep TS models probabilistic.

## Archivist Review

Approved only engression, the one candidate that is central to the paper's contribution, distinct from generic probabilistic forecasting vocabulary, and likely to recur as a distributional learning mechanism. Rejected the generic umbrella term probabilistic forecasting, and no open questions or named datasets met the reusability bar. The paper's three benchmarks were not named in the candidate set, so no dataset notes were created.

### Approved Concepts
- Engression: The paper's core contribution is integrating engression with deep TS architectures to obtain intrinsic probabilistic outputs without post-hoc calibration.

### Rejected Candidates
- [concept] Probabilistic Forecasting (`probabilistic-forecasting`) - generic: Umbrella term that is too broad to justify a distinct standalone concept note and is already covered by existing vault tags.

## Links

- [Abstract](https://arxiv.org/abs/2611.35695)
- [PDF](https://arxiv.org/pdf/2611.35695)

