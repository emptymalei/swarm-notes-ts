---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Auditing Acceptance-Curve Transfer for MTP Serving Under a Joint Latency Objective"
description: "The paper evaluates whether acceptance curves measured on code and chat workloads can predict the benefit and correct on/off decision for multi-token prediction (MTP) in serving a Qwen3.8-27B chat replay. Performance is scored by goodput, the number of requests per second meeting both a 1.5 s time-to-first-token limit and a 30 ms per-token limit. Across nine paired runs at 8, 16, and 24 clients, both curves and an always-ON rule matched the native winner, but both curves underestimated native gains under a timing adjustment calibrated at 96 clients and overestimated gains under the shared OFF-based scale. The authors show that the predicted winner and gain magnitude are sensitive to the latency threshold and to how the scoring window is defined, with strict disagreements appearing under 40 ms timing and under an alternative window ending at cohort completion."
resource: "https://arxiv.org/abs/2612.18125"
tags:
  - "model-evaluation"
  - "benchmarking"
  - "efficiency"
  - "computational-efficiency"
  - "large-language-models"
  - "sensitivity-analysis"
  - "evaluation-metrics"
  - "calibration"
  - "simulation-study"
  - "llm"
timestamp: "2026-12-14T04:24:07Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "You Liu"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18125"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "transfer-of-timing-calibration-from-anchor-loads"
    description: "It is unresolved whether a timing correction estimated from a single high-concurrency speculative decoding measurement transfers reliably to lower or untested loads, and whether the correction should be a scalar or load-dependent. Errors in predicted time per token at other loads remain large when the correction rests on one anchor."
skill: "GeneralMLSkill"
processed_at: "2026-12-14T04:24:07Z"
created_at: "2026-12-14T04:24:07Z"
---

# Auditing Acceptance-Curve Transfer for MTP Serving Under a Joint Latency Objective

**Authors**: You Liu
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18125](https://arxiv.org/abs/2612.18125)

## Summary

The paper evaluates whether acceptance curves measured on code and chat workloads can predict the benefit and correct on/off decision for multi-token prediction (MTP) in serving a Qwen3.8-27B chat replay. Performance is scored by goodput, the number of requests per second meeting both a 1.5 s time-to-first-token limit and a 30 ms per-token limit. Across nine paired runs at 8, 16, and 24 clients, both curves and an always-ON rule matched the native winner, but both curves underestimated native gains under a timing adjustment calibrated at 96 clients and overestimated gains under the shared OFF-based scale. The authors show that the predicted winner and gain magnitude are sensitive to the latency threshold and to how the scoring window is defined, with strict disagreements appearing under 40 ms timing and under an alternative window ending at cohort completion.

## Key Contributions

- Shows acceptance-curve forecasts from code and chat workloads select the native winner (ON vs OFF) in all nine paired 8/16/24-client runs at a 1.5 s TTFT and 30 ms TPOT goodput objective.
- Finds both curves underestimate every native MTP gain under a 96-client-calibrated ON timing adjustment and overestimate every gain under the shared OFF-based scale.
- Demonstrates that a 20 ms retrospective rescore makes the adjusted chat forecast tie OFF in all three 24-client pairs despite native gains above 6 requests/s.
- Reports zero strict disagreements across the full simulated grid, but seven disagreements at 30 ms when the scoring window ends at cohort completion, and six directly compared disagreements at 40 ms timing.
- Separates the winning action, the predicted gain magnitude, and sensitivity to the scoring definition as distinct audit targets for MTP serving decisions.

## Limitations

The evaluation uses a single model replay and simulated grids; predictions depend on the timing model calibration and the scoring-window definition, and several blocks lack paired ON runs.

## Open Questions & Future Work

- [[transfer-of-timing-calibration-from-anchor-loads]]

## Archivist Review

The approval standard required a reusable mechanism or a substantial unresolved bottleneck that would recur beyond this single audit. No concepts or datasets qualified: MTP is established prior work and the goodput metric is local to this scoring setup. One open question was approved because anchor-based timing calibration for simulators is a broader reliability problem, while the scoring-window question was rejected as too tied to this paper's specific denominator choice.

### Approved Open Questions
- Anchor-load timing calibration transfer: Simulator-based decisions about speculative decoding depend on the timing model of the ON arm, which is often calibrated from few measurements. Knowing when a single anchor suffices would guide how much hardware measurement is needed before trusting simulated gains.

### Rejected Candidates
- [concept] Multi-Token Prediction (`multi-token-prediction`) - not_novel: MTP is an established decoding technique that this paper studies rather than introduces.
- [concept] Goodput under latency SLO (`goodput-under-latency-slo`) - paper_local: The joint TTFT/TPOT goodput metric is specific to this audit's scoring setup and is not a distinct reusable mechanism.
- [open_question] Scoring window length sensitivity in serving decisions (`scoring-window-length-sensitivity`) - paper_local: The question is tied to this audit's intake-versus-completion denominator choice and does not describe a broader unresolved bottleneck beyond this paper.

## Links

- [Abstract](https://arxiv.org/abs/2612.18125)
- [PDF](https://arxiv.org/pdf/2612.18125)

