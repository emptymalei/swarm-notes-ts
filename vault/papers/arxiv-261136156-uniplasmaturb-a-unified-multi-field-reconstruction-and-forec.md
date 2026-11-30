---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "UniPlasmaTurb: A Unified Multi-Field Reconstruction and Forecasting Framework for Tokamak Edge Plasma Turbulence"
description: "The paper addresses tokamak edge turbulence observations that suffer from limited resolution, sparse sampling, and missing physical fields. It builds a coupled four-field model of pressure, density, vorticity, and effective potential with background-gradient driving and scrape-off-layer losses to generate simulated plasma trajectories. The proposed UniPlasmaTurb framework uses observation histories, masks, and task indicators in a shared network with output projections that preserve reconstruction measurements, and region-balanced supervision that emphasizes strong positive density fluctuations. Predicted four-field states are fed back autoregressively, and the model achieves lower reconstruction error than baselines and higher strong-density-structure recall at all evaluated forecasting horizons. The authors argue that field error and localized structure recall must be evaluated together since their rankings can differ."
resource: "https://arxiv.org/abs/2611.36156"
tags:
  - "plasma-physics"
  - "tokamak"
  - "spatiotemporal-forecasting"
  - "physics-informed-ml"
  - "multi-task-learning"
  - "physical-simulation"
  - "missing-data"
timestamp: "2026-11-30T04:19:40Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Xinxu Du"
  - literal: "Xiao Wang"
  - literal: "Xiang Gao"
  - literal: "Qingquan Yang"
  - literal: "Yaowei Wang"
  - literal: "Yonghong Tian"
  - literal: "Jin Tang"
  - literal: "Guosheng Xu"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36156"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "measurement-uncertainty-in-consistency-projection"
    description: "Open question of how to adapt hard observation-consistent output projections, such as right-inverse corrections for downsampling or copy-through for observed entries, when measurements carry noise, calibration error, or systematic uncertainty. Such adaptation would require a principled way to weight or soften the projection."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:19:40Z"
created_at: "2026-11-30T04:19:40Z"
---

# UniPlasmaTurb: A Unified Multi-Field Reconstruction and Forecasting Framework for Tokamak Edge Plasma Turbulence

**Authors**: Xinxu Du, Xiao Wang, Xiang Gao, Qingquan Yang, Yaowei Wang, Yonghong Tian, Jin Tang, Guosheng Xu
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36156](https://arxiv.org/abs/2611.36156)

## Summary

The paper addresses tokamak edge turbulence observations that suffer from limited resolution, sparse sampling, and missing physical fields. It builds a coupled four-field model of pressure, density, vorticity, and effective potential with background-gradient driving and scrape-off-layer losses to generate simulated plasma trajectories. The proposed UniPlasmaTurb framework uses observation histories, masks, and task indicators in a shared network with output projections that preserve reconstruction measurements, and region-balanced supervision that emphasizes strong positive density fluctuations. Predicted four-field states are fed back autoregressively, and the model achieves lower reconstruction error than baselines and higher strong-density-structure recall at all evaluated forecasting horizons. The authors argue that field error and localized structure recall must be evaluated together since their rankings can differ.

## Key Contributions

- Unified framework (UniPlasmaTurb) jointly performing super-resolution, field completion, and autoregressive forecasting of tokamak edge turbulence from masked, multi-field observations.
- Region-balanced supervision that improves recall of strong positive density structures while suppressing spurious background responses, reported across all evaluated forecasting horizons.
- Coupled four-field simulation model (pressure, density, vorticity, effective potential) with background-gradient driving and scrape-off-layer losses used to generate plasma trajectories.
- Output projections that preserve reconstruction measurements, and evidence that field-error and strong-structure-recall rankings differ, motivating joint evaluation.

## Open Questions & Future Work

- [[measurement-uncertainty-in-consistency-projection]]

## Archivist Review

No concept candidates were supplied, so none were approved. The open question on noisy-measurement consistency was approved because it names a reusable bottleneck in hard projections for inverse problems that extends beyond this plasma paper. The long-horizon structure decay question and the self-generated simulation dataset were rejected as near-duplicates of existing long-horizon drift questions or as paper-local simulation artifacts.

### Approved Open Questions
- Exact measurement consistency under noisy observations: Exact projection is a central design choice that guarantees measurement preservation on simulated data, but its validity for experimental diagnostics is unresolved and affects transfer from simulation to real devices.

### Rejected Candidates
- [open_question] Long-horizon forecasting of strong structures (`long-horizon-structure-forecasting-decay`) - duplicate_existing: It restates the existing autoregressive error-accumulation and long-horizon drift questions in the vault, with only a narrower focus on structure recall.
- [dataset] uniplasmaturb-simulated-plasma-trajectories (`uniplasmaturb-simulated-plasma-trajectories`) - paper_local: It is a self-generated simulation dataset from the authors' own four-field model rather than a specific, established reusable benchmark.

## Links

- [Abstract](https://arxiv.org/abs/2611.36156)
- [PDF](https://arxiv.org/pdf/2611.36156)

