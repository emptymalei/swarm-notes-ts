---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Anytime-valid inference for time series via self-normalization"
description: "The paper develops a self-normalized approach to constructing asymptotic confidence sequences for nonlinear marginal parameters of stationary weakly dependent time series, including quantiles, expectiles, expected shortfall, and autoregressive coefficients. Self-normalization avoids direct estimation of the long-run variance, which is difficult for nonlinear parameters under serial dependence. After a burn-in period of length m, confidence intervals are released sequentially with simultaneous coverage converging to 1-alpha as m grows. Two constructions are proposed: a forward self-normalizer using only the history of sequential estimates with minimal overhead, and a three-block self-normalizer that yields narrower sequences and attains the optimal law-of-the-iterated-logarithm width rate."
resource: "https://arxiv.org/abs/2611.26536"
tags:
  - "statistical-inference"
  - "time-series-analysis"
  - "sequential-forecasting"
  - "uncertainty-quantification"
  - "asymptotic-analysis"
  - "monte-carlo-methods"
  - "time-series"
  - "parameter-estimation"
  - "stationary-processes"
timestamp: "2026-11-23T04:23:14Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Tim Kutta"
  - literal: "Xiaofeng Shao"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26536"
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
processed_at: "2026-11-23T04:23:14Z"
created_at: "2026-11-23T04:23:14Z"
---

# Anytime-valid inference for time series via self-normalization

**Authors**: Tim Kutta, Xiaofeng Shao
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26536](https://arxiv.org/abs/2611.26536)

## Summary

The paper develops a self-normalized approach to constructing asymptotic confidence sequences for nonlinear marginal parameters of stationary weakly dependent time series, including quantiles, expectiles, expected shortfall, and autoregressive coefficients. Self-normalization avoids direct estimation of the long-run variance, which is difficult for nonlinear parameters under serial dependence. After a burn-in period of length m, confidence intervals are released sequentially with simultaneous coverage converging to 1-alpha as m grows. Two constructions are proposed: a forward self-normalizer using only the history of sequential estimates with minimal overhead, and a three-block self-normalizer that yields narrower sequences and attains the optimal law-of-the-iterated-logarithm width rate.

## Key Contributions

- First use of self-normalization to construct asymptotic confidence sequences for time series, covering nonlinear parameters such as quantiles, expectiles and expected shortfall.
- Forward self-normalized construction using only the history of sequential estimates, giving minimal computational overhead.
- Three-block self-normalized construction that typically yields narrower confidence sequences and is compatible with the optimal law-of-the-iterated-logarithm width rate.
- Simultaneous coverage over all subsequent times converging to 1-alpha as the burn-in length m tends to infinity.
- Finite-sample simulation evidence and an illustration in MCMC output analysis in the supplementary appendix.

## Links

- [Abstract](https://arxiv.org/abs/2611.26536)
- [PDF](https://arxiv.org/pdf/2611.26536)

