---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Automatic adjoints from a differentiable general circulation model enable global 4D-Var assimilation"
description: "The paper introduces PlaSTiC, a physics-based general circulation model implemented in PyTorch that is differentiable end to end, combining a spectral dynamical core with surface-flux, turbulence, radiation, convection, land and ocean components. Its adjoint model is generated automatically via reverse-mode automatic differentiation rather than hand-coded, removing the need to re-derive the adjoint whenever dynamics or physics change. In a six-month global observing-system simulation experiment, PlaSTiC 4D-Var reduced analysis RMSE by 9.1-15.2% versus 4D-LETKF and 2.9-55.1% versus 3D-FGAT for key atmospheric variables. The method also reconstructs high-impact weather systems more faithfully and yields lower forecast biases at every lead time than both baselines."
resource: "https://arxiv.org/abs/2612.18269"
tags:
  - "weather-forecasting"
  - "data-assimilation"
  - "differentiable-programming"
  - "physics-informed-ml"
  - "numerical-weather-prediction"
  - "simulation"
  - "earth-system-modeling"
  - "forecasting"
timestamp: "2026-12-14T04:22:38Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Sencan Sun"
  - literal: "Hongkai Guo"
  - literal: "Wenhao Dong"
  - literal: "Yanluan Lin"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18269"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "gradient-instability-stiff-parametrizations"
    description: "Differentiating stiff boundary-layer and convective parametrizations amplifies adjoint gradients over a single assimilation window and can stall minimization. Current remedies are scheme-specific, such as freezing exchange coefficients and bounding a convective-closure derivative. A general, principled method for diagnosing and regularizing unstable derivative pathways across arbitrary physics schemes, without altering the nonlinear trajectory, remains an open problem for differentiable GCMs."
  - name: "differentiable-radiance-assimilation-weak-constraint"
    description: "Extending automatically differentiated 4D-Var from synthetic conventional observations to real-world assimilation requires differentiable radiative-transfer operators for satellite radiances, weak-constraint control of model error, richer cloud microphysics, and a dynamic ocean. How these components interact with reverse-mode AD in a single codebase, and whether the resulting adjoints remain stable and accurate, is not yet established."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:22:38Z"
created_at: "2026-12-14T04:22:38Z"
---

# Automatic adjoints from a differentiable general circulation model enable global 4D-Var assimilation

**Authors**: Sencan Sun, Hongkai Guo, Wenhao Dong, Yanluan Lin
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18269](https://arxiv.org/abs/2612.18269)

## Summary

The paper introduces PlaSTiC, a physics-based general circulation model implemented in PyTorch that is differentiable end to end, combining a spectral dynamical core with surface-flux, turbulence, radiation, convection, land and ocean components. Its adjoint model is generated automatically via reverse-mode automatic differentiation rather than hand-coded, removing the need to re-derive the adjoint whenever dynamics or physics change. In a six-month global observing-system simulation experiment, PlaSTiC 4D-Var reduced analysis RMSE by 9.1-15.2% versus 4D-LETKF and 2.9-55.1% versus 3D-FGAT for key atmospheric variables. The method also reconstructs high-impact weather systems more faithfully and yields lower forecast biases at every lead time than both baselines.

## Key Contributions

- A fully differentiable PyTorch general circulation model (PlaSTiC) with automatically generated adjoints via reverse-mode differentiation, replacing hand-coded adjoint models for 4D-Var.
- Global 4D-Var assimilation in a six-month OSSE achieving 9.1-15.2% RMSE reduction over 4D-LETKF and 2.9-55.1% over 3D-FGAT for key atmospheric variables.
- Improved reconstruction of diverse high-impact weather systems relative to 4D-LETKF and 3D-FGAT.
- Single-observation experiments showing flow-dependent, dynamically coherent analysis increments.
- Forecasts initialized from PlaSTiC 4D-Var analyses show lower biases than both baselines at every lead time.

## Open Questions & Future Work

- [[gradient-instability-stiff-parametrizations]]
- [[differentiable-radiance-assimilation-weak-constraint]]

## Archivist Review

The approval standard was strict: concepts were rejected because the candidate list was empty, so no standalone mechanism qualified for a permanent note. Both open questions were approved because they expose substantial unresolved bottlenecks (gradient instability in stiff parametrizations and differentiable radiances with model-error control) that extend beyond this single paper and relate to cross-paper data assimilation and differentiable modeling themes. No datasets were supplied as candidates, so none were approved.

### Approved Open Questions
- Taming gradient instability in stiff physics: Gradient stability determines whether reverse-mode AD can replace hand-coded adjoints in full physics-based models, and the regularizations needed so far are tailored to individual schemes.
- Differentiable radiances and model-error control: These capabilities are the stated prerequisites for moving from idealized OSSEs to operational or reanalysis-grade assimilation with automatically generated adjoints.

## Links

- [Abstract](https://arxiv.org/abs/2612.18269)
- [PDF](https://arxiv.org/pdf/2612.18269)

