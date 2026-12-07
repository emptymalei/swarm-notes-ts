---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Learning capacity of noisy quantum temporal processors"
description: "Quantum temporal processors are proposed as a platform for time-series tasks, but assessing whether a noisy hardware device can reliably learn a given task typically requires costly classical post-processing and model training. This work introduces two training-free quantities, target-state alignment and the quadratic Holevo quantity, that bound the learning capacity of a processor under circuit, measurement, and sampling noise. Target-state alignment certifies whether a specific target function is learnable, while the quadratic Holevo quantity bounds the total learning capacity built on it. Both quantities are measurable on hardware via destructive SWAP tests with small classical memory overhead, providing a geometric and information-theoretic pre-screening tool for candidate processors before training."
resource: "https://arxiv.org/abs/2612.07737"
tags:
  - "quantum-machine-learning"
  - "quantum-computing"
  - "time-series"
  - "learning-theory"
  - "information-theory"
  - "hardware"
timestamp: "2026-12-07T04:17:52Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Haochen Jay Li"
  - literal: "Weijie Xiong"
  - literal: "Thiparat Chotibut"
  - literal: "Supanut Thanasilp"
  - literal: "Graeme D. Berk"
  - literal: "Francesco Tacchino"
  - literal: "Jayne Thompson"
  - literal: "Mile Gu"
  - literal: "Yudai Suzuki"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07737"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "practical-readout-noise-tradeoff"
    description: "The gap between practical and ideal bounded-norm errors is bounded by W times the RMS feature perturbation, and numerical observations indicate the gap grows with W. Whether a regression-norm-aware or noise-adaptive readout can preserve accuracy while keeping the norm small, and whether such tradeoffs can be characterized analytically beyond the worst-case bound, remains unresolved."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:17:52Z"
created_at: "2026-12-07T04:17:52Z"
---

# Learning capacity of noisy quantum temporal processors

**Authors**: Haochen Jay Li, Weijie Xiong, Thiparat Chotibut, Supanut Thanasilp, Graeme D. Berk, Francesco Tacchino, Jayne Thompson, Mile Gu, Yudai Suzuki
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07737](https://arxiv.org/abs/2612.07737)

## Summary

Quantum temporal processors are proposed as a platform for time-series tasks, but assessing whether a noisy hardware device can reliably learn a given task typically requires costly classical post-processing and model training. This work introduces two training-free quantities, target-state alignment and the quadratic Holevo quantity, that bound the learning capacity of a processor under circuit, measurement, and sampling noise. Target-state alignment certifies whether a specific target function is learnable, while the quadratic Holevo quantity bounds the total learning capacity built on it. Both quantities are measurable on hardware via destructive SWAP tests with small classical memory overhead, providing a geometric and information-theoretic pre-screening tool for candidate processors before training.

## Key Contributions

- Introduces target-state alignment, a training-free quantity certifying whether a noisy quantum temporal processor can learn a specific target function.
- Introduces the quadratic Holevo quantity, which bounds the total learning capacity of a noisy quantum temporal processor.
- Shows both quantities can be estimated on quantum hardware via destructive SWAP tests with small classical memory and post-processing.
- Provides a pre-screening framework to rule out unsuitable processors before costly training.

## Open Questions & Future Work

- [[practical-readout-noise-tradeoff]]

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. The open question on noise-amplified regression norms addresses a general readout bottleneck for noisy quantum reservoir computing that is not covered by existing vault entries, so it was approved. The dynamics-to-learning-capacity link overlaps substantially with existing quantum reservoir capacity questions and was rejected as a duplicate.

### Approved Open Questions
- Noise-amplifying regression norm tradeoff: Determines whether noisy quantum temporal processors can achieve accurate estimation under realistic shot budgets, a bottleneck for practical quantum reservoir computing.

### Rejected Candidates
- [open_question] Link between dynamics and learning capacity (`physical-dynamics-learning-capacity-link`) - duplicate_existing: Substantially overlaps existing vault questions on quantum reservoir computing capacity (theoretical-framework-qrc-capacity and theoretical-link-quantum-resources-computational-capacity).

## Links

- [Abstract](https://arxiv.org/abs/2612.07737)
- [PDF](https://arxiv.org/pdf/2612.07737)

