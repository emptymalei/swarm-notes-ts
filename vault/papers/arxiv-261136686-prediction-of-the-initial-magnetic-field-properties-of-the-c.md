---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Prediction of the Initial Magnetic Field Properties of the CMEs Based on Simulated L1 Dynamics"
description: "The paper addresses the inverse problem of recovering the initial Gibson-Low flux rope parameters of coronal mass ejections (CMEs) from their in-situ time series at L1, kinematic properties, and background solar wind conditions, rather than relying on iterative forward modeling. The authors train and compare time-series-forest, LSTM-based recurrent models, and Transformers on a grid of over 23,000 GAMERA-GL MHD simulations, mapping L1 time series and spherical harmonic background context to GL parameters. The Transformer was selected as it outperformed other approaches on every target, while chirality proved unpredictable above chance, so the final model targets the three continuous flux-rope parameters. For CMEs delivering peak |B| > 20 nT, the model reaches R2 values of 0.967 (TOPMORPH), 0.860 (Bpar), and 0.833 (orientation), indicating that L1 dynamics carry substantial recoverable information about initial CME magnetic structure."
resource: "https://arxiv.org/abs/2611.36686"
tags:
  - "space-weather-forecasting"
  - "solar-physics"
  - "transformer-based-modeling"
  - "inverse-problem"
  - "physics-informed-ml"
  - "time-series-analysis"
  - "surrogate-modeling"
  - "predictive-modeling"
  - "data-driven-control"
  - "model-interpretability"
timestamp: "2026-11-30T04:17:08Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Djalil Sawadogo"
  - literal: "Dustin Kempton"
  - literal: "Viacheslav M Sadykov"
  - literal: "Elena Provornikova"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36686"
paper_source: "arxiv"
architectures:
  - "Transformer"
  - "LSTM"
concepts:
  []
datasets:
  []
open_questions:
  - name: "posterior-uncertainty-inverse-flux-rope"
    description: "Deterministic regressors return a single point estimate and give no indication of which predictions are ambiguous when different flux-rope configurations yield similar L1 signatures. An open direction is to reformulate the inversion as posterior estimation of flux-rope parameters given in-situ observations, quantifying per-parameter uncertainty. Candidate approaches include conditional variational autoencoders, invertible neural networks, and simulation-based inference frameworks, with output distributions matched to the discrete or bounded nature of each parameter."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:17:08Z"
created_at: "2026-11-30T04:17:08Z"
---

# Prediction of the Initial Magnetic Field Properties of the CMEs Based on Simulated L1 Dynamics

**Authors**: Djalil Sawadogo, Dustin Kempton, Viacheslav M Sadykov, Elena Provornikova
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36686](https://arxiv.org/abs/2611.36686)

## Summary

The paper addresses the inverse problem of recovering the initial Gibson-Low flux rope parameters of coronal mass ejections (CMEs) from their in-situ time series at L1, kinematic properties, and background solar wind conditions, rather than relying on iterative forward modeling. The authors train and compare time-series-forest, LSTM-based recurrent models, and Transformers on a grid of over 23,000 GAMERA-GL MHD simulations, mapping L1 time series and spherical harmonic background context to GL parameters. The Transformer was selected as it outperformed other approaches on every target, while chirality proved unpredictable above chance, so the final model targets the three continuous flux-rope parameters. For CMEs delivering peak |B| > 20 nT, the model reaches R2 values of 0.967 (TOPMORPH), 0.860 (Bpar), and 0.833 (orientation), indicating that L1 dynamics carry substantial recoverable information about initial CME magnetic structure.

## Key Contributions

- Formulates CME initial flux-rope parameter estimation as an inverse problem solved from simulated L1 in-situ time series.
- Trains and benchmarks time-series-forest, LSTM, and Transformer models on a grid of over 23,000 GAMERA-GL MHD simulations.
- Shows chirality is not predictable above chance, leading the final Transformer model to target TOPMORPH, Bpar, and orientation.
- Achieves R2 of 0.967, 0.860, and 0.833 for TOPMORPH, Bpar, and orientation on CMEs with peak |B| > 20 nT impacts.

## Limitations

Chirality cannot be predicted above chance level, and performance is strongly dependent on CME magnetic imprints at L1, with weaker results for low-field events.

## Open Questions & Future Work

- [[posterior-uncertainty-inverse-flux-rope]]

## Archivist Review

No concept candidates were proposed, so none could be approved. The approval standard favored open questions that expose a substantial, reusable unresolved bottleneck (uncertainty quantification for simulation-trained inverse problems) and rejected narrow, paper-specific issues. The GAMERA-GL simulation grid was rejected as a one-off simulation set rather than a reusable named benchmark.

### Approved Open Questions
- Uncertainty-Aware Flux-Rope Parameter Inference: Quantifying ambiguity is necessary for trustworthy use of inverse flux-rope estimates in forward-modeling initialization, and it applies broadly to simulation-trained inverse problems in space weather.

### Rejected Candidates
- [open_question] Chirality Inference from Source Region Observations (`cme-chirality-from-source-region-observations`) - not_reusable: The question is narrowly tied to CME flux-rope chirality and does not generalize beyond this specific parameter and modeling setup.
- [dataset] GAMERA-GL MHD simulation grid (`gamera-gl-mhd-simulation-grid`) - paper_local: This is a paper-specific simulation grid generated for this study rather than a reusable named benchmark with standalone value to future papers.

## Links

- [Abstract](https://arxiv.org/abs/2611.36686)
- [PDF](https://arxiv.org/pdf/2611.36686)

