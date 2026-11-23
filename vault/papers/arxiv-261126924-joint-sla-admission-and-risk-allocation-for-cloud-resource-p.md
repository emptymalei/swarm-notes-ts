---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Joint SLA Admission and Risk Allocation for Cloud Resource Provisioning"
description: "The paper studies cloud resource provisioning under a joint SLA that limits the probability of CPU or memory shortage to a shared budget, where the choice of how to split the allowed shortage risk between resources changes how much extra capacity must be reserved. The proposed controller evaluates candidate risk splits using historical forecast-error statistics, checks that the history is sufficient and temporally consistent for each split, and selects the admissible split with the lowest combined shortage and idle-capacity cost, falling back to a calibrated default otherwise. In simulation with a 95% joint SLA target and 192 hours of forecast-error history, the controller reduces the fraction of time slots with either resource shortage by 1.04 percentage points on average relative to always using fallback, at a cost increase of 0.0091 in normalized shortage-plus-idle cost. On five nonoverlapping Bitbrains test windows the shortage effect was not clearly signed, and the paper also analyses how execution delays and adjustment limits alter this trade-off."
resource: "https://arxiv.org/abs/2611.26924"
tags:
  - "resource allocation"
  - "risk-management"
  - "time-series-forecasting"
  - "uncertainty-quantification"
  - "workload-scheduling"
  - "decision-making"
  - "reliability"
  - "calibration"
timestamp: "2026-11-23T04:21:10Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yihua Xu"
  - literal: "Jize Li"
  - literal: "Yan Lyu"
  - literal: "Jiani He"
  - literal: "You Lin"
  - literal: "Shangjing Tang"
  - literal: "Dishu Yang"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.26924"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  - name: "bitbrains-trace"
    description: "Bitbrains cloud workload trace used to derive forecast-error histories and to evaluate the controller over five nonoverlapping test windows, where the headline shortage result is reported."
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:21:10Z"
created_at: "2026-11-23T04:21:10Z"
---

# Joint SLA Admission and Risk Allocation for Cloud Resource Provisioning

**Authors**: Yihua Xu, Jize Li, Yan Lyu, Jiani He, You Lin, Shangjing Tang, Dishu Yang
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.26924](https://arxiv.org/abs/2611.26924)

## Summary

The paper studies cloud resource provisioning under a joint SLA that limits the probability of CPU or memory shortage to a shared budget, where the choice of how to split the allowed shortage risk between resources changes how much extra capacity must be reserved. The proposed controller evaluates candidate risk splits using historical forecast-error statistics, checks that the history is sufficient and temporally consistent for each split, and selects the admissible split with the lowest combined shortage and idle-capacity cost, falling back to a calibrated default otherwise. In simulation with a 95% joint SLA target and 192 hours of forecast-error history, the controller reduces the fraction of time slots with either resource shortage by 1.04 percentage points on average relative to always using fallback, at a cost increase of 0.0091 in normalized shortage-plus-idle cost. On five nonoverlapping Bitbrains test windows the shortage effect was not clearly signed, and the paper also analyses how execution delays and adjustment limits alter this trade-off.

## Key Contributions

- A controller that jointly allocates CPU and memory shortage risk under a shared SLA by searching over risk splits and selecting the lowest-cost admissible split.
- A data-sufficiency and temporal-consistency admission test built on historical forecast errors that falls back to a calibrated policy when the history is insufficient.
- Simulation on the Bitbrains trace showing a 1.04 percentage point average reduction in time slots with either resource shortage versus always-fallback at a 0.0091 normalized cost increase, with mixed evidence across five test windows.
- Analysis of how execution delays and adjustment limits affect the shortage-versus-cost trade-off.

## Limitations

Shortage effects on the Bitbrains test windows were not clearly signed across five nonoverlapping windows, and the evaluation relies on simulation with historical forecast errors that may be short or temporally correlated.

## Archivist Review

No concept or open-question candidates were supplied, so none could be approved. The single dataset candidate, the Bitbrains cloud workload trace, is a specific named dataset that underpins the paper's evaluation claims, so it is approved as a standalone dataset note. The paper-local risk-split controller was not offered as a concept candidate and is not created here.

## Datasets

- [[bitbrains-trace]]

## Links

- [Abstract](https://arxiv.org/abs/2611.26924)
- [PDF](https://arxiv.org/pdf/2611.26924)

