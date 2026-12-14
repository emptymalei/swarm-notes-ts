---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Balancing Stability and Expressivity in Reservoir Computing"
description: "Reservoir computing is an effective framework for forecasting dynamical processes, but the relationship between reservoir structure, dynamics, and predictive accuracy is not fully understood. Existing stability-based theory based on consistency and generalized synchronization does not fully explain forecasting performance, so the authors introduce four reservoir expressivity measures (spatial, rate, spectral, and rank diversity) quantifying the diversity of reservoir responses to a common input. They establish a contraction condition tied to effective gain and a diversity-collapse criterion tied to effective connectivity as theoretical guarantees for consistency and response diversity. Experiments on the Lorenz, Rössler, and Thomas systems reveal two high-accuracy regimes, a classical regime and a high-performance thinned regime of sparse reservoirs with larger spectral scaling, where different diversity measures distinguish the regimes beyond what consistency captures."
resource: "https://arxiv.org/abs/2612.18872"
tags:
  - "reservoir-computing"
  - "stability-analysis"
  - "dynamical-systems"
  - "chaotic-systems"
  - "forecasting"
  - "theory"
  - "nonlinear-dynamics"
  - "spectral-analysis"
  - "time-series-forecasting"
  - "neuromorphic-computing"
timestamp: "2026-12-14T04:19:29Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Trevor Larsen"
  - literal: "Dallin Seyfried"
  - literal: "Benjamin Z. Webb"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18872"
paper_source: "arxiv"
architectures:
  - "Reservoir Computing"
concepts:
  - name: "reservoir-expressivity"
    description: "A family of four measures (spatial, rate, spectral, rank diversity) quantifying the diversity of reservoir responses to a common input."
datasets:
  []
open_questions:
  - name: "system-dependence-of-reservoir-proxies"
    description: "Consistency and diversity proxies vary little across the Lorenz, Rössler, and Thomas systems even though valid prediction time differs substantially between them. It is unresolved why these proxies are so similar across systems and whether measures exist that are more sensitive to system-specific forecasting performance."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:19:29Z"
created_at: "2026-12-14T04:19:29Z"
---

# Balancing Stability and Expressivity in Reservoir Computing

**Authors**: Trevor Larsen, Dallin Seyfried, Benjamin Z. Webb
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18872](https://arxiv.org/abs/2612.18872)

## Summary

Reservoir computing is an effective framework for forecasting dynamical processes, but the relationship between reservoir structure, dynamics, and predictive accuracy is not fully understood. Existing stability-based theory based on consistency and generalized synchronization does not fully explain forecasting performance, so the authors introduce four reservoir expressivity measures (spatial, rate, spectral, and rank diversity) quantifying the diversity of reservoir responses to a common input. They establish a contraction condition tied to effective gain and a diversity-collapse criterion tied to effective connectivity as theoretical guarantees for consistency and response diversity. Experiments on the Lorenz, Rössler, and Thomas systems reveal two high-accuracy regimes, a classical regime and a high-performance thinned regime of sparse reservoirs with larger spectral scaling, where different diversity measures distinguish the regimes beyond what consistency captures.

## Key Contributions

- Introduces four reservoir expressivity measures (spatial, rate, spectral, and rank diversity) to quantify diversity of reservoir responses to a common input.
- Proves a contraction condition linking consistency to effective gain and a diversity-collapse criterion linking response diversity to effective connectivity.
- Identifies two high-accuracy regimes on Lorenz, Rössler, and Thomas systems: the classical regime and a sparse, larger-spectral-scaling thinned regime.
- Shows that both high-accuracy regimes have high consistency while the expressivity measures separate them, indicating complementary information beyond consistency.
- Offers practical reservoir design principles based on balancing stability and expressivity.

## Open Questions & Future Work

- [[system-dependence-of-reservoir-proxies]]

## Key Concepts

- [[reservoir-expressivity]]: A family of four measures (spatial, rate, spectral, rank diversity) quantifying the diversity of reservoir responses to a common input.

## Archivist Review

No datasets were supplied as candidates, so none were approved. The reservoir-expressivity concept was approved because it is the paper's central, reusable measurement framework and is distinct from existing reservoir-geometry notes. The cross-system proxy question was approved as a substantial, reusable bottleneck, while the Rössler-specific island mechanism was rejected as too paper-local.

### Approved Concepts
- Reservoir Expressivity: The paper's central contribution is pairing stability theory with these expressivity measures to explain forecasting accuracy.

### Approved Open Questions
- System Dependence of Reservoir Proxies: Proxies that track forecasting accuracy across systems would enable reservoir design without costly closed-loop evaluation, while proxies that miss system-specific differences limit their practical use.

### Rejected Candidates
- [open_question] Dynamical Origin of Rössler Performance Island (`rossler-high-performance-island-mechanism`) - paper_local: The question concerns a single performance island observed for one specific attractor in this paper, so it is too tied to local experiments to warrant a permanent note.

## Links

- [Abstract](https://arxiv.org/abs/2612.18872)
- [PDF](https://arxiv.org/pdf/2612.18872)

