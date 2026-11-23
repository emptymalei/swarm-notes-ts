---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "FlowScope: 3D Scene Flow Pretraining Improves Surgical Robot Policies"
description: "Imitation learning for surgical robots is limited by the cost of collecting demonstrations, while many robot-assisted procedures are recorded as unlabeled stereo video. FlowScope pretrains the trunk of an Action Chunking Transformer on 1,149 clinical procedures (1.35M clips) by forecasting metric 3D scene flow, with labels computed by off-the-shelf stereo depth and optical flow models, and discards the flow head so the deployed policy has no added inference cost. On a real surgical robot, the approach raises needle pickup success from 54% to 90% and first-handover success on needle regrasp from 4% to 52% over training from scratch (n=50 trials each). Ablations indicate metric 3D motion is the strongest pretraining signal among those tested, and representation analyses suggest scene-flow pretraining encodes metric needle depth more accurately."
resource: "https://arxiv.org/abs/2611.26865"
tags:
  - "robotics"
  - "imitation-learning"
  - "self-supervised-learning"
  - "representation-learning"
  - "scene-flow"
  - "healthcare-ai"
  - "transformer"
  - "flow-matching"
timestamp: "2026-11-23T04:21:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "John J. Han"
  - literal: "Adam Schmidt"
  - literal: "Jingpei Lu"
  - literal: "Zooey He"
  - literal: "Muhammad Abdullah Jamal"
  - literal: "Jie Ying Wu"
  - literal: "Omid Mohareri"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26865"
paper_source: "arxiv"
architectures:
  - "Transformer"
concepts:
  []
datasets:
  []
open_questions:
  - name: "kinematics-pretraining-state-shortcut"
    description: "It is unresolved whether the weak gains from predicting recorded kinematics during pretraining come from the kinematic target itself or from the robot-state input that the pretrained trunk learns to attend to. Separating these factors requires a control in which kinematics are predicted with the state input masked, so the trunk cannot copy the state. Without this control, the cause of the failure of kinematics pretraining remains open."
  - name: "surgical-policy-transfer-to-tissue"
    description: "It is unresolved whether visuomotor policies pretrained on clinical video and fine-tuned on suture-pad demonstrations transfer to other robotic platforms and to ex vivo or in vivo tissue. Establishing this requires evaluation across platforms, tissue types, and deformation regimes, as well as measuring how pseudo-label errors from stereo depth and optical flow affect transfer."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:21:30Z"
created_at: "2026-11-23T04:21:30Z"
---

# FlowScope: 3D Scene Flow Pretraining Improves Surgical Robot Policies

**Authors**: John J. Han, Adam Schmidt, Jingpei Lu, Zooey He, Muhammad Abdullah Jamal, Jie Ying Wu, Omid Mohareri
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26865](https://arxiv.org/abs/2611.26865)

## Summary

Imitation learning for surgical robots is limited by the cost of collecting demonstrations, while many robot-assisted procedures are recorded as unlabeled stereo video. FlowScope pretrains the trunk of an Action Chunking Transformer on 1,149 clinical procedures (1.35M clips) by forecasting metric 3D scene flow, with labels computed by off-the-shelf stereo depth and optical flow models, and discards the flow head so the deployed policy has no added inference cost. On a real surgical robot, the approach raises needle pickup success from 54% to 90% and first-handover success on needle regrasp from 4% to 52% over training from scratch (n=50 trials each). Ablations indicate metric 3D motion is the strongest pretraining signal among those tested, and representation analyses suggest scene-flow pretraining encodes metric needle depth more accurately.

## Key Contributions

- Proposes FlowScope, pretraining an ACT policy trunk on unlabeled clinical stereo video by forecasting metric 3D scene flow with pseudo-labels from off-the-shelf stereo depth and optical flow.
- Raises real-robot needle pickup success from 54% to 90% and first-handover success on needle regrasp from 4% to 52% (full task 2% to 14%) versus training from scratch.
- Shows gains persist with a generative flow-matching action head, and the deployed policy is a standard ACT with no added inference cost.
- Ablations find metric 3D motion is the strongest pretraining signal among kinematics, 2D tracks, depth alone, and scale-free 3D flow.
- Representation analyses show scene-flow pretraining encodes metric needle depth more accurately and that needle-depth probes track real-robot success ordering where offline validation error does not.

## Open Questions & Future Work

- [[kinematics-pretraining-state-shortcut]]
- [[surgical-policy-transfer-to-tissue]]

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. For open questions, I approved only those that expose a general bottleneck beyond this paper: the proprioceptive shortcut in action-supervised pretraining and the lab-to-clinic transfer gap for learned surgical manipulation. Both are specific, unresolved, and not duplicates of existing vault entries, and I did not approve the paper-specific scene-flow idea or the proprietary clinical video collection.

### Approved Open Questions
- Kinematics Pretraining State Shortcut: Determines whether action-supervised pretraining on clinical or demonstration data is inherently harmful for visual policies or only harmful under a proprioceptive shortcut, which affects how future work chooses pretraining targets.
- Surgical Policy Transfer to Real Tissue: Lab-only evaluation on a single platform leaves open whether scene-flow pretraining generalizes to the clinical settings that motivate surgical robot learning, which is a central bottleneck for the field.

### Rejected Candidates
- [concept] Scene Flow Pretraining (`scene-flow-pretraining`) - paper_local: The metric 3D scene-flow pretraining recipe is tied to this surgical stereo setup and is not yet established as a reusable concept beyond this paper.

## Links

- [Abstract](https://arxiv.org/abs/2611.26865)
- [PDF](https://arxiv.org/pdf/2611.26865)

