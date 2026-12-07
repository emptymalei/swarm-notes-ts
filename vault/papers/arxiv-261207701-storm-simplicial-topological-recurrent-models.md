---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "STORM: Simplicial Topological Recurrent Models"
description: "STORM introduces recurrent architectures defined on simplicial complexes, embedding simplicial operators into GRU-style memory gates so that higher-order topology shapes hidden-state dynamics over time. The authors prove permutation equivariance, finite-horizon stability under bounded admissible topology perturbations, and a Rademacher-complexity generalization bound with explicit temporal dependence. Experiments on four traffic, hydraulic, and power-system datasets show STORM outperforms strong baselines at long forecasting horizons, with error reductions up to 50%. For node-only forecasting, STORM and the lighter LightSTORM are competitive with strong graph models, with LightSTORM using up to roughly two orders of magnitude fewer parameters."
resource: "https://arxiv.org/abs/2612.07701"
tags:
  - "time-series-forecasting"
  - "graph-neural-networks"
  - "spatio-temporal-forecasting"
  - "long-horizon-tasks"
  - "traffic-forecasting"
  - "stability-analysis"
  - "generalization"
  - "recurrent-depth"
  - "spatio-temporal-modeling"
  - "graph-signals"
timestamp: "2026-12-07T04:19:03Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Mohamed Salah Jebali"
  - literal: "Claudio Battiloro"
  - literal: "Elvin Isufi"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07701"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "orientation-equivariant-gated-recurrence"
    description: "Designing a gated recurrent architecture that is fully orientation-equivariant remains unsolved. It would require separating orientation-equivariant candidate dynamics from orientation-invariant gating signals, whereas current gated cells are orientation-sensitive and depend on a fixed orientation convention."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:19:03Z"
created_at: "2026-12-07T04:19:03Z"
---

# STORM: Simplicial Topological Recurrent Models

**Authors**: Mohamed Salah Jebali, Claudio Battiloro, Elvin Isufi
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07701](https://arxiv.org/abs/2612.07701)

## Summary

STORM introduces recurrent architectures defined on simplicial complexes, embedding simplicial operators into GRU-style memory gates so that higher-order topology shapes hidden-state dynamics over time. The authors prove permutation equivariance, finite-horizon stability under bounded admissible topology perturbations, and a Rademacher-complexity generalization bound with explicit temporal dependence. Experiments on four traffic, hydraulic, and power-system datasets show STORM outperforms strong baselines at long forecasting horizons, with error reductions up to 50%. For node-only forecasting, STORM and the lighter LightSTORM are competitive with strong graph models, with LightSTORM using up to roughly two orders of magnitude fewer parameters.

## Key Contributions

- Simplicial recurrent architecture that embeds simplicial operators into memory gates so topology shapes hidden-state dynamics across nodes, edges, and higher-order groups
- Proofs of permutation equivariance, finite-horizon stability to bounded topology perturbations, and a Rademacher-complexity generalization bound with explicit temporal dependence
- Up to 50% error reduction over strongest baselines at long forecasting horizons on four traffic, hydraulic, and power-system datasets
- LightSTORM variant competitive with strong graph forecasting models using up to ~100x fewer parameters on node-only forecasting
- Ablations showing cross-order coupling and topology-aware hidden-state dynamics contribute even without observed edge inputs

## Open Questions & Future Work

- [[orientation-equivariant-gated-recurrence]]

## Archivist Review

Concepts and datasets were rejected because the core architecture is paper-local and no named standalone datasets were given. Of the two open questions, I approved only the orientation-equivariant gated recurrence gap, which is a specific, technically substantial symmetry problem likely to recur in simplicial and topological sequence models. The cross-order coupling question was rejected as overlapping with existing higher-order predictive-advantage questions in the vault.

### Approved Open Questions
- Orientation-equivariant gated recurrence: Orientation equivariance is a symmetry property of simplicial networks that affects generalization and robustness, and the gap between linear filter equivariance and nonlinear gated equivariance is a substantial technical issue.

### Rejected Candidates
- [open_question] Cross-order coupling in recurrent states (`cross-order-coupling-in-recurrent-states`) - duplicate_existing: Overlaps substantially with existing vault questions on the predictive advantage of higher-order structures, and is framed around this paper's specific architecture.

## Links

- [Abstract](https://arxiv.org/abs/2612.07701)
- [PDF](https://arxiv.org/pdf/2612.07701)

