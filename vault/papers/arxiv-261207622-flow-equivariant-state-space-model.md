---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Flow Equivariant State Space Model"
description: "Selective state space models such as Mamba process sequences efficiently, but their recurrent state is updated at fixed spatial coordinates, so evidence from a moving object is accumulated across inconsistent locations. The paper introduces Flow-SSM, which lifts recurrent memory to candidate motion branches and transports each branch along its corresponding flow before the selective update, yielding flow-equivariant recurrence. It further proposes Hierarchical Flow-SSM, organizing flow-aligned memory in a coarse-to-fine hierarchy to handle broad motion combined with local deformation at different scales. The architecture is validated progressively on Moving and Rotating MNIST, KTH action videos, UCF-101 natural videos, and the SEVIR weather dataset, with ablations attributing gains to explicit flow alignment and hierarchical communication."
resource: "https://arxiv.org/abs/2612.07622"
tags:
  - "state-space-models"
  - "spatiotemporal-modeling"
  - "video-prediction"
  - "weather-forecasting"
  - "representation-learning"
  - "multi-scale"
  - "dynamics-modeling"
timestamp: "2026-12-07T04:20:51Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Chengrong Ye"
  - literal: "Xinyan Gong"
  - literal: "Lingwei Zhang"
  - literal: "Yue Song"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07622"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "flow-equivariant-recurrence"
    description: "A recurrent state update in which memory is transported along an estimated motion flow so that evidence is accumulated in the object's moving reference frame."
datasets:
  []
open_questions:
  - name: "non-autonomous-dynamics-in-flow-equivariant-models"
    description: "Existing flow-equivariant recurrent models assume constant or locally persistent generators. Real physical systems may involve acceleration, deformation, splitting and merging structures, or other non-autonomous dynamics. Extending these models to continuous or steerable flow generators, and to dynamic routing with controllable approximate-equivariance error, is an unresolved direction."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:20:51Z"
created_at: "2026-12-07T04:20:51Z"
---

# Flow Equivariant State Space Model

**Authors**: Chengrong Ye, Xinyan Gong, Lingwei Zhang, Yue Song
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07622](https://arxiv.org/abs/2612.07622)

## Summary

Selective state space models such as Mamba process sequences efficiently, but their recurrent state is updated at fixed spatial coordinates, so evidence from a moving object is accumulated across inconsistent locations. The paper introduces Flow-SSM, which lifts recurrent memory to candidate motion branches and transports each branch along its corresponding flow before the selective update, yielding flow-equivariant recurrence. It further proposes Hierarchical Flow-SSM, organizing flow-aligned memory in a coarse-to-fine hierarchy to handle broad motion combined with local deformation at different scales. The architecture is validated progressively on Moving and Rotating MNIST, KTH action videos, UCF-101 natural videos, and the SEVIR weather dataset, with ablations attributing gains to explicit flow alignment and hierarchical communication.

## Key Contributions

- Flow-SSM: a flow-equivariant selective SSM that transports per-branch recurrent memory along candidate motion flows before selective updates.
- Hierarchical Flow-SSM: a coarse-to-fine flow-aligned memory hierarchy that handles multi-scale motion and deformation.
- Exact transformation capture demonstrated on Moving and Rotating MNIST, with interpretable flow structures shown on KTH action videos.
- Improved video prediction on UCF-101 with unconstrained motion, and evidence that multi-scale design is necessary for complex forecasting on SEVIR weather data.

## Open Questions & Future Work

- [[non-autonomous-dynamics-in-flow-equivariant-models]]

## Key Concepts

- [[flow-equivariant-recurrence]]: A recurrent state update in which memory is transported along an estimated motion flow so that evidence is accumulated in the object's moving reference frame.

## Archivist Review

Approval required a reusable mechanism or a substantial unresolved bottleneck that extends beyond this paper. The core flow-equivariant recurrence mechanism was approved as a standalone concept, and the non-autonomous motion limitation was approved as a distinct open question. Candidates that duplicated existing vault entries, such as SEVIR and the generator-set scaling question, were rejected in favor of the canonical slugs.

### Approved Concepts
- Flow-Equivariant Recurrence: It is the core mechanism distinguishing Flow-SSM from standard selective SSMs such as Mamba.

### Approved Open Questions
- Non-Autonomous Motion in Flow Models: Constant-velocity assumptions limit applicability to real-world sequences, and approximate equivariance under non-autonomous motion is not yet characterized.

### Rejected Candidates
- [open_question] Reducing Large Generator Sets (`reducing-large-generator-sets-in-equivariant-recurrence`) - duplicate_existing: It overlaps substantially with the existing minimal-generating-set-problem open question and is mainly a compute-scaling detail of this architecture.
- [dataset] SEVIR (`sevir`) - duplicate_existing: SEVIR already exists in the vault as the canonical dataset note, so no new standalone entry should be created.

## Links

- [Abstract](https://arxiv.org/abs/2612.07622)
- [PDF](https://arxiv.org/pdf/2612.07622)

