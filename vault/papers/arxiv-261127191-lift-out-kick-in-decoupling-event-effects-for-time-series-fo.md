---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Lift Out, Kick In: Decoupling Event Effects for Time Series Forecasting"
description: "Real-world time series are frequently shaped by exogenous events whose effects superimpose on underlying temporal dynamics, entangling persistent patterns with event-induced deviations. The authors propose Loki, an event-aware forecasting framework built on a shared Event Response Function (ERF) that models event effects by event type and relative temporal position. Loki first lifts out estimated event-induced deviations from historical observations, then kicks in the same ERF's responses to known future events, coupling historical attribution with future generation. Across five forecasting benchmarks, Loki achieves the best standardized MAE on all five datasets, reducing error by roughly 2.2%-11.7% over the strongest non-Loki baseline. Ablations and controlled analyses support the contributions of each component and compatibility with multiple forecasting backbones."
resource: "https://arxiv.org/abs/2611.27191"
tags:
  - "time-series-forecasting"
  - "time-series-dynamics"
  - "forecasting"
  - "nonlinear-dynamics"
  - "time-series"
timestamp: "2026-11-23T04:19:08Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yunying Zhu"
  - literal: "Zichun Cao"
  - literal: "Siwei Sun"
  - literal: "Xiaocen Guo"
  - literal: "Shengsheng Lin"
  - literal: "Jing Hu"
  - literal: "Enyun Yu"
  - literal: "Zhichao Zou"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27191"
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
processed_at: "2026-11-23T04:19:08Z"
created_at: "2026-11-23T04:19:08Z"
---

# Lift Out, Kick In: Decoupling Event Effects for Time Series Forecasting

**Authors**: Yunying Zhu, Zichun Cao, Siwei Sun, Xiaocen Guo, Shengsheng Lin, Jing Hu, Enyun Yu, Zhichao Zou
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27191](https://arxiv.org/abs/2611.27191)

## Summary

Real-world time series are frequently shaped by exogenous events whose effects superimpose on underlying temporal dynamics, entangling persistent patterns with event-induced deviations. The authors propose Loki, an event-aware forecasting framework built on a shared Event Response Function (ERF) that models event effects by event type and relative temporal position. Loki first lifts out estimated event-induced deviations from historical observations, then kicks in the same ERF's responses to known future events, coupling historical attribution with future generation. Across five forecasting benchmarks, Loki achieves the best standardized MAE on all five datasets, reducing error by roughly 2.2%-11.7% over the strongest non-Loki baseline. Ablations and controlled analyses support the contributions of each component and compatibility with multiple forecasting backbones.

## Key Contributions

- Loki, an event-aware forecasting framework that decouples event-response modeling from temporal forecasting
- A shared Event Response Function that models event effects by type and relative temporal position across historical and forecast windows
- Lift Out procedure that removes estimated event-induced deviations from historical observations before forecasting
- Kick In procedure that applies the same ERF to generate responses to known future events
- Best standardized MAE on all five benchmarks, with 2.2%-11.7% error reduction over the strongest non-Loki baseline

## Archivist Review

The analysis supplied no concept or dataset candidates, so none could be approved, and I did not create new ones such as the Event Response Function or Lift Out/Kick In. Both open-question candidates were rejected as near-duplicates of existing vault entries, since the vault already covers time-series decomposition identifiability and event-driven forecasting bottlenecks. The approval bar was substantial, reusable, non-duplicative unresolved questions, and none of the candidates cleared it.

### Rejected Candidates
- [open_question] Identifiability of Event Effects from Observational Data (`event-component-identifiability`) - duplicate_existing: This overlaps substantially with the existing time-series-decomposition-identifiability and causal-identification-in-forecasting open questions.
- [open_question] Event Responses Conditioned on Unobserved State (`state-dependent-event-responses`) - duplicate_existing: This is a specific facet of the existing event-driven-forecasting-bottlenecks question and does not add a distinct unresolved bottleneck to the vault.

## Links

- [Abstract](https://arxiv.org/abs/2611.27191)
- [PDF](https://arxiv.org/pdf/2611.27191)

