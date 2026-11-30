---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Forecasting tipping times from data: extrapolation of critical transitions and uncertainty quantification"
description: "The paper addresses forecasting of critical transitions (tipping phenomena) in complex systems such as those in ecology, biology, and climate science, where nonlinear excursions away from equilibria can have catastrophic consequences. The authors propose a fully data-driven pipeline that combines existing techniques from nonautonomous dynamics and statistical estimation for stochastic differential equations within a novel extrapolation scheme. The method is designed to deliver both accurate tipping-time forecasts and uncertainty quantification as an out-of-the-box tool for scientists and modelers. The pipeline rests on explicit assumptions that the authors discuss, which are used to define an optimal observation protocol for tipping-time forecasting."
resource: "https://arxiv.org/abs/2611.35398"
tags:
  - "critical-transitions"
  - "stochastic-differential-equations"
  - "uncertainty-quantification"
  - "tipping-points"
  - "nonlinear-dynamics"
  - "early-warning-systems"
  - "tipping-time-forecasting"
timestamp: "2026-11-30T04:24:24Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Davide Papapicco"
  - literal: "Lauren Smith"
  - literal: "Graham Donovan"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35398"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "early-warning-theory-beyond-assumptions"
    description: "Theoretical guarantees for forecasting tipping times from timeseries are largely developed under additive noise, strong fast-slow timescale separation, and low-dimensional or homogeneous settings. Open questions remain on how such forecasts behave when the noise is multiplicative or state-dependent, when the driving involves jump processes or non-Gaussian stable noise, when the parameter shift is nonlinear or periodically forced with little timescale separation, and when the system is spatially extended. Developing mathematical theory for these regimes is required before such methods can be reliably applied to these systems."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:24:24Z"
created_at: "2026-11-30T04:24:24Z"
---

# Forecasting tipping times from data: extrapolation of critical transitions and uncertainty quantification

**Authors**: Davide Papapicco, Lauren Smith, Graham Donovan
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35398](https://arxiv.org/abs/2611.35398)

## Summary

The paper addresses forecasting of critical transitions (tipping phenomena) in complex systems such as those in ecology, biology, and climate science, where nonlinear excursions away from equilibria can have catastrophic consequences. The authors propose a fully data-driven pipeline that combines existing techniques from nonautonomous dynamics and statistical estimation for stochastic differential equations within a novel extrapolation scheme. The method is designed to deliver both accurate tipping-time forecasts and uncertainty quantification as an out-of-the-box tool for scientists and modelers. The pipeline rests on explicit assumptions that the authors discuss, which are used to define an optimal observation protocol for tipping-time forecasting.

## Key Contributions

- A fully data-driven pipeline for forecasting tipping times in complex systems from time series
- A novel extrapolation scheme combining nonautonomous dynamics techniques with SDE statistical estimation
- Integrated uncertainty quantification for tipping-time predictions
- An optimal observation protocol derived from the pipeline's stated assumptions

## Limitations

The pipeline relies on a series of assumptions that constrain its applicability; these are discussed throughout the paper.

## Open Questions & Future Work

- [[early-warning-theory-beyond-assumptions]]

## Archivist Review

I applied a scarce approval standard, approving only open questions that expose a broad, unresolved theoretical bottleneck reusable beyond this paper. The early-warning theory question was approved because it spans multiple violated assumptions (multiplicative noise, jumps, periodic forcing, spatial extent) and is distinct enough from the narrower existing correlated non-Gaussian noise note. The window-length question was rejected as a near-duplicate of existing window-selection open questions in the vault, and no concepts or datasets were proposed for review.

### Approved Open Questions
- Early-warning theory beyond standard assumptions: Many real-world tipping systems violate the additive-noise and strong timescale-separation assumptions, so the reliability of return-rate extrapolation in these regimes is a substantive, reusable gap across early-warning studies.

### Rejected Candidates
- [open_question] Observation window length selection under uncertainty (`window-length-selection-circularity`) - duplicate_existing: Near-duplicate of existing window-selection open questions such as lwo-window-size-selection and data-driven-window-selection-lwo, so it should be tracked under those canonical notes.

## Links

- [Abstract](https://arxiv.org/abs/2611.35398)
- [PDF](https://arxiv.org/pdf/2611.35398)

