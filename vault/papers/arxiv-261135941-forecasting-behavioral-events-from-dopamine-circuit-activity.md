---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Forecasting Behavioral Events from Dopamine-Circuit Activity: Temporal Hyperparameter Search"
description: "This study examines how temporal hyperparameters, specifically history-window length and forecast horizon, affect forecasting performance for models predicting physiological processes. Using fiber-photometry GCaMP6 recordings from dopaminoceptive neurons in the ventrolateral striatum alongside licking behavior in head-fixed mice, the authors fit generalized linear models to predict individual licking events and burst onsets across a grid of window and horizon settings, evaluated for cross-subject generalization. The dopamine channel is compared against an isosbestic control channel to account for residual non-dopaminergic predictors. Results show the dopamine signal gives its largest advantage for short-timescale single-event forecasting, while burst-start prediction peaks at intermediate horizons with both short and longer history windows, indicating that optimal temporal hyperparameters depend on the behavioral target."
resource: "https://arxiv.org/abs/2611.35941"
tags:
  - "time-series-forecasting"
  - "forecast-horizon"
  - "physiological-signals"
  - "empirical-study"
  - "neural-networks"
  - "hyperparameter optimization"
timestamp: "2026-11-30T04:21:15Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "S. Grigorovich"
  - literal: "M. Bairachnaya"
  - literal: "B. Giros"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35941"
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
processed_at: "2026-11-30T04:21:15Z"
created_at: "2026-11-30T04:21:15Z"
---

# Forecasting Behavioral Events from Dopamine-Circuit Activity: Temporal Hyperparameter Search

**Authors**: S. Grigorovich, M. Bairachnaya, B. Giros
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35941](https://arxiv.org/abs/2611.35941)

## Summary

This study examines how temporal hyperparameters, specifically history-window length and forecast horizon, affect forecasting performance for models predicting physiological processes. Using fiber-photometry GCaMP6 recordings from dopaminoceptive neurons in the ventrolateral striatum alongside licking behavior in head-fixed mice, the authors fit generalized linear models to predict individual licking events and burst onsets across a grid of window and horizon settings, evaluated for cross-subject generalization. The dopamine channel is compared against an isosbestic control channel to account for residual non-dopaminergic predictors. Results show the dopamine signal gives its largest advantage for short-timescale single-event forecasting, while burst-start prediction peaks at intermediate horizons with both short and longer history windows, indicating that optimal temporal hyperparameters depend on the behavioral target.

## Key Contributions

- Systematic grid search over history-window lengths and forecast horizons for GLM-based prediction of licking events from striatal dopamine photometry signals
- Cross-subject generalization evaluation showing DA-channel advantage over an isosbestic control for single licking event forecasting at short timescales
- Finding that burst-onset prediction peaks at intermediate horizons across both short and long history windows, showing optimal temporal settings depend on the behavioral target

## Archivist Review

No concepts or open questions were accepted; the paper's contribution is application-specific and no candidate meets the reusability bar. No standalone datasets were retained.

## Links

- [Abstract](https://arxiv.org/abs/2611.35941)
- [PDF](https://arxiv.org/pdf/2611.35941)

