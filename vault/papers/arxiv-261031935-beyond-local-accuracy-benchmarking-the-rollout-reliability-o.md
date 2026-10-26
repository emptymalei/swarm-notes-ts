---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Local Accuracy: Benchmarking the Rollout Reliability of PDE Foundation Models"
description: "This paper benchmarks the reliability of Partial Differential Equation (PDE) foundation models when deployed for long-horizon autoregressive simulation. By evaluating seven models—including scratch-trained baselines and fine-tuned foundation models like Poseidon and Walrus—across seven 2D datasets, the authors reveal that short-term accuracy is a poor predictor of long-term stability. They introduce 'error amplification' (G) as a key metric, finding that errors typically double (median G=2.04) when moving from short to full horizons, and argue that future benchmarks must prioritize horizon-resolved absolute errors and failure incidence."
resource: "https://arxiv.org/abs/2610.31935"
tags:
  - "foundation-models"
  - "physics-informed-machine-learning"
  - "benchmarking"
  - "time-series-analysis"
  - "scientific-machine-learning"
  - "reliability"
  - "forecasting-horizon"
  - "model-evaluation"
  - "error-recovery"
timestamp: "2026-10-26T04:37:55Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jaewan Park"
  - literal: "Seid Koric"
  - literal: "Giri Krishnan"
  - literal: "Sudhakar Pamidighantam"
  - literal: "Surresh Marru"
issued:
  date-parts:
    - [2026, 10, 22]

# Domain-specific custom fields
paper_id: "2610.31935"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "pde-error-amplification"
    description: "A metric defined as the ratio of full-horizon error to short-horizon error used to quantify the compounding of predictive errors in iterative PDE simulations."
datasets:
  []
open_questions:
  - name: "pde-multi-horizon-checkpoint-validation"
    description: "It remains an unresolved empirical question whether selecting model checkpoints based on multi-horizon validation performance—evaluating the model over the intended deployment horizon during training—can effectively mitigate long-term error amplification compared to standard local accuracy metrics."
  - name: "pde-mechanistic-failure-attribution"
    description: "Developing diagnostic tools to mechanistically attribute rollout divergence to specific physical or numerical defects remains an open challenge. Current frameworks cannot isolate whether a model fails due to accumulating phase errors, energy dissipation, or a lack of physical inductive bias."
skill: "GeneralMLSkill"
processed_at: "2026-10-26T04:37:55Z"
created_at: "2026-10-26T04:37:55Z"
---

# Beyond Local Accuracy: Benchmarking the Rollout Reliability of PDE Foundation Models

**Authors**: Jaewan Park, Seid Koric, Giri Krishnan, Sudhakar Pamidighantam, Surresh Marru
**Date**: 2026-10-22
**Paper ID**: [arxiv:2610.31935](https://arxiv.org/abs/2610.31935)

## Summary

This paper benchmarks the reliability of Partial Differential Equation (PDE) foundation models when deployed for long-horizon autoregressive simulation. By evaluating seven models—including scratch-trained baselines and fine-tuned foundation models like Poseidon and Walrus—across seven 2D datasets, the authors reveal that short-term accuracy is a poor predictor of long-term stability. They introduce 'error amplification' (G) as a key metric, finding that errors typically double (median G=2.04) when moving from short to full horizons, and argue that future benchmarks must prioritize horizon-resolved absolute errors and failure incidence.

## Key Contributions

- Developed a benchmark comparing 7 PDE models (including FNO, DeepONet, Poseidon, and Walrus) across 7 2D time-dependent datasets to evaluate long-term rollout performance.
- Introduced the Error Amplification metric (G) to quantify the ratio of full-horizon error to short-horizon error in autoregressive predictions.
- Demonstrated that while foundation models (like Walrus and Poseidon) outperform scratch-trained baselines in 86% of short-rollout tests, they suffer from a median error amplification of 2.04.
- Identified that superior short-horizon rankings can coexist with high failure rates and significant error accumulation in long-term simulations.

## Limitations

The study finds that even top-performing foundation models like Walrus exhibit high error amplification (median 2.70), suggesting that current foundation model recipes do not inherently solve the autoregressive drift problem.

## Open Questions & Future Work

- [[pde-multi-horizon-checkpoint-validation]]
- [[pde-mechanistic-failure-attribution]]

## Key Concepts

- [[pde-error-amplification]]: A metric defined as the ratio of full-horizon error to short-horizon error used to quantify the compounding of predictive errors in iterative PDE simulations.

## Archivist Review

Approved the 'pde-error-amplification' metric as it provides a formal, reusable way to measure the compounding of errors in autoregressive PDE simulations. Accepted two open questions regarding the misalignment of training/validation objectives (multi-horizon validation) and the lack of mechanistic diagnostics for rollout failures, both of which are critical technical hurdles in scientific machine learning. Rejected 'rollout-reliability' as it is a generic term synonymous with existing drift-related concepts in the vault.

### Approved Concepts
- PDE Error Amplification: It provides a normalized, architecture-agnostic metric to quantify the severity of autoregressive drift, which is the primary failure mode of PDE surrogates.

### Approved Open Questions
- Multi-Horizon Checkpoint Validation Effectiveness: Addressing the objective mismatch between training (local) and deployment (global) is a prerequisite for creating stable long-term PDE simulators.
- Mechanistic PDE Rollout Failure Attribution: Identifying the specific physical cause of divergence is necessary to design architectures with more effective physics-based constraints.

### Rejected Candidates
- [concept] Rollout Reliability (`rollout-reliability`) - duplicate_existing: This is a generic term for simulation stability or drift resistance. Similar concepts like 'mitigating-autoregressive-error-accumulation' and 'compounding-drift-in-long-horizon-trajectories' already exist in the vault.
- [dataset] CE-RM (`ce-rm`) - paper_local: This appears to be a specific physics case study (Compressible Euler - Richtmyer-Meshkov) rather than a broadly recognized or standalone benchmark dataset.

## Links

- [Abstract](https://arxiv.org/abs/2610.31935)
- [PDF](https://arxiv.org/pdf/2610.31935)

