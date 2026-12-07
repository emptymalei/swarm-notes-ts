---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Scenario-Based Comparative Analysis of Forecasting Methods for Multivariate Time Series"
description: "This study compares econometric (VAR), ensemble tree methods (Bagging, Random Forest, XGBoost, LightGBM, CatBoost), Support Vector Regression with linear, polynomial and radial kernels, and LSTM networks for multivariate time series forecasting. A unified evaluation framework spans five controlled simulation scenarios (stationary dynamics, seasonality, outlier contamination, higher-order dependence, heteroskedastic volatility) plus an empirical application to seven monthly Italian macroeconomic indicators. Accuracy is measured with MSE and SMAPE. VAR performs strongly in linear and stationary settings, boosting and SVR are competitive under sharp fluctuations or irregular behaviour, and LSTM achieves the best accuracy under nonlinear patterns, persistent cycles and time-varying volatility. On the empirical data, LSTM gives the most accurate forecasts for the Business Production Balance, Composite Leading Indicator and Order Books series, capturing both the COVID-19 contraction and rebound."
resource: "https://arxiv.org/abs/2612.07826"
tags:
  - "time-series-forecasting"
  - "multivariate-time-series"
  - "empirical-study"
  - "evaluation-framework"
  - "ensemble-learning"
  - "LSTM"
  - "forecasting-accuracy"
  - "time-series-anomaly-detection"
  - "ensemble methods"
  - "model-evaluation"
timestamp: "2026-12-07T04:16:59Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Matteo Vezzoli"
  - literal: "Matteo Farnè"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07826"
paper_source: "arxiv"
architectures:
  - "LSTM"
  - "Support Vector Regression"
  - "XGBoost"
  - "LightGBM"
  - "CatBoost"
  - "Random Forest"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:16:59Z"
created_at: "2026-12-07T04:16:59Z"
---

# A Scenario-Based Comparative Analysis of Forecasting Methods for Multivariate Time Series

**Authors**: Matteo Vezzoli, Matteo Farnè
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07826](https://arxiv.org/abs/2612.07826)

## Summary

This study compares econometric (VAR), ensemble tree methods (Bagging, Random Forest, XGBoost, LightGBM, CatBoost), Support Vector Regression with linear, polynomial and radial kernels, and LSTM networks for multivariate time series forecasting. A unified evaluation framework spans five controlled simulation scenarios (stationary dynamics, seasonality, outlier contamination, higher-order dependence, heteroskedastic volatility) plus an empirical application to seven monthly Italian macroeconomic indicators. Accuracy is measured with MSE and SMAPE. VAR performs strongly in linear and stationary settings, boosting and SVR are competitive under sharp fluctuations or irregular behaviour, and LSTM achieves the best accuracy under nonlinear patterns, persistent cycles and time-varying volatility. On the empirical data, LSTM gives the most accurate forecasts for the Business Production Balance, Composite Leading Indicator and Order Books series, capturing both the COVID-19 contraction and rebound.

## Key Contributions

- A unified evaluation framework combining five controlled simulation scenarios with an empirical application to seven monthly Italian macroeconomic indicators.
- A consistent performance hierarchy across environments: VAR leads in linear/stationary settings while LSTM is most accurate under nonlinear, persistent-cycle and time-varying volatility regimes.
- Boosting methods and SVR are shown to be competitive on series dominated by sharp fluctuations or irregular behaviour.
- On the Italian macro data, LSTM gives the most accurate MSE/SMAPE forecasts for Business Production Balance, Composite Leading Indicator and Order Books, capturing the COVID-19 contraction and rebound.

## Archivist Review

The paper is a comparative benchmark study whose main contribution is an evaluation framework and empirical ranking of established models (VAR, boosting, SVR, LSTM), with no distinct reusable mechanism or novel concept. The single open question on regime-switching robustness is a plausible, reusable issue in distribution shift, but the candidate list in the analysis was empty of concepts and the question is only weakly supported by an excerpt, so it was not approved against the scarce-approval standard. No dataset was approved because the Italian macroeconomic indicators are paper-local and no named reusable dataset was provided.

### Rejected Candidates
- [open_question] Forecasting Model Robustness Under Regime Switching (`forecasting-model-robustness-regime-switching`) - weak_evidence: The question is a generic future-work suggestion to add regime-switching simulations rather than a specific, substantial unresolved bottleneck with strong evidence from the paper itself.

## Links

- [Abstract](https://arxiv.org/abs/2612.07826)
- [PDF](https://arxiv.org/pdf/2612.07826)

