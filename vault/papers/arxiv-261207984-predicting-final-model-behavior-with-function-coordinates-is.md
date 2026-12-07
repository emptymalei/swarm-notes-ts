---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Predicting Final Model Behavior with Function Coordinates is Feasible"
description: "The paper introduces function-space endpoint forecasting, which estimates a model's final predictive behavior from a partial training trajectory rather than only aggregate metrics like accuracy or loss. Models are represented as function coordinates, the predicted class distributions over a fixed evaluation set, and a non-parametric analog forecasting estimator transfers function-space changes from similar completed runs to an unseen run. Across 1,061 CLIP vision-encoder pretraining runs (over 15,500 checkpoints, 13 Vision Transformer configurations, three pretraining datasets), observing about 20% of a run yields strong endpoint estimates, including for larger architectures forecast from smaller ones. In the matched-architecture setting the estimator reaches roughly 0.5-0.7 nats KL divergence to final distributions versus 1.8-2.1 nats for the latest checkpoint, and it predicts aggregate and per-class accuracy competitively with learning-curve extrapolation."
resource: "https://arxiv.org/abs/2612.07984"
tags:
  - "forecasting"
  - "model-evaluation"
  - "vision-transformer"
  - "computer-vision"
  - "vision-language-models"
  - "time-series-forecasting"
  - "transfer-learning"
  - "evaluation-metrics"
  - "probabilistic-forecasting"
timestamp: "2026-12-07T04:16:25Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "George Stoica"
  - literal: "Yashas Samaga"
  - literal: "Ali Farhadi"
  - literal: "Ranjay Krishna"
  - literal: "Judy Hoffman"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07984"
paper_source: "arxiv"
architectures:
  - "vision-transformer"
concepts:
  []
datasets:
  []
open_questions:
  - name: "cross-task-function-forecasting-generalization"
    description: "Open question whether trajectory-based endpoint forecasting in function space, where models are represented by their predicted class distributions over a fixed evaluation set, remains accurate for tasks other than ImageNet-1K linear probing, for architectures other than Vision Transformers, and for training schedules other than linear warmup followed by cosine decay, such as constant learning rates. The answer determines whether analog-style forecasting of training trajectories transfers beyond the regime where it was validated."
  - name: "run-metadata-aware-trajectory-forecasting"
    description: "Open question of how to combine function-space trajectory similarity with run metadata (architecture, dataset, batch size, learning rate, warmup schedule, samples seen) to weight historical runs and improve endpoint estimates. A specific unresolved limitation is that nearest-neighbor weighting of historical runs can inherit trajectory changes that held-out runs never undergo, so estimates degrade when held-out runs diverge in trajectory structure from the historical pool."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:16:25Z"
created_at: "2026-12-07T04:16:25Z"
---

# Predicting Final Model Behavior with Function Coordinates is Feasible

**Authors**: George Stoica, Yashas Samaga, Ali Farhadi, Ranjay Krishna, Judy Hoffman
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07984](https://arxiv.org/abs/2612.07984)

## Summary

The paper introduces function-space endpoint forecasting, which estimates a model's final predictive behavior from a partial training trajectory rather than only aggregate metrics like accuracy or loss. Models are represented as function coordinates, the predicted class distributions over a fixed evaluation set, and a non-parametric analog forecasting estimator transfers function-space changes from similar completed runs to an unseen run. Across 1,061 CLIP vision-encoder pretraining runs (over 15,500 checkpoints, 13 Vision Transformer configurations, three pretraining datasets), observing about 20% of a run yields strong endpoint estimates, including for larger architectures forecast from smaller ones. In the matched-architecture setting the estimator reaches roughly 0.5-0.7 nats KL divergence to final distributions versus 1.8-2.1 nats for the latest checkpoint, and it predicts aggregate and per-class accuracy competitively with learning-curve extrapolation.

## Key Contributions

- Introduces function-space endpoint forecasting, extending performance forecasting from aggregate metrics to per-example predictive behavior.
- Represents models via function coordinates (predicted class distributions on a fixed evaluation set) and applies a simple analog-forecasting estimator to transfer changes from completed runs.
- Achieves approximately 0.5-0.7 nats KL divergence to final distributions in the matched-architecture setting, versus 1.8-2.1 nats for the latest observed checkpoint, after observing about 20% of a run.
- Predicts aggregate and per-class accuracy competitively with direct learning-curve extrapolation and supports confusion-matrix and individual class decision forecasts.
- Evaluates on 1,061 CLIP vision-encoder pretraining runs (15,500+ checkpoints, 13 ViT configurations, three pretraining datasets), including cross-architecture forecasting from smaller to larger models.

## Open Questions & Future Work

- [[cross-task-function-forecasting-generalization]]
- [[run-metadata-aware-trajectory-forecasting]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. The two open questions were approved because each names a specific unresolved bottleneck: transfer of trajectory-based endpoint forecasting across tasks, architectures, and learning-rate schedules, and misalignment between held-out and pooled trajectories when weighting historical runs. Boilerplate calls for more experiments or scale were not approved, and both approved questions were checked against existing vault generalization questions to avoid near-duplicates.

### Approved Open Questions
- Function-space forecasting across tasks and schedules: If forecasting transfers across tasks, architectures, and schedules, it could reduce pretraining ablation costs broadly. If it does not, the practical scope of trajectory-based endpoint forecasting is limited, and the failure modes would need to be characterized.
- Incorporating run metadata into trajectory forecasting: Metadata is cheap to use and may resolve failure cases where trajectory alignment between held-out and pooled runs is poor, which is a recurring bottleneck for forecasting when architectures or schedules shift.

## Links

- [Abstract](https://arxiv.org/abs/2612.07984)
- [PDF](https://arxiv.org/pdf/2612.07984)

