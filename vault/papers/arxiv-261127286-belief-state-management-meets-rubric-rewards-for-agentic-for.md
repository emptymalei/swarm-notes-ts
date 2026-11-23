---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Belief-State Management Meets Rubric Rewards for Agentic Forecasting"
description: "LLM agents struggle to forecast real-world events, partly because standard ReAct harnesses accumulate reasoning and evidence in one growing context and because outcome-only rewards are slow and noisy. The paper proposes Proactive Belief-State Management (PBM), which gives agents a fold tool that compresses context into compact belief states and resets the context for further exploration. On the training side, it introduces SEIPH, a five-dimensional outcome-blind rubric that provides process-quality rewards for PPO and GRPO post-training of a 35B model. The resulting DeepForecaster-PPO achieves the best Brier score on ForecastBench and Polymarket-Sim, outperforming much larger frontier agents, while calibration and trajectory analyses show improved high-confidence accuracy and belief revision over time."
resource: "https://arxiv.org/abs/2611.27286"
tags:
  - "llm-agents"
  - "forecasting"
  - "llm"
  - "reasoning"
  - "calibration"
  - "agentic-workflow"
  - "probabilistic-forecasting"
  - "model-training"
timestamp: "2026-11-23T04:18:32Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jingyi Chai"
  - literal: "Yun Liao"
  - literal: "Hao Lu"
  - literal: "Kemeng Zhang"
  - literal: "Bingyang Zheng"
  - literal: "Yujie Ge"
  - literal: "Xiangrui Liu"
  - literal: "Linfeng Zhang"
  - literal: "Siheng Chen"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27286"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "proactive-belief-state-management"
    description: "A harness design in which agents periodically invoke a fold tool to compress accumulated reasoning and evidence into a compact belief state and reset the context for further exploration."
  - name: "seiph-rubric"
    description: "A five-dimensional, outcome-blind rubric that provides process-quality rewards for post-training forecasting agents without access to realized outcomes."
datasets:
  []
open_questions:
  - name: "agentic-forecasting-process-reward-evaluation"
    description: "How to reliably evaluate the quality of intermediate forecasting reasoning, search, and belief updates without access to realized outcomes, and how to calibrate such process rubrics against outcome-correlated quality so that they do not reward superficially sound but incorrect reasoning or penalize valid reasoning."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:18:32Z"
created_at: "2026-11-23T04:18:32Z"
---

# Belief-State Management Meets Rubric Rewards for Agentic Forecasting

**Authors**: Jingyi Chai, Yun Liao, Hao Lu, Kemeng Zhang, Bingyang Zheng, Yujie Ge, Xiangrui Liu, Linfeng Zhang, Siheng Chen
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27286](https://arxiv.org/abs/2611.27286)

## Summary

LLM agents struggle to forecast real-world events, partly because standard ReAct harnesses accumulate reasoning and evidence in one growing context and because outcome-only rewards are slow and noisy. The paper proposes Proactive Belief-State Management (PBM), which gives agents a fold tool that compresses context into compact belief states and resets the context for further exploration. On the training side, it introduces SEIPH, a five-dimensional outcome-blind rubric that provides process-quality rewards for PPO and GRPO post-training of a 35B model. The resulting DeepForecaster-PPO achieves the best Brier score on ForecastBench and Polymarket-Sim, outperforming much larger frontier agents, while calibration and trajectory analyses show improved high-confidence accuracy and belief revision over time.

## Key Contributions

- Proactive Belief-State Management (PBM) with a fold tool that compresses context into compact belief states, improving the untrained base model without any training.
- SEIPH, a five-dimensional outcome-blind rubric providing process-quality rewards for post-training agents.
- DeepForecaster-PPO (35B) attains the best Brier score on both ForecastBench and Polymarket-Sim, outperforming agents based on DeepSeek-V4-Pro (1.6T), Kimi-K2.6 (1T), and GPT-5.5.
- DeepForecaster-GRPO ranks second on both FutureX metrics.
- Theoretical convergence result for idealized fold-based stopping and variance reduction from calibrated local rewards, plus calibration analysis showing more accurate high-confidence predictions than Qwen3.6 and GPT-5.5.

## Open Questions & Future Work

- [[agentic-forecasting-process-reward-evaluation]]

## Key Concepts

- [[proactive-belief-state-management]]: A harness design in which agents periodically invoke a fold tool to compress accumulated reasoning and evidence into a compact belief state and reset the context for further exploration.
- [[seiph-rubric]]: A five-dimensional, outcome-blind rubric that provides process-quality rewards for post-training forecasting agents without access to realized outcomes.

## Archivist Review

The approval standard favored reusable mechanisms over paper-local labels: PBM and SEIPH were approved as central, likely-to-recur ideas, while the process-reward evaluation question was approved as a substantial unresolved bottleneck. Candidates were rejected when they duplicated existing vault notes, were generic agent vocabulary, or lacked a standalone concept candidate. No datasets were approved because none were provided as named candidates.

### Approved Concepts
- Proactive Belief-State Management (PBM): PBM is the paper's central harness-level contribution and targets the context-accumulation bottleneck of ReAct-style forecasting agents; it also improves an untrained base model.
- SEIPH Rubric: SEIPH is the paper's training-side contribution, replacing slow outcome-based rewards with process-quality signals used for PPO and GRPO.

### Approved Open Questions
- Outcome-Free Process Evaluation for Forecasting: Process rewards are a promising route to faster, less noisy training signals for forecasting agents, but the validity of rubric-based judgments relative to true forecast quality remains unverified.

## Links

- [Abstract](https://arxiv.org/abs/2611.27286)
- [PDF](https://arxiv.org/pdf/2611.27286)

