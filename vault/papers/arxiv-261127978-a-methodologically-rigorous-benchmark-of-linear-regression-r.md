---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Methodologically Rigorous Benchmark of Linear Regression, RNN, and LSTM for S&P 500 Forecasting: Identifying Sources of Performance Inflation in Financial Deep Learning"
description: "This study benchmarks linear regression, vanilla RNN, and LSTM models for one-day-ahead forecasting of the S&P 500 closing level using 2006-2025 data with fundamental, macroeconomic, and engineered technical features. The authors audit common deep-learning-for-stock-prediction practices and identify three sources of result inflation: wavelet-denoised evaluation targets, absence of a naive persistence baseline, and best-of-N replicate reporting. Under a corrected chronological evaluation protocol, all models are assessed with RMSE, MAPE, and Pearson correlation averaged over 30 independent replicates. The naive persistence forecast serves as the primary baseline that every candidate model must beat."
resource: "https://arxiv.org/abs/2611.27978"
tags:
  - "time-series-forecasting"
  - "financial-time-series"
  - "benchmarking"
  - "evaluation-framework"
  - "LSTM"
  - "neural-networks"
  - "regression"
  - "forecasting-accuracy"
  - "model-evaluation"
  - "financial-forecasting"
timestamp: "2026-11-23T04:16:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Hari Sitaula"
  - literal: "Joseph Opitz"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27978"
paper_source: "arxiv"
architectures:
  - "LSTM"
  - "RNN"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:16:30Z"
created_at: "2026-11-23T04:16:30Z"
---

# A Methodologically Rigorous Benchmark of Linear Regression, RNN, and LSTM for S&P 500 Forecasting: Identifying Sources of Performance Inflation in Financial Deep Learning

**Authors**: Hari Sitaula, Joseph Opitz
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27978](https://arxiv.org/abs/2611.27978)

## Summary

This study benchmarks linear regression, vanilla RNN, and LSTM models for one-day-ahead forecasting of the S&P 500 closing level using 2006-2025 data with fundamental, macroeconomic, and engineered technical features. The authors audit common deep-learning-for-stock-prediction practices and identify three sources of result inflation: wavelet-denoised evaluation targets, absence of a naive persistence baseline, and best-of-N replicate reporting. Under a corrected chronological evaluation protocol, all models are assessed with RMSE, MAPE, and Pearson correlation averaged over 30 independent replicates. The naive persistence forecast serves as the primary baseline that every candidate model must beat.

## Key Contributions

- Methodological audit identifying wavelet-denoised targets, missing naive persistence baselines, and best-of-N replicate reporting as sources of performance inflation in financial deep learning.
- Re-evaluation of linear regression, RNN, and LSTM under a corrected chronological protocol averaged over N=30 replicates per configuration.
- Comparison of models on accuracy, cross-replicate stability, and architectural depth sensitivity against a naive persistence baseline.

## Archivist Review

No candidates met the bar for permanent vault notes. Both open questions are future-work suggestions (test at higher frequencies, reformulate targets) rather than specific unresolved mechanisms, and the first overlaps existing vault questions on financial deep learning predictability and microstructure forecasting. No concepts or datasets were proposed, and the paper's aggregate 2006-2025 S&P 500 data is not a named standalone dataset.

### Rejected Candidates
- [open_question] Intraday Forecasting Beyond Persistence (`intraday-predictability-beyond-persistence`) - duplicate_existing: Largely restates the existing vault questions on financial deep learning predictability and long-term microstructure forecasting, and mainly proposes testing at higher frequencies, which is boilerplate future work.
- [open_question] Stationary Targets for Price Forecasting (`stationary-targets-for-price-forecasting`) - generic: Proposes a target reformulation (returns, volatility, direction) without a specific unresolved mechanism beyond this benchmark, and it overlaps with existing vault questions on financial forecasting predictability.

## Links

- [Abstract](https://arxiv.org/abs/2611.27978)
- [PDF](https://arxiv.org/pdf/2611.27978)

