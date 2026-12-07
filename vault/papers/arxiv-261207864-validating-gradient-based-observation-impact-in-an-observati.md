---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Validating Gradient-Based Observation Impact in an Observation-Driven Neural Weather Model"
description: "Forecast sensitivity to observation impact (FSOI) estimates how observations affect forecast error, and this work evaluates its numerical accuracy in the Observation-Centric Estimation and Learning for Outlook Trajectories (OCELOT) neural weather model. Directional finite-difference tests across three perturbation sizes support local gradient accuracy for three observation-space verification metrics, using nine observing systems. Two-endpoint FSOI matches the sign of realized forecast-error change in all 694 combined background-replacement evaluations across January, April, July, and October 2025, with monthly median closure ratios of 0.974-1.017. Path integration refinements improve closure, with seventeen-point integration bringing SEVIRI ASR cases to ratios of 0.998-1.001, identifying path quadrature error as the source of earlier discrepancies. The results support FSOI as a conditional diagnostic for neural weather models and show that individual-instrument effects need direct validation even when combined closure is strong."
resource: "https://arxiv.org/abs/2612.07864"
tags:
  - "numerical-weather-prediction"
  - "weather-forecasting"
  - "model-evaluation"
  - "sensitivity-analysis"
  - "neural-networks"
timestamp: "2026-12-07T04:16:46Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Azadeh Gholoubi"
  - literal: "Daniel Holdaway"
  - literal: "Andrew Collard"
  - literal: "Daryl Kleist"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07864"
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
processed_at: "2026-12-07T04:16:46Z"
created_at: "2026-12-07T04:16:46Z"
---

# Validating Gradient-Based Observation Impact in an Observation-Driven Neural Weather Model

**Authors**: Azadeh Gholoubi, Daniel Holdaway, Andrew Collard, Daryl Kleist
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07864](https://arxiv.org/abs/2612.07864)

## Summary

Forecast sensitivity to observation impact (FSOI) estimates how observations affect forecast error, and this work evaluates its numerical accuracy in the Observation-Centric Estimation and Learning for Outlook Trajectories (OCELOT) neural weather model. Directional finite-difference tests across three perturbation sizes support local gradient accuracy for three observation-space verification metrics, using nine observing systems. Two-endpoint FSOI matches the sign of realized forecast-error change in all 694 combined background-replacement evaluations across January, April, July, and October 2025, with monthly median closure ratios of 0.974-1.017. Path integration refinements improve closure, with seventeen-point integration bringing SEVIRI ASR cases to ratios of 0.998-1.001, identifying path quadrature error as the source of earlier discrepancies. The results support FSOI as a conditional diagnostic for neural weather models and show that individual-instrument effects need direct validation even when combined closure is strong.

## Key Contributions

- Directional finite-difference tests confirm local gradient accuracy of FSOI in OCELOT across three verification metrics and three perturbation sizes.
- Two-endpoint FSOI agrees in sign with realized forecast-error change in all 694 combined background-replacement evaluations, with monthly median closure ratios of 0.974-1.017.
- Seventeen-point path integration yields closure ratios of 0.998-1.001 in all 12 SEVIRI ASR cases, attributing earlier discrepancies to path quadrature error.
- Single-instrument replacement closure ratios of 0.823-0.991 reveal that individual-instrument effects require direct validation even when combined closure is strong.

## Limitations

Individual-instrument closure is weaker than combined closure, and satellite contributions depend on the verification network; FSOI is presented as a conditional diagnostic.

## Archivist Review

No concepts or datasets met the novelty and reusability bar; the paper is primarily a validation study of an existing diagnostic.

## Links

- [Abstract](https://arxiv.org/abs/2612.07864)
- [PDF](https://arxiv.org/pdf/2612.07864)

