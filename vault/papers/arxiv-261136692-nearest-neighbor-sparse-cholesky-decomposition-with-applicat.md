---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Nearest-Neighbor Sparse Cholesky Decomposition with Applications to High-Dimensional Spatio-Temporal Filtering"
description: "High-dimensional spatio-temporal state-space filtering requires repeated posterior covariance operations that are infeasible for exact Kalman filters on fine grids. The authors propose a three-stage sparse Cholesky decomposition: a forward-KL-optimal Vecchia factor approximates the prior precision, incomplete Cholesky factorizes the sparse posterior precision, and a sparse approximate inverse yields a sparse posterior covariance factor. This construction decouples into small closed-form least-squares problems, controls reverse KL divergence, and produces forecast covariances and samples at quasilinear cost without global solves. Conditioning sets independent of domain partitions avoid the boundary artifacts of hierarchical Vecchia filters, and non-Gaussian observations are handled via a Laplace approximation. On simulated Gaussian, logistic, Poisson, and gamma data the filter is near-exact, with log-score loss 8 to 28 times smaller than hierarchical Vecchia and 100 to 350 times smaller than low-rank filters; on satellite water vapor over 61,009 cells its prediction error is 0.1 percent above the exact filter versus 4.5 percent for hierarchical Vecchia and 159 percent for low-rank."
resource: "https://arxiv.org/abs/2611.36692"
tags:
  - "spatio-temporal-modeling"
  - "state-space-models"
  - "gaussian-processes"
  - "high-dimensional-data"
  - "bayesian-inference"
  - "sparse-data-modeling"
  - "uncertainty-quantification"
timestamp: "2026-11-30T04:16:42Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Pratik Nag"
  - literal: "Matthias Katzfuss"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36692"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "nearest-neighbor-sparse-cholesky-decomposition"
    description: "A three-stage Vecchia-based factorization that turns conditional sparsity of a prior precision into generative sparsity of a posterior covariance factor for scalable spatio-temporal filtering."
datasets:
  []
open_questions:
  - name: "incomplete-cholesky-accuracy-guarantee"
    description: "Establishing theoretical error bounds for incomplete Cholesky (IC0) applied to nearest-neighbor Vecchia posterior precision matrices, including its dependence on the sparsity pattern, noise precisions, and covariance structure, remains unresolved. Bounds on the resulting covariance-factor error would be needed to certify the approximation without comparing against exact computations."
  - name: "sparse-covariance-filtering-nonlinear-dynamics"
    description: "Extending sparse generative covariance factorizations to nonlinear state-space evolution without relying on ensembles, for example via linearization or nonlinear generative maps, is an open problem. Current approaches apply extended Kalman linearization, which may lose the accuracy and closed-form structure of the linear filter."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:16:42Z"
created_at: "2026-11-30T04:16:42Z"
---

# Nearest-Neighbor Sparse Cholesky Decomposition with Applications to High-Dimensional Spatio-Temporal Filtering

**Authors**: Pratik Nag, Matthias Katzfuss
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36692](https://arxiv.org/abs/2611.36692)

## Summary

High-dimensional spatio-temporal state-space filtering requires repeated posterior covariance operations that are infeasible for exact Kalman filters on fine grids. The authors propose a three-stage sparse Cholesky decomposition: a forward-KL-optimal Vecchia factor approximates the prior precision, incomplete Cholesky factorizes the sparse posterior precision, and a sparse approximate inverse yields a sparse posterior covariance factor. This construction decouples into small closed-form least-squares problems, controls reverse KL divergence, and produces forecast covariances and samples at quasilinear cost without global solves. Conditioning sets independent of domain partitions avoid the boundary artifacts of hierarchical Vecchia filters, and non-Gaussian observations are handled via a Laplace approximation. On simulated Gaussian, logistic, Poisson, and gamma data the filter is near-exact, with log-score loss 8 to 28 times smaller than hierarchical Vecchia and 100 to 350 times smaller than low-rank filters; on satellite water vapor over 61,009 cells its prediction error is 0.1 percent above the exact filter versus 4.5 percent for hierarchical Vecchia and 159 percent for low-rank.

## Key Contributions

- Three-stage sparse Cholesky factorization that converts conditional (Vecchia) sparsity into generative sparsity for posterior covariance factors in spatio-temporal filtering
- Partition-free nearest-neighbor conditioning sets that avoid the boundary artifacts of hierarchical Vecchia filters
- Log-score loss 8 to 28 times smaller than hierarchical Vecchia and 100 to 350 times smaller than low-rank filters across Gaussian, logistic, Poisson, and gamma simulations
- On satellite water vapor over 61,009 cells, prediction error is 0.1 percent above the exact filter versus 4.5 percent for hierarchical Vecchia and 159 percent for low-rank
- Non-Gaussian observations handled via Laplace approximation at comparable computational cost

## Open Questions & Future Work

- [[incomplete-cholesky-accuracy-guarantee]]
- [[sparse-covariance-filtering-nonlinear-dynamics]]

## Key Concepts

- [[nearest-neighbor-sparse-cholesky-decomposition]]: A three-stage Vecchia-based factorization that turns conditional sparsity of a prior precision into generative sparsity of a posterior covariance factor for scalable spatio-temporal filtering.

## Archivist Review

I applied a strict standard: a concept must be the paper's central reusable mechanism, and open questions must expose substantial unresolved bottlenecks beyond this paper. The Vecchia-based sparse factorization qualifies as the core contribution, while the two open questions address genuine gaps in certification of incomplete Cholesky and nonlinear sparse covariance filtering. The satellite water vapor grid and simulated likelihood families are paper-specific evaluation settings and were not approved as standalone datasets, and the remaining concepts were rejected as subcomponents or generic terms.

### Approved Concepts
- Nearest-Neighbor Sparse Cholesky Decomposition: This is the central mechanism of the paper, converting Vecchia sparsity into sparse posterior covariance factors that yield forecast covariances and samples without global solves.

### Approved Open Questions
- Accuracy Guarantees for Incomplete Cholesky: Such a bound would turn an empirically accurate but unproven factorization step into a certified component of scalable sparse Cholesky filters.
- Sparse Covariance Filtering for Nonlinear Dynamics: Many spatio-temporal geophysical and remote-sensing dynamics are nonlinear, and closed-form sparse covariance propagation would avoid the cost and sampling error of ensemble methods.

## Links

- [Abstract](https://arxiv.org/abs/2611.36692)
- [PDF](https://arxiv.org/pdf/2611.36692)

