---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events"
description: "Time series foundation models (TSFMs) roughly halve the weighted quantile loss of seasonal naive on current leaderboards, but the paper asks whether their forecasts are actually usable in deployment. The authors introduce UseCast, a zero-shot benchmark that checks each forecast for documented data-publisher laws, realism of sample paths, and correct event/threshold decisions, with a window succeeding only if all answers are right and error stays near seasonal naive. Using 55 public tasks whose evaluation windows all fall in 2026 (after release of the tested models), plus 100 fev-bench tasks and 32 synthetic tasks, five quantile-only TSFMs achieve about half the seasonal naive WQL yet succeed on only 15-21% of windows versus 21% for seasonal naive. Most failures stem from broken laws (fixable partly by rounding, clipping, and reconciliation, doubling success to 33-41%), unrealistic sample paths, and wrong threshold decisions, and WQL and deployment success rank systems differently on a third of pairs."
resource: "https://arxiv.org/abs/2612.07139"
tags:
  - "time-series"
  - "foundation-models"
  - "evaluation-benchmark"
  - "model-evaluation"
  - "forecasting"
  - "probabilistic-forecasting"
  - "benchmarking"
  - "deployment"
  - "evaluation-metrics"
  - "zero-shot-learning"
timestamp: "2026-12-07T04:24:27Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Xihao Piao"
  - literal: "Zheng Chen"
  - literal: "Yasuko Matsubara"
  - literal: "Yasushi Sakurai"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07139"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "tsfm-path-realism-under-joint-dependence"
    description: "Open question: how to construct or train probabilistic time series forecasts whose sample paths, not only their per-step marginals, reproduce the realistic joint structure (roughness, spikes, cross-step dependence) of the series, when the model delivers only quantiles or when per-step accuracy is already high. The paper shows that building paths from quantiles with a rank-reordering wrapper substantially changes realism pass rates, but the authors do not establish a principled method that closes this gap for models that deliver paths directly."
  - name: "law-consistent-forecast-outputs"
    description: "Open question: whether forecasting models can be trained or designed so that their delivered outputs satisfy documented laws (identities, inequalities, running totals) natively, rather than relying on post-hoc rounding, clipping and reconciliation. The paper reports that post-hoc law fixes roughly double usable windows, but treats whether models should internalize such constraints as an unresolved design question."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:24:27Z"
created_at: "2026-12-07T04:24:27Z"
---

# Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events

**Authors**: Xihao Piao, Zheng Chen, Yasuko Matsubara, Yasushi Sakurai
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07139](https://arxiv.org/abs/2612.07139)

## Summary

Time series foundation models (TSFMs) roughly halve the weighted quantile loss of seasonal naive on current leaderboards, but the paper asks whether their forecasts are actually usable in deployment. The authors introduce UseCast, a zero-shot benchmark that checks each forecast for documented data-publisher laws, realism of sample paths, and correct event/threshold decisions, with a window succeeding only if all answers are right and error stays near seasonal naive. Using 55 public tasks whose evaluation windows all fall in 2026 (after release of the tested models), plus 100 fev-bench tasks and 32 synthetic tasks, five quantile-only TSFMs achieve about half the seasonal naive WQL yet succeed on only 15-21% of windows versus 21% for seasonal naive. Most failures stem from broken laws (fixable partly by rounding, clipping, and reconciliation, doubling success to 33-41%), unrealistic sample paths, and wrong threshold decisions, and WQL and deployment success rank systems differently on a third of pairs.

## Key Contributions

- UseCast, a zero-shot benchmark of 55 post-release 2026 tasks plus 100 fev-bench and 32 synthetic tasks, scoring forecasts on laws, sample-path realism, and event decisions.
- Finds five quantile-only TSFMs with about half the seasonal naive WQL succeed on only 15-21% of evaluation windows versus 21% for seasonal naive.
- Shows a broken documented law is the first failure in 54% of windows, and a simple rounding/clipping/reconciliation fix doubles success to 33-41%.
- Reports TSFMs that output their own sample paths pass the realism check on only 13-31% of tasks.
- Demonstrates WQL and deployment success pick different winners on a third of system pairs, with the best metric depending on the downstream use (amounts, alarms, or large jumps).

## Open Questions & Future Work

- [[tsfm-path-realism-under-joint-dependence]]
- [[law-consistent-forecast-outputs]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. Of the three open-question candidates, the two that address unresolved structural limits beyond this paper were approved: path realism under joint dependence and native law-consistent outputs. The threshold-decision question was rejected as overlapping the existing decision-aligned and fidelity-versus-decision-value entries in the vault, keeping the approval count within the scarcity limit.

### Approved Open Questions
- Realistic joint structure of forecast paths: Decisions such as capacity sizing for the largest one-step change or alarm timing depend on path-level dependence that per-step error metrics such as WQL cannot see, and realism and WQL disagree on rankings.
- Forecasts obeying documented data constraints: Constraint violations are the most common first failure in the reported benchmark, and reconciling outputs post hoc does not address the underlying distributional errors in the model.

### Rejected Candidates
- [open_question] Accurate threshold-crossing event forecasts (`event-threshold-decisions-from-forecasts`) - duplicate_existing: Threshold decision accuracy overlaps substantially with existing decision-aligned forecasting and fidelity-versus-decision-value open questions in the vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.07139)
- [PDF](https://arxiv.org/pdf/2612.07139)

