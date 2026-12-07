---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Spiking neural network initialization for scale-invariant stabilization at any spike rate"
description: "Spiking neural networks suffer from spike-rate collapse, where binary outputs, temporal leak, and reset-induced membrane drops suppress activity over time and across depth, and prior initialization methods address only parts of this problem. The authors derive closed-form weight and bias distributions, yielding the data-agnostic Closed-Form Stable (CFS) method, which uses a bias correction to hold each neuron at a target spike rate that is stationary across time and depth and scale-invariant in width. In controlled 30-layer simulations CFS reaches the target rate at the neuron level, unlike the alternatives tested. For settings where the ideal spike rate is unknown, they propose the maximum-entropy Bernoulli rate p=0.5 as a default that avoids dead and saturated neurons. This default ranks first across time-series classification, neuromorphic classification, and continuous-control reinforcement learning without per-task tuning."
resource: "https://arxiv.org/abs/2612.07709"
tags:
  - "neural-networks"
  - "deep-learning"
  - "time-series-classification"
  - "reinforcement-learning"
  - "training-paradigm"
  - "control"
  - "efficient-training"
  - "neuromorphic-computing"
timestamp: "2026-12-07T04:18:46Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Reinier Willem Vos"
  - literal: "Aurora Micheli"
  - literal: "Nergis Tomen"
  - literal: "Christophe De Wagter"
  - literal: "Jan van Gemert"
  - literal: "Sander M. Bohté"
  - literal: "Guido C. H. E. de Croon"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07709"
paper_source: "arxiv"
architectures:
  - "Spiking Neural Network"
concepts:
  - name: "spike-rate-collapse"
    description: "The suppression of activity propagation in spiking neural networks over time (via recurrence and reset) and across depth, causing neurons to fire at vanishing rates."
datasets:
  []
open_questions:
  - name: "spike-rate-collapse-recurrence-reset"
    description: "Forward signal statistics can be fixed in closed form at initialization, but it remains unresolved whether backward gradient flow is well conditioned through the same recurrent spiking stack. Performance still declines with depth even when forward statistics are held on target, so the backward-pass problem is a separate unsolved bottleneck."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:18:46Z"
created_at: "2026-12-07T04:18:46Z"
---

# Spiking neural network initialization for scale-invariant stabilization at any spike rate

**Authors**: Reinier Willem Vos, Aurora Micheli, Nergis Tomen, Christophe De Wagter, Jan van Gemert, Sander M. Bohté, Guido C. H. E. de Croon
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07709](https://arxiv.org/abs/2612.07709)

## Summary

Spiking neural networks suffer from spike-rate collapse, where binary outputs, temporal leak, and reset-induced membrane drops suppress activity over time and across depth, and prior initialization methods address only parts of this problem. The authors derive closed-form weight and bias distributions, yielding the data-agnostic Closed-Form Stable (CFS) method, which uses a bias correction to hold each neuron at a target spike rate that is stationary across time and depth and scale-invariant in width. In controlled 30-layer simulations CFS reaches the target rate at the neuron level, unlike the alternatives tested. For settings where the ideal spike rate is unknown, they propose the maximum-entropy Bernoulli rate p=0.5 as a default that avoids dead and saturated neurons. This default ranks first across time-series classification, neuromorphic classification, and continuous-control reinforcement learning without per-task tuning.

## Key Contributions

- Closed-form weight and bias initialization (CFS) that jointly accounts for temporal recurrence, refractory reset, and depth-wise signal propagation in SNNs
- A bias correction that holds each neuron at any target spike rate, stationary across time and depth and scale-invariant in width
- Empirical validation in 30-layer simulations where CFS attains the target rate at neuron-specific level, unlike alternatives tested
- A data-agnostic default of maximum-entropy Bernoulli rate p=0.5 that ranks first across time-series classification, neuromorphic classification, and continuous-control RL without per-paradigm tuning

## Open Questions & Future Work

- [[spike-rate-collapse-recurrence-reset]]

## Key Concepts

- [[spike-rate-collapse]]: The suppression of activity propagation in spiking neural networks over time (via recurrence and reset) and across depth, causing neurons to fire at vanishing rates.

## Archivist Review

I applied a scarce standard: only the spike-rate collapse concept was approved, since it names a recurring SNN failure mode that future papers would reuse. The CFS method and maximum-entropy default are paper-specific and were not offered as standalone candidates. The backward gradient-flow question was approved as a substantial unresolved bottleneck in deep recurrent spiking stacks, while the task-optimal spike-rate question was rejected as a narrow tuning issue. No datasets were named as central evaluation resources, so none were approved.

### Approved Concepts
- Spike-Rate Collapse: The paper centers its initialization derivation on jointly preventing this failure mode in both temporal and depth dimensions.

### Approved Open Questions
- Gradient flow in recurrent spiking stacks: Depth-induced performance drops persist despite stable forward statistics, so forward initialization alone does not explain or remove them; a tractable backward-pass formulation would be broadly reusable across SNN initialization and training work.

### Rejected Candidates
- [open_question] Task-optimal initial spike rate selection (`optimal-operating-spike-rate`) - low_impact: It concerns tuning a single design variable for this paper's benchmarks and does not identify a broader mechanism or bottleneck beyond the two operating points tested.

## Links

- [Abstract](https://arxiv.org/abs/2612.07709)
- [PDF](https://arxiv.org/pdf/2612.07709)

