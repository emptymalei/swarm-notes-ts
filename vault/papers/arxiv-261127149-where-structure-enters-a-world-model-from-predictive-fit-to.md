---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Where Structure Enters a World Model: From Predictive Fit to Physical Rollout"
description: "The paper studies how incorporating physical structure into predictive world models improves physically coherent long-horizon behavior without abandoning predictive objectives. For token-based models of planetary motion, it finds that angular-momentum supervision improves autonomous next-token forecasting, while temporal regularization benefits depend on the accompanying physical objective and representation. For JEPA-style visual models of mechanical systems, generating rollouts through supervised energy-based dynamics heads yields more faithful trajectories and phase-space evolution. The authors show that auxiliary physical readouts or local acceleration estimates do not automatically yield reliable long-horizon rollouts, and evaluate generalization across initial conditions and physical parameter shifts. The central lesson is that physical inductive biases must both shape representations and be used to generate future states."
resource: "https://arxiv.org/abs/2611.27149"
tags:
  - "world-models"
  - "physics-informed-ml"
  - "representation-learning"
  - "long-horizon-tasks"
  - "generalization"
  - "dynamical-systems"
  - "energy-based-models"
  - "model-evaluation"
timestamp: "2026-11-23T04:19:26Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Panayiotis Christou"
  - literal: "Satyapragnya Kar"
  - literal: "Flavjo Xhelollari"
  - literal: "Parijat Dube"
  - literal: "Rajarshi Das"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27149"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "body-count-invariance-in-joint-predictors"
    description: "Joint predictors can change the forecast of an existing body when a noninteracting body is added or reordered, even though its true trajectory is unchanged. Normalizing messages does not resolve this failure. One proposed direction is factorized inference, which runs a frozen predictor independently on each pair and combines the results. Achieving body-count invariance without relying on factorization, and extending it to learned interacting bodies, remains unresolved."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:19:26Z"
created_at: "2026-11-23T04:19:26Z"
---

# Where Structure Enters a World Model: From Predictive Fit to Physical Rollout

**Authors**: Panayiotis Christou, Satyapragnya Kar, Flavjo Xhelollari, Parijat Dube, Rajarshi Das
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27149](https://arxiv.org/abs/2611.27149)

## Summary

The paper studies how incorporating physical structure into predictive world models improves physically coherent long-horizon behavior without abandoning predictive objectives. For token-based models of planetary motion, it finds that angular-momentum supervision improves autonomous next-token forecasting, while temporal regularization benefits depend on the accompanying physical objective and representation. For JEPA-style visual models of mechanical systems, generating rollouts through supervised energy-based dynamics heads yields more faithful trajectories and phase-space evolution. The authors show that auxiliary physical readouts or local acceleration estimates do not automatically yield reliable long-horizon rollouts, and evaluate generalization across initial conditions and physical parameter shifts. The central lesson is that physical inductive biases must both shape representations and be used to generate future states.

## Key Contributions

- Shows that angular-momentum supervision improves autonomous next-token forecasting for token-based planetary motion models.
- Demonstrates that temporal regularization benefits depend on the accompanying physical objective and representation.
- Shows that supervised energy-based dynamics heads used for rollouts yield more faithful trajectories and phase-space evolution in JEPA-style visual models of mechanical systems.
- Finds that improvements in auxiliary physical readouts or local acceleration estimates do not automatically translate into reliable long-horizon behavior.
- Evaluates generalization across initial conditions and physical parameter shifts, identifying where benefits persist and where they are limited.

## Open Questions & Future Work

- [[body-count-invariance-in-joint-predictors]]

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. The open question on body-count invariance was approved because it names a specific structural failure mode in joint multi-body predictors that is not yet covered in the vault and is likely to recur. The parameter identifiability question was rejected because it substantially duplicates existing identifiability entries in the vault.

### Approved Open Questions
- Body-count invariance in joint predictors: Robustness to changes in the number of bodies is needed before learned multi-body world models can be trusted for planning in scenes with varying object counts.

### Rejected Candidates
- [open_question] Parameter identifiability from observations (`parameter-identifiability-from-observations`) - duplicate_existing: The general identifiability problem overlaps heavily with existing vault entries such as parameter-identifiability-in-pg-node and interaction-identifiability-biases.

## Links

- [Abstract](https://arxiv.org/abs/2611.27149)
- [PDF](https://arxiv.org/pdf/2611.27149)

