---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Average first, then normalise: Pitfalls of relative scores in forecast evaluation"
description: "Relative scores of the form S(x,y)/S(b,y) are a common way to compare a forecast against a baseline, but their statistical and decision-theoretic properties have received limited formal scrutiny. The paper analyses mean relative scores in both probabilistic and point forecasting settings and identifies two main drawbacks: they unfairly favour the baseline, which can be drastic for point forecasts, and they distort incentives so that forecasters are encouraged to hedge rather than report truthfully. Geometric averaging mitigates the baseline bias but can intensify incentive distortion. The authors recommend collective relative scores, defined as ratios of average scores, which perform better on both criteria, and illustrate the findings on daily returns of the German DAX index."
resource: "https://arxiv.org/abs/2612.07524"
tags:
  - "model-evaluation"
  - "evaluation-metrics"
  - "forecasting"
  - "probabilistic-forecasting"
  - "statistical-analysis"
  - "decision-making"
timestamp: "2026-12-07T04:22:10Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Marc-Oliver Pohle"
  - literal: "Johannes Resin"
  - literal: "Sebastian Lerch"
  - literal: "Johannes Bracher"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07524"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "aggregating-relative-scores-across-series"
    description: "Collective relative scores (ratios of average scores) are scale-independent and suitable for comparing performance within a series. Aggregating them across many series requires a method that does not favour the baseline. Arithmetic averaging of collective relative scores across series reintroduces the baseline advantage at the series level, while a geometric mean over series is one candidate that has been proposed in the literature. Developing and analysing suitable cross-series aggregation methods remains unresolved."
  - name: "asymptotic-consistency-dependent-sequential-settings"
    description: "Collective relative scores have been shown to be asymptotically consistent under independence and a law of large numbers for baseline scores. It is conjectured that this property extends to more general settings, including sequentially forecast time series with dependence, provided a law of large numbers holds for baseline scores and suitable integrability conditions are satisfied. A rigorous proof of this extension, and a characterisation of the hedging behaviour in such general settings, remains open."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:22:10Z"
created_at: "2026-12-07T04:22:10Z"
---

# Average first, then normalise: Pitfalls of relative scores in forecast evaluation

**Authors**: Marc-Oliver Pohle, Johannes Resin, Sebastian Lerch, Johannes Bracher
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07524](https://arxiv.org/abs/2612.07524)

## Summary

Relative scores of the form S(x,y)/S(b,y) are a common way to compare a forecast against a baseline, but their statistical and decision-theoretic properties have received limited formal scrutiny. The paper analyses mean relative scores in both probabilistic and point forecasting settings and identifies two main drawbacks: they unfairly favour the baseline, which can be drastic for point forecasts, and they distort incentives so that forecasters are encouraged to hedge rather than report truthfully. Geometric averaging mitigates the baseline bias but can intensify incentive distortion. The authors recommend collective relative scores, defined as ratios of average scores, which perform better on both criteria, and illustrate the findings on daily returns of the German DAX index.

## Key Contributions

- Shows that mean relative scores give an unfair advantage to the baseline model, with the effect being especially drastic for point forecasts.
- Demonstrates that mean relative scores distort forecaster incentives and encourage hedging, so truthful reporting is not optimal.
- Shows that geometric averaging of relative scores reduces baseline favouritism but can strengthen incentive distortion.
- Recommends collective relative scores (ratios of average scores) as more suitable on both fairness and incentive criteria for practical forecast evaluation.
- Illustrates the findings with an application to daily returns of the German DAX stock market index.

## Open Questions & Future Work

- [[aggregating-relative-scores-across-series]]
- [[asymptotic-consistency-dependent-sequential-settings]]

## Archivist Review

The approval standard was to be scarce: only concepts that are reusable forecasting mechanisms or evaluation ideas distinct enough for standalone notes were eligible, and none of the proposed concept candidates were supplied. Open questions were approved only where they expose a substantial unresolved theoretical or methodological bottleneck (cross-series aggregation of relative scores and asymptotic consistency under dependence) that persists beyond this paper. No datasets were approved because the DAX return application is a routine, paper-local illustration rather than a reusable named benchmark.

### Approved Open Questions
- Aggregating collective relative scores across series: Forecasting competitions and multi-series benchmarks routinely aggregate relative performance across many series, so a principled cross-series aggregation rule that avoids baseline favouritism would affect many evaluations.
- Asymptotic consistency beyond independent settings: Most real forecast evaluations involve dependent sequential predictions, so whether collective relative scores retain their incentive properties under dependence determines their practical validity.

## Links

- [Abstract](https://arxiv.org/abs/2612.07524)
- [PDF](https://arxiv.org/pdf/2612.07524)

