---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Diagnosing the Transfer Gap of a Physics Prior Planner for HVAC Control"
description: "The paper addresses the cost of tuning HVAC controllers building by building by targeting the Smart Buildings Challenge, which requires a single policy that transfers unchanged to unseen buildings and climates without forecasts or building identifiers. The authors fit per-zone thermal models on generated buildings, freeze their median as a physics prior, and plan over it, outperforming the official baseline and tuned rules on held-out buildings. Its unpaired public score (0.0182) is more than twice its held-out score, and the planner degrades most in large rooms on a harsher stress grid where the prior overstates airflow effects. Four refinements lower the grid score to 0.0142 but only modestly improve the public score (0.0160), which tracks small-room performance; a reimplemented public one-step inversion scores over a third lower there. The planner beats a variant given an approximate perfect model on eight scenarios, indicating that model accuracy alone does not close the transfer gap, and the authors report two simulator inconsistencies and two reward omissions."
resource: "https://arxiv.org/abs/2611.35718"
tags:
  - "control-systems"
  - "data-driven-control"
  - "model-generalization"
  - "transfer-learning"
  - "energy-management"
  - "simulation"
  - "physics-informed-learning"
  - "benchmarking"
timestamp: "2026-11-30T04:23:01Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Hironmoy Roy Rudra"
  - literal: "Md. Moshiur Rahman"
  - literal: "Anik Fouzder"
  - literal: "Abu Nafis Mohammod Noor Rohan"
  - literal: "Nafis Fuyad"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35718"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "closed-loop-parameter-identifiability"
    description: "An online Kalman filter that adapts ten coupled per-zone thermal parameters from a random-walk prior did not improve one-hour prediction error over a frozen prior and gave no closed-loop benefit. The attributed cause is weak information in closed-loop data about many coupled parameters, while a single adapted offset per zone remained well conditioned. Whether richer excitation, reduced parameterizations, or structural priors can make online identification of multi-parameter building models useful under feedback remains unresolved."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T04:23:01Z"
created_at: "2026-11-30T04:23:01Z"
---

# Diagnosing the Transfer Gap of a Physics Prior Planner for HVAC Control

**Authors**: Hironmoy Roy Rudra, Md. Moshiur Rahman, Anik Fouzder, Abu Nafis Mohammod Noor Rohan, Nafis Fuyad
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35718](https://arxiv.org/abs/2611.35718)

## Summary

The paper addresses the cost of tuning HVAC controllers building by building by targeting the Smart Buildings Challenge, which requires a single policy that transfers unchanged to unseen buildings and climates without forecasts or building identifiers. The authors fit per-zone thermal models on generated buildings, freeze their median as a physics prior, and plan over it, outperforming the official baseline and tuned rules on held-out buildings. Its unpaired public score (0.0182) is more than twice its held-out score, and the planner degrades most in large rooms on a harsher stress grid where the prior overstates airflow effects. Four refinements lower the grid score to 0.0142 but only modestly improve the public score (0.0160), which tracks small-room performance; a reimplemented public one-step inversion scores over a third lower there. The planner beats a variant given an approximate perfect model on eight scenarios, indicating that model accuracy alone does not close the transfer gap, and the authors report two simulator inconsistencies and two reward omissions.

## Key Contributions

- Physics prior planner built from per-zone thermal models fit on generated buildings, beating the official baseline and tuned rules on held-out buildings
- Diagnoses a transfer gap: public score 0.0182 is over twice the held-out score and a third above the shipped scenario score
- Stress-grid analysis shows degradation concentrated in large rooms where the prior overstates airflow effects; refinements lower grid score to 0.0142 but public score only to 0.0160
- Shows a better perfect model does not close the gap: the planner beats an approximate perfect-model variant on eight scenarios
- Reports two simulator inconsistencies and two reward omissions in the Smart Buildings Challenge setup

## Limitations

Gap between public and held-out performance remains unexplained by model accuracy; refinements give limited public-score gains; results depend on the challenge simulator and its reported inconsistencies.

## Open Questions & Future Work

- [[closed-loop-parameter-identifiability]]

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. Of the two open-question candidates, I approved the closed-loop identifiability question because it poses a general bottleneck about parameter estimation under feedback that extends beyond building control. I rejected the public-grid transfer gap as tied to one challenge's unpaired leaderboard setup, which is paper-local rather than a standing research bottleneck.

### Approved Open Questions
- Closed-Loop Identifiability of Thermal Parameters: Zero-shot building controllers depend on whether model parameters can be corrected online; if closed-loop data cannot identify coupled parameters, adaptation must be restricted to low-dimensional terms, which constrains how transferable building models are.

### Rejected Candidates
- [open_question] Explaining Public-Grid Transfer Gap (`public-grid-transfer-gap`) - paper_local: The disagreement between unpaired public leaderboard scores and internal stress grids is specific to this challenge setup and is not a standing research bottleneck on its own.

## Links

- [Abstract](https://arxiv.org/abs/2611.35718)
- [PDF](https://arxiv.org/pdf/2611.35718)

