---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum"
description: "The paper addresses VNF resource demand forecasting in NFV environments, where prior work models each VNF as an isolated univariate series, treats metrics as independent channels, and assumes failure-free operation. CEFIRA is a modular model with three components: a residual module capturing intra-VNF metric correlations, a topology-aware gated message-passing module that propagates latent VNF states across the Service Function Chain graph while gating on a binary crash indicator, and a heterogeneous temporal forecasting module producing the final forecast. It is evaluated on a containerized SFC testbed with two topologies under non-shared and shared-VNF configurations. Reported results include an average R2 of up to 0.98 and up to 22% error reduction from crash-aware gating on high-crash-rate VNFs."
resource: "https://arxiv.org/abs/2611.36441"
tags:
  - "forecasting"
  - "multivariate-time-series"
  - "graph-neural-networks"
  - "ensemble-learning"
  - "time-series-forecasting"
  - "model-fitting"
  - "uncertainty-aware"
timestamp: "2026-11-30T04:18:37Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Milad Rafiee"
  - literal: "Andres Ocampo-Palacio"
  - literal: "Amir Taherkordi"
  - literal: "Ozgu Alay"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36441"
paper_source: "arxiv"
architectures:
  - "graph-neural-networks"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:18:37Z"
created_at: "2026-11-30T04:18:37Z"
---

# CEFIRA: Modular Correlation-Aware Ensemble for VNF Performance Forecasting in Computing Continuum

**Authors**: Milad Rafiee, Andres Ocampo-Palacio, Amir Taherkordi, Ozgu Alay
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36441](https://arxiv.org/abs/2611.36441)

## Summary

The paper addresses VNF resource demand forecasting in NFV environments, where prior work models each VNF as an isolated univariate series, treats metrics as independent channels, and assumes failure-free operation. CEFIRA is a modular model with three components: a residual module capturing intra-VNF metric correlations, a topology-aware gated message-passing module that propagates latent VNF states across the Service Function Chain graph while gating on a binary crash indicator, and a heterogeneous temporal forecasting module producing the final forecast. It is evaluated on a containerized SFC testbed with two topologies under non-shared and shared-VNF configurations. Reported results include an average R2 of up to 0.98 and up to 22% error reduction from crash-aware gating on high-crash-rate VNFs.

## Key Contributions

- CEFIRA jointly models intra-VNF metric correlations, inter-VNF topological dependencies, and heterogeneous temporal dynamics for VNF resource demand forecasting.
- A topology-aware gated message-passing module uses a binary crash indicator to suppress corrupted signals from crashing or recovering neighboring VNFs.
- Crash-aware gating yields up to 22% error reduction on high-crash-rate VNFs in a containerized SFC testbed.
- CEFIRA achieves an average R2 of up to 0.98 across two SFC topologies under non-shared and shared-VNF configurations.

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. The single open question, on end-to-end forecast-driven autoscaling validation, was rejected because it is close to the existing ems-benefit-under-uncertain-forecasts question and reads as routine future-work framing rather than a distinct unresolved bottleneck. The standard applied was to approve only substantial, reusable unresolved questions and to default to approving nothing when candidates are weak.

### Rejected Candidates
- [open_question] End-to-End Forecast-Driven Autoscaling Validation (`forecast-driven-autoscaling-end-to-end-validation`) - duplicate_existing: It overlaps the existing open question ems-benefit-under-uncertain-forecasts on whether forecast accuracy translates into better downstream decisions, and it reads largely as boilerplate future work to test at larger scale.

## Links

- [Abstract](https://arxiv.org/abs/2611.36441)
- [PDF](https://arxiv.org/pdf/2611.36441)

