---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Task-aligned bosonic quantum reservoir computing with SNAP encoding"
description: "The paper introduces a task-alignment framework for bosonic quantum reservoir computing (QRC), where selective number-dependent arbitrary phase (SNAP) encoding produces nonlinear input responses that hopping propagates through time, with first and second moments used as readout features. The authors analytically characterize the encoding-induced Fourier function space, derive input-dependent moment functions with delay-propagation recursions, and prove a finite-history fading-memory bound. A Legendre teacher model expresses targets in terms of nonlinear, delayed, interacting history functions, and nested projections decompose prediction risk into candidate-function, alignment, and readout terms, giving a configuration-selection criterion. Experiments on Mackey-Glass, ETT, and Weather datasets show task-aligned configurations improve forecasting accuracy and match or exceed state-of-the-art methods on several benchmarks."
resource: "https://arxiv.org/abs/2611.35726"
tags:
  - "quantum-reservoir-computing"
  - "reservoir-computing"
  - "time-series-forecasting"
  - "quantum-computing"
  - "quantum-machine-learning"
  - "forecasting-accuracy"
  - "nonlinear-systems"
  - "model-selection"
timestamp: "2026-11-30T04:22:37Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Lu-Fan Zhang"
  - literal: "Yusen Wu"
  - literal: "Yong-Pan Gao"
  - literal: "Chuan Wang"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35726"
paper_source: "arxiv"
architectures:
  - "Reservoir Computing"
concepts:
  []
datasets:
  []
open_questions:
  - name: "measurement-aware-readable-space-selection"
    description: "Configuration selection based on exact expectation values ignores the conditioning and sampling cost of accessible feature directions. Incorporating shot budgets and measurement-resource allocation into task-aligned selection of quantum reservoir configurations remains unresolved."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:22:37Z"
created_at: "2026-11-30T04:22:37Z"
---

# Task-aligned bosonic quantum reservoir computing with SNAP encoding

**Authors**: Lu-Fan Zhang, Yusen Wu, Yong-Pan Gao, Chuan Wang
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35726](https://arxiv.org/abs/2611.35726)

## Summary

The paper introduces a task-alignment framework for bosonic quantum reservoir computing (QRC), where selective number-dependent arbitrary phase (SNAP) encoding produces nonlinear input responses that hopping propagates through time, with first and second moments used as readout features. The authors analytically characterize the encoding-induced Fourier function space, derive input-dependent moment functions with delay-propagation recursions, and prove a finite-history fading-memory bound. A Legendre teacher model expresses targets in terms of nonlinear, delayed, interacting history functions, and nested projections decompose prediction risk into candidate-function, alignment, and readout terms, giving a configuration-selection criterion. Experiments on Mackey-Glass, ETT, and Weather datasets show task-aligned configurations improve forecasting accuracy and match or exceed state-of-the-art methods on several benchmarks.

## Key Contributions

- A task-alignment framework for bosonic QRC that decomposes prediction risk into candidate-function, alignment, and readout contributions with a configuration-selection criterion
- Analytical characterization of the SNAP-encoding-induced Fourier function space and delay-propagation recursions for input-dependent moment features, with a finite-history fading-memory bound
- A Legendre teacher model that expresses prediction targets in terms of nonlinear, delayed, and interacting history functions
- Empirical results on Mackey-Glass, ETT, and Weather datasets where task-aligned configurations improve forecasting accuracy and match or exceed state-of-the-art methods on several benchmarks

## Open Questions & Future Work

- [[measurement-aware-readable-space-selection]]

## Archivist Review

No concepts were proposed by the analysis, so none were approved. I approved only the measurement-aware selection question, which names a shot-noise bottleneck that recurs across quantum reservoir computing beyond this paper. The higher-order interaction question overlaps the existing higher-order delayed interactions note, and the ETT and Weather benchmarks are routine standard datasets, so they were rejected.

### Approved Open Questions
- Measurement-aware reservoir configuration selection: Selection based on ideal expectations may favor ill-conditioned or closely spaced feature directions whose estimation requires prohibitive numbers of shots, limiting physical implementability.

### Rejected Candidates
- [open_question] Interaction coverage beyond moment order (`higher-order-interaction-readout-coverage`) - duplicate_existing: Substantially overlaps the existing higher-order-delayed-interactions open question on capturing interactions beyond low-order moments.
- [dataset] ETT (`ett`) - low_impact: ETT is a routine standard forecasting benchmark rather than a distinctive dataset warranting a standalone note.
- [dataset] Weather (`weather`) - low_impact: The Weather benchmark is a routine standard forecasting benchmark rather than a distinctive dataset warranting a standalone note.

## Links

- [Abstract](https://arxiv.org/abs/2611.35726)
- [PDF](https://arxiv.org/pdf/2611.35726)

