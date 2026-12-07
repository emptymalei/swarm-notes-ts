---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Fast and accessible day-ahead electricity price forecasting with next-generation reservoir computing"
description: "This paper applies next-generation reservoir computing (NG-RC) to day-ahead electricity price forecasting for the German-Luxembourg (DE-LU) market, using only publicly available data. The model combines deterministic time-delay feature embeddings with exogenous drivers such as fuel and carbon prices, calendar encodings, load indicators, and renewable generation forecasts, and is trained in closed form via ridge regression without backpropagation, random weights, or extensive hyperparameter tuning. On hourly data from 2023-2025, the full NG-RC reaches an MAE of 16.75 EUR/MWh, matching deep neural baselines, while a simplified linear parametrization reaches 17.32 EUR/MWh, a 3.5% error reduction relative to the LEAR benchmark. The linear variant trains in 0.72 s on a single general-purpose CPU, roughly 120 times faster than LEAR, which supports rapid retraining and deployment in real-time and edge energy management."
resource: "https://arxiv.org/abs/2612.07658"
tags:
  - "electricity-price-forecasting"
  - "reservoir-computing"
  - "time-series-forecasting"
  - "energy-management"
  - "real-time systems"
  - "edge-computing"
  - "computational-efficiency"
  - "ridge-regression"
  - "nonlinear-dynamics"
  - "energy-systems"
timestamp: "2026-12-07T04:19:45Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Roman Lind"
  - literal: "Karoline Brucke"
  - literal: "Davide Prosperino"
  - literal: "Sagar Pandit"
  - literal: "Christoph Räth"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07658"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "next-generation-reservoir-computing"
    description: "A reservoir computing variant that replaces random recurrent reservoirs with deterministic time-delay feature embeddings and trains a readout in closed form via ridge regression."
datasets:
  - name: "de-lu-day-ahead-electricity-prices"
    description: "Hourly day-ahead electricity price data for the German-Luxembourg (DE-LU) market from 2023 to 2025, used as the sole evaluation dataset together with exogenous fuel, carbon, load, and renewable forecast inputs."
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:19:45Z"
created_at: "2026-12-07T04:19:45Z"
---

# Fast and accessible day-ahead electricity price forecasting with next-generation reservoir computing

**Authors**: Roman Lind, Karoline Brucke, Davide Prosperino, Sagar Pandit, Christoph Räth
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07658](https://arxiv.org/abs/2612.07658)

## Summary

This paper applies next-generation reservoir computing (NG-RC) to day-ahead electricity price forecasting for the German-Luxembourg (DE-LU) market, using only publicly available data. The model combines deterministic time-delay feature embeddings with exogenous drivers such as fuel and carbon prices, calendar encodings, load indicators, and renewable generation forecasts, and is trained in closed form via ridge regression without backpropagation, random weights, or extensive hyperparameter tuning. On hourly data from 2023-2025, the full NG-RC reaches an MAE of 16.75 EUR/MWh, matching deep neural baselines, while a simplified linear parametrization reaches 17.32 EUR/MWh, a 3.5% error reduction relative to the LEAR benchmark. The linear variant trains in 0.72 s on a single general-purpose CPU, roughly 120 times faster than LEAR, which supports rapid retraining and deployment in real-time and edge energy management.

## Key Contributions

- First application of next-generation reservoir computing to day-ahead electricity price forecasting, built exclusively on publicly available data.
- Closed-form ridge-regression training that matches deep neural architectures on DE-LU day-ahead prices with an MAE of 16.75 EUR/MWh (2023-2025).
- A simplified linear NG-RC parametrization achieving 17.32 EUR/MWh MAE, a 3.5% error reduction over the LEAR benchmark.
- Training acceleration by a factor of about 120 (0.72 s on single-node CPU hardware) relative to LEAR, enabling rapid retraining and edge deployment.

## Key Concepts

- [[next-generation-reservoir-computing]]: A reservoir computing variant that replaces random recurrent reservoirs with deterministic time-delay feature embeddings and trains a readout in closed form via ridge regression.

## Archivist Review

Approved only candidates that introduce a distinct, reusable mechanism or a specific named evaluation resource not already covered in the vault. Open questions on rare-event price spikes and probabilistic outputs overlap heavily with existing extreme-price and uncertainty-calibration notes, so they were rejected as duplicates. The time-delay embedding was rejected as a subcomponent of the NG-RC mechanism.

### Approved Concepts
- Next-Generation Reservoir Computing: The paper's central contribution is the first application of NG-RC to day-ahead electricity price forecasting, achieving deep-learning-level accuracy with a fraction of the training cost.

### Rejected Candidates
- [concept] Time-Delay Feature Embedding (`time-delay-feature-embedding`) - subcomponent_of_broader_mechanism: Time-delay embedding is a component of the NG-RC mechanism rather than a standalone reusable concept at this stage.
- [open_question] Rare-event electricity price spike forecasting (`rare-event-price-spike-forecasting`) - duplicate_existing: The vault already contains overlapping open questions on extreme price spike forecasting challenges and uncertainty.
- [open_question] Uncertainty quantification for NG-RC forecasts (`uncertainty-quantification-next-generation-reservoir-computing`) - duplicate_existing: This is a method-specific instance of general probabilistic forecast calibration questions already tracked in the vault.

## Datasets

- [[de-lu-day-ahead-electricity-prices]]

## Links

- [Abstract](https://arxiv.org/abs/2612.07658)
- [PDF](https://arxiv.org/pdf/2612.07658)

