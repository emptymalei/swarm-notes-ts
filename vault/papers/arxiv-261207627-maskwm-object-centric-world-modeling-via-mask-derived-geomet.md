---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "MaskWM: Object-Centric World Modeling via Mask-Derived Geometry"
description: "MaskWM is an object-centric world model that builds one state per tracked object from masks produced by a frozen segmentation model. Each state concatenates explicit 5D geometry (center, size, orientation, elongation) computed from mask moments with appearance features pooled from a frozen visual encoder inside the same mask. A causal tracker maintains object correspondence across frames, and a Transformer dynamics predictor, trained without image reconstruction, autoregressively forecasts per-step changes in geometry and appearance. Compared with evaluated object-centric world models, MaskWM reduces object-center trajectory error on synthetic and real-world videos and improves future foreground mask overlap, with higher accuracy on predictive questions in physical reasoning benchmarks. Ablations indicate that mask-derived geometry substantially lowers trajectory error and complements appearance features for physical reasoning."
resource: "https://arxiv.org/abs/2612.07627"
tags:
  - "world-models"
  - "object detection"
  - "latent-state-modeling"
  - "physical-simulation"
  - "video-modeling"
  - "transformer-based-modeling"
  - "trajectory-prediction"
  - "visual-representation"
  - "physics"
timestamp: "2026-12-07T04:20:34Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Kyungrae Kang"
  - literal: "Hyunuk Shin"
  - literal: "Dongwon Kim"
  - literal: "Suha Kwak"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07627"
paper_source: "arxiv"
architectures:
  - "Transformer"
concepts:
  - name: "mask-derived-geometry"
    description: "Explicit object state features (center, size, orientation, elongation) computed from the spatial moments of a segmentation mask."
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-07T04:20:34Z"
created_at: "2026-12-07T04:20:34Z"
---

# MaskWM: Object-Centric World Modeling via Mask-Derived Geometry

**Authors**: Kyungrae Kang, Hyunuk Shin, Dongwon Kim, Suha Kwak
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07627](https://arxiv.org/abs/2612.07627)

## Summary

MaskWM is an object-centric world model that builds one state per tracked object from masks produced by a frozen segmentation model. Each state concatenates explicit 5D geometry (center, size, orientation, elongation) computed from mask moments with appearance features pooled from a frozen visual encoder inside the same mask. A causal tracker maintains object correspondence across frames, and a Transformer dynamics predictor, trained without image reconstruction, autoregressively forecasts per-step changes in geometry and appearance. Compared with evaluated object-centric world models, MaskWM reduces object-center trajectory error on synthetic and real-world videos and improves future foreground mask overlap, with higher accuracy on predictive questions in physical reasoning benchmarks. Ablations indicate that mask-derived geometry substantially lowers trajectory error and complements appearance features for physical reasoning.

## Key Contributions

- Object-centric world model that represents each tracked object by explicit 5D mask-moment geometry plus mask-pooled frozen appearance features, rather than implicit slots
- Causal tracker plus Transformer dynamics predictor trained without image reconstruction that autoregressively forecasts per-step geometry and appearance changes
- Reduces object-center trajectory error relative to evaluated object-centric world models on synthetic and real-world videos
- Improves foreground mask overlap in future frames and raises accuracy on predictive questions in physical reasoning benchmarks
- Ablations show mask-derived geometry substantially reduces trajectory error and complements appearance features for physical reasoning

## Key Concepts

- [[mask-derived-geometry]]: Explicit object state features (center, size, orientation, elongation) computed from the spatial moments of a segmentation mask.

## Archivist Review

I applied a scarce standard: a concept must be central to the paper's contribution and reusable as a distinct representation. Mask-derived geometry meets this bar as an explicit, training-free alternative to implicit slots and learned geometric encoders. Both open questions were rejected because one duplicates existing error-accumulation questions in the vault and the other is tied to this paper's 2D mask-state design, and no datasets were named as critical.

### Approved Concepts
- Mask-Derived Geometry: The paper's central claim is that explicit geometry from mask moments, rather than implicit slots or learned geometric encoders, drives trajectory prediction gains.

### Rejected Candidates
- [open_question] Multimodal Future Prediction in Object-Centric Dynamics (`stochastic-multimodal-object-dynamics`) - duplicate_existing: Error accumulation in long autoregressive rollouts is already covered by existing vault open questions on mitigating autoregressive error accumulation and compounding drift.
- [open_question] Explicit 3D Geometry in Object States (`explicit-3d-object-geometry-states`) - paper_local: The question concerns lifting this paper's 2D mask-moment state to 3D and is not yet a substantial, broadly reusable bottleneck beyond this design.

## Links

- [Abstract](https://arxiv.org/abs/2612.07627)
- [PDF](https://arxiv.org/pdf/2612.07627)

