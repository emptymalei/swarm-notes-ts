---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Bayesian scale-mixture power-asymmetric model for quantile regression with an application to tail-risk forecasting"
description: "The paper addresses the fixed shape and exponential tails of the asymmetric Laplace distribution (ALD) used as a working likelihood in Bayesian quantile regression, which can limit density forecasts for financial losses. It proposes a power asymmetric Laplace distribution (PALD) obtained by raising the check loss to a power r>0, which nests the ALD and approaches a uniform distribution as r grows, and a power-scale mixture of ALDs (PSMALD) obtained by mixing the scale over an inverse-gamma distribution. Theoretical results include PALD distribution, quantile and moment functions, PSMALD marginal tails, and a closed-form limiting distribution, plus a misspecification analysis showing that slopes are preserved while the intercept may shift the effective quantile level. Inference uses one-dimensional quadrature to integrate out latent scales followed by No-U-Turn sampling, and simulations show good parameter recovery. On Nifty Bank, Ibovespa and Indian rupee data, PSMALD attains the highest mean log predictive density at high quantile levels and lowers 99% check loss relative to ALD."
resource: "https://arxiv.org/abs/2611.36600"
tags:
  - "quantile regression"
  - "tail risk"
  - "heavy-tailed-distributions"
  - "bayesian-inference"
  - "risk-forecasting"
  - "financial-forecasting"
  - "density-estimation"
  - "uncertainty-quantification"
  - "volatility forecasting"
timestamp: "2026-11-30T04:17:45Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Nikita Rawat"
  - literal: "Rishikesh Yadav"
  - literal: "Deepak Prajapati"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36600"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "tail-index-estimation-scale-mixture-quantile"
    description: "Whether the tail index of an inverse-gamma scale-mixture quantile likelihood can be estimated from data, possibly separately for the left and right tails, remains unresolved. Estimating it jointly would let the data select the tail behaviour and could reduce over-conservatism in calm periods. The challenge is identifying the tail exponent from finitely many observations near extreme quantiles."
  - name: "quantile-target-under-heteroscedastic-misspecification"
    description: "The pseudo-true target of flexible asymmetric working likelihoods with covariate-dependent scales is not characterised in general. When the error scale depends on covariates, the independence argument used for location models breaks down, and the flexible likelihood may shift slope coefficients as well as the intercept. Establishing when slopes are preserved and what effective quantile level is targeted under heteroscedastic misspecification is an open theoretical problem."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:17:45Z"
created_at: "2026-11-30T04:17:45Z"
---

# A Bayesian scale-mixture power-asymmetric model for quantile regression with an application to tail-risk forecasting

**Authors**: Nikita Rawat, Rishikesh Yadav, Deepak Prajapati
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36600](https://arxiv.org/abs/2611.36600)

## Summary

The paper addresses the fixed shape and exponential tails of the asymmetric Laplace distribution (ALD) used as a working likelihood in Bayesian quantile regression, which can limit density forecasts for financial losses. It proposes a power asymmetric Laplace distribution (PALD) obtained by raising the check loss to a power r>0, which nests the ALD and approaches a uniform distribution as r grows, and a power-scale mixture of ALDs (PSMALD) obtained by mixing the scale over an inverse-gamma distribution. Theoretical results include PALD distribution, quantile and moment functions, PSMALD marginal tails, and a closed-form limiting distribution, plus a misspecification analysis showing that slopes are preserved while the intercept may shift the effective quantile level. Inference uses one-dimensional quadrature to integrate out latent scales followed by No-U-Turn sampling, and simulations show good parameter recovery. On Nifty Bank, Ibovespa and Indian rupee data, PSMALD attains the highest mean log predictive density at high quantile levels and lowers 99% check loss relative to ALD.

## Key Contributions

- Introduces the power asymmetric Laplace distribution (PALD) that preserves the tau-quantile at zero while allowing shape and tail behaviour to vary, nesting the ALD.
- Defines the power-scale mixture of asymmetric Laplace distributions (PSMALD) via inverse-gamma scale mixing, with survival exponent governed by the mixing shape and body/tail behaviour governed by the power.
- Derives closed-form distribution, quantile and moment functions for PALD and marginal density, tails and limiting distribution for PSMALD.
- Shows under misspecification in a homoscedastic location model that population projection preserves regression slopes but may shift the intercept, altering the effective quantile level.
- On Nifty Bank, Ibovespa and Indian rupee series, PSMALD achieves the highest mean log predictive density among three Bayesian models at high quantile levels and reduces 99% check loss relative to ALD on all three datasets.

## Open Questions & Future Work

- [[tail-index-estimation-scale-mixture-quantile]]
- [[quantile-target-under-heteroscedastic-misspecification]]

## Archivist Review

Concepts were rejected because the paper's central ideas (power asymmetric Laplace and power-scale mixture of ALDs) are paper-specific distribution constructions without strong evidence of recurring standalone vault utility beyond this paper, and the concepts list was empty. Both open questions were approved because they expose unresolved tail-behaviour calibration and heteroscedastic misspecification issues in quantile regression that extend beyond this paper. No datasets were approved since the analysis listed none as named, central datasets.

### Approved Open Questions
- Estimating tail index in scale mixtures: Fixing the tail index in advance determines how heavy the fitted tails are for every observation, and mis-specifying it can distort calibration at high quantile levels used in risk management.
- Quantile target under heteroscedastic misspecification: Heteroscedasticity is common in financial returns, and if flexible working likelihoods shift slopes, the interpretation of fitted conditional quantiles changes; the location-model results do not cover this case.

## Links

- [Abstract](https://arxiv.org/abs/2611.36600)
- [PDF](https://arxiv.org/pdf/2611.36600)

