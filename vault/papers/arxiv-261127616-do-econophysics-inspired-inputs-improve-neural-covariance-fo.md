---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Do Econophysics-Inspired Inputs Improve Neural Covariance Forecasting? A Leakage-Free Walk-Forward Study of Intraday DJIA Data"
description: "The paper introduces PINC, a Physics-Inspired Neural Covariance framework for one-day-ahead covariance forecasting using 1-minute data from 29 Dow Jones Industrial Average constituents over 545 trading days. It feeds RMT-cleaned correlations, Tsallis tail indices, and Hawkes intensities as inputs, with an optional Fokker-Planck-inspired regularizer chosen on validation data. Evaluation uses a nested walk-forward design with 11 folds, 231 out-of-sample days, multiple seeds, and explicit leakage controls. Neural models beat static estimators (sample, Ledoit-Wolf, RMT, EVT) but do not significantly outperform HAR-RV or LSTM, the regularizer is consistently rejected, and econophysics features and portfolio Sharpe gains after costs are not statistically significant."
resource: "https://arxiv.org/abs/2611.27616"
tags:
  - "financial-forecasting"
  - "volatility forecasting"
  - "risk-management"
  - "time-series-forecasting"
  - "econophysics"
  - "model-evaluation"
  - "reproducibility"
  - "physics-informed-ml"
timestamp: "2026-11-23T04:17:33Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Gabriele Ranco"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27616"
paper_source: "arxiv"
architectures:
  - "LSTM"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:17:33Z"
created_at: "2026-11-23T04:17:33Z"
---

# Do Econophysics-Inspired Inputs Improve Neural Covariance Forecasting? A Leakage-Free Walk-Forward Study of Intraday DJIA Data

**Authors**: Gabriele Ranco
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27616](https://arxiv.org/abs/2611.27616)

## Summary

The paper introduces PINC, a Physics-Inspired Neural Covariance framework for one-day-ahead covariance forecasting using 1-minute data from 29 Dow Jones Industrial Average constituents over 545 trading days. It feeds RMT-cleaned correlations, Tsallis tail indices, and Hawkes intensities as inputs, with an optional Fokker-Planck-inspired regularizer chosen on validation data. Evaluation uses a nested walk-forward design with 11 folds, 231 out-of-sample days, multiple seeds, and explicit leakage controls. Neural models beat static estimators (sample, Ledoit-Wolf, RMT, EVT) but do not significantly outperform HAR-RV or LSTM, the regularizer is consistently rejected, and econophysics features and portfolio Sharpe gains after costs are not statistically significant.

## Key Contributions

- Proposes PINC, a neural covariance forecaster combining RMT-cleaned correlations, Tsallis tail indices, and Hawkes intensities for one-day-ahead covariance prediction on 29 DJIA stocks.
- Uses a nested walk-forward evaluation with 11 folds and 231 out-of-sample days with explicit leakage controls and reproducibility tests.
- Shows neural models outperform static covariance estimators (sample, Ledoit-Wolf, RMT, EVT) but not HAR-RV or LSTM benchmarks.
- Finds validation consistently rejects the Fokker-Planck-inspired regularizer and ablations show no measurable contribution from RMT, Tsallis, or Hawkes features.
- Reports no statistically significant Sharpe ratio improvement after transaction costs in portfolio experiments.

## Limitations

Results are specific to this 29-stock DJIA dataset and one-day-ahead horizon; econophysics components may matter in other settings.

## Archivist Review

No candidates met the approval bar for this skill. Both open questions are tied to this paper's specific null results and implementation choices, such as the 5-minute grid, the shared decay cap, and the single-market setup, rather than to a substantial unresolved bottleneck in forecasting. The physics-prior question also overlaps existing physics-constrained vault questions, and no concepts or datasets were supplied for approval.

### Rejected Candidates
- [open_question] Physics-inspired priors for covariance forecasting (`physics-priors-covariance-forecasting-limits`) - duplicate_existing: It is a paper-local null-result question that overlaps existing physics-constrained forecasting open questions and its listed extensions (longer samples, other markets, other horizons) are boilerplate.
- [open_question] Event-time Hawkes estimation for intraday data (`event-time-hawkes-intraday-estimation`) - paper_local: It is tied to this paper's specific implementation choices (5-minute grid, shared decay parameter, L1 penalty, decay cap) and is not a forecasting-level bottleneck across datasets and horizons.

## Links

- [Abstract](https://arxiv.org/abs/2611.27616)
- [PDF](https://arxiv.org/pdf/2611.27616)

