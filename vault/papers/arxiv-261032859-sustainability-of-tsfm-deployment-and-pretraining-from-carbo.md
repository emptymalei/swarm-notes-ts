---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Sustainability of TSFM Deployment and Pretraining: From Carbon Footprint Analysis to Mitigation via Pruning"
description: "This paper investigates the environmental sustainability of Time Series Foundation Models (TSFMs) by modeling their cumulative carbon footprint across a realistic industrial deployment lifecycle. Comparing the high initial pretraining cost of models like Chronos-2 against the recurring training costs of supervised models, the authors identify specific scenarios (large-scale or high-frequency) where foundation models become the more sustainable choice. To further improve efficiency, they propose a gradient-free pruning method that removes redundant encoder blocks, achieving significant reductions in latency and emissions while maintaining competitive zero-shot performance across a 25-task benchmark."
resource: "https://arxiv.org/abs/2610.32859"
tags:
  - "time-series-forecasting"
  - "foundation-models"
  - "sustainability"
  - "deployment"
  - "zero-shot-learning"
  - "industrial-ai"
  - "forecasting"
  - "benchmark"
timestamp: "2026-10-26T04:25:52Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Cécile Luc"
  - literal: "Nathanaël Lemonnier"
  - literal: "Ievgen Redko"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32859"
paper_source: "arxiv"
architectures:
  - "transformer"
concepts:
  - name: "carbon-footprint-amortization-analysis"
    description: "A methodology for determining the point at which the initial high carbon cost of pretraining a foundation model is offset by the avoided costs of repeatedly training smaller, task-specific models."
datasets:
  []
open_questions:
  - name: "tsfm-pruning-cross-learning-preservation"
    description: "Research is required to determine if structured pruning—specifically the removal of entire encoder blocks—impairs the ability of foundation models to perform in-context learning. While zero-shot univariate performance may remain stable after pruning, the impact on 'cross-learning' modes, where the model learns from the relationships between different time series provided in the context, remains unexamined. Current evaluations often isolate pruning effects to univariate settings, leaving the preservation of inter-series information processing unverified."
  - name: "global-vs-foundation-carbon-comparison"
    description: "A matched lifecycle carbon comparison is required between foundation models and global or multitask supervised models. Current benchmarks frequently compare zero-shot foundation models (which share costs across all assets) against per-asset supervised models (which scale costs linearly with assets). This creates an unequal informational comparison that may misrepresent the relative sustainability of specialized architectures that could also leverage asset-sharing to reduce training overhead."
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:25:52Z"
created_at: "2026-10-26T04:25:52Z"
---

# Sustainability of TSFM Deployment and Pretraining: From Carbon Footprint Analysis to Mitigation via Pruning

**Authors**: Cécile Luc, Nathanaël Lemonnier, Ievgen Redko
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32859](https://arxiv.org/abs/2610.32859)

## Summary

This paper investigates the environmental sustainability of Time Series Foundation Models (TSFMs) by modeling their cumulative carbon footprint across a realistic industrial deployment lifecycle. Comparing the high initial pretraining cost of models like Chronos-2 against the recurring training costs of supervised models, the authors identify specific scenarios (large-scale or high-frequency) where foundation models become the more sustainable choice. To further improve efficiency, they propose a gradient-free pruning method that removes redundant encoder blocks, achieving significant reductions in latency and emissions while maintaining competitive zero-shot performance across a 25-task benchmark.

## Key Contributions

- Quantifies the break-even point for the carbon footprint of Time Series Foundation Models (TSFMs) compared to supervised models, showing that Chronos-2 amortizes its pretraining cost within months for large-scale deployments.
- Provides a sensitivity analysis on deployment frequency and scale, identifying that classical models remain more environmentally sustainable for smaller or infrequently queried industrial applications.
- Demonstrates that removing a single encoder block via a gradient-free pruning criterion yields a 6-9% reduction in FLOPs and CO2 emissions with negligible impact on zero-shot forecasting performance.

## Limitations

The analysis is focused on a specific model (Chronos-2) and the pruning strategy is relatively conservative (removing only one block); more aggressive or hardware-specific pruning might yield different trade-offs.

## Open Questions & Future Work

- [[tsfm-pruning-cross-learning-preservation]]
- [[global-vs-foundation-carbon-comparison]]

## Key Concepts

- [[carbon-footprint-amortization-analysis]]: A methodology for determining the point at which the initial high carbon cost of pretraining a foundation model is offset by the avoided costs of repeatedly training smaller, task-specific models.

## Archivist Review

I approved the concept of 'Carbon Footprint Amortization Analysis' as it provides a critical lifecycle perspective on the sustainability of TSFMs, which is increasingly relevant for industrial deployment. I also approved two open questions: one focusing on the impact of pruning on in-context learning (a key TSFM mechanism) and another addressing the fairness of carbon benchmarks when comparing foundation models to global supervised models. I rejected 'Gradient-Free Pruning' because it is a routine implementation detail rather than a unique conceptual contribution of this paper.

### Approved Concepts
- Carbon Footprint Amortization Analysis: It provides a framework for evaluating the sustainability of foundation models versus traditional task-specific models, accounting for the entire lifecycle rather than just training.

### Approved Open Questions
- Pruning Impacts on Cross-Series Learning: In-context learning is a defining feature of modern foundation models; verifying its preservation is essential to ensure that compressed models remain functional for multivariate or multi-series forecasting tasks where inter-series dependencies are critical.
- Global Supervised Model Carbon Lifecycle: Establishing a fair comparison between foundation models and global supervised models is vital for industrial decision-making regarding the most sustainable architecture for large-scale deployments.

### Rejected Candidates
- [concept] Gradient-Free Pruning (`gradient-free-pruning`) - not_novel: Gradient-free pruning is a standard technique in model compression and not novel or specific enough to time-series foundation models to warrant a standalone vault note in this context.

## Links

- [Abstract](https://arxiv.org/abs/2610.32859)
- [PDF](https://arxiv.org/pdf/2610.32859)

