---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Neural Conditional Gaussian Model: Efficient Data Assimilation with Sequential Uncertainty Quantification for Nonlinear Dynamics"
description: "The paper introduces the Neural Conditional Gaussian Model (Neural CGM), a data-driven dynamical model that encodes unobserved physical states into a learned latent space where dynamics follow a conditional Gaussian structure. This structure enables closed-form data assimilation updates in latent space, while nonlinear encoder-decoder mappings handle complex dynamics in physical space. A Gaussian decoder combining local moment propagation with learned nonlinear corrections maps latent posterior statistics to physical-space uncertainty, and these statistics are trained end-to-end via a Gaussian negative log-likelihood. Experiments on benchmark nonlinear dynamical systems show accurate state estimation and forecasting with substantially reduced online assimilation cost relative to conventional nonlinear filtering methods."
resource: "https://arxiv.org/abs/2611.26463"
tags:
  - "data-assimilation"
  - "uncertainty-quantification"
  - "latent-dynamics"
  - "conditional-gaussian"
  - "nonlinear-dynamics"
  - "state-space-models"
  - "nonlinear-filtering"
  - "neural-networks"
  - "simulation-based-inference"
  - "dynamical-systems"
timestamp: "2026-11-23T04:24:25Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Chuanqi Chen"
  - literal: "Nan Chen"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26463"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "partially-supervised-latent-da-training"
    description: "How to train conditional Gaussian latent dynamical models with encoders and decoders when unobserved physical states are missing or only partially available during offline training, including partially supervised or heterogeneous training data. Such a relaxation would extend these models to settings where full-state reference trajectories cannot be obtained."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:24:25Z"
created_at: "2026-11-23T04:24:25Z"
---

# Neural Conditional Gaussian Model: Efficient Data Assimilation with Sequential Uncertainty Quantification for Nonlinear Dynamics

**Authors**: Chuanqi Chen, Nan Chen
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26463](https://arxiv.org/abs/2611.26463)

## Summary

The paper introduces the Neural Conditional Gaussian Model (Neural CGM), a data-driven dynamical model that encodes unobserved physical states into a learned latent space where dynamics follow a conditional Gaussian structure. This structure enables closed-form data assimilation updates in latent space, while nonlinear encoder-decoder mappings handle complex dynamics in physical space. A Gaussian decoder combining local moment propagation with learned nonlinear corrections maps latent posterior statistics to physical-space uncertainty, and these statistics are trained end-to-end via a Gaussian negative log-likelihood. Experiments on benchmark nonlinear dynamical systems show accurate state estimation and forecasting with substantially reduced online assimilation cost relative to conventional nonlinear filtering methods.

## Key Contributions

- Neural CGM learns a latent space where dynamics follow a conditional Gaussian structure, enabling closed-form sequential data assimilation updates
- A Gaussian decoder combining local moment propagation with learned nonlinear corrections yields physical-space posterior mean and covariance
- Training with a Gaussian negative log-likelihood on the sequentially updated posterior statistics jointly shapes mean estimates and uncertainty
- Reports substantially reduced online assimilation cost relative to conventional nonlinear DA methods on benchmark nonlinear dynamical systems

## Open Questions & Future Work

- [[partially-supervised-latent-da-training]]

## Archivist Review

No concept candidates were proposed, so none were approved. The partial-supervision question was approved because it names a broad, recurring bottleneck (lack of hidden-state supervision) in learned latent data assimilation that extends beyond this paper. The structured posterior covariance question was rejected because it reads as a limitation of one diagonal-covariance decoder implementation rather than a standalone unresolved research problem.

### Approved Open Questions
- Training Latent DA Models Without Full-State Pairs: Full-state supervision is a major practical bottleneck for data-driven filtering in geophysical and engineering systems, where the hidden state is typically never directly measured.

### Rejected Candidates
- [open_question] Structured Physical-Space Posterior Covariance (`structured-posterior-covariance-in-decoders`) - low_impact: It is framed as an implementation limitation of a diagonal covariance in this decoder rather than a broader unresolved bottleneck worth a permanent note.

## Links

- [Abstract](https://arxiv.org/abs/2611.26463)
- [PDF](https://arxiv.org/pdf/2611.26463)

