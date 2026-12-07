---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Robust LSTM Forecasting through Iterative Outlier Cleaning"
description: "Long short-term memory (LSTM) networks are widely used for time series forecasting, but additive outliers can degrade their performance through distorted standardization, biased parameter estimation, and propagation through input windows. The proposed robLSTM combines median-based standardization, Huber loss, and iterative cleaning of the observed series driven by one-step-ahead predictions and a redescending Hampel function, alternated with model training. Simulations on stationary and nonstationary series show substantially improved forecast accuracy under contamination, especially when outliers occur near the forecast origin, while matching a standard LSTM on clean data. Application to electricity load data confirms these gains and shows the approach extends to GRUs and temporal convolutional networks. Outlier detection results are strong for point outliers but weaker for persistent pattern outliers, and limitations remain under heavy-tailed innovations and sudden level shifts where cleaning may remove genuine information."
resource: "https://arxiv.org/abs/2612.07475"
tags:
  - "time-series-forecasting"
  - "LSTM"
  - "anomaly-detection"
  - "neural-networks"
  - "robust-learning"
  - "outlier-detection"
  - "multivariate-forecasting"
  - "model-training"
timestamp: "2026-12-07T04:22:26Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Mika Sipilä"
  - literal: "Christophe Croux"
  - literal: "Klaus Nordhausen"
  - literal: "Sara Taskinen"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07475"
paper_source: "arxiv"
architectures:
  - "LSTM"
concepts:
  []
datasets:
  []
open_questions:
  - name: "level-shift-vs-outlier-cleaning"
    description: "Cleaning schemes that flag and pull back large one-step-ahead prediction errors cannot tell a sustained change of level from an isolated contaminated value. After a level change, the observations are pulled back toward the old level, so forecasts are based on a level that is no longer valid. An open question is how to detect and stop cleaning when a shift is genuine, for example by requiring several consecutive same-sign flags or by using a rule that separates persistent shifts from transient outliers, while keeping the robustness to isolated outliers."
  - name: "robust-deep-forecasting-theory"
    description: "Iterative procedures that alternate robust loss-based training with model-based cleaning of the observed series have no known formal robustness guarantees. Open questions include the influence function of the resulting forecasts with respect to a single contaminated observation, the breakdown point under contamination, and the convergence or stability of the alternating training and cleaning steps for nonconvex neural network objectives."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:22:26Z"
created_at: "2026-12-07T04:22:26Z"
---

# Robust LSTM Forecasting through Iterative Outlier Cleaning

**Authors**: Mika Sipilä, Christophe Croux, Klaus Nordhausen, Sara Taskinen
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07475](https://arxiv.org/abs/2612.07475)

## Summary

Long short-term memory (LSTM) networks are widely used for time series forecasting, but additive outliers can degrade their performance through distorted standardization, biased parameter estimation, and propagation through input windows. The proposed robLSTM combines median-based standardization, Huber loss, and iterative cleaning of the observed series driven by one-step-ahead predictions and a redescending Hampel function, alternated with model training. Simulations on stationary and nonstationary series show substantially improved forecast accuracy under contamination, especially when outliers occur near the forecast origin, while matching a standard LSTM on clean data. Application to electricity load data confirms these gains and shows the approach extends to GRUs and temporal convolutional networks. Outlier detection results are strong for point outliers but weaker for persistent pattern outliers, and limitations remain under heavy-tailed innovations and sudden level shifts where cleaning may remove genuine information.

## Key Contributions

- robLSTM combines median-based standardization, Huber loss, and iterative Hampel-based cleaning of the series using one-step-ahead predictions, alternated with model training.
- Simulations with stationary and nonstationary series show substantially improved forecast accuracy under additive contamination, especially for outliers close to the forecast origin, while matching a standard LSTM on uncontaminated data.
- Robustification transfers to GRUs and temporal convolutional networks, demonstrated on electricity load data.
- Outlier detection performance is strong for point outliers but less favorable for persistent pattern outliers, with limitations under heavy-tailed innovations and level shifts.

## Limitations

Cleaning may remove genuine information under heavy-tailed innovations and sudden level shifts; weaker detection of persistent pattern outliers.

## Open Questions & Future Work

- [[level-shift-vs-outlier-cleaning]]
- [[robust-deep-forecasting-theory]]

## Archivist Review

The approval standard was strict: concepts must be reusable mechanisms with broad recurrence, and this paper's robLSTM pipeline is a paper-specific combination of established components (median standardization, Huber loss, Hampel cleaning) that do not warrant new standalone notes. Open questions were approved only where they expose substantial unresolved robustness issues in forecasting, namely level-shift versus outlier separation and theoretical influence/breakdown properties of iterative cleaning, both of which extend beyond this paper. No named datasets were present in the candidates, so none were approved.

### Approved Open Questions
- Distinguishing Level Shifts from Outliers: Level shifts and structural breaks are common in economic, energy, and sensor data, and a cleaning rule that erases them can make forecasts worse at the origins where the level changes. A reliable separation rule would matter for any model-based robust forecaster.
- Theoretical Robustness of Iterative Cleaning: Neural forecasters are widely deployed in settings where contamination is expected, and empirical robustness without theoretical characterization is hard to certify. Establishing influence and breakdown properties for such iterative schemes would make robustness claims verifiable.

## Links

- [Abstract](https://arxiv.org/abs/2612.07475)
- [PDF](https://arxiv.org/pdf/2612.07475)

