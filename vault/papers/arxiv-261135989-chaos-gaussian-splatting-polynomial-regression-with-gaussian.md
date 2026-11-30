---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Chaos Gaussian Splatting: Polynomial Regression with Gaussian Splats for Chaotic Maps with Gradient Discontinuities"
description: "Polynomial regression forecasts noise-free, fully observed, low-dimensional chaotic systems almost to machine precision, but many one-step chaotic maps contain kinks or are observed through a single coordinate, violating low-degree polynomial assumptions. The authors introduce chaos Gaussian splatting (CGS), which models a map as a polynomial trend plus local Gaussian-splat quadratics that are split, pruned, and fitted in closed form, with a compact mode and a full mode that combines six splat fields and uses a referee to locate kinks. In a pre-registered test across ten chaotic systems, full mode achieved lower one-step error than the S-map and Farmer-Sidorowich predictors on every unit, with median error 72 times lower at a 24x slower prediction speed. On kinked scalar maps, compact mode met accuracy targets more often and used 25-76 times less memory than local competitors, while under substantial observation noise all methods performed comparably, and on a measured laser series CGS was not more accurate than the S-map."
resource: "https://arxiv.org/abs/2611.35989"
tags:
  - "chaotic-systems"
  - "time-series-forecasting"
  - "nonlinear-dynamics"
  - "nonparametric-methods"
  - "gaussian-processes"
  - "forecasting-accuracy"
  - "dynamical-systems"
  - "model-selection"
timestamp: "2026-11-30T04:21:12Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Daniel Ortiz Valete"
  - literal: "Gonzalo Travieso"
  - literal: "Odemir Martinez Bruno"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35989"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "high-dimensional-splat-scaling"
    description: "Whether Gaussian-splat or partition-of-unity local polynomial models can be made to scale to high-dimensional delay windows or full-state systems, without exceeding memory and fitting budgets, remains unresolved. Current splat fields have a per-splat coefficient count that grows quadratically with window length, and the required number of splats grows with dimension, so such models become impractical at moderate dimension."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T04:21:12Z"
created_at: "2026-11-30T04:21:12Z"
---

# Chaos Gaussian Splatting: Polynomial Regression with Gaussian Splats for Chaotic Maps with Gradient Discontinuities

**Authors**: Daniel Ortiz Valete, Gonzalo Travieso, Odemir Martinez Bruno
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35989](https://arxiv.org/abs/2611.35989)

## Summary

Polynomial regression forecasts noise-free, fully observed, low-dimensional chaotic systems almost to machine precision, but many one-step chaotic maps contain kinks or are observed through a single coordinate, violating low-degree polynomial assumptions. The authors introduce chaos Gaussian splatting (CGS), which models a map as a polynomial trend plus local Gaussian-splat quadratics that are split, pruned, and fitted in closed form, with a compact mode and a full mode that combines six splat fields and uses a referee to locate kinks. In a pre-registered test across ten chaotic systems, full mode achieved lower one-step error than the S-map and Farmer-Sidorowich predictors on every unit, with median error 72 times lower at a 24x slower prediction speed. On kinked scalar maps, compact mode met accuracy targets more often and used 25-76 times less memory than local competitors, while under substantial observation noise all methods performed comparably, and on a measured laser series CGS was not more accurate than the S-map.

## Key Contributions

- Chaos Gaussian splatting (CGS) models chaotic maps as polynomial trend plus closed-form fitted local Gaussian-splat quadratics, reducing to polynomial regression when sufficient.
- Full mode combines six splat fields with a referee that locates kinks, achieving lower one-step error than S-map and Farmer-Sidorowich on every unit in a pre-registered test, with median error 72 times lower.
- Compact mode meets Farmer-Sidorowich accuracy targets in 67 of 89 runs on six kinked scalar maps while using 25-76 times less memory than local models meeting the target.
- Closed-loop forecasts outlast S-map, Farmer-Sidorowich, and echo state network baselines by 1 to 7 steps on every map unit.
- Under dominant observation noise, methods agree within a factor of 1.5 in 35 of 36 cases, and CGS is not more accurate than S-map on a measured laser series.

## Limitations

Full mode predicts 24 times more slowly than baselines; under dominant observation noise the methods' errors agree and CGS offers no accuracy advantage; on a measured laser series CGS was not more accurate than the S-map.

## Open Questions & Future Work

- [[high-dimensional-splat-scaling]]

## Archivist Review

The analysis supplied no concept or dataset candidates, so none could be approved or rejected at those levels. Of the two open-question candidates, the curse-of-dimensionality bottleneck for local chaotic-map models is a general, reusable scaling limit and was approved as a distinct question. The kink-localisation candidate was rejected as too tied to this paper's piecewise-smooth test maps and its splat-specific hinge setup.

### Approved Open Questions
- Scaling local splat models to high dimension: Many real chaotic systems and spatiotemporal benchmarks have high-dimensional state spaces, so a local method that cannot scale past roughly 16 delay values limits practical forecasting reach.

### Rejected Candidates
- [open_question] Kink localisation in delay space with few points (`kink-hyperplane-data-efficiency`) - paper_local: The question is tied to this paper's hinge-based splat setup and specific kinked test maps rather than a broadly recurring unresolved bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.35989)
- [PDF](https://arxiv.org/pdf/2611.35989)

