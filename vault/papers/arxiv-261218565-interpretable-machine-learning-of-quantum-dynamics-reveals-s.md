---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Interpretable machine learning of quantum dynamics reveals slow scars in driven Rydberg arrays"
description: "The paper introduces a variational autoencoder that compresses an entire time series of projective measurements from a quantum simulator into a few latent variables, paired with an autoregressive decoder that generates samples at arbitrary times, including beyond the training window. Applied to a periodically driven chain of Rydberg atoms, the model recovers the known frozen, thermalizing, and scarred regimes without supervision. It also identifies a previously undetected regime that standard time-averaged observables miss, exhibiting slow, high-quality quantum many-body scars without additional Hamiltonian engineering. The results position time-resolved representation learning as a tool for discovering dynamical phenomena directly from raw measurement data."
resource: "https://arxiv.org/abs/2612.18565"
tags:
  - "representation-learning"
  - "quantum-computing"
  - "latent-variables"
  - "generative-models"
  - "interpretability"
  - "dynamical-systems"
  - "time-series-dynamics"
  - "scientific-machine-learning"
timestamp: "2026-12-14T04:21:24Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Paulin de Schoulepnikoff"
  - literal: "Hendrik Poulsen Nautrup"
  - literal: "Maksym Serbyn"
  - literal: "Hans J. Briegel"
  - literal: "Gorka Muñoz-Gil"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18565"
paper_source: "arxiv"
architectures:
  - "Variational Autoencoder"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:21:24Z"
created_at: "2026-12-14T04:21:24Z"
---

# Interpretable machine learning of quantum dynamics reveals slow scars in driven Rydberg arrays

**Authors**: Paulin de Schoulepnikoff, Hendrik Poulsen Nautrup, Maksym Serbyn, Hans J. Briegel, Gorka Muñoz-Gil
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18565](https://arxiv.org/abs/2612.18565)

## Summary

The paper introduces a variational autoencoder that compresses an entire time series of projective measurements from a quantum simulator into a few latent variables, paired with an autoregressive decoder that generates samples at arbitrary times, including beyond the training window. Applied to a periodically driven chain of Rydberg atoms, the model recovers the known frozen, thermalizing, and scarred regimes without supervision. It also identifies a previously undetected regime that standard time-averaged observables miss, exhibiting slow, high-quality quantum many-body scars without additional Hamiltonian engineering. The results position time-resolved representation learning as a tool for discovering dynamical phenomena directly from raw measurement data.

## Key Contributions

- A variational autoencoder with autoregressive decoder that compresses full measurement time series into a few interpretable latent variables and generates samples beyond the training window
- Unsupervised recovery of known frozen, thermalizing, and scarred regimes in a periodically driven Rydberg atom chain
- Discovery of a regime with slow, high-quality scars that time-averaged observables fail to detect, without Hamiltonian engineering

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. Both open-question candidates were judged against the requirement for a substantial, reusable unresolved bottleneck that extends beyond this paper. The disentanglement question is generic VAE vocabulary, and the scar-stabilizing term question is specific to the PXP model in this paper, so both were rejected.

### Rejected Candidates
- [open_question] Disentangling latent representations of quantum dynamics (`latent-disentanglement-vae-quantum-dynamics`) - generic: Latent disentanglement in VAEs is generic ML vocabulary, and this candidate does not identify a specific unresolved mechanism beyond the paper's own application.
- [open_question] Mechanism of combined scar-stabilizing terms (`scar-stabilizing-term-weighting-mechanism`) - paper_local: The question concerns the microscopic interplay of specific PXP Hamiltonian deformations, which is paper-local physics rather than a reusable question for the ML vault.

## Links

- [Abstract](https://arxiv.org/abs/2612.18565)
- [PDF](https://arxiv.org/pdf/2612.18565)

