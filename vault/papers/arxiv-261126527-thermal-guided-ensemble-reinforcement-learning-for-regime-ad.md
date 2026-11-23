---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Thermal-Guided Ensemble Reinforcement Learning for Regime-Adaptive Short-Term GPU Power Forecasting in AI Data Centers"
description: "The paper addresses bursty, regime-dependent load in AI data centers (AIDCs) that complicates energy management and predictive grid control. It proposes a thermal-guided ensemble reinforcement learning framework in which a soft actor-critic agent with a simplex-preserving policy adaptively weights LSTM, TCN, and Transformer predictors at each time step based on realized errors. A thermal-guided neural correction models the ensemble residual, a sensitivity-projection regularizer enforces non-negative sensitivity of power to GPU utilization and temperature, and a Bayesian layer produces predictive distributions. On 1-second MIT Supercloud telemetry, the method reduces normalized MAE to about 1% across all computing regimes versus 4-11% for deep learning and ensemble baselines, with faster convergence and narrower prediction intervals than a DRL ensemble lacking thermal guidance."
resource: "https://arxiv.org/abs/2611.26527"
tags:
  - "reinforcement-learning"
  - "ensemble-learning"
  - "energy-forecasting"
  - "probabilistic-forecasting"
  - "uncertainty-quantification"
  - "GPU workloads"
  - "data-centers"
timestamp: "2026-11-23T04:23:27Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yuanshuo Zhang"
  - literal: "Ying Zhang"
  - literal: "Ziying Wang"
  - literal: "Fanping Sui"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26527"
paper_source: "arxiv"
architectures:
  - "LSTM"
  - "Transformer"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:23:27Z"
created_at: "2026-11-23T04:23:27Z"
---

# Thermal-Guided Ensemble Reinforcement Learning for Regime-Adaptive Short-Term GPU Power Forecasting in AI Data Centers

**Authors**: Yuanshuo Zhang, Ying Zhang, Ziying Wang, Fanping Sui
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26527](https://arxiv.org/abs/2611.26527)

## Summary

The paper addresses bursty, regime-dependent load in AI data centers (AIDCs) that complicates energy management and predictive grid control. It proposes a thermal-guided ensemble reinforcement learning framework in which a soft actor-critic agent with a simplex-preserving policy adaptively weights LSTM, TCN, and Transformer predictors at each time step based on realized errors. A thermal-guided neural correction models the ensemble residual, a sensitivity-projection regularizer enforces non-negative sensitivity of power to GPU utilization and temperature, and a Bayesian layer produces predictive distributions. On 1-second MIT Supercloud telemetry, the method reduces normalized MAE to about 1% across all computing regimes versus 4-11% for deep learning and ensemble baselines, with faster convergence and narrower prediction intervals than a DRL ensemble lacking thermal guidance.

## Key Contributions

- Soft actor-critic agent with simplex-preserving policy that adaptively weights LSTM, TCN, and Transformer predictors per time step, achieving about 1% normalized MAE across all computing regimes on 1-second MIT Supercloud telemetry
- Thermal-guided neural correction that estimates the ensemble residual using GPU temperature information
- Sensitivity-projection regularizer enforcing non-negative sensitivity of power to GPU utilization and temperature
- Bayesian probabilistic layer producing predictive distributions with narrower prediction intervals than a DRL ensemble without thermal guidance

## Archivist Review

No concept candidates were supplied, so none could be approved. The single open question is a narrow extension of this paper's own sensitivity constraints to additional GPU drivers, which is paper-local and overlaps existing physics-constrained entries in the vault. The MIT Supercloud dataset already exists in the vault as mit-supercloud-dataset, so it is rejected as a duplicate rather than re-added.

### Rejected Candidates
- [open_question] Physics-Consistent Multi-Driver GPU Power Forecasting (`physics-consistency-multi-driver-gpu-power`) - paper_local: The question is a narrow extension of this paper's own sensitivity constraints to memory utilization and active jobs, and it overlaps existing physics-constrained open questions in the vault without a broader unresolved bottleneck.
- [dataset] MIT Supercloud telemetry (`mit-supercloud-dataset`) - duplicate_existing: The MIT Supercloud dataset already has a canonical note in the vault as mit-supercloud-dataset.

## Links

- [Abstract](https://arxiv.org/abs/2611.26527)
- [PDF](https://arxiv.org/pdf/2611.26527)

