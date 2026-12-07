---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery"
description: "The paper studies whether an LLM-driven propose-execute-evaluate loop can autonomously discover forecasting models, where the agent edits a single dataset-agnostic predict function and keeps changes only when they improve a frozen held-out evaluation harness. On the M5 competition benchmark, the resulting experiment sequence reduces seasonal-naive WRMSSE from 0.807 to 0.542 under the official 12-level dollar-weighted metric. The largest single gain comes from reconstructing the deterministic SNAP calendar signal from information available at the forecast origin, without reading the prohibited calendar table. The agent converges on a global gradient-boosted model with short autoregressive lags and Tweedie loss, and the experiment journal documents rejected ideas such as item-level categorical features, yearly-seasonality lags, and Poisson loss. The authors caution that gains are measured against a single empirical holdout and call for stronger validation across windows and datasets."
resource: "https://arxiv.org/abs/2612.07372"
tags:
  - "time-series-forecasting"
  - "llm-agents"
  - "automl"
  - "forecasting-accuracy"
  - "evaluation-framework"
  - "model-discovery"
  - "llm"
  - "open-source-software"
timestamp: "2026-12-07T04:23:10Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Kumar Saurabh"
  - literal: "Debapriya Das"
  - literal: "Rahul Kumar Singh"
  - literal: "Shanti Swarup Nayak"
  - literal: "Kumarjit Pathak"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07372"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  - name: "M5"
    description: "M5 competition benchmark of hierarchical retail sales forecasting, used as the sole evaluation testbed for the agent-discovered forecasting models via WRMSSE under the official 12-level dollar-weighted metric."
open_questions:
  - name: "single-track-search-diversity"
    description: "It is open how to add population or diversity mechanisms to single-track LLM experimentation loops so that directions abandoned early can be revisited, without sacrificing the auditability and simplicity of a single-path search."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:23:10Z"
created_at: "2026-12-07T04:23:10Z"
---

# Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery

**Authors**: Kumar Saurabh, Debapriya Das, Rahul Kumar Singh, Shanti Swarup Nayak, Kumarjit Pathak
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07372](https://arxiv.org/abs/2612.07372)

## Summary

The paper studies whether an LLM-driven propose-execute-evaluate loop can autonomously discover forecasting models, where the agent edits a single dataset-agnostic predict function and keeps changes only when they improve a frozen held-out evaluation harness. On the M5 competition benchmark, the resulting experiment sequence reduces seasonal-naive WRMSSE from 0.807 to 0.542 under the official 12-level dollar-weighted metric. The largest single gain comes from reconstructing the deterministic SNAP calendar signal from information available at the forecast origin, without reading the prohibited calendar table. The agent converges on a global gradient-boosted model with short autoregressive lags and Tweedie loss, and the experiment journal documents rejected ideas such as item-level categorical features, yearly-seasonality lags, and Poisson loss. The authors caution that gains are measured against a single empirical holdout and call for stronger validation across windows and datasets.

## Key Contributions

- An LLM-driven propose-execute-evaluate system that iteratively edits a single dataset-agnostic predict function, retaining changes only when they improve a frozen held-out evaluation harness.
- On M5, reduces seasonal-naive WRMSSE from 0.807 to 0.542 under the official 12-level dollar-weighted metric.
- Reconstructs the deterministic SNAP calendar signal from forecast-origin information without reading the prohibited calendar table, yielding the largest single improvement.
- Documents an experiment journal of rejected ideas (item-level categorical features, yearly-seasonality lags, Poisson loss) to make the discovery trajectory auditable.
- Releases the system as an open-source package.

## Limitations

Improvements are interpreted against a single empirical holdout; the authors note the need for stronger validation across windows and datasets.

## Open Questions & Future Work

- [[single-track-search-diversity]]

## Archivist Review

No concept candidates were supplied, so none could be approved. I approved only the open question that identifies a structural limitation of single-path LLM search (no diversity mechanism) and is not already covered in the vault. I rejected the evaluator-gap and cross-domain generalization questions as near-duplicates of existing noisy-verifier and agentic-forecasting generalization entries. M5 is approved as the named benchmark carrying the paper's central evaluation claim.

### Approved Open Questions
- Diversity in Single-Track LLM Search: Greedy single-path search can lock in local optima and discard promising branches, a structural limitation that affects how well autonomous discovery explores the model space.

### Rejected Candidates
- [open_question] Empirical Versus Exact Evaluator Gap (`empirical-vs-exact-evaluator-gap`) - duplicate_existing: Substantially overlaps the existing noisy-verifier-stability-in-agentic-loops open question on corrupted empirical verifiers in agentic loops.
- [open_question] Cross-Domain Generalization of Search Loops (`llm-search-cross-domain-generalization`) - duplicate_existing: Largely duplicates the existing agentic-forecasting-scalability-and-generalization and generalization-to-novel-research-capabilities questions in the vault.

## Datasets

- [[M5]]

## Links

- [Abstract](https://arxiv.org/abs/2612.07372)
- [PDF](https://arxiv.org/pdf/2612.07372)

