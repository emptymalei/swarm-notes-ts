---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones"
description: "The paper introduces a controlled evaluation protocol that measures how much usable scientific knowledge a zero-shot LLM contributes beyond the tools it uses, with every policy reading the same tool briefing, acting within one bounded contract, and scored on a frozen test set against static, regime-conditioned, and supervised baselines. Applied to tropical cyclone forecasting on 1,433 cycles from two held-out seasons, the authors find that safety comes from the action contract rather than the language model, since unconstrained free generation places 43-45% of positions more than 2,000 km off track. Inside the contract, zero-shot LLMs from 7B to 120B parameters, including a reasoning model, add no measurable skill over static tool combinations, and decisive prompting degrades performance. Fine-tuning the same model on prior seasons matches the supervised baseline, indicating that case-specific skill arises from supervision rather than zero-shot language reasoning. The authors release briefings, baselines, test manifest, and code as a tropical cyclone testbed and reusable protocol for scientific LLM agents."
resource: "https://arxiv.org/abs/2612.07644"
tags:
  - "llm-agent-evaluation"
  - "evaluation-framework"
  - "scientific-ml"
  - "tropical-cyclones"
  - "llm-agents"
  - "zero-shot-learning"
  - "model-selection"
  - "forecasting"
timestamp: "2026-12-07T04:20:16Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Xiaoning Yu"
  - literal: "Lei Liu"
  - literal: "Wuyang Zhang"
  - literal: "Jiahui Huang"
  - literal: "Bin Li"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07644"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:20:16Z"
created_at: "2026-12-07T04:20:16Z"
---

# How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones

**Authors**: Xiaoning Yu, Lei Liu, Wuyang Zhang, Jiahui Huang, Bin Li
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07644](https://arxiv.org/abs/2612.07644)

## Summary

The paper introduces a controlled evaluation protocol that measures how much usable scientific knowledge a zero-shot LLM contributes beyond the tools it uses, with every policy reading the same tool briefing, acting within one bounded contract, and scored on a frozen test set against static, regime-conditioned, and supervised baselines. Applied to tropical cyclone forecasting on 1,433 cycles from two held-out seasons, the authors find that safety comes from the action contract rather than the language model, since unconstrained free generation places 43-45% of positions more than 2,000 km off track. Inside the contract, zero-shot LLMs from 7B to 120B parameters, including a reasoning model, add no measurable skill over static tool combinations, and decisive prompting degrades performance. Fine-tuning the same model on prior seasons matches the supervised baseline, indicating that case-specific skill arises from supervision rather than zero-shot language reasoning. The authors release briefings, baselines, test manifest, and code as a tropical cyclone testbed and reusable protocol for scientific LLM agents.

## Key Contributions

- A controlled evaluation protocol with a shared tool briefing, bounded action contract, and frozen test set that isolates the contribution of a zero-shot LLM beyond its tools
- Finds that unconstrained LLM-generated tropical cyclone positions land more than 2,000 km off track in 43-45% of cases, while the contract provides safety
- Shows zero-shot LLMs from 7B to 120B, including a reasoning model, add no measurable skill over static combinations inside the contract, and decisive prompting worsens results
- Shows fine-tuning on prior seasons matches the supervised baseline, attributing case-specific skill to supervision rather than zero-shot reasoning
- Releases briefings, reference baselines, test manifest, and code as a tropical cyclone testbed for scientific LLM agents

## Archivist Review

No candidates met the approval bar, so nothing was added to the vault. The paper supplied no concept or dataset candidates. The zero-shot LLM versus supervision question overlaps closely with existing scientific-LLM bottleneck questions, so it was rejected as a near-duplicate. The rapid intensification question is specific to tropical cyclone RI forecasting and is paper-local, so it was rejected.

### Rejected Candidates
- [open_question] Zero-shot LLM domain skill versus supervision (`zero-shot-llm-domain-skill-supervision`) - duplicate_existing: Substantially overlaps existing vault questions on scientific LLM modeling bottlenecks and LLM forecasting limits, so it would create a near-duplicate.
- [open_question] Rapid intensification prediction with LLMs (`tc-rapid-intensification-llm-prediction`) - paper_local: The question is tied to tropical cyclone rapid intensification and this paper's specific RI results, without a broader unresolved mechanism that transfers across papers.

## Links

- [Abstract](https://arxiv.org/abs/2612.07644)
- [PDF](https://arxiv.org/pdf/2612.07644)

