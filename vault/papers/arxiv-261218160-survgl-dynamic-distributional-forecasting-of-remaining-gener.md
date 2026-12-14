---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "SurvGL: Dynamic Distributional Forecasting of Remaining Generation Length in Large Language Models"
description: "The paper addresses the problem of predicting the full distribution of remaining generation length for large language models, which matters for latency-aware scheduling, memory allocation, and cost-efficient serving. SurvGL uses LLM decoder hidden states as input to a lightweight MLP that estimates the discrete-time hazard of end-of-sequence emission, trained with a survival likelihood that handles right-censored requests from truncated or interrupted generations. A variant, SurvGL-AR(1), applies a first-order autoregressive update to smooth hidden states across decoding steps. Across four LLMs, three datasets, and three decoding settings, SurvGL and SurvGL-AR(1) obtain lower step-weighted integrated Brier scores than both baselines in 31 and 30 of 36 configurations, while updating 128 forecasts in 0.17-0.40 ms per batch."
resource: "https://arxiv.org/abs/2612.18160"
tags:
  - "large-language-models"
  - "llm"
  - "uncertainty-quantification"
  - "probabilistic-forecasting"
  - "nlp"
  - "real-time-modeling"
  - "stochastic-modeling"
timestamp: "2026-12-14T04:23:45Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Gansen Deng"
  - literal: "Chengqian Xian"
  - literal: "Lianbing Deng"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18160"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "discrete-time-survival-length-forecasting"
    description: "Framing LLM generation length as a discrete-time survival process in which per-step end-of-sequence hazards are predicted from decoder hidden states."
datasets:
  []
open_questions:
  - name: "cross-model-length-predictor-generalization"
    description: "Whether a remaining-length predictor trained on one LLM's hidden states, dataset, or decoding configuration can generalize to unseen models, workloads, and decoding settings without retraining. Current evaluations cover a limited set of models and datasets, so retraining per model is still required, and methods for cross-model and cross-domain transfer that reduce retraining remain unexplored."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:23:45Z"
created_at: "2026-12-14T04:23:45Z"
---

# SurvGL: Dynamic Distributional Forecasting of Remaining Generation Length in Large Language Models

**Authors**: Gansen Deng, Chengqian Xian, Lianbing Deng
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18160](https://arxiv.org/abs/2612.18160)

## Summary

The paper addresses the problem of predicting the full distribution of remaining generation length for large language models, which matters for latency-aware scheduling, memory allocation, and cost-efficient serving. SurvGL uses LLM decoder hidden states as input to a lightweight MLP that estimates the discrete-time hazard of end-of-sequence emission, trained with a survival likelihood that handles right-censored requests from truncated or interrupted generations. A variant, SurvGL-AR(1), applies a first-order autoregressive update to smooth hidden states across decoding steps. Across four LLMs, three datasets, and three decoding settings, SurvGL and SurvGL-AR(1) obtain lower step-weighted integrated Brier scores than both baselines in 31 and 30 of 36 configurations, while updating 128 forecasts in 0.17-0.40 ms per batch.

## Key Contributions

- SurvGL models remaining generation length as a discrete-time survival process by predicting the end-of-sequence hazard from decoder hidden states with a lightweight MLP.
- The survival likelihood explicitly accommodates right-censored observations from truncated or interrupted requests, avoiding bias from incomplete generations.
- SurvGL-AR(1) adds a first-order autoregressive smoothing of hidden states across decoding steps to stabilize per-step distributional forecasts.
- SurvGL and SurvGL-AR(1) achieve lower Global-IBS than both baselines in 31 and 30 of 36 configurations across four LLMs, three datasets, and three decoding settings.
- The prediction head updates 128 forecasts in 0.17-0.40 ms per batch, a 4.1-14.8x speedup over the faster baseline.

## Open Questions & Future Work

- [[cross-model-length-predictor-generalization]]

## Key Concepts

- [[discrete-time-survival-length-forecasting]]: Framing LLM generation length as a discrete-time survival process in which per-step end-of-sequence hazards are predicted from decoder hidden states.

## Archivist Review

Approved only the core methodological framing that is central to the paper and likely to recur in LLM serving work: discrete-time survival modeling of generation length with censored likelihood. Approved one open question on cross-model generalization of hidden-state predictors because it is a substantive deployment bottleneck beyond this paper. Rejected the uncertainty-of-predicted-distributions question as overlapping with existing uncertainty-quantification open questions and generic, and rejected the AR(1) smoothing as a submodule, and no datasets were approved since none were named.

### Approved Concepts
- Discrete-Time Survival Length Forecasting: The paper's core novelty is recasting generation length prediction as hazard estimation with censored likelihood rather than point regression, which changes how uncertainty is represented.

### Approved Open Questions
- Cross-model length predictor generalization: Serving systems host many models and changing workloads, so per-model retraining of hidden-state predictors limits practical adoption of distribution-aware scheduling.

### Rejected Candidates
- [open_question] Uncertainty in predicted length distributions (`uncertainty-of-predicted-length-distributions`) - duplicate_existing: Overlaps substantially with existing uncertainty-quantification open questions in the vault and is generic calibration vocabulary.

## Links

- [Abstract](https://arxiv.org/abs/2612.18160)
- [PDF](https://arxiv.org/pdf/2612.18160)

