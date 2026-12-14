---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SW-CAST: Solar Wind Convolutional-Attention Spatio-Temporal Forecaster"
description: "Solar wind forecasts at Earth depend on heliospheric models that require an inner boundary condition at the Sun, which is not routinely measured and is conventionally inferred from photospheric magnetograms via empirical speed relations, leading to day-scale timing errors and roughly 100 km/s speed errors. SW-CAST instead learns this equatorial boundary profile directly from near-Earth observations: a convolutional encoder with a Transformer maps 27 days of inverse-backmapped near-Sun wind profiles to the boundary profile of a future day, which the HUXt model propagates to 1 AU. Trained on 1996-2016, validated on 2017-2019, and tested out-of-sample over Solar Cycle 25 (2020-2025), it predicts daily-mean speed five days ahead with an RMSE of 76.6 km/s against ICME-free OMNI. Because the output is a boundary condition rather than a point forecast, CME transients can be superposed, which in a May 2024 superstorm case reduced 1 AU RMSE from 170 to 73 km/s."
resource: "https://arxiv.org/abs/2612.18081"
tags:
  - "solar-physics"
  - "spatio-temporal-forecasting"
  - "transformer"
  - "convolutional-neural-networks"
  - "space-weather"
  - "forecasting"
  - "time-series-forecasting"
  - "physics-informed-ml"
timestamp: "2026-12-14T04:24:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yaroslav Egorov"
  - literal: "V. G. Fainshtein"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18081"
paper_source: "arxiv"
architectures:
  - "Transformer"
  - "CNN"
concepts:
  []
datasets:
  - name: "OMNI"
    description: "Near-Earth solar wind observations used as the source for inverse backmapped near-Sun profiles and as the ICME-free daily-mean speed reference for training, validation (2017-2019), and out-of-sample evaluation (2020-2025)."
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:24:47Z"
created_at: "2026-12-14T04:24:47Z"
---

# SW-CAST: Solar Wind Convolutional-Attention Spatio-Temporal Forecaster

**Authors**: Yaroslav Egorov, V. G. Fainshtein
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18081](https://arxiv.org/abs/2612.18081)

## Summary

Solar wind forecasts at Earth depend on heliospheric models that require an inner boundary condition at the Sun, which is not routinely measured and is conventionally inferred from photospheric magnetograms via empirical speed relations, leading to day-scale timing errors and roughly 100 km/s speed errors. SW-CAST instead learns this equatorial boundary profile directly from near-Earth observations: a convolutional encoder with a Transformer maps 27 days of inverse-backmapped near-Sun wind profiles to the boundary profile of a future day, which the HUXt model propagates to 1 AU. Trained on 1996-2016, validated on 2017-2019, and tested out-of-sample over Solar Cycle 25 (2020-2025), it predicts daily-mean speed five days ahead with an RMSE of 76.6 km/s against ICME-free OMNI. Because the output is a boundary condition rather than a point forecast, CME transients can be superposed, which in a May 2024 superstorm case reduced 1 AU RMSE from 170 to 73 km/s.

## Key Contributions

- Learns the solar wind inner boundary condition directly from near-Earth measurements via a convolutional-Transformer model, bypassing magnetogram-based empirical speed relations.
- Achieves 76.6 km/s RMSE for five-day-ahead daily-mean speed at 1 AU against ICME-free OMNI on an out-of-sample Solar Cycle 25 benchmark (2020-2025).
- Produces propagation-ready boundary conditions into which catalogued CMEs can be superposed, enabling coupled ambient-CME propagation.
- In a May 2024 superstorm retrospective demonstration, CME superposition reduces 1 AU RMSE against raw OMNI from 170 to 73 km/s.

## Limitations

The demonstration of CME insertion is a single-event retrospective case, and the forecast is evaluated against ICME-free OMNI rather than including transients in the baseline.

## Archivist Review

No concepts were approved because the candidate list was empty, and the learned inner-boundary approach is paper-specific. Both open-question candidates overlap existing vault entries on hybrid mechanistic-data modeling and CME forecasting uncertainty, so they were rejected as near-duplicates. OMNI was approved as the single central, named, reusable dataset that anchors the evaluation claims; it is not yet in the vault.

### Rejected Candidates
- [open_question] Hybrid magnetic-prior solar wind forecasting (`hybrid-magnetic-prior-solar-wind-forecast`) - duplicate_existing: It is a solar-wind-specific instance of the existing hybrid-mechanistic-data-modeling open question, so a separate note would be a near-duplicate.
- [open_question] Coupled ambient-transient probabilistic forecasting (`coupled-ambient-transient-probabilistic-forecasting`) - duplicate_existing: Its real-time CME uncertainty and ensemble arrival-time question substantially overlaps the existing cme-forecasting-uncertainty-reduction and probabilistic-arrival-time-modeling-robustness entries.

## Datasets

- [[OMNI]]

## Links

- [Abstract](https://arxiv.org/abs/2612.18081)
- [PDF](https://arxiv.org/pdf/2612.18081)

