---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Drive Failure and Lifetime Simulation in the Backblaze Drive Statistics Corpus, 2013-2026"
description: "The paper tests the assumptions that storage simulators use for drive lifetimes and dependence between failures against Backblaze daily records from April 2013 to June 2026, covering 504,624 data drives, 99 drive models, 2.0 million drive-years, and 31,881 recorded failures. Accounting for drive-model differences and attributes improves the score of observed failure-count forecasts about 4.3 times as much as replacing a single Weibull with two competing Weibulls. A fixed bathtub benchmark over-predicts failures by 2.4 times, and 95% prediction intervals with fleet-wide annual changes and shared drive-model good or bad years cover 92% of observed counts versus 44% without annual variation. For drives in service, boosted trees on monthly SMART records give the best individual probability forecasts but over-predict failures by 19% at one year and 22% at 90 days, and fifteen-year survival estimates shift by up to 18 points depending on how aging is separated from calendar time."
resource: "https://arxiv.org/abs/2611.27122"
tags:
  - "reliability"
  - "simulation"
  - "risk-management"
  - "statistical-modeling"
  - "forecasting"
  - "uncertainty-quantification"
  - "model-evaluation"
  - "tabular-data"
  - "calibration"
  - "statistical-inference"
timestamp: "2026-11-23T04:19:54Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ahmed Amer"
  - literal: "Darrell D. E. Long"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27122"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  - name: "backblaze-drive-stats"
    description: "Backblaze daily drive statistics from April 2013 to June 2026, with 504,624 data drives, 99 drive models, 2.0 million drive-years, and 31,881 recorded failures; used to test failure-count forecasts, survival models, and SMART-based risk predictions."
open_questions:
  - name: "age-period-cohort-separation"
    description: "When age, calendar year, and service-start cohort are linearly dependent, trend effects of each can be traded against the others, so any fitted aging curve depends on the chosen identifying assumptions. Open questions include which non-linear or structural assumptions are defensible for fleet data, and how to report the sensitivity of long-term survival predictions to those assumptions."
  - name: "informative-removal-versus-failure"
    description: "Removals without a failure flag may be driven by the operator's replacement policy, which can depend on a unit's condition. Whether these removals are informative about failure risk is not determined by the operational record alone, so the right censoring model, and the effect of counting some removals as failures, remains unresolved."
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:19:54Z"
created_at: "2026-11-23T04:19:54Z"
---

# Drive Failure and Lifetime Simulation in the Backblaze Drive Statistics Corpus, 2013-2026

**Authors**: Ahmed Amer, Darrell D. E. Long
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27122](https://arxiv.org/abs/2611.27122)

## Summary

The paper tests the assumptions that storage simulators use for drive lifetimes and dependence between failures against Backblaze daily records from April 2013 to June 2026, covering 504,624 data drives, 99 drive models, 2.0 million drive-years, and 31,881 recorded failures. Accounting for drive-model differences and attributes improves the score of observed failure-count forecasts about 4.3 times as much as replacing a single Weibull with two competing Weibulls. A fixed bathtub benchmark over-predicts failures by 2.4 times, and 95% prediction intervals with fleet-wide annual changes and shared drive-model good or bad years cover 92% of observed counts versus 44% without annual variation. For drives in service, boosted trees on monthly SMART records give the best individual probability forecasts but over-predict failures by 19% at one year and 22% at 90 days, and fifteen-year survival estimates shift by up to 18 points depending on how aging is separated from calendar time.

## Key Contributions

- Shows that drive-model and attribute heterogeneity improves failure-count forecast scores about 4.3 times more than switching from one Weibull to two competing Weibulls.
- Shows that the fixed bathtub benchmark predicts 2.4 times the observed failures, and that shared fleet-wide annual changes and per-model good or bad years raise 95% interval coverage from 44% to 92%.
- Shows that a SMART warning raises one-year failure-risk ranking AUC for in-service drives from 0.64 to 0.73, while boosted trees on monthly SMART records over-predict failures by 19% at one year and 22% at 90 days.
- Shows that fitted fifteen-year survival probabilities differ by up to 18 percentage points depending on how aging is separated from calendar time, and by up to 27 points under alternative calendar-trend assumptions.
- Provides samplers for storage simulations that represent drive-model differences, shared risks, and changes in drive condition.

## Open Questions & Future Work

- [[age-period-cohort-separation]]
- [[informative-removal-versus-failure]]

## Archivist Review

No concept candidates were proposed, so none were approved. For open questions and datasets I approved only items that expose a substantial unresolved identification or censoring problem, or a specific named corpus central to the evaluation, and that are useful beyond this paper. The correlated-failure-group question was rejected as narrower and less reusable than the two approved questions, given the cap of two.

### Approved Open Questions
- Separating Age, Calendar Time, and Cohort: Long-term survival and wear-out forecasts for simulators depend on which time scale is credited with a trend, and different defensible fits can produce survival probabilities that differ substantially.
- Informative Removal Versus Failure: If removals carry information about failure risk, standard censored likelihoods bias lifetime estimates and retirement-based survival forecasts; the appropriate model depends on policy information that the records do not contain.

### Rejected Candidates
- [open_question] Defining Groups for Shared Failure Shocks (`correlated-failure-group-definition`) - low_impact: The question is narrower and tied to a specific size-dependent shock model, and it is excluded to stay within the cap of two open questions.

## Datasets

- [[backblaze-drive-stats]]

## Links

- [Abstract](https://arxiv.org/abs/2611.27122)
- [PDF](https://arxiv.org/pdf/2611.27122)

