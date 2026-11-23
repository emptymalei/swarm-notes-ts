---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "A Sparsity Analysis of Traffic Forecasting Architectures: How Much Missing Data is Too Much?"
description: "This paper benchmarks multivariate traffic forecasting architectures, including graph neural networks, attention-based Transformers, and selective state-space models, under varying levels of sensor data loss at inference time, ranging from zero to complete sensor failure. Evaluation uses two widely used multi-channel traffic benchmarks with normalized metrics and a defined usability threshold to flag when predictions become unreliable. The results reveal a trade-off between baseline accuracy and robustness: the most accurate full-data models often degrade most sharply as sparsity increases, while less accurate models remain more stable. The authors conclude that model selection should account for expected sensor network reliability rather than peak accuracy alone, and provide a practical framework for assessing robustness."
resource: "https://arxiv.org/abs/2611.26847"
tags:
  - "traffic-forecasting"
  - "missing-data"
  - "robustness"
  - "reliability"
  - "model-selection"
  - "graph-neural-networks"
  - "transformers"
  - "state-space-models"
  - "multivariate-forecasting"
  - "evaluation-benchmark"
timestamp: "2026-11-23T04:22:05Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Mohamed Hamad"
  - literal: "Bilal Mutahir"
  - literal: "Mohamed Mabrok"
  - literal: "Nizar Zorba"
  - literal: "Hamid Saeedi"
  - literal: "Halim Yanikomeroglu"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26847"
paper_source: "arxiv"
architectures:
  - "Graph Neural Network"
  - "Transformer"
  - "State Space Model"
concepts:
  []
datasets:
  []
open_questions:
  - name: "correlated-sensor-failure-robustness"
    description: "It remains open how forecasting models behave under spatially or temporally correlated sensor failures and under alternative missing-input representations such as last-observation carry-forward and mean fill, since evaluations so far have used uniform random masking with zero fill."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:22:05Z"
created_at: "2026-11-23T04:22:05Z"
---

# A Sparsity Analysis of Traffic Forecasting Architectures: How Much Missing Data is Too Much?

**Authors**: Mohamed Hamad, Bilal Mutahir, Mohamed Mabrok, Nizar Zorba, Hamid Saeedi, Halim Yanikomeroglu
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26847](https://arxiv.org/abs/2611.26847)

## Summary

This paper benchmarks multivariate traffic forecasting architectures, including graph neural networks, attention-based Transformers, and selective state-space models, under varying levels of sensor data loss at inference time, ranging from zero to complete sensor failure. Evaluation uses two widely used multi-channel traffic benchmarks with normalized metrics and a defined usability threshold to flag when predictions become unreliable. The results reveal a trade-off between baseline accuracy and robustness: the most accurate full-data models often degrade most sharply as sparsity increases, while less accurate models remain more stable. The authors conclude that model selection should account for expected sensor network reliability rather than peak accuracy alone, and provide a practical framework for assessing robustness.

## Key Contributions

- Systematic sparsity analysis of GNN, Transformer, and selective state-space traffic forecasters across zero-to-complete sensor loss at inference time
- Normalized metrics and a usability threshold that identify when traffic predictions become unreliable under missing data
- Empirical finding that the highest-accuracy full-data models tend to degrade most sharply under sparse inputs, implying accuracy alone is an insufficient selection criterion

## Open Questions & Future Work

- [[correlated-sensor-failure-robustness]]

## Archivist Review

No concept candidates were provided, so none were approved and no datasets were named in the analysis. The standard applied was to approve only open questions that expose a structured, unresolved robustness bottleneck (here, correlated sensor outages and input representations under missingness) that extends beyond this single benchmark. A generic suggestion to add masking during training was rejected as a routine technique rather than a distinct unresolved mechanism.

### Approved Open Questions
- Robustness to Correlated Sensor Failures: Uniform random masking may not capture the outage topologies of real deployments, so model rankings and breakdown points derived from it may not transfer to structured failure scenarios.

### Rejected Candidates
- [open_question] Sparsity-Aware Training for Traffic Forecasting (`sparsity-aware-training-traffic-forecasting`) - generic: Training with random masking to improve robustness is a familiar technique and the question reads as boilerplate future work rather than a distinct unresolved mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2611.26847)
- [PDF](https://arxiv.org/pdf/2611.26847)

