---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Action-Conditioned Spatio-Temporal Forecasting"
description: "This paper studies spatio-temporal forecasting in networked systems conditioned on specified actions, where the goal is to capture intervention effects without predicting spurious changes in unaffected regions. Because observational data reveal only the realized future, the authors introduce PairST, a benchmark of six datasets spanning traffic, power transmission, and water distribution, with paired reference and intervened futures simulated from identical system states. These pairs enable separate evaluation of affected-region forecast accuracy and quiet-region response error. The proposed ActionST model forecasts the intervened future by writing an explicit response onto an intervention-independent reference forecast, using node-time addressing, a state-conditioned response writer, and a graph-aware locality gate."
resource: "https://arxiv.org/abs/2611.27044"
tags:
  - "spatio-temporal-forecasting"
  - "forecasting"
  - "benchmark"
  - "graph-neural-networks"
  - "time-series"
  - "simulation"
  - "evaluation-benchmark"
  - "causal-inference"
timestamp: "2026-11-23T04:20:25Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yutong Xia"
  - literal: "Yangyou Liu"
  - literal: "Yuxuan Liang"
  - literal: "Yuankai Wu"
  - literal: "See-Kiong Ng"
  - literal: "Roger Zimmermann"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27044"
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
processed_at: "2026-11-23T04:20:25Z"
created_at: "2026-11-23T04:20:25Z"
---

# Action-Conditioned Spatio-Temporal Forecasting

**Authors**: Yutong Xia, Yangyou Liu, Yuxuan Liang, Yuankai Wu, See-Kiong Ng, Roger Zimmermann
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27044](https://arxiv.org/abs/2611.27044)

## Summary

This paper studies spatio-temporal forecasting in networked systems conditioned on specified actions, where the goal is to capture intervention effects without predicting spurious changes in unaffected regions. Because observational data reveal only the realized future, the authors introduce PairST, a benchmark of six datasets spanning traffic, power transmission, and water distribution, with paired reference and intervened futures simulated from identical system states. These pairs enable separate evaluation of affected-region forecast accuracy and quiet-region response error. The proposed ActionST model forecasts the intervened future by writing an explicit response onto an intervention-independent reference forecast, using node-time addressing, a state-conditioned response writer, and a graph-aware locality gate.

## Key Contributions

- PairST, a six-dataset benchmark across traffic, power transmission, and water distribution with paired reference and intervened futures simulated from the same system state
- Separate evaluation protocol measuring affected-region forecast accuracy and quiet-region response error
- ActionST, which writes an explicit response onto an intervention-independent reference forecast via node-time addressing, a state-conditioned response writer, and a graph-aware locality gate
- ActionST achieves the lowest mean absolute error on five of six datasets and the best average rank at new action targets

## Archivist Review

No concepts or datasets were submitted for review, so none can be approved. The one open-question candidate on compound and repeated actions overlaps substantially with the existing vault note extending-forecast-action-spaces and is largely tied to this paper's single-action PairST setup, so it was rejected as a duplicate. The standard applied was to approve only substantial, reusable unresolved questions that are not already tracked in the vault.

### Rejected Candidates
- [open_question] Compound and Repeated Action Forecasting (`action-conditioned-forecasting-compound-actions`) - duplicate_existing: This open question is a near-duplicate of the existing vault note extending-forecast-action-spaces and is framed mainly around extending this paper's PairST benchmark.

## Links

- [Abstract](https://arxiv.org/abs/2611.27044)
- [PDF](https://arxiv.org/pdf/2611.27044)

