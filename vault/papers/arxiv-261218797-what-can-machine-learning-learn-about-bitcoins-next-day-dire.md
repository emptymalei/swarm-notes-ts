---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "What Can Machine Learning Learn About Bitcoin's Next-Day Direction?"
description: "The paper forecasts the sign of Bitcoin's next-24-hour return hourly using 25 causal price, volatility, and order-flow features from Binance spot data. It benchmarks 20 supervised learners across eight families, including penalised logistic regression, SVMs, tree ensembles, MLPs, and a GRU, against AR, Kalman, k-means, and momentum baselines under a purged quarterly walk-forward protocol over 2019-2022 with a frozen final test on 2023-2026. Directional skill is small and fragile: pooled out-of-sample AUCs range from 0.49 to 0.54, accuracy is at most 52%, and no model beats a constant forecast in log loss, with the best development model (RBF SVM, AUC 0.539) dropping to 0.503 out of sample. Diagnostics attribute the failure to a drifting share of up-days that no model forecasts and to validation blocks too noisy for hyperparameter search, while a weak within-quarter ranking signal persists and 1- and 4-hour horizons are more predictable (AUC 0.54-0.56)."
resource: "https://arxiv.org/abs/2612.18797"
tags:
  - "time-series-forecasting"
  - "model-evaluation"
  - "benchmarking"
  - "financial-forecasting"
  - "classification"
  - "walk-forward-validation"
  - "anomaly-detection"
  - "machine-learning-applications"
timestamp: "2026-12-14T04:20:07Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Wirachapong Suwanphibun"
  - literal: "Shivesh Prakash"
  - literal: "Xin Yang Soo"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18797"
paper_source: "arxiv"
architectures:
  - "Multilayer Perceptron"
  - "Recurrent Neural Network"
  - "Support Vector Machine"
  - "Decision Tree"
  - "Random Forest"
  - "Gradient Boosting"
  - "K-Nearest Neighbors"
concepts:
  []
datasets:
  []
open_questions:
  - name: "validation-design-noisy-hyperparameter-selection"
    description: "When the validation window contains few effectively independent observations, random or Bayesian hyperparameter search picks settings that are lucky on validation, producing optimism that can exceed differences between learners. Increasing the search budget can worsen this unless the validation design changes, but which purged or multi-block validation schemes reliably reduce selection bias under weak signal remains an open methodological question."
skill: "GeneralMLSkill"
processed_at: "2026-12-14T04:20:07Z"
created_at: "2026-12-14T04:20:07Z"
---

# What Can Machine Learning Learn About Bitcoin's Next-Day Direction?

**Authors**: Wirachapong Suwanphibun, Shivesh Prakash, Xin Yang Soo
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18797](https://arxiv.org/abs/2612.18797)

## Summary

The paper forecasts the sign of Bitcoin's next-24-hour return hourly using 25 causal price, volatility, and order-flow features from Binance spot data. It benchmarks 20 supervised learners across eight families, including penalised logistic regression, SVMs, tree ensembles, MLPs, and a GRU, against AR, Kalman, k-means, and momentum baselines under a purged quarterly walk-forward protocol over 2019-2022 with a frozen final test on 2023-2026. Directional skill is small and fragile: pooled out-of-sample AUCs range from 0.49 to 0.54, accuracy is at most 52%, and no model beats a constant forecast in log loss, with the best development model (RBF SVM, AUC 0.539) dropping to 0.503 out of sample. Diagnostics attribute the failure to a drifting share of up-days that no model forecasts and to validation blocks too noisy for hyperparameter search, while a weak within-quarter ranking signal persists and 1- and 4-hour horizons are more predictable (AUC 0.54-0.56).

## Key Contributions

- Head-to-head benchmark of 20 supervised learners from eight families plus AR, Kalman, k-means, and momentum baselines on hourly Bitcoin 24-hour direction under a purged quarterly walk-forward protocol
- Finds the best development model (RBF SVM, AUC 0.539) falls to 0.503 out of sample, and no model beats a constant forecast in log loss
- Diagnoses that out-of-sample AUC is flat in model complexity once trees are averaged and that an expanding training window adds 0.02-0.03 AUC by fixing the level
- Shows the same features predict 1- and 4-hour direction with AUC 0.54-0.56 while funding-rate, ETH, open-interest, and change-point features add nothing

## Limitations

Directional skill is small and fragile; out-of-sample AUC is near 0.5 for the 24-hour horizon, and most remaining error stems from a drifting share of up-days that no model forecasts.

## Open Questions & Future Work

- [[validation-design-noisy-hyperparameter-selection]]

## Archivist Review

No concept candidates were supplied, so none could be approved. The validation-design question was approved because it names a specific mechanism (selection optimism from few effectively independent validation observations) that recurs across noisy time-series benchmarks. The profitability question and the Binance feed were rejected as generic or routine, since the paper does not test trading profit and the exchange feed is not a reusable named benchmark.

### Approved Open Questions
- Validation design for noisy time-series tuning: Selection optimism on noisy financial time series can reverse model rankings and is not addressed by standard optimisers alone, so it affects how many forecasting comparisons can be trusted.

### Rejected Candidates
- [open_question] Trading profitability of weak short-horizon signals (`net-profitability-short-horizon-signals`) - generic: The question of whether statistical predictability survives transaction costs is a broad, recurring gap not specific to this paper's mechanism, and the paper itself leaves it untested.
- [dataset] binance-spot-bitcoin-hourly-data (`binance-spot-bitcoin-hourly-data`) - low_impact: This is a routine exchange price and order-flow feed with a descriptive rather than named benchmark identity, so it is not a reusable standalone dataset note.

## Links

- [Abstract](https://arxiv.org/abs/2612.18797)
- [PDF](https://arxiv.org/pdf/2612.18797)

