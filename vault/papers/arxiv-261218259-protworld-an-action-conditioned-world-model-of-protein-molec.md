---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "ProtWorld: An Action-Conditioned World Model of Protein Molecular Dynamics"
description: "ProtWorld is an action-conditioned world model that predicts future protein structures at a specified physical time lag, trained only on unlabeled molecular dynamics trajectories. An action lens maps protein structures to discrete codes capturing persistent conformational behavior, and these codes serve as hindsight actions for training an action policy and an action-conditioned flow-matching generator. Selecting a target code steers a protein toward a metastable state, while sampling from the learned policy yields coarse trajectories at specified physical times. On tetrapeptides, ProtWorld reaches rarely visited target states in 47.3% of single-call requests versus 31.2% for tuned classifier guidance, with fewer deep atomic overlaps, and on held-out protein domains at 450 K it matches MD trajectories spanning 500 ns within five calls."
resource: "https://arxiv.org/abs/2612.18259"
tags:
  - "flow-matching"
  - "dynamical-systems"
  - "world-models"
  - "generative-modeling"
  - "continuous-time-modeling"
  - "model-agnostic"
  - "latent-dynamics"
  - "physical-simulation"
timestamp: "2026-12-14T04:22:52Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jeongchan Kim"
  - literal: "Hongeun Kim"
  - literal: "Jong Chul Ye"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18259"
paper_source: "arxiv"
architectures:
  - "Flow Matching"
concepts:
  []
datasets:
  []
open_questions:
  - name: "rare-state-steering-generalization"
    description: "Whether learned state vocabularies and action-conditioned generators can reliably steer protein structure generation to rare metastable states across diverse proteins, with control that holds under physical MD restarts and avoids steric overlaps, remains unresolved. Targets are defined by learned lenses, so control of arbitrary metastable basins is not established."
skill: "GeneralMLSkill"
processed_at: "2026-12-14T04:22:52Z"
created_at: "2026-12-14T04:22:52Z"
---

# ProtWorld: An Action-Conditioned World Model of Protein Molecular Dynamics

**Authors**: Jeongchan Kim, Hongeun Kim, Jong Chul Ye
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18259](https://arxiv.org/abs/2612.18259)

## Summary

ProtWorld is an action-conditioned world model that predicts future protein structures at a specified physical time lag, trained only on unlabeled molecular dynamics trajectories. An action lens maps protein structures to discrete codes capturing persistent conformational behavior, and these codes serve as hindsight actions for training an action policy and an action-conditioned flow-matching generator. Selecting a target code steers a protein toward a metastable state, while sampling from the learned policy yields coarse trajectories at specified physical times. On tetrapeptides, ProtWorld reaches rarely visited target states in 47.3% of single-call requests versus 31.2% for tuned classifier guidance, with fewer deep atomic overlaps, and on held-out protein domains at 450 K it matches MD trajectories spanning 500 ns within five calls.

## Key Contributions

- Action-conditioned protein dynamics world model that predicts future structures at a specified physical time lag, trained solely on unlabeled MD trajectories
- Action lens that maps protein structures to discrete codes generalizing to unseen proteins, used as hindsight actions for policy and flow-matching training
- Steering to target metastable states reaches rarely visited codes in 47.3% of single-call requests versus 31.2% for tuned classifier guidance on tetrapeptides
- On held-out protein domains at 450 K, 500 ns trajectories take at most five calls and agree better with MD than MARS in secondary structure and state populations, and better than chained MDGen in time-resolved unfolding

## Open Questions & Future Work

- [[rare-state-steering-generalization]]

## Archivist Review

No concept or dataset candidates were supplied in the analysis, so none could be approved. The open question on steering generative models to rare metastable states was approved because it names a substantive, reusable control and generalization bottleneck beyond this paper. The physiological-timescale emulation question was rejected as a scope-extension limitation that is closer to routine future work than a distinct unresolved mechanism.

### Approved Open Questions
- Steering generative models to rare states: Reliable steering to rare metastable states would let generative simulators access functionally relevant conformations without costly sampling, a bottleneck for generative MD emulators.

### Rejected Candidates
- [open_question] Emulating physiological temperature and long timescale dynamics (`physiological-timescale-md-emulation`) - low_impact: Testing transfer to physiological temperatures and longer timescales is largely a scope-extension request rather than a specific unresolved mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2612.18259)
- [PDF](https://arxiv.org/pdf/2612.18259)

