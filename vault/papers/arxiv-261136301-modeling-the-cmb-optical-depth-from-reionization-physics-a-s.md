---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Modeling the CMB Optical Depth from Reionization Physics: A Symbolic Regression Approach"
description: "The paper addresses the cost of evaluating the CMB optical depth τ from reionization codes, which depend on cosmological and astrophysical parameters and are slow to run. The authors apply PySR, an automated symbolic regression algorithm, to emulate the τ predictions of three codes: 21cmFAST, AMBER, and Zeus21. Emulation errors Δτ are reported to be below 10^-3 across these codes. Symbolic regression also yields reparametrizations that map one code's parameters onto another's, enabling a fair cross-code comparison of τ predictions. As an application, a Fisher forecast combining 21 cm, CMB, and galaxy survey data shows that modeling differences between codes produce meaningful parameter biases."
resource: "https://arxiv.org/abs/2611.36301"
tags:
  - "symbolic-regression"
  - "cosmology"
  - "astrophysics"
  - "surrogate-modeling"
  - "scientific-machine-learning"
  - "fisher-forecast"
  - "parameter-estimation"
  - "model-discovery"
timestamp: "2026-11-30T04:18:55Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Marek Detière-Venkatesh"
  - literal: "Adrian Liu"
  - literal: "Debanjan Sarkar"
  - literal: "Wassim Tenachi"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36301"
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
processed_at: "2026-11-30T04:18:55Z"
created_at: "2026-11-30T04:18:55Z"
---

# Modeling the CMB Optical Depth from Reionization Physics: A Symbolic Regression Approach

**Authors**: Marek Detière-Venkatesh, Adrian Liu, Debanjan Sarkar, Wassim Tenachi
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36301](https://arxiv.org/abs/2611.36301)

## Summary

The paper addresses the cost of evaluating the CMB optical depth τ from reionization codes, which depend on cosmological and astrophysical parameters and are slow to run. The authors apply PySR, an automated symbolic regression algorithm, to emulate the τ predictions of three codes: 21cmFAST, AMBER, and Zeus21. Emulation errors Δτ are reported to be below 10^-3 across these codes. Symbolic regression also yields reparametrizations that map one code's parameters onto another's, enabling a fair cross-code comparison of τ predictions. As an application, a Fisher forecast combining 21 cm, CMB, and galaxy survey data shows that modeling differences between codes produce meaningful parameter biases.

## Key Contributions

- Demonstrates PySR symbolic regression emulates reionization codes 21cmFAST, AMBER, and Zeus21 for τ with errors below 10^-3
- Shows symbolic regression enables reparametrization of one reionization code's parameters in terms of another's, allowing fair cross-code τ comparison
- Performs a Fisher forecast combining 21 cm, CMB, and galaxy surveys that reveals code-dependent modeling differences causing parameter biases

## Archivist Review

No concept or dataset candidates were proposed, and the two open questions did not meet the bar for permanent notes. The accuracy-gap question substantially overlaps the existing symbolic-vs-neural-inference-scalability open question, so it was rejected as a duplicate. The reionization-observables extension is routine future-work framing without a specific unresolved mechanism, so it was rejected as low impact.

### Rejected Candidates
- [open_question] Symbolic Regression Accuracy Gap for Complex Simulators (`symbolic-regression-accuracy-gap-complex-simulators`) - duplicate_existing: This overlaps closely with the existing open question symbolic-vs-neural-inference-scalability on the same symbolic-versus-neural emulator trade-off.
- [open_question] Symbolic Regression for Reionization Observables Beyond Tau (`symbolic-regression-beyond-optical-depth-reionization`) - low_impact: Extending symbolic regression to other observables is boilerplate future work that does not identify a specific unresolved mechanism or bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.36301)
- [PDF](https://arxiv.org/pdf/2611.36301)

