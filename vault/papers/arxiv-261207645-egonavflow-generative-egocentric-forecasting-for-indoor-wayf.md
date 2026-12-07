---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "EgoNavFlow: Generative Egocentric Forecasting for Indoor Wayfinding"
description: "EgoNavFlow forecasts future human head-pose sequences from first-person observations by fusing egocentric video, eye gaze, and past head poses into a multimodal context. It uses conditional flow matching to model a distribution over plausible futures rather than a single deterministic trajectory, which suits wayfinding where goals and environments induce varied search strategies. To address data scarcity, the authors introduce the Egocentric Indoor Wayfinding (EIW) dataset of 16.5 hours of multimodal recordings across 12 wayfinding task types. A recurrent extension summarizes successive observation windows to supply historical context during streaming prediction, and experiments on EIW and EgoTraj show that EgoNavFlow outperforms the evaluated baselines while recurrent conditioning gives complementary gains across forecasting models."
resource: "https://arxiv.org/abs/2612.07645"
tags:
  - "conditional flow matching"
  - "flow-matching"
  - "generative-modeling"
  - "trajectory-prediction"
  - "motion-prediction"
  - "future-forecasting"
  - "human-behavior-analysis"
  - "human-computer-interaction"
  - "multimodal-learning"
  - "navigation"
timestamp: "2026-12-07T04:20:02Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Lin Che"
  - literal: "Ming Yan"
  - literal: "Elina Scheiring"
  - literal: "Yiwei Wang"
  - literal: "Konrad Schindler"
  - literal: "Xi Wang"
  - literal: "Martin Raubal"
  - literal: "Peter Kiefer"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07645"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  - name: "egocentric-indoor-wayfinding-dataset"
    description: "A newly introduced named dataset of 16.5 hours of multimodal egocentric recordings (first-person video, eye gaze, head poses) across 12 indoor wayfinding task types. It is the paper's primary training and evaluation resource for the claimed gains, and it addresses data scarcity in wayfinding forecasting."
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:20:02Z"
created_at: "2026-12-07T04:20:02Z"
---

# EgoNavFlow: Generative Egocentric Forecasting for Indoor Wayfinding

**Authors**: Lin Che, Ming Yan, Elina Scheiring, Yiwei Wang, Konrad Schindler, Xi Wang, Martin Raubal, Peter Kiefer
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07645](https://arxiv.org/abs/2612.07645)

## Summary

EgoNavFlow forecasts future human head-pose sequences from first-person observations by fusing egocentric video, eye gaze, and past head poses into a multimodal context. It uses conditional flow matching to model a distribution over plausible futures rather than a single deterministic trajectory, which suits wayfinding where goals and environments induce varied search strategies. To address data scarcity, the authors introduce the Egocentric Indoor Wayfinding (EIW) dataset of 16.5 hours of multimodal recordings across 12 wayfinding task types. A recurrent extension summarizes successive observation windows to supply historical context during streaming prediction, and experiments on EIW and EgoTraj show that EgoNavFlow outperforms the evaluated baselines while recurrent conditioning gives complementary gains across forecasting models.

## Key Contributions

- EgoNavFlow fuses first-person video, eye gaze, and past head poses and uses conditional flow matching to generate multimodal distributions over future head-pose sequences.
- The Egocentric Indoor Wayfinding (EIW) dataset provides 16.5 hours of multimodal recordings spanning 12 everyday wayfinding task types, from familiar-route navigation to self-directed room and object search.
- A recurrent extension summarizes observations across successive windows, enabling historical context during streaming prediction.
- On EIW and EgoTraj, EgoNavFlow outperforms the evaluated baselines, and recurrent conditioning yields complementary gains across forecasting models.

## Archivist Review

I applied a scarce standard: only reusable, paper-distinctive concepts and open questions with substantial unresolved bottlenecks qualify for permanent notes. Conditional flow matching is a standard generative technique that the vault already covers through several flow-matching variants, so it was rejected as generic. No open questions were proposed. The EIW dataset is approved because it is a specific named resource central to the evaluation claims, while EgoTraj is a routine second benchmark and was rejected.

### Rejected Candidates
- [concept] Conditional Flow Matching (`conditional-flow-matching`) - generic: Conditional flow matching is a widely used general generative training objective, and the paper applies it as a standard tool rather than introducing a distinct reusable mechanism.
- [dataset] EgoTraj (`egotraj`) - low_impact: EgoTraj is a routine existing navigation benchmark used only as a secondary evaluation, not a standalone reusable resource introduced or central to this paper.

## Datasets

- [[egocentric-indoor-wayfinding-dataset]]

## Links

- [Abstract](https://arxiv.org/abs/2612.07645)
- [PDF](https://arxiv.org/pdf/2612.07645)

