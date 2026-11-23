---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Graph Signal Generation via Graph-Aware Diffusion Models"
description: "Graph signals, such as traffic flow at road sensors or user purchases of related products, are often partially observed, and learning their distribution enables imputation and forecasting. The authors introduce graph-aware diffusion (GAD), whose forward process is heat diffusion on the graph driven by Gaussian noise, so that in the graph Fourier basis each frequency undergoes a scalar Gaussian channel with graph-dependent attenuation. They propose Mode-Adaptive SNR Scheduling (MASS), which assigns each graph frequency its own diffusion rate to equalize SNR across frequencies, and show that for graph-stationary signals this equalizes the normalized error of the optimal linear denoiser. Theoretically, reverse-SDE stiffness is bounded logarithmically in the shifted Laplacian's condition number for MASS versus linearly for shared rates. Empirically, GAD with MASS improves recommendation accuracy by 5-19%, reduces traffic-imputation RMSE by up to 7.8% with half the reverse steps, and improves forecasting with only 3 reverse steps."
resource: "https://arxiv.org/abs/2611.27826"
tags:
  - "diffusion-models"
  - "graph-neural-networks"
  - "graph-signals"
  - "imputation"
  - "forecasting"
  - "generative-models"
timestamp: "2026-11-23T04:16:48Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Vimal K B"
  - literal: "Sergio Rozada"
  - literal: "Antonio G. Marques"
  - literal: "Elvin Isufi"
  - literal: "Hadi J. Rad"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27826"
paper_source: "arxiv"
architectures:
  - "diffusion-models"
concepts:
  - name: "graph-aware-diffusion"
    description: "A diffusion model whose forward noising process is heat diffusion on a graph, so noise attenuates differently across graph frequencies."
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:16:48Z"
created_at: "2026-11-23T04:16:48Z"
---

# Graph Signal Generation via Graph-Aware Diffusion Models

**Authors**: Vimal K B, Sergio Rozada, Antonio G. Marques, Elvin Isufi, Hadi J. Rad
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27826](https://arxiv.org/abs/2611.27826)

## Summary

Graph signals, such as traffic flow at road sensors or user purchases of related products, are often partially observed, and learning their distribution enables imputation and forecasting. The authors introduce graph-aware diffusion (GAD), whose forward process is heat diffusion on the graph driven by Gaussian noise, so that in the graph Fourier basis each frequency undergoes a scalar Gaussian channel with graph-dependent attenuation. They propose Mode-Adaptive SNR Scheduling (MASS), which assigns each graph frequency its own diffusion rate to equalize SNR across frequencies, and show that for graph-stationary signals this equalizes the normalized error of the optimal linear denoiser. Theoretically, reverse-SDE stiffness is bounded logarithmically in the shifted Laplacian's condition number for MASS versus linearly for shared rates. Empirically, GAD with MASS improves recommendation accuracy by 5-19%, reduces traffic-imputation RMSE by up to 7.8% with half the reverse steps, and improves forecasting with only 3 reverse steps.

## Key Contributions

- Graph-aware diffusion (GAD) whose forward process is heat diffusion on the graph, yielding per-frequency scalar Gaussian channels in the graph Fourier basis.
- Mode-Adaptive SNR Scheduling (MASS), assigning each graph frequency its own diffusion rate to keep SNR equal across modes.
- Theoretical result that MASS gives logarithmic reverse-SDE stiffness bounds in the shifted Laplacian condition number versus linear bounds for shared rates.
- MASS equalizes normalized optimal linear denoiser error across frequencies for graph-stationary signals.
- Improves recommendation accuracy by 5-19% and reduces traffic-imputation RMSE by up to 7.8% with half as many reverse steps.

## Key Concepts

- [[graph-aware-diffusion]]: A diffusion model whose forward noising process is heat diffusion on a graph, so noise attenuates differently across graph frequencies.

## Archivist Review

Approved only the central reusable mechanism, graph-aware diffusion, since it introduces a graph-dependent forward process that future graph-signal imputation and forecasting work would likely reuse. The MASS scheduler is a component of this mechanism and was folded into it rather than approved separately. Both open questions were rejected as extensions of the paper's own next steps rather than substantial unresolved bottlenecks, and no datasets were named as central. Existing vault concepts and open questions were checked for near-duplicates before approval.

### Approved Concepts
- Graph-Aware Diffusion: The paper's core novelty replaces graph-independent forward noise with graph-dependent heat diffusion.

### Rejected Candidates
- [concept] Mode-Adaptive SNR Scheduling (MASS) (`mode-adaptive-snr-scheduling`) - subcomponent_of_broader_mechanism: MASS is the per-frequency scheduling component of graph-aware diffusion and is not independently proposed as a standalone mechanism.
- [open_question] Time-Varying Spectral Power in Graph Diffusion (`time-varying-spectral-power-diffusion`) - low_impact: It is a paper-specific extension of the method to horizon-dependent clean powers, not a substantial bottleneck that remains useful beyond this paper.
- [open_question] Scalable Spectral Graph Diffusion Models (`scalable-spectral-graph-diffusion`) - not_reusable: Avoiding eigendecomposition is a routine scalability next step for this method and does not expose a distinct unresolved mechanism warranting a standalone note.

## Links

- [Abstract](https://arxiv.org/abs/2611.27826)
- [PDF](https://arxiv.org/pdf/2611.27826)

