---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Graph-based flood-wave tracking from multi-station water-level time series: a case study on the Tisza River, Central Europe"
description: "The paper addresses reconstructing flood-wave propagation in regulated lowland rivers, where hydrograph peaks are delayed, attenuated, split, or merged between gauging stations. It introduces a graph-based framework in which local water-level peaks are vertices of a directed acyclic graph, with edges connecting temporally plausible peaks at consecutive downstream stations under prescribed propagation-time bounds. Flood waves are formalized as equivalence classes of characteristic paths, and a graph-reduction procedure enables section-level analysis that preserves flood-wave counts and peak-to-peak propagation times. Applied to long-term records from six gauging stations on the Tisza River, the method identifies 630 to 1,615 flood waves across five consecutive river sections, with mean propagation times of 2.65 to 4.09 days and apparent speeds of 39.0 to 83.1 km/day."
resource: "https://arxiv.org/abs/2612.18574"
tags:
  - "time-series-analysis"
  - "graph-theory"
  - "hybrid-modeling"
  - "environmental-monitoring"
  - "spatio-temporal-analysis"
timestamp: "2026-12-14T04:21:09Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zsolt Vizi"
  - literal: "Marcell Dabis"
  - literal: "Norbert Deák"
  - literal: "Balázs Mindszenti"
  - literal: "Péter Kozák"
  - literal: "István Fehérváry"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18574"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "branching-river-network-flood-tracking"
    description: "Extending station-ordered peak-association graphs to branching river networks would require representing tributary stations and confluences explicitly, so that flood-wave paths can split and merge at junctions while preserving the acyclic, equivalence-class-based definition of flood waves. How to define a consistent ordering and admissible connection rules on a tree or general directed river network, and how to count flood waves across confluences without double counting, remain unresolved."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:21:09Z"
created_at: "2026-12-14T04:21:09Z"
---

# Graph-based flood-wave tracking from multi-station water-level time series: a case study on the Tisza River, Central Europe

**Authors**: Zsolt Vizi, Marcell Dabis, Norbert Deák, Balázs Mindszenti, Péter Kozák, István Fehérváry
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18574](https://arxiv.org/abs/2612.18574)

## Summary

The paper addresses reconstructing flood-wave propagation in regulated lowland rivers, where hydrograph peaks are delayed, attenuated, split, or merged between gauging stations. It introduces a graph-based framework in which local water-level peaks are vertices of a directed acyclic graph, with edges connecting temporally plausible peaks at consecutive downstream stations under prescribed propagation-time bounds. Flood waves are formalized as equivalence classes of characteristic paths, and a graph-reduction procedure enables section-level analysis that preserves flood-wave counts and peak-to-peak propagation times. Applied to long-term records from six gauging stations on the Tisza River, the method identifies 630 to 1,615 flood waves across five consecutive river sections, with mean propagation times of 2.65 to 4.09 days and apparent speeds of 39.0 to 83.1 km/day.

## Key Contributions

- A directed acyclic graph representation of local water-level peaks linked by prescribed propagation-time bounds for flood-wave tracking.
- Formal representation of flood waves as equivalence classes of characteristic paths that retains ambiguous peak associations.
- A graph-reduction procedure that enables section-level propagation analysis while preserving flood-wave counts and peak-to-peak times.
- Demonstration on six Tisza River gauging stations yielding 630 to 1,615 flood waves per section with mean propagation times of 2.65 to 4.09 days.

## Open Questions & Future Work

- [[branching-river-network-flood-tracking]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. Of the two open questions, the branching-network question was approved because it names a specific structural limitation (confluence handling and double counting) that bounds transferability of the method beyond single main-stem reaches. The parameter-sensitivity question was rejected because a threshold sensitivity analysis is a generic, routine next step tied to this paper's local settings rather than a reusable unresolved bottleneck.

### Approved Open Questions
- Branching river network tracking: Most real river systems are branching, and an unresolved treatment of confluences limits the transferability of graph-based flood-wave tracking beyond single main-stem reaches.

### Rejected Candidates
- [open_question] Sensitivity of peak-association graph parameters (`graph-parameter-sensitivity-event-association`) - generic: A routine sensitivity analysis of local thresholds is boilerplate future work specific to this paper's parameterization rather than a reusable unresolved mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2612.18574)
- [PDF](https://arxiv.org/pdf/2612.18574)

