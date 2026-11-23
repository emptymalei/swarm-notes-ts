---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "ManipScope: A Diagnostic Benchmark for Instruction Following and Generalization in Robotic Manipulation"
description: "ManipScope is an evaluation-only diagnostic benchmark built on RoboTwin 2.0 simulation resources, with 48 held-out scenes across six task families and explicit source-task links, where policies are trained on unmodified RoboTwin 2.0 demonstrations and never see demonstrations of the test scenes. Beyond task success, it provides a chain of diagnostics that test explanations of failure, including distractor displacement and gripper records showing failed episodes usually grasp a non-target. Reassigning the target among candidates on identical initial states, ten policy checkpoints follow every instruction on only 3.9% of 1,000 states, below an instruction-blind chooser at 16%, while a GPT-6 agent positive control reaches 88%. The authors conclude that success in these scenes largely reflects instruction-independent preferences, and a feasibility test with an agent selecting the target partly restores instruction following."
resource: "https://arxiv.org/abs/2611.27305"
tags:
  - "robotics"
  - "evaluation-benchmark"
  - "generalization"
  - "robustness"
  - "vision-language-action"
  - "multi-task-learning"
  - "benchmarking"
  - "reliability"
timestamp: "2026-11-23T04:18:18Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jiacheng Li"
  - literal: "Yaping Li"
  - literal: "Congsheng Xu"
  - literal: "Qingchen Liu"
  - literal: "Haonan Wang"
  - literal: "Zhijie Deng"
  - literal: "Jiahu Qin"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27305"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "instruction-conditioned-target-selection-in-robot-policies"
    description: "It remains unresolved how to train or condition manipulation policies so that the object they commit to follows a changed instruction on identical scenes, rather than a preference inherited from demonstrations. Reassigning the target on frozen initial states yields near-chance all-candidate following for most checkpoints, and the demonstration-order account is observational, while inference-time guidance and added target-selection changed the outcome only in limited ways."
  - name: "forecast-action-agreement-vs-instruction-correctness"
    description: "It is unresolved how to ensure that predicted outcomes and executed actions are tied to the requested goal rather than agreeing on the same wrong target. Cases exist where forecasts and actions both target a non-requested object, and action sensitivity to instruction changes does not by itself establish goal-directed transfer, so the link between forecasts, action generation, and goal following remains unexplained."
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:18:18Z"
created_at: "2026-11-23T04:18:18Z"
---

# ManipScope: A Diagnostic Benchmark for Instruction Following and Generalization in Robotic Manipulation

**Authors**: Jiacheng Li, Yaping Li, Congsheng Xu, Qingchen Liu, Haonan Wang, Zhijie Deng, Jiahu Qin
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27305](https://arxiv.org/abs/2611.27305)

## Summary

ManipScope is an evaluation-only diagnostic benchmark built on RoboTwin 2.0 simulation resources, with 48 held-out scenes across six task families and explicit source-task links, where policies are trained on unmodified RoboTwin 2.0 demonstrations and never see demonstrations of the test scenes. Beyond task success, it provides a chain of diagnostics that test explanations of failure, including distractor displacement and gripper records showing failed episodes usually grasp a non-target. Reassigning the target among candidates on identical initial states, ten policy checkpoints follow every instruction on only 3.9% of 1,000 states, below an instruction-blind chooser at 16%, while a GPT-6 agent positive control reaches 88%. The authors conclude that success in these scenes largely reflects instruction-independent preferences, and a feasibility test with an agent selecting the target partly restores instruction following.

## Key Contributions

- ManipScope, an evaluation-only benchmark of 48 held-out scenes across six task families built on RoboTwin 2.0 with explicit source-task links and no in-scene demonstrations
- Diagnostic chain showing 84.6% of failures in 13,200 episodes displace a distractor, with failed episodes usually grasping a non-target
- Target-reassignment test where ten checkpoints follow every instruction on 3.9% of 1,000 states, below a 16% instruction-blind chooser and far below an 88% agent positive control
- Feasibility test showing an agent-selected target executed by the policy partly restores instruction following
- Case studies with future-video and internal-intervention probes showing forecasts and execution can agree on the wrong target

## Open Questions & Future Work

- [[instruction-conditioned-target-selection-in-robot-policies]]
- [[forecast-action-agreement-vs-instruction-correctness]]

## Archivist Review

The candidate list contained no concept or dataset candidates, so none could be approved or rejected at those levels. Two open questions were evaluated against the standard of a substantial, reusable unresolved bottleneck rather than boilerplate future work. Both address instruction-following failures and the consistency of forecasts and actions with the requested goal, which are likely to recur across robot manipulation and world-action model evaluations, so both were approved.

### Approved Open Questions
- Instruction-conditioned target selection in policies: Target choice that ignores the instruction undermines reliable language following across many VLA and world-action policies, and the failure persists across architectures trained on the same demonstrations.
- Forecast-action agreement versus instruction correctness: World-action models increasingly expose predicted video, and consistency between prediction and action can coexist with wrong goal following, so evaluating such models requires a principled link to the instruction.

## Links

- [Abstract](https://arxiv.org/abs/2611.27305)
- [PDF](https://arxiv.org/pdf/2611.27305)

