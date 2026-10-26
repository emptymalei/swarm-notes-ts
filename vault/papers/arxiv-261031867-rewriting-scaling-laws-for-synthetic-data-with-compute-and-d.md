---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Rewriting Scaling Laws for Synthetic Data with Compute and Data Constraints"
description: "The paper introduces scaling laws for training language models on synthetic rewrites of natural text, addressing how to balance natural data, synthetic rewrites, and generation compute. Through extensive experiments, the authors show that the optimal proportion of synthetic rewrites increases as the compute budget grows. A key finding is that models trained on these rewrites can outperform the rewriter model itself, achieving superior performance on various web domains even with less total training compute. The study confirms that synthetic data utility is highly predictable via scaling laws, providing a roadmap for training larger models in data-constrained environments."
resource: "https://arxiv.org/abs/2610.31867"
tags:
  - "scaling-laws"
  - "llm"
  - "training-paradigm"
  - "efficiency"
  - "generative-models"
  - "data-limited"
  - "foundation-models"
  - "nlp"
timestamp: "2026-10-26T04:39:21Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Nicholas Roberts"
  - literal: "Ahmed Ahmed"
  - literal: "Suhas Kotha"
  - literal: "Percy Liang"
  - literal: "Yu Wang"
  - literal: "Alex Renda"
  - literal: "Nitya Mani"
issued:
  date-parts:
    - [2026, 10, 22]

# Domain-specific custom fields
paper_id: "2610.31867"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "rewriting-scaling-laws"
    description: "A scaling law framework that predicts model performance based on model size, token count, and the fraction of synthetic rewrites in the training set, explicitly incorporating generation compute costs."
datasets:
  []
open_questions:
  - name: "integrated-rewriter-pretraining-compute-accounting"
    description: "Current formulations for determining optimal data mixtures do not incorporate the initial compute investment required to pretrain the rewriter itself. A complete accounting would require a scaling law that treats rewriter pretraining either as a non-amortized cost or defines specific conditions for its amortization across multiple downstream target-model training runs."
  - name: "scaling-law-transferability-across-generation-parameters"
    description: "It remains unknown how optimal rewrite fractions predicted by scaling laws generalize across diverse distributions of rewrite prompts or different families of rewriter models. Determining whether these scaling coefficients remain stable or require recalibration for different prompt distributions is a critical step for the broader applicability of synthetic data scaling laws."
skill: "GeneralMLSkill"
processed_at: "2026-10-26T04:39:21Z"
created_at: "2026-10-26T04:39:21Z"
---

# Rewriting Scaling Laws for Synthetic Data with Compute and Data Constraints

**Authors**: Nicholas Roberts, Ahmed Ahmed, Suhas Kotha, Percy Liang, Yu Wang, Alex Renda, Nitya Mani
**Date**: 2026-10-22
**Paper ID**: [arxiv:2610.31867](https://arxiv.org/abs/2610.31867)

## Summary

The paper introduces scaling laws for training language models on synthetic rewrites of natural text, addressing how to balance natural data, synthetic rewrites, and generation compute. Through extensive experiments, the authors show that the optimal proportion of synthetic rewrites increases as the compute budget grows. A key finding is that models trained on these rewrites can outperform the rewriter model itself, achieving superior performance on various web domains even with less total training compute. The study confirms that synthetic data utility is highly predictable via scaling laws, providing a roadmap for training larger models in data-constrained environments.

## Key Contributions

- Formulated a scaling law that incorporates the compute cost of generating synthetic rewrites alongside standard parameters and token counts.
- Discovered that the optimal fraction of synthetic rewrites in a training corpus increases with the total compute budget, reaching approximately 32% at 10^22 FLOPs.
- Demonstrated that models trained on synthetic rewrites can achieve better Bits Per Byte (BPB) than their own rewriters, proving that scaling does not necessarily cap at the rewriter's capability.
- Empirically validated the proposed scaling law with a 33x FLOP extrapolation, accurately predicting the loss of a 22B-parameter model within 1.1% error.

## Limitations

The study focuses on style rewriting of existing documents rather than de novo synthetic data generation (e.g., synthetic reasoning chains), and the data-limited setting assumes a fixed seed set of natural data.

## Open Questions & Future Work

- [[integrated-rewriter-pretraining-compute-accounting]]
- [[scaling-law-transferability-across-generation-parameters]]

## Key Concepts

- [[rewriting-scaling-laws]]: A scaling law framework that predicts model performance based on model size, token count, and the fraction of synthetic rewrites in the training set, explicitly incorporating generation compute costs.

## Archivist Review

The core contribution of this paper is the formalization of 'Rewriting Scaling Laws,' which allows for predictable optimization of synthetic data mixtures under compute constraints. I approved this concept as it represents a significant and reusable expansion of scaling law research. I also approved two open questions that address critical gaps in the economic and generalizability aspects of synthetic data training, specifically regarding the hidden costs of rewriter pretraining and the stability of scaling coefficients across different generation prompts.

### Approved Concepts
- Rewriting Scaling Laws: It provides the first formal scaling framework to optimize the trade-off between natural data and synthetic rewrites while accounting for the inference compute required to generate them.

### Approved Open Questions
- Integrated Rewriter Pretraining Compute Accounting: Excluding rewriter pretraining costs may lead to an underestimation of the total compute required to implement a synthetic rewriting pipeline, potentially skewing the identification of the true global compute-optimal training strategy.
- Scaling Law Generalization Across Rewrite Parameters: The lack of evidence for generalizability across prompt styles and rewriter architectures limits the predictive power of current scaling laws when applied to novel domains or different synthetic generation pipelines.

### Rejected Candidates
- [concept] Synthetic Rewrites (`synthetic-rewrites`) - generic: The paper treats synthetic rewriting as an established training ingredient; the primary contribution is the scaling law that formalizes its optimization, not the rewriting process itself.

## Links

- [Abstract](https://arxiv.org/abs/2610.31867)
- [PDF](https://arxiv.org/pdf/2610.31867)

