---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction"
description: "RULix is a prognostic foundation model for remaining useful life (RUL) estimation that is pretrained exclusively on synthetic run-to-failure data, addressing the scarcity of labeled degradation histories in industrial settings. A synthetic prior generates sensor data from SDE-based degradation processes observed through structural causal graphs unrolled over time. An xLSTM encoder maps sliding sensor windows into a latent space representing machine dynamics, from which health state, degradation dynamics, and RUL are predicted. Evaluated without fine-tuning on nine run-to-failure benchmarks including C-MAPSS, the model outperforms trained baselines when only two to four run-to-failure units are available."
resource: "https://arxiv.org/abs/2611.36076"
tags:
  - "time-series"
  - "foundation-models"
  - "stochastic-differential-equations"
  - "remaining-useful-life"
  - "prognostics"
  - "synthetic-data"
  - "time-series-forecasting"
  - "industrial-ai"
  - "structural-causal-models"
timestamp: "2026-11-30T04:20:14Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Felix Saretzky"
  - literal: "Andreas Pauly"
  - literal: "Thomas Engel"
  - literal: "Jakob Rehof"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36076"
paper_source: "arxiv"
architectures:
  - "xLSTM"
concepts:
  - name: "synthetic-degradation-pretraining"
    description: "Pretraining a prognostic model exclusively on synthetic run-to-failure sensor data generated from SDE-based degradation processes and structural causal graphs."
datasets:
  []
open_questions:
  - name: "rul-interval-calibration-under-shift"
    description: "How to obtain RUL uncertainty intervals that remain well calibrated across heterogeneous industrial assets and datasets without asset-specific retraining, including whether sampling drift and diffusion functions per simulated path can make epistemic uncertainty widen intervals enough to close the gap between nominal and empirical coverage."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:20:14Z"
created_at: "2026-11-30T04:20:14Z"
---

# RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction

**Authors**: Felix Saretzky, Andreas Pauly, Thomas Engel, Jakob Rehof
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36076](https://arxiv.org/abs/2611.36076)

## Summary

RULix is a prognostic foundation model for remaining useful life (RUL) estimation that is pretrained exclusively on synthetic run-to-failure data, addressing the scarcity of labeled degradation histories in industrial settings. A synthetic prior generates sensor data from SDE-based degradation processes observed through structural causal graphs unrolled over time. An xLSTM encoder maps sliding sensor windows into a latent space representing machine dynamics, from which health state, degradation dynamics, and RUL are predicted. Evaluated without fine-tuning on nine run-to-failure benchmarks including C-MAPSS, the model outperforms trained baselines when only two to four run-to-failure units are available.

## Key Contributions

- Introduces RULix, a prognostic foundation model pretrained exclusively on synthetic run-to-failure data generated from SDE-based degradation processes.
- Proposes a synthetic prior that combines stochastic differential equation degradation dynamics with structural causal graphs unrolled over time to produce sensor observations.
- Uses an xLSTM encoder to embed sliding sensor windows into a latent space for jointly predicting health state, degradation dynamics, and RUL.
- Evaluates the model without fine-tuning on nine run-to-failure benchmarks including C-MAPSS turbofan datasets, outperforming trained models when only two to four run-to-failure units are available.

## Open Questions & Future Work

- [[rul-interval-calibration-under-shift]]

## Key Concepts

- [[synthetic-degradation-pretraining]]: Pretraining a prognostic model exclusively on synthetic run-to-failure sensor data generated from SDE-based degradation processes and structural causal graphs.

## Archivist Review

I approved the synthetic degradation pretraining concept because it is the paper's central, reusable mechanism for prognostic foundation models trained without real run-to-failure histories. I approved the RUL interval calibration under shift question because it exposes a general coverage failure under cross-dataset distribution shift that matters beyond this paper. The learned in-context calibration question was rejected as a duplicate-like extension of the vault's existing calibration and transfer themes, and C-MAPSS was rejected as a routine benchmark rather than a standalone reusable dataset note.

### Approved Concepts
- Synthetic Degradation Pretraining: The paper's central novelty is replacing scarce real degradation histories with a synthetic prior for pretraining a RUL foundation model.

### Approved Open Questions
- Calibrated RUL Uncertainty Under Shift: Maintenance planners rely on interval width to schedule interventions; coverage that varies strongly across datasets is a general obstacle for zero-shot prognostic models.

### Rejected Candidates
- [open_question] Learned In-Context Calibration for Prognostics (`learned-in-context-calibration-prognostics`) - weak_evidence: The evidence is a single speculative sentence about a possible future extension rather than a substantial unresolved bottleneck established by the paper.
- [dataset] C-MAPSS (`c-mapss`) - low_impact: C-MAPSS is a routine, widely used turbofan benchmark and not a distinctive reusable standalone dataset note in this context.

## Links

- [Abstract](https://arxiv.org/abs/2611.36076)
- [PDF](https://arxiv.org/pdf/2611.36076)

