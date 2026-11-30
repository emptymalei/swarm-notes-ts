---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Data-Augmented State-Space Modelling for Fertiliser-Aware Decision Support in Precision Agricultural Automation"
description: "The paper addresses accurate prediction of fertiliser-induced nitrous oxide (N2O) emissions, which is needed to design fertiliser strategies that cut greenhouse gas emissions without reducing crop yields. The authors propose DA-Mamba, a data-augmentation-enhanced state-space model that captures long-range temporal dynamics and high-order interactions among multivariate agro-environmental variables for single- and multi-step prediction. On public fertiliser-induced N2O datasets, DA-Mamba reports gains of up to 12.0% RMSE and 25.8% MAE over six baselines for single-step prediction, and 2.0% RMSE and 4.8% MAE over three baselines for multi-step forecasting. The model is deployed as a containerised microservice within the ParallelFarm precision fertilisation system and is refined through a closed loop with on-farm trials and UK chamber measurements."
resource: "https://arxiv.org/abs/2611.35357"
tags:
  - "time-series-forecasting"
  - "multi-step-forecasting"
  - "state-space-models"
  - "data-augmentation"
  - "environmental-monitoring"
  - "precision-livestock-farming"
  - "decision-support"
  - "multivariate-time-series"
  - "data-limited"
  - "real-time-modeling"
timestamp: "2026-11-30T04:24:44Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Gaoshan Bi"
  - literal: "Tong Liu"
  - literal: "Yu Zhang"
  - literal: "Qing Xue"
  - literal: "Yang Li"
  - literal: "Po Yang"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35357"
paper_source: "arxiv"
architectures:
  - "Mamba"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:24:44Z"
created_at: "2026-11-30T04:24:44Z"
---

# Data-Augmented State-Space Modelling for Fertiliser-Aware Decision Support in Precision Agricultural Automation

**Authors**: Gaoshan Bi, Tong Liu, Yu Zhang, Qing Xue, Yang Li, Po Yang
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35357](https://arxiv.org/abs/2611.35357)

## Summary

The paper addresses accurate prediction of fertiliser-induced nitrous oxide (N2O) emissions, which is needed to design fertiliser strategies that cut greenhouse gas emissions without reducing crop yields. The authors propose DA-Mamba, a data-augmentation-enhanced state-space model that captures long-range temporal dynamics and high-order interactions among multivariate agro-environmental variables for single- and multi-step prediction. On public fertiliser-induced N2O datasets, DA-Mamba reports gains of up to 12.0% RMSE and 25.8% MAE over six baselines for single-step prediction, and 2.0% RMSE and 4.8% MAE over three baselines for multi-step forecasting. The model is deployed as a containerised microservice within the ParallelFarm precision fertilisation system and is refined through a closed loop with on-farm trials and UK chamber measurements.

## Key Contributions

- Proposes DA-Mamba, a data-augmentation-enhanced state-space framework for single- and multi-step N2O emission prediction.
- Reports up to 12.0% RMSE and 25.8% MAE improvement over six baselines on single-step prediction of fertiliser-induced N2O.
- Reports 2.0% RMSE and 4.8% MAE improvement over three baselines on multi-step forecasting.
- Deploys DA-Mamba as a containerised microservice in the ParallelFarm precision fertilisation system with automated retraining in a closed-loop workflow.
- Validates externally using chamber-based N2O measurements from UK field sites.

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. Both open-question candidates were rejected as near-duplicates of existing vault questions: the extreme-peak question overlaps extreme-event-data-distribution-shift, and the cross-regional question overlaps the existing cross-region generalizability questions. The standard applied was to approve only substantial, reusable bottlenecks that are not already tracked, and to default to approving nothing when candidates are weak or duplicative.

### Rejected Candidates
- [open_question] Predicting Extreme Emission Peaks (`extreme-n2o-peak-prediction`) - duplicate_existing: Underestimation of rare extreme events under distribution shift is already tracked by the existing extreme-event-data-distribution-shift question, and this candidate is largely a domain-specific instance of it.
- [open_question] Cross-Regional Generalisation of Flux Models (`cross-regional-n2o-generalisation`) - duplicate_existing: Cross-region generalisation of data-driven environmental models is already covered by existing cross-region generalizability questions in the vault, and this candidate adds no distinct mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2611.35357)
- [PDF](https://arxiv.org/pdf/2611.35357)

