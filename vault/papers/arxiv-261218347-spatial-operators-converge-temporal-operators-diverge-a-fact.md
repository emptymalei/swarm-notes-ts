---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Spatial Operators Converge, Temporal Operators Diverge: A Factorial Study of Representational Identity in Traffic Forecasting"
description: "This paper studies spatiotemporal graph neural networks for traffic forecasting by factorially exchanging the spatial slot (GCN or GAT) and temporal slot (BiLSTM or Transformer) in an otherwise identical template. Representational change is measured with 13 positionally matched probes using centered kernel alignment calibrated against random-initialisation variance, across 100 trained models on five road networks in three countries. Although MAE differences between configurations are only about 1%, swapping the temporal operator moves the learned representation 3.4 to 8.0 times the initialisation noise floor, whereas swapping the spatial operator barely exceeds it. Gradient analysis indicates both spatial operators receive comparable optimisation pressure, so they converge rather than being neglected, and Dirichlet energy rises with depth, ruling out oversmoothing as the explanation for shallow designs. The results suggest representational compatibility across datasets depends on the temporal module, motivating reallocation of STGNN design effort toward the temporal component."
resource: "https://arxiv.org/abs/2612.18347"
tags:
  - "spatiotemporal-forecasting"
  - "traffic-forecasting"
  - "graph-neural-networks"
  - "representation-learning"
  - "transformer"
  - "empirical-study"
  - "deep-learning"
timestamp: "2026-12-14T04:22:21Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Soban Nasir Lone"
  - literal: "Hamza Begic"
  - literal: "Constantinos Antoniou"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18347"
paper_source: "arxiv"
architectures:
  - "GCN"
  - "GAT"
  - "LSTM"
  - "Transformer"
concepts:
  []
datasets:
  []
open_questions:
  - name: "oversmoothing-depth-sweep-stgnn"
    description: "It remains unclear at what depth oversmoothing begins to bind in spatiotemporal graph neural networks for traffic forecasting, and whether the conventional two-block depth is optimal. Measuring Dirichlet energy across deeper stacks, and whether the energy trajectory changes at greater depths, is an unresolved question."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:22:21Z"
created_at: "2026-12-14T04:22:21Z"
---

# Spatial Operators Converge, Temporal Operators Diverge: A Factorial Study of Representational Identity in Traffic Forecasting

**Authors**: Soban Nasir Lone, Hamza Begic, Constantinos Antoniou
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18347](https://arxiv.org/abs/2612.18347)

## Summary

This paper studies spatiotemporal graph neural networks for traffic forecasting by factorially exchanging the spatial slot (GCN or GAT) and temporal slot (BiLSTM or Transformer) in an otherwise identical template. Representational change is measured with 13 positionally matched probes using centered kernel alignment calibrated against random-initialisation variance, across 100 trained models on five road networks in three countries. Although MAE differences between configurations are only about 1%, swapping the temporal operator moves the learned representation 3.4 to 8.0 times the initialisation noise floor, whereas swapping the spatial operator barely exceeds it. Gradient analysis indicates both spatial operators receive comparable optimisation pressure, so they converge rather than being neglected, and Dirichlet energy rises with depth, ruling out oversmoothing as the explanation for shallow designs. The results suggest representational compatibility across datasets depends on the temporal module, motivating reallocation of STGNN design effort toward the temporal component.

## Key Contributions

- Factorial 2x2 study showing temporal operator choice (BiLSTM vs Transformer) moves learned representations 3.4 to 8.0 times the initialisation noise floor, while spatial operator (GCN vs GAT) barely clears it, across 100 trained models.
- Gradient measurements showing the spatial slot receives at least as much optimisation pressure as the temporal slot, so spatial operators converge rather than being neglected.
- Dirichlet energy analysis showing it increases with depth in every configuration, so oversmoothing does not explain shallow designs conventional in the literature.
- Cross-cluster analysis showing dataset representational compatibility depends on the temporal module, with the generalising structure formed in the first block and lost in the second.
- Recommendation to reallocate STGNN design effort toward the temporal component and to compute representational compatibility screens on the deployment architecture.

## Open Questions & Future Work

- [[oversmoothing-depth-sweep-stgnn]]

## Archivist Review

No concept or dataset candidates were proposed, so nothing was approved in those categories. The open-question standard was to keep only a substantial, reusable bottleneck: the oversmoothing depth threshold in graph networks qualifies as a general question. The learned-adjacency question overlaps an existing vault question on dynamic graph construction, and the freezing-protocol question duplicates the existing cross-dataset transfer question, so both were rejected.

### Approved Open Questions
- Depth limits of STGNN oversmoothing: Determines whether shallow STGNN depth is a genuine optimum or merely a precaution, which affects architecture design choices across the field.

### Rejected Candidates
- [open_question] Spatial null under learned adjacency (`spatial-operator-learned-adjacency`) - duplicate_existing: Overlaps the existing vault question on dynamic graph construction for spatiotemporal modeling and is tied to this paper's specific spatial-null finding.
- [open_question] Validating layer-wise freezing for transfer (`transfer-freeze-block-validation`) - duplicate_existing: A paper-local transfer protocol hypothesis that duplicates the existing cross-dataset knowledge transfer open question and lacks a broader unresolved mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2612.18347)
- [PDF](https://arxiv.org/pdf/2612.18347)

