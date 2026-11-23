---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Window Lever: Longer Observation Windows Outweigh the Observed Effects of Data, Capacity, and Architecture in Customer Behavior Forecasting"
description: "The paper studies long-horizon customer-behavior forecasting and finds that extending the observation window (weeks of history before the forecast week) yields larger log-space R^2 gains than increasing data, model capacity, or architecture changes. Going from an 8- to a 16-week window adds +0.070 to +0.107 raw log-space R^2 across model families at 1M scale, and matched test cohorts show the raw comparison understates this gain. The direction holds on five public datasets, four spanning over a year, for ridge regression and the authors' transformer, though internal data confounds window length with colder training customers and calendar coverage. The authors explicitly do not identify the magnitude of a calendar-independent history effect, reporting only a robust positive association. For sequence families, the other levers produce observed effects roughly an order of magnitude smaller (at most 0.006), presented as observed intervals rather than equivalence bounds."
resource: "https://arxiv.org/abs/2611.26521"
tags:
  - "time-series-forecasting"
  - "forecasting"
  - "model-evaluation"
  - "robustness"
  - "tabular-data"
  - "benchmarking"
  - "timeseries-forecasting"
timestamp: "2026-11-23T04:23:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Tara Sowrirajan"
  - literal: "Yanqiao Wang"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26521"
paper_source: "arxiv"
architectures:
  - "Transformer"
concepts:
  []
datasets:
  []
open_questions:
  - name: "window-length-calendar-confound"
    description: "When every test anchor falls in one narrow calendar band, a longer observation window necessarily reaches further back into particular months, so window length and calendar coverage cannot be separated. Resolving this requires a calendar-balanced anchor set spread across the year, which needs a new extraction and re-run."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:23:47Z"
created_at: "2026-11-23T04:23:47Z"
---

# The Window Lever: Longer Observation Windows Outweigh the Observed Effects of Data, Capacity, and Architecture in Customer Behavior Forecasting

**Authors**: Tara Sowrirajan, Yanqiao Wang
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26521](https://arxiv.org/abs/2611.26521)

## Summary

The paper studies long-horizon customer-behavior forecasting and finds that extending the observation window (weeks of history before the forecast week) yields larger log-space R^2 gains than increasing data, model capacity, or architecture changes. Going from an 8- to a 16-week window adds +0.070 to +0.107 raw log-space R^2 across model families at 1M scale, and matched test cohorts show the raw comparison understates this gain. The direction holds on five public datasets, four spanning over a year, for ridge regression and the authors' transformer, though internal data confounds window length with colder training customers and calendar coverage. The authors explicitly do not identify the magnitude of a calendar-independent history effect, reporting only a robust positive association. For sequence families, the other levers produce observed effects roughly an order of magnitude smaller (at most 0.006), presented as observed intervals rather than equivalence bounds.

## Key Contributions

- Shows that going from an 8- to 16-week observation window adds +0.070 to +0.107 log-space R^2 across every model family at 1M scale, exceeding the observed effects of data, capacity, and architecture changes.
- Introduces matched test cohorts that score identical customer-weeks across windows, showing the raw window comparison understates the gain in every covered family.
- Replicates the window-length direction on five public datasets (four spanning over a year) for ridge regression and a transformer.
- Transparently reports confounds (calendar coverage, colder training customers) and a failed fully blind pre-registered prediction (activity-mixture model predicted +0.014 from 24 to 32 weeks; probe returned -0.0004).
- Bounds the other levers (data scale, capacity, architecture) at most 0.006 observed effect for sequence families, roughly an order of magnitude below the window effect.

## Limitations

The window effect is confounded with calendar coverage since all test anchors fall within one eight-week band, so the calendar-independent magnitude is not identified. Internal data longer windows admit colder training customers, which matching does not fix. Several results are single-seed, and the other-lever intervals are observed rather than equivalence bounds.

## Open Questions & Future Work

- [[window-length-calendar-confound]]

## Archivist Review

I approved no concepts or datasets because the paper's findings are domain-specific empirical results without a clearly reusable named mechanism, and no dataset is a standalone evaluation anchor. I approved one open question, the confound between window length and calendar coverage, since it is an explicit, unresolved identifiability issue that recurs across history-length studies. The saturation-point question overlaps an existing vault question on long-horizon input scaling, and the activity-dependent allocation question rests on greedy in-sample search and is too local to justify a standalone note.

### Approved Open Questions
- Separating window length from calendar: Determines whether a measured window effect reflects genuine history value or seasonality, which affects how practitioners choose window lengths for behavioral forecasting.

### Rejected Candidates
- [open_question] Saturation point of the observation window (`saturation-point-of-history-window`) - duplicate_existing: Substantially overlaps the existing open question on long-horizon input scaling optimization and would create a near-duplicate.
- [open_question] Activity-dependent history allocation (`activity-dependent-history-allocation`) - weak_evidence: The allocation rule is evaluated greedily on the same test rows and is confined to one population, so it is too local and weakly supported for a permanent note.

## Links

- [Abstract](https://arxiv.org/abs/2611.26521)
- [PDF](https://arxiv.org/pdf/2611.26521)

