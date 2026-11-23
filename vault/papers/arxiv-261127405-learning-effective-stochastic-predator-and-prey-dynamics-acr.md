---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning effective stochastic predator and prey dynamics across physical and biological systems from limited data"
description: "The paper introduces TC-AdaNSDE, an adaptive neural stochastic differential equation with topology constraints for learning effective low-dimensional stochastic models of two-variable predator-prey dynamics from sparse observations. It combines flexible drift and correlated diffusion fields with density-adaptive local Kramers-Moyal moment estimates and soft phase-space constraints reflecting saddle behavior near extinction and local stability near coexistence. The authors argue that short-time trajectory error alone cannot assess diffusion accuracy, and recommend pairing it with distributional measures of one-step transitions and long-time phase-space occupancy. The framework is applied to turbulence and zonal flow energies from Hasegawa-Wakatani plasma simulations and to short ecological time series, where it reproduces short-horizon evolution and long-time invariant energy distributions in the sparse-data regime."
resource: "https://arxiv.org/abs/2611.27405"
tags:
  - "stochastic-differential-equations"
  - "dynamical-systems"
  - "stochastic-modeling"
  - "data-limited"
  - "nonlinear-dynamics"
  - "physics-informed-learning"
  - "stochastic-systems"
  - "neural-odes"
  - "sparse-data-modeling"
  - "stochastic-processes"
timestamp: "2026-11-23T04:18:02Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "J. C. Huang"
  - literal: "Z. S. Qu"
  - literal: "R. Varennes"
  - literal: "X. Garbet"
  - literal: "C. G. Wang"
  - literal: "C. Guet"
  - literal: "D. Niyato"
  - literal: "K. Lim"
  - literal: "V. Grandgirard"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27405"
paper_source: "arxiv"
architectures:
  - "Neural SDE"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:18:02Z"
created_at: "2026-11-23T04:18:02Z"
---

# Learning effective stochastic predator and prey dynamics across physical and biological systems from limited data

**Authors**: J. C. Huang, Z. S. Qu, R. Varennes, X. Garbet, C. G. Wang, C. Guet, D. Niyato, K. Lim, V. Grandgirard
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27405](https://arxiv.org/abs/2611.27405)

## Summary

The paper introduces TC-AdaNSDE, an adaptive neural stochastic differential equation with topology constraints for learning effective low-dimensional stochastic models of two-variable predator-prey dynamics from sparse observations. It combines flexible drift and correlated diffusion fields with density-adaptive local Kramers-Moyal moment estimates and soft phase-space constraints reflecting saddle behavior near extinction and local stability near coexistence. The authors argue that short-time trajectory error alone cannot assess diffusion accuracy, and recommend pairing it with distributional measures of one-step transitions and long-time phase-space occupancy. The framework is applied to turbulence and zonal flow energies from Hasegawa-Wakatani plasma simulations and to short ecological time series, where it reproduces short-horizon evolution and long-time invariant energy distributions in the sparse-data regime.

## Key Contributions

- Proposes TC-AdaNSDE, a neural SDE with topology constraints that jointly learns drift and correlated diffusion fields for two-variable predator-prey systems from sparse data.
- Introduces density-adaptive local Kramers-Moyal moment estimates combined with soft phase-space constraints near extinction saddles and coexistence stability.
- Shows on a known nonlinear stochastic system that short-time trajectory error is insufficient for diffusion accuracy and should be paired with one-step transition and long-time occupancy distribution measures.
- Demonstrates that TC-AdaNSDE reproduces short-horizon dynamics and long-time invariant energy distributions on Hasegawa-Wakatani plasma turbulence/zonal flow reductions and short ecological time series where deterministic and unconstrained stochastic fits fail.

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. Both open questions were judged against the policy of approving only substantial, reusable bottlenecks, and neither met that bar. The first duplicates an existing non-Markovian dynamics question in the vault, and the second is tied to a specific pooling choice in this paper's estimator, so nothing was approved.

### Rejected Candidates
- [open_question] Stochastic reduction beyond Markov and single attractor (`non-markovian-multi-attractor-stochastic-reduction`) - duplicate_existing: It substantially overlaps the existing vault questions learning-non-markovian-dynamical-systems and robust-da-non-markovian-systems, and adds only a multi-attractor extension of the same memory problem.
- [open_question] Local moment estimation with unequal intervals (`unequal-interval-moment-estimation-bias`) - paper_local: The bias arises from this paper's specific median-reference-interval pooling choice, and the question is not framed as a broadly unresolved bottleneck beyond this method.

## Links

- [Abstract](https://arxiv.org/abs/2611.27405)
- [PDF](https://arxiv.org/pdf/2611.27405)

