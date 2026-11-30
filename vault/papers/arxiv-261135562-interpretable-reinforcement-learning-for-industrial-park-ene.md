---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Interpretable Reinforcement Learning for Industrial Park Energy Management with Heterogeneous Batteries under Demand Response"
description: "The paper addresses industrial park dispatch that must balance demand response revenue against office comfort, EV departure requirements, and battery ageing, where neural policies are hard to constrain and inspect. It proposes DDPG-Lag, a constrained deep deterministic policy gradient agent with dual-ascent Lagrange multipliers that optimises net operating profit with chemistry-specific battery ageing costs, and distils its battery dispatch policy into shallow decision trees over physics-informed features. A residual tree controls HVAC through a model-predicted comfort projection, providing readable policy summaries alongside constraint enforcement. Case studies with outdoor temperature forecast errors and uncertain EV departures report 0.04 h average comfort violation and 98% departure compliance, with a 9.5% cost reduction versus a rule-based strategy. Compared with fixed-penalty DRL, comfort and departure violations fall by 99.9% and by 72.7% to 95.4% respectively."
resource: "https://arxiv.org/abs/2611.35562"
tags:
  - "reinforcement-learning"
  - "energy-management"
  - "demand-response"
  - "interpretability"
  - "energy-systems"
  - "battery-management-systems"
  - "industrial-applications"
  - "physics-informed-learning"
  - "control-theory"
  - "energy-efficiency"
timestamp: "2026-11-30T04:23:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Meng Yuan"
  - literal: "Tinghui Yan"
  - literal: "Zhezhuang Xu"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35562"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-11-30T04:23:22Z"
created_at: "2026-11-30T04:23:22Z"
---

# Interpretable Reinforcement Learning for Industrial Park Energy Management with Heterogeneous Batteries under Demand Response

**Authors**: Meng Yuan, Tinghui Yan, Zhezhuang Xu
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35562](https://arxiv.org/abs/2611.35562)

## Summary

The paper addresses industrial park dispatch that must balance demand response revenue against office comfort, EV departure requirements, and battery ageing, where neural policies are hard to constrain and inspect. It proposes DDPG-Lag, a constrained deep deterministic policy gradient agent with dual-ascent Lagrange multipliers that optimises net operating profit with chemistry-specific battery ageing costs, and distils its battery dispatch policy into shallow decision trees over physics-informed features. A residual tree controls HVAC through a model-predicted comfort projection, providing readable policy summaries alongside constraint enforcement. Case studies with outdoor temperature forecast errors and uncertain EV departures report 0.04 h average comfort violation and 98% departure compliance, with a 9.5% cost reduction versus a rule-based strategy. Compared with fixed-penalty DRL, comfort and departure violations fall by 99.9% and by 72.7% to 95.4% respectively.

## Key Contributions

- DDPG-Lag: a DDPG agent with dual-ascent Lagrange multipliers for constrained profit optimisation with chemistry-specific battery ageing costs in industrial parks
- Distillation of the DRL battery dispatch policy into shallow decision trees using physics-informed features for operator-readable policy summaries
- A residual tree HVAC controller using a model-predicted comfort projection, achieving 0.04 h average comfort violation under outdoor temperature forecast errors
- Achieves 98% EV departure compliance and a 9.5% cost reduction relative to a rule-based strategy under uncertain EV departures
- Reduces comfort and departure violations versus fixed-penalty DRL by 99.9% and 72.7% to 95.4% respectively

## Archivist Review

No standalone concepts or datasets were accepted; the method components are paper-specific and the evaluation uses no named public datasets.

## Links

- [Abstract](https://arxiv.org/abs/2611.35562)
- [PDF](https://arxiv.org/pdf/2611.35562)

