---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Adapting AI Weather Foundation Models to a Changing Climate"
description: "AI weather foundation models are trained on historical archives, yet the climate distribution they face at deployment keeps shifting, creating a model-climate mismatch. The paper proposes an online adaptation framework that combines flow-dependent corrections restricted to fixed low-dimensional sensitivity subspaces of the decoder with a residual memory that tracks geographically persistent biases, gated per variable by an online mechanism. Sensitivity analysis of Aurora-1.3B shows strongly concentrated forecast-loss sensitivity in the decoder, which motivates the subspace design. Evaluation uses ERA5 with offline initialization on 1959-1968 and a strictly chronological online stream from 1969-2022, updating only on previously available verification targets. Across 69 output fields and lead times from 6 to 72 hours, the method reduces MSE and MAE by 6.90% and 6.45% relative to the strongest of six online adaptation baselines, δ-Adapter."
resource: "https://arxiv.org/abs/2611.27605"
tags:
  - "adaptation"
  - "online-learning"
  - "weather-forecasting"
  - "climate-modeling"
  - "foundation-models"
  - "distribution-shift"
  - "bias-correction"
  - "sensitivity-analysis"
  - "continual-training-weather-emulation"
  - "era5"
timestamp: "2026-11-23T04:17:45Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Xinlei Xiong"
  - literal: "Wenbo Hu"
  - literal: "Shuxun Zhou"
  - literal: "Lingxi Xie"
  - literal: "Richang Hong"
  - literal: "Qi Tian"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27605"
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
processed_at: "2026-11-23T04:17:45Z"
created_at: "2026-11-23T04:17:45Z"
---

# Adapting AI Weather Foundation Models to a Changing Climate

**Authors**: Xinlei Xiong, Wenbo Hu, Shuxun Zhou, Lingxi Xie, Richang Hong, Qi Tian
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27605](https://arxiv.org/abs/2611.27605)

## Summary

AI weather foundation models are trained on historical archives, yet the climate distribution they face at deployment keeps shifting, creating a model-climate mismatch. The paper proposes an online adaptation framework that combines flow-dependent corrections restricted to fixed low-dimensional sensitivity subspaces of the decoder with a residual memory that tracks geographically persistent biases, gated per variable by an online mechanism. Sensitivity analysis of Aurora-1.3B shows strongly concentrated forecast-loss sensitivity in the decoder, which motivates the subspace design. Evaluation uses ERA5 with offline initialization on 1959-1968 and a strictly chronological online stream from 1969-2022, updating only on previously available verification targets. Across 69 output fields and lead times from 6 to 72 hours, the method reduces MSE and MAE by 6.90% and 6.45% relative to the strongest of six online adaptation baselines, δ-Adapter.

## Key Contributions

- An online adaptation framework for Aurora-1.3B that jointly corrects flow-dependent errors in fixed low-dimensional decoder sensitivity subspaces and persistent errors via a residual memory.
- A variable-wise online gate that controls the contribution of the persistent-bias component, improving stability across evaluation periods.
- Empirical finding that distributional departure of 2-metre temperature from the historical reference correlates with larger frozen-model errors and greater adaptation gains.
- On 69 output fields and lead times of 6 to 72 hours, the method reduces MSE by 6.90% and MAE by 6.45% relative to δ-Adapter, the strongest of six online baselines.

## Archivist Review

No concept or open-question candidates were supplied for this paper, so none could be approved. The only candidate was the ERA5 reanalysis dataset, which is already in the vault as 'era5' and is a routine, widely used dataset, so it was rejected as a duplicate. The approval standard applied was to approve only novel, reusable, and centrally evaluated items that are not already in the vault.

### Rejected Candidates
- [dataset] ERA5 (`era5`) - duplicate_existing: ERA5 is a routine reanalysis dataset already present in the vault as 'era5', so a new note would be a near-duplicate.

## Links

- [Abstract](https://arxiv.org/abs/2611.27605)
- [PDF](https://arxiv.org/pdf/2611.27605)

