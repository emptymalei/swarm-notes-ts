---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Prompt Imitation: Capability-Aware Video Generation with Smaller Models"
description: "The paper addresses the limitation of preference-based evaluation for inference-time methods that lift small open video generators toward proprietary ones, since preference scores do not quantify how much of the gap to a target video is closed. It introduces an oracle control ladder that gives a fixed student model progressively richer information from a target clip (dense caption, first frame, depth video, and combined controls) and measures closure of appearance and motion fidelity metrics at each rung as an empirical headroom reference. On 954 clips, a first frame closes about half the appearance gap and a tenth of the motion gap, a depth video closes about three quarters of the motion gap, and the combined controls close 64 to 94% of every fidelity gap across four teachers. An item response model predicts which rung closes which clip with held-out AUC of 0.76 to 0.95 and serves as the prior for a budgeted control selection policy that outperforms fixed-rung frontiers at matched cost."
resource: "https://arxiv.org/abs/2611.27252"
tags:
  - "video-generation"
  - "inference-time-adaptation"
  - "model-evaluation"
  - "conditional-generation"
  - "diffusion-models"
  - "benchmarking"
timestamp: "2026-11-23T04:18:51Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Ziqi Ding"
  - literal: "Yuxin Cao"
  - literal: "Kai Ye"
  - literal: "Yaobo Yang"
  - literal: "Wei Song"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27252"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "text-only-capability-prediction"
    description: "Capability models that forecast which control rung will close a fidelity gap for a clip depend on features read from the reference clip, such as motion magnitudes, optical flow, planner programs, and self-scores. Whether comparable forecasts can be made from the text prompt alone, before any target video exists, is untested and would require features predicted from the prompt."
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:18:51Z"
created_at: "2026-11-23T04:18:51Z"
---

# Beyond Prompt Imitation: Capability-Aware Video Generation with Smaller Models

**Authors**: Ziqi Ding, Yuxin Cao, Kai Ye, Yaobo Yang, Wei Song
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27252](https://arxiv.org/abs/2611.27252)

## Summary

The paper addresses the limitation of preference-based evaluation for inference-time methods that lift small open video generators toward proprietary ones, since preference scores do not quantify how much of the gap to a target video is closed. It introduces an oracle control ladder that gives a fixed student model progressively richer information from a target clip (dense caption, first frame, depth video, and combined controls) and measures closure of appearance and motion fidelity metrics at each rung as an empirical headroom reference. On 954 clips, a first frame closes about half the appearance gap and a tenth of the motion gap, a depth video closes about three quarters of the motion gap, and the combined controls close 64 to 94% of every fidelity gap across four teachers. An item response model predicts which rung closes which clip with held-out AUC of 0.76 to 0.95 and serves as the prior for a budgeted control selection policy that outperforms fixed-rung frontiers at matched cost.

## Key Contributions

- Introduces the oracle control ladder, a diagnostic that measures fidelity-gap closure for a fixed small video generator under progressively richer target-derived controls, replacing preference-only evaluation.
- Shows that a first frame closes about half the appearance gap and about a tenth of the motion gap, while a depth video closes about three quarters of the motion gap and leaves color untouched.
- Demonstrates that combining first-frame and depth controls closes 64 to 94% of every fidelity gap across four teachers, with a second student agreeing on accepted rungs.
- Proposes an item response model that forecasts which control rung closes which clip (held-out AUC 0.76 to 0.95) and uses it as the prior of a budgeted selection policy.
- Shows that once controls are priced, the budgeted policy lies above the fixed-rung cost frontier at matched cost and remains robust to critics that degrade critic-driven search.

## Open Questions & Future Work

- [[text-only-capability-prediction]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. The open-question standard requires a substantial unresolved bottleneck that remains useful beyond this paper, which the text-only capability prediction gap meets because it limits deployment of any reference-dependent control predictor. The cross-architecture transfer question was rejected as too narrow and paper-local, since it mainly asks whether one student's results replicate on other generators.

### Approved Open Questions
- Text-Only Control Capability Prediction: Practical deployment of budgeted control selection requires predicting rung value without access to the target, so the reference-dependence of the predictor limits real-world use.

### Rejected Candidates
- [open_question] Cross-Architecture Transfer of Dense Controls (`dense-control-cross-architecture-transfer`) - paper_local: The question is largely a replication check of this paper's single-student dense-control results on other generators, which is narrower than a reusable bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2611.27252)
- [PDF](https://arxiv.org/pdf/2611.27252)

