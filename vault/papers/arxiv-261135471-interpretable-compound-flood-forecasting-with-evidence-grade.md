---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Interpretable Compound Flood Forecasting with Evidence-Graded Explanations"
description: "Learning-based compound flood models achieve high predictive accuracy, but neither accuracy nor model-faithful explanations guarantee physical validity, and extreme floods cannot be reproduced under controlled interventions to validate explanations against observations. The authors introduce evidence grading, a framework that assesses forecast explanations through model checks, observational diagnostics, and paired simulator runs with identical histories alongside untrained model controls, assigning an explicit evidence class to each explanation type. Applied to an interpretable water-level forecasting system driven by explicit future drivers across four architectures, the scenario interface answers driver attribution, scenario change, and minimum crossing rainfall queries for each forecast peak. Across six flood regions on two continents explicit scenario inputs largely preserve forecast skill, and on a simulated coastal network the architectures learn the rainfall impact node ranking and recover 70% to 97% of the simulated rainfall response while missing inland surge propagation and control operations. Where observational checks cannot resolve driver responses, explanations are classified as not checkable, separating partially supported, contradicted, and uncheckable explanations."
resource: "https://arxiv.org/abs/2611.35471"
tags:
  - "forecasting"
  - "interpretability"
  - "physics-informed-ml"
  - "extreme-event-forecasting"
  - "model-interpretability"
  - "time-series-forecasting"
  - "simulation-validity"
  - "robustness"
  - "climate-modeling"
timestamp: "2026-11-30T04:23:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Xu Zheng"
  - literal: "Zhuomin Chen"
  - literal: "Al Lim"
  - literal: "Wei Cheng"
  - literal: "Jayantha Obeysekera"
  - literal: "Mo Sha"
  - literal: "Orlando Woods"
  - literal: "Jason Liu"
  - literal: "Dongsheng Luo"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35471"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "explanation-faithfulness-vs-physical-validity"
    description: "An open question is how to validate that attributions and counterfactual scenario responses of learned flood or environmental forecasters reflect the physical system's interventional responses when real-world counterfactual ground truth is unavailable, given that observed events occur once and cannot be replayed under alternative drivers."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:23:41Z"
created_at: "2026-11-30T04:23:41Z"
---

# Interpretable Compound Flood Forecasting with Evidence-Graded Explanations

**Authors**: Xu Zheng, Zhuomin Chen, Al Lim, Wei Cheng, Jayantha Obeysekera, Mo Sha, Orlando Woods, Jason Liu, Dongsheng Luo
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35471](https://arxiv.org/abs/2611.35471)

## Summary

Learning-based compound flood models achieve high predictive accuracy, but neither accuracy nor model-faithful explanations guarantee physical validity, and extreme floods cannot be reproduced under controlled interventions to validate explanations against observations. The authors introduce evidence grading, a framework that assesses forecast explanations through model checks, observational diagnostics, and paired simulator runs with identical histories alongside untrained model controls, assigning an explicit evidence class to each explanation type. Applied to an interpretable water-level forecasting system driven by explicit future drivers across four architectures, the scenario interface answers driver attribution, scenario change, and minimum crossing rainfall queries for each forecast peak. Across six flood regions on two continents explicit scenario inputs largely preserve forecast skill, and on a simulated coastal network the architectures learn the rainfall impact node ranking and recover 70% to 97% of the simulated rainfall response while missing inland surge propagation and control operations. Where observational checks cannot resolve driver responses, explanations are classified as not checkable, separating partially supported, contradicted, and uncheckable explanations.

## Key Contributions

- Introduces evidence grading, combining model checks, observational diagnostics, paired simulator runs, and untrained model controls to assign explicit evidence classes to forecast explanations.
- Proposes a scenario interface answering driver attribution, scenario change, and minimum crossing rainfall queries for water-level forecast peaks across four architectures.
- Shows explicit scenario inputs largely preserve forecast skill across six flood regions on two continents.
- On a simulated coastal network, all four architectures recover 70% to 97% of the simulated rainfall response and learn node ranking of rainfall impacts, but miss inland surge propagation and control operations.

## Limitations

Where observational checks cannot resolve driver responses in real systems, explanations are classified as not checkable.

## Open Questions & Future Work

- [[explanation-faithfulness-vs-physical-validity]]

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. The single open question on physical validity of explanations under unobservable counterfactuals was approved because it is a substantial, cross-domain bottleneck for interpretable forecasting. The coastal backwater question was rejected as too tied to this paper's coastal network and its specific failed fixes.

### Approved Open Questions
- Validating Physical Validity of Explanations: Field observations cannot isolate the response to a changed driver from the same state, so explanation validity for real systems remains unverified, affecting trust in operational use across compound flood and related domains.

### Rejected Candidates
- [open_question] Learning Coastal Boundary Backwater Responses (`coastal-boundary-response-learning`) - paper_local: The question is tied to one coastal drainage surrogate and its specific failed modifications rather than a broadly reusable unresolved mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2611.35471)
- [PDF](https://arxiv.org/pdf/2611.35471)

