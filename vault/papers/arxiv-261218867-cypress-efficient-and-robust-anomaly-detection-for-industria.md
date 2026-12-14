---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "CyPRESS: Efficient and Robust Anomaly Detection for Industrial Control Systems with Structurally Sparse Representations"
description: "The paper addresses anomaly detection in industrial control systems (ICS) using time-series process data, where fully-connected neural networks are commonly used but are inefficient, hard to interpret, and vulnerable to evasion attacks. The authors propose CyPRESS, which trains structurally sparse representations that only learn parameters for pre-specified inter-feature relationships. Evaluated across three ICS datasets against fully-connected networks, CyPRESS achieves similar detection performance with models up to 1000x smaller. It also improves anomaly attribution accuracy by about 50% in identifying manipulated components and resists about 75% more evasion attempts."
resource: "https://arxiv.org/abs/2612.18867"
tags:
  - "industrial-control-systems"
  - "time-series-anomaly-detection"
  - "anomaly-detection"
  - "robustness"
  - "multivariate-time-series"
  - "interpretability"
  - "adversarial-attacks"
  - "efficient-training"
timestamp: "2026-12-14T04:19:47Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Clement Fung"
  - literal: "Alessandro Erba"
  - literal: "Christian Wressnegger"
  - literal: "Lujo Bauer"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18867"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "structurally-sparse-representations"
    description: "Neural representations that are both sparse in parameter count and structured so that only pre-specified inter-feature relationships are trained."
datasets:
  []
open_questions:
  - name: "automatic-ics-structure-specification"
    description: "Structurally sparse models depend on a specification of which process features should be connected, such as PLC groupings, subprocess labels, covariance-based links, or learned function templates. Whether an accurate connection structure can be recovered automatically, without heavy expert input and without heuristics that only approximate the true process structure, remains unresolved. The open problem is how to derive structures that are both lightweight to specify and close enough to the true process structure to preserve detection and robustness."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:19:47Z"
created_at: "2026-12-14T04:19:47Z"
---

# CyPRESS: Efficient and Robust Anomaly Detection for Industrial Control Systems with Structurally Sparse Representations

**Authors**: Clement Fung, Alessandro Erba, Christian Wressnegger, Lujo Bauer
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18867](https://arxiv.org/abs/2612.18867)

## Summary

The paper addresses anomaly detection in industrial control systems (ICS) using time-series process data, where fully-connected neural networks are commonly used but are inefficient, hard to interpret, and vulnerable to evasion attacks. The authors propose CyPRESS, which trains structurally sparse representations that only learn parameters for pre-specified inter-feature relationships. Evaluated across three ICS datasets against fully-connected networks, CyPRESS achieves similar detection performance with models up to 1000x smaller. It also improves anomaly attribution accuracy by about 50% in identifying manipulated components and resists about 75% more evasion attempts.

## Key Contributions

- CyPRESS, a structurally sparse representation approach for ICS process anomaly detection that trains only parameters for pre-specified inter-feature relationships.
- Matches fully-connected neural network detection performance with models up to 1000x smaller.
- Improves anomaly attribution accuracy by roughly 50% at identifying manipulated ICS components.
- Increases robustness to evasion attacks, resisting about 75% more evasion attempts than fully-connected baselines.

## Open Questions & Future Work

- [[automatic-ics-structure-specification]]

## Key Concepts

- [[structurally-sparse-representations]]: Neural representations that are both sparse in parameter count and structured so that only pre-specified inter-feature relationships are trained.

## Archivist Review

Approved only the core structurally sparse representation concept, which is central to the contribution and plausibly reusable for multivariate time-series with known topology. Approved one open question on automatically specifying sensor-actuator structure, since it is a substantial bottleneck for structured models beyond this ICS paper. Rejected the operator-interpretability question as a human-factors issue of limited technical scope, and approved no datasets because none were proposed as candidates.

### Approved Concepts
- Structurally Sparse Representations: This is the core technical idea of CyPRESS and yields its claimed gains in model size, attribution, and robustness over fully-connected networks.

### Approved Open Questions
- Automatic Sensor-Actuator Structure Specification: Sparse, structured models are only as useful as their specifications. Expert-derived structure is costly to deploy across many ICS, while heuristic structure has an uncharacterized effect on accuracy and robustness.

### Rejected Candidates
- [open_question] Operator Interpretability of Learned Process Models (`operator-interpretability-of-learned-ics-models`) - low_impact: The question concerns human-factors validation of explanation formats for one application domain and is not a substantial technical bottleneck for the broader time-series community.

## Links

- [Abstract](https://arxiv.org/abs/2612.18867)
- [PDF](https://arxiv.org/pdf/2612.18867)

