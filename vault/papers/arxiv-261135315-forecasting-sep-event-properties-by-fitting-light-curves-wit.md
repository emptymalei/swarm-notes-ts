---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Forecasting SEP Event Properties By Fitting Light Curves With Functional Forms"
description: "This paper explores fitting lognormal, Weibull, and inverse Weibull functional forms to the early rise phase of solar energetic particle (SEP) events to forecast their profiles. The fits are applied to 410 GOES 10-MeV+ proton datasets representing 203 distinct events, using both flux light curves and smoother cumulative fluence profiles. Lognormal and Weibull functions fit nearly all events, while inverse Weibull performs worse under the least-squares method used. Fixing shape parameters to longitude-dependent values and fixing the zero-time parameter at onset enables earlier fits, and a prototype process forecasts the peak of well-behaved events within about a factor of 5 within one hour of onset."
resource: "https://arxiv.org/abs/2611.35315"
tags:
  - "time-series-forecasting"
  - "solar-physics"
  - "space-weather-forecasting"
  - "parameter-estimation"
  - "model-fitting"
  - "extreme-event-forecasting"
timestamp: "2026-11-30T04:24:51Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Stephen M. White"
issued:
  date-parts:
    - [2026, 11, 25]

# Domain-specific custom fields
paper_id: "2611.35315"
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
processed_at: "2026-11-30T04:24:51Z"
created_at: "2026-11-30T04:24:51Z"
---

# Forecasting SEP Event Properties By Fitting Light Curves With Functional Forms

**Authors**: Stephen M. White
**Date**: 2026-11-25
**Paper ID**: [arxiv:2611.35315](https://arxiv.org/abs/2611.35315)

## Summary

This paper explores fitting lognormal, Weibull, and inverse Weibull functional forms to the early rise phase of solar energetic particle (SEP) events to forecast their profiles. The fits are applied to 410 GOES 10-MeV+ proton datasets representing 203 distinct events, using both flux light curves and smoother cumulative fluence profiles. Lognormal and Weibull functions fit nearly all events, while inverse Weibull performs worse under the least-squares method used. Fixing shape parameters to longitude-dependent values and fixing the zero-time parameter at onset enables earlier fits, and a prototype process forecasts the peak of well-behaved events within about a factor of 5 within one hour of onset.

## Key Contributions

- Demonstrates that lognormal and Weibull functional forms fit virtually all of 203 GOES 10-MeV+ proton SEP events, while inverse Weibull is less successful.
- Shows that shape parameters must be fixed to longitude-dependent values and the zero-time parameter fixed at onset for early fitting, since shape parameters cannot be reliably fit until after the peak.
- Identifies a prototype forecasting process that predicts the peak of 78 well-behaved events to within about a factor of 5 within one hour of event onset.

## Limitations

The shape parameters cannot be reliably fitted until the event peak has passed, and erratic events are excluded from the forecasting analysis since two shape parameters may not capture them.

## Archivist Review

No candidates were supplied as concept, open-question, or dataset items beyond the analysis summary, and the paper's functional-form fitting of SEP light curves is a paper-local application of standard lognormal and Weibull distributions. The GOES 10-MeV+ proton dataset is a routine archive used for evaluation rather than a reusable standalone dataset note. The approval standard applied was to approve only reusable forecasting mechanisms, substantial open questions, or central named datasets, and none met that bar here.

### Rejected Candidates
- [concept] Functional Form Light Curve Fitting (`functional-form-light-curve-fitting`) - generic: Fitting standard parametric distributions to early rise phases is generic curve-fitting vocabulary rather than a distinct reusable method.
- [dataset] GOES 10-MeV+ proton flux dataset (`GOES-10-MeV-proton-flux-dataset`) - low_impact: This is a routine GOES archive used for evaluation and is not a specific named dataset with standalone reuse value.

## Links

- [Abstract](https://arxiv.org/abs/2611.35315)
- [PDF](https://arxiv.org/pdf/2611.35315)

