---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Should Belgians Install an Advanced Energy Management System in Their Electrified Dwelling ?"
description: "The paper simulates 500 representative Belgian dwellings in which fossil heating, hot water, and transport are replaced by controllable electric technologies (air-to-air heat pumps, electric boilers, and EVs with home chargers), with PV assigned according to current adoption rates. It compares two advanced energy management systems, model predictive control (MPC) and TreeC, a decision-tree-based imitation of the EMS strategy, against a rule-based controller and an MPC with perfect forecasts as an upper bound. Under 2023 hourly prices and a monthly peak tariff, average annual savings versus the rule-based controller are 82.5 EUR for TreeC, 116.6 EUR for MPC, and 177.4 EUR for perfect-forecast MPC, with similar thermal comfort across all controllers. TreeC achieves higher EV charge completion and smoother aggregate load, while MPC saves more. The authors conclude that modest savings relative to EMS purchase and subscription costs make widespread adoption unfavourable."
resource: "https://arxiv.org/abs/2611.26441"
tags:
  - "energy-management"
  - "model-predictive-control"
  - "energy-systems"
  - "energy-policy"
  - "decision-support"
  - "simulation-study"
  - "electricity-price-forecasting"
  - "energy-efficiency"
  - "decision-making"
timestamp: "2026-11-23T04:24:45Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Julian Ruddick"
  - literal: "Cedric De Cauwer"
  - literal: "Thierry Coosemans"
  - literal: "Maarten Messagie"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26441"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "ems-coordinated-peak-smoothing"
    description: "How can residential energy management strategies be designed so that large populations of dwellings using identical controllers avoid sharp, short-lived aggregate spikes within hourly pricing periods, without sacrificing individual cost savings?"
  - name: "ems-benefit-under-uncertain-forecasts"
    description: "How can residential energy management controllers be designed to remain robust when key inputs such as EV departure times, connection durations, and charging demand are highly variable and poorly predicted? Stochastic or multi-scenario MPC formulations that explicitly account for this uncertainty are proposed but remain unexplored in this setting."
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:24:45Z"
created_at: "2026-11-23T04:24:45Z"
---

# Should Belgians Install an Advanced Energy Management System in Their Electrified Dwelling ?

**Authors**: Julian Ruddick, Cedric De Cauwer, Thierry Coosemans, Maarten Messagie
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26441](https://arxiv.org/abs/2611.26441)

## Summary

The paper simulates 500 representative Belgian dwellings in which fossil heating, hot water, and transport are replaced by controllable electric technologies (air-to-air heat pumps, electric boilers, and EVs with home chargers), with PV assigned according to current adoption rates. It compares two advanced energy management systems, model predictive control (MPC) and TreeC, a decision-tree-based imitation of the EMS strategy, against a rule-based controller and an MPC with perfect forecasts as an upper bound. Under 2023 hourly prices and a monthly peak tariff, average annual savings versus the rule-based controller are 82.5 EUR for TreeC, 116.6 EUR for MPC, and 177.4 EUR for perfect-forecast MPC, with similar thermal comfort across all controllers. TreeC achieves higher EV charge completion and smoother aggregate load, while MPC saves more. The authors conclude that modest savings relative to EMS purchase and subscription costs make widespread adoption unfavourable.

## Key Contributions

- Simulation of 500 representative Belgian dwellings electrified with heat pumps, electric boilers, and EVs under 2023 real hourly and monthly-peak tariffs
- Comparison of MPC and TreeC against a rule-based controller, showing MPC saves 116.6 EUR/year and TreeC 82.5 EUR/year versus baseline
- Finding that TreeC achieves 93.3% EV charge completion versus 88.8% for MPC and a smoother aggregate load across dwellings
- Economic assessment showing annual savings are smaller than EMS purchase (280-680 EUR) and subscription (0-360 EUR/year) costs, so widespread adoption is not favourable

## Open Questions & Future Work

- [[ems-coordinated-peak-smoothing]]
- [[ems-benefit-under-uncertain-forecasts]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved and no such rejections are recorded. For open questions, I approved only those describing a substantial, recurring bottleneck beyond this paper: synchronized aggregate peaks from shared controllers and robustness of controllers to forecast uncertainty. I rejected the interpretable-controller question because its scope is tied to tuning TreeC for this study and lacks a broader unresolved mechanism.

### Approved Open Questions
- Shared-Controller Aggregate Peak Smoothing: Synchronized demand spikes from optimizing controllers can cause local congestion and complicate grid balancing, undermining the purpose of hourly pricing signals at scale.
- Robust EMS Under Forecast Uncertainty: Forecast errors in EV behaviour cause unmet charging targets and unexpected grid peaks, limiting the practical value of optimization-based home energy management across many dwellings.

### Rejected Candidates
- [open_question] Interpretable Controllers for Hourly Price Response (`interpretable-ems-hourly-price-responsiveness`) - paper_local: The question is largely about improving this paper's TreeC policy (retraining, price features, leaf actions) rather than exposing a broader unresolved bottleneck that will recur across papers.

## Links

- [Abstract](https://arxiv.org/abs/2611.26441)
- [PDF](https://arxiv.org/pdf/2611.26441)

