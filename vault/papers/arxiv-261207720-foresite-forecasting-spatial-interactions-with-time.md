---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "ForeSITe: Forecasting Spatial Interactions with Time"
description: "ForeSITe is a unified framework for forecasting future human-object interactions over time, addressing the limitation that prior methods ignore distinct stages of an activity and optimize interaction localization and body pose prediction separately. It predicts interactions across discrete future time intervals to capture how interactions evolve throughout an activity. The framework jointly optimizes interaction localization and body pose prediction to exploit their complementary information. On the future interaction prediction benchmark, it yields consistent improvements across three scenarios, with the largest gains on Bike Repair, where it achieves 56% relative PR-AUC and 24% relative MPJPE improvement over the next-best method."
resource: "https://arxiv.org/abs/2612.07720"
tags:
  - "trajectory-prediction"
  - "multimodal-learning"
  - "forecasting"
timestamp: "2026-12-07T04:18:25Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Laura Bragagnolo"
  - literal: "Olga Zatsarynna"
  - literal: "Lars Doorenbos"
  - literal: "Stefano Ghidoni"
  - literal: "Juergen Gall"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07720"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "interaction-forecasting-dynamic-objects-long-horizons"
    description: "Extending future interaction forecasting to scenes containing dynamic (movable) objects and to longer time horizons remains open. Static voxel-grid scene representations cannot capture objects whose positions change over the course of an activity, and longer horizons compound uncertainty about which activity stage will occur and where interactions will happen."
  - name: "sparse-supervision-fine-temporal-bins"
    description: "Finer temporal discretization of future interactions yields a growing fraction of empty training bins, which reduces the number of positive supervision signals per query and limits gains from higher temporal resolution. Methods that retain fine-grained temporal structure while mitigating label sparsity remain unresolved."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:18:25Z"
created_at: "2026-12-07T04:18:25Z"
---

# ForeSITe: Forecasting Spatial Interactions with Time

**Authors**: Laura Bragagnolo, Olga Zatsarynna, Lars Doorenbos, Stefano Ghidoni, Juergen Gall
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07720](https://arxiv.org/abs/2612.07720)

## Summary

ForeSITe is a unified framework for forecasting future human-object interactions over time, addressing the limitation that prior methods ignore distinct stages of an activity and optimize interaction localization and body pose prediction separately. It predicts interactions across discrete future time intervals to capture how interactions evolve throughout an activity. The framework jointly optimizes interaction localization and body pose prediction to exploit their complementary information. On the future interaction prediction benchmark, it yields consistent improvements across three scenarios, with the largest gains on Bike Repair, where it achieves 56% relative PR-AUC and 24% relative MPJPE improvement over the next-best method.

## Key Contributions

- Temporal formulation that predicts spatial interactions across discrete future time intervals rather than a single unordered future window
- Joint optimization of interaction localization and body pose prediction to exploit their correlation
- On the Bike Repair scenario, achieves 56% relative gain in PR-AUC and 24% relative reduction in MPJPE over the next-best method

## Open Questions & Future Work

- [[interaction-forecasting-dynamic-objects-long-horizons]]
- [[sparse-supervision-fine-temporal-bins]]

## Archivist Review

No concept or dataset candidates were supplied for this paper, so none could be approved or rejected. Of the two open-question candidates, both were kept because they name specific unresolved mechanisms (static voxel-grid scene representations and label sparsity across fine temporal bins) rather than generic future-work statements. Both are distinct from existing vault questions and would plausibly recur across forecasting papers, while the approval cap of two was respected.

### Approved Open Questions
- Forecasting Interactions with Dynamic Objects: Real assistive and collaborative settings involve objects that move, and activities unfold over longer durations. Handling these requires modeling scene dynamics and long-range temporal dependencies, which current static-scene formulations do not address.
- Sparse Supervision at Fine Temporal Resolution: Temporal resolution is central to modeling when interactions occur, yet the sparsity bottleneck caps the benefit of finer resolution. Addressing it would make temporally grounded forecasting scale more effectively.

## Links

- [Abstract](https://arxiv.org/abs/2612.07720)
- [PDF](https://arxiv.org/pdf/2612.07720)

