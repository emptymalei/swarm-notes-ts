---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Context-Aware Generative Imputation for Robust Multimodal Learning in Missing Modality Scenarios"
description: "The paper addresses performance degradation of multimodal models when data modalities are missing due to cost, privacy, or sensor failure. It proposes Cross-modal Embedding Prediction and Alignment (CEPA), which performs task-driven latent representation imputation instead of raw input synthesis, using masked representation learning with data-driven masking patterns. A context-conditional distribution alignment objective is introduced to stabilize latent prediction and mitigate representation collapse. CEPA is evaluated on the MIMIC benchmark (EHR time-series, chest X-rays, radiology reports) across three clinical prediction tasks under controlled missing-modality patterns, and on CMU-MOSEI sentiment, achieving comparable or better performance than prior methods with ablations supporting adaptive masking and context-conditional alignment."
resource: "https://arxiv.org/abs/2612.07894"
tags:
  - "multimodal-learning"
  - "missing-data"
  - "representation-learning"
  - "imputation"
  - "clinical-prediction"
  - "ehr-analysis"
  - "multi-modal-learning"
  - "robust-learning"
  - "self-supervised-learning"
timestamp: "2026-12-07T04:16:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jungwon Choi"
  - literal: "Juho Lee"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07894"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "conditional-distribution-estimation-sparse-support"
    description: "Kernel-based Nadaraya-Watson estimates of conditional characteristic functions are not guaranteed to be consistent when the context encoder, kernel geometry, and predictor are learned jointly, so resulting targets act as structural regularizers rather than estimates of the true conditional law. Reliability also depends on minibatch support: queries in sparse regions of context space receive targets built from few similar references. Open questions include how to obtain reliable conditional targets under limited support, such as larger or retrieved reference pools, nearest-neighbor restriction, or adaptive bandwidths, and how to quantify the bias this introduces for rare observation patterns."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:16:41Z"
created_at: "2026-12-07T04:16:41Z"
---

# Context-Aware Generative Imputation for Robust Multimodal Learning in Missing Modality Scenarios

**Authors**: Jungwon Choi, Juho Lee
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07894](https://arxiv.org/abs/2612.07894)

## Summary

The paper addresses performance degradation of multimodal models when data modalities are missing due to cost, privacy, or sensor failure. It proposes Cross-modal Embedding Prediction and Alignment (CEPA), which performs task-driven latent representation imputation instead of raw input synthesis, using masked representation learning with data-driven masking patterns. A context-conditional distribution alignment objective is introduced to stabilize latent prediction and mitigate representation collapse. CEPA is evaluated on the MIMIC benchmark (EHR time-series, chest X-rays, radiology reports) across three clinical prediction tasks under controlled missing-modality patterns, and on CMU-MOSEI sentiment, achieving comparable or better performance than prior methods with ablations supporting adaptive masking and context-conditional alignment.

## Key Contributions

- Proposes CEPA, a latent-representation imputation framework for missing modalities that avoids raw input synthesis.
- Introduces data-driven masking patterns within masked representation learning to handle unobserved modalities.
- Adds a context-conditional distribution alignment objective that reportedly mitigates representation collapse in latent prediction.
- Evaluates on MIMIC multimodal clinical prediction tasks under controlled missing-modality patterns and reports comparable or better performance than prior methods.
- Extends evaluation to CMU-MOSEI sentiment benchmark with ablations on adaptive masking and context-conditional alignment.

## Open Questions & Future Work

- [[conditional-distribution-estimation-sparse-support]]

## Archivist Review

The approval standard required concepts to be reusable mechanisms likely to recur across papers, not paper-specific framework names like CEPA. Open questions were approved only when they expose a substantive unresolved estimation bottleneck, which the sparse-support conditional distribution question does for missing-modality and clinical settings. MIMIC and CMU-MOSEI are established benchmarks already in the vault or routine evaluation sets, so they were not approved as standalone dataset notes.

### Approved Open Questions
- Conditional Distribution Estimation Under Sparse Support: Whether context-conditional alignment provides valid targets for rare or minority observation patterns determines how far such regularizers can be trusted in clinical settings where some modality configurations are uncommon.

## Links

- [Abstract](https://arxiv.org/abs/2612.07894)
- [PDF](https://arxiv.org/pdf/2612.07894)

