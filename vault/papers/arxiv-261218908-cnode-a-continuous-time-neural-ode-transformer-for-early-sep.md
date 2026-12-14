---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "cNODE: A Continuous-Time Neural ODE Transformer for Early Sepsis Prediction"
description: "The paper addresses early sepsis prediction from electronic health records, where clinical time series are sparse, irregularly sampled, and affected by missingness. It proposes cNODE, a continuous-time Transformer that combines missingness-aware token representations with neural ODE-based latent dynamics so that latent states evolve continuously between observation times. The model is evaluated on an ICU cohort from MIMIC-IV across multiple prediction horizons before sepsis onset. At the 24-hour horizon it reaches a mean test AUROC of 0.753 and AUPRC of 0.782, outperforming the compared baselines."
resource: "https://arxiv.org/abs/2612.18908"
tags:
  - "continuous-time-modeling"
  - "irregular-time-series"
  - "neural-ode"
  - "transformer-based-modeling"
  - "clinical-prediction"
  - "sepsis-prediction"
  - "clinical-data"
  - "healthcare-ai"
  - "irregular-sampling"
timestamp: "2026-12-14T04:19:11Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yiran Wang"
  - literal: "Jihoon Kim"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18908"
paper_source: "arxiv"
architectures:
  - "transformer"
  - "neural-ode"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:19:11Z"
created_at: "2026-12-14T04:19:11Z"
---

# cNODE: A Continuous-Time Neural ODE Transformer for Early Sepsis Prediction

**Authors**: Yiran Wang, Jihoon Kim
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18908](https://arxiv.org/abs/2612.18908)

## Summary

The paper addresses early sepsis prediction from electronic health records, where clinical time series are sparse, irregularly sampled, and affected by missingness. It proposes cNODE, a continuous-time Transformer that combines missingness-aware token representations with neural ODE-based latent dynamics so that latent states evolve continuously between observation times. The model is evaluated on an ICU cohort from MIMIC-IV across multiple prediction horizons before sepsis onset. At the 24-hour horizon it reaches a mean test AUROC of 0.753 and AUPRC of 0.782, outperforming the compared baselines.

## Key Contributions

- cNODE couples a Transformer encoder with neural ODE latent dynamics to model patient trajectories in continuous clinical time.
- Missingness-aware token representations are integrated so irregular and sparse EHR observations are handled without discretization.
- On MIMIC-IV ICU data, cNODE achieves a mean test AUROC of 0.753 and AUPRC of 0.782 at the 24-hour sepsis prediction horizon, outperforming baselines.

## Archivist Review

No concept candidates were supplied, so none could be approved. The only dataset, MIMIC-IV, already exists in the vault as mimic-iv, so it is rejected as a duplicate rather than given a new note. Both open questions overlap existing clinical-generalizability entries or read as generic feature-addition work, so neither meets the bar for a permanent note.

### Rejected Candidates
- [dataset] MIMIC-IV (`mimic-iv`) - duplicate_existing: A MIMIC-IV note already exists in the vault as mimic-iv, so a new dataset entry would be a near-duplicate.
- [open_question] External validation of clinical prediction models (`external-validation-clinical-prediction-models`) - duplicate_existing: The vault already contains cross-center and cross-population clinical generalizability open questions covering this same issue.
- [open_question] Incorporating static and intervention covariates (`static-and-intervention-covariates-continuous-time-models`) - generic: Adding static and treatment covariates to a model is a broad feature-engineering question without a specific unresolved mechanism that would recur beyond this paper.

## Links

- [Abstract](https://arxiv.org/abs/2612.18908)
- [PDF](https://arxiv.org/pdf/2612.18908)

