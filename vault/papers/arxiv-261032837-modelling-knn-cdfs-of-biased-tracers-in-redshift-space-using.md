---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Modelling kNN-CDFs of biased tracers in redshift space using hybrid Lagrangian bias expansion"
description: "This paper introduces a framework for modeling the k-nearest neighbor cumulative distribution functions (kNN-CDFs) of biased tracers in redshift space, utilizing a hybrid Lagrangian bias expansion. By validating the model against the Quijote simulation suite for luminous red galaxy (LRG) samples, the authors demonstrate that kNN-CDFs provide consistent cosmological information with the galaxy power spectrum while significantly enhancing parameter constraints. Fisher forecasts indicate that the synergy between these statistics can improve constraints on σ8 and Ωm by factors of up to 4.2 and 1.7, respectively, highlighting the potential for higher-order statistics in future Large-Scale Structure (LSS) analyses."
resource: "https://arxiv.org/abs/2610.32837"
tags:
  - "cosmology"
  - "clustering"
  - "statistical-modeling"
  - "fisher-forecast"
  - "simulation-based-inference"
  - "large-scale-structure"
  - "statistical-inference"
timestamp: "2026-10-26T04:26:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Eishica Chand"
  - literal: "Arka Banerjee"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32837"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "knn-cdf-statistics"
    description: "A higher-order statistical tool that uses the cumulative distribution functions of distances to k-nearest neighbors to characterize the clustering and non-Gaussianity of point processes."
datasets:
  - name: "Quijote simulations"
    description: "A large-scale suite of N-body simulations used for quantifying the information content of cosmological observables and training machine learning algorithms in Large-Scale Structure studies."
open_questions:
  - name: "anisotropic-knn-cdf-formalism"
    description: "Redshift-space distortions create significant anisotropy in galaxy distributions due to peculiar velocities. Current kNN-CDF formalisms lack a rigorous framework to incorporate angular dependence, which is necessary to extract growth-rate information and improve constraints from spectroscopic surveys."
  - name: "redshift-space-cross-clustering-bottlenecks"
    description: "While the galaxy auto-power spectrum and higher-order statistics like kNN-CDFs can be modeled down to small scales, the galaxy-matter cross-power spectrum often shows early divergence from theoretical predictions (around k ~ 0.25 h/Mpc). It remains unclear if this failure stems from the damping descriptions of Finger-of-God effects or fundamental limitations in the advection of bias operators within the Lagrangian framework."
skill: "GeneralMLSkill"
processed_at: "2026-10-26T04:26:30Z"
created_at: "2026-10-26T04:26:30Z"
---

# Modelling kNN-CDFs of biased tracers in redshift space using hybrid Lagrangian bias expansion

**Authors**: Eishica Chand, Arka Banerjee
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32837](https://arxiv.org/abs/2610.32837)

## Summary

This paper introduces a framework for modeling the k-nearest neighbor cumulative distribution functions (kNN-CDFs) of biased tracers in redshift space, utilizing a hybrid Lagrangian bias expansion. By validating the model against the Quijote simulation suite for luminous red galaxy (LRG) samples, the authors demonstrate that kNN-CDFs provide consistent cosmological information with the galaxy power spectrum while significantly enhancing parameter constraints. Fisher forecasts indicate that the synergy between these statistics can improve constraints on σ8 and Ωm by factors of up to 4.2 and 1.7, respectively, highlighting the potential for higher-order statistics in future Large-Scale Structure (LSS) analyses.

## Key Contributions

- Developed a modeling pipeline for kNN-CDFs in redshift space using hybrid Lagrangian bias expansion for biased tracers.
- Demonstrated that kNN-CDFs can be accurately modeled down to scales of 10 Mpc/h for LRG-like galaxy samples.
- Showed that combining kNN-CDFs with the galaxy power spectrum P(k) significantly tightens cosmological parameter constraints, improving σ8 by a factor of 3.5.
- Validated the consistency of model parameters across both two-point (P(k)) and higher-order (kNN-CDF) statistics.

## Limitations

The minimum reliable scale of the model increases with higher nearest-neighbour orders, and performance depends on the specific tracer type.

## Open Questions & Future Work

- [[anisotropic-knn-cdf-formalism]]
- [[redshift-space-cross-clustering-bottlenecks]]

## Key Concepts

- [[knn-cdf-statistics]]: A higher-order statistical tool that uses the cumulative distribution functions of distances to k-nearest neighbors to characterize the clustering and non-Gaussianity of point processes.

## Archivist Review

Approved the kNN-CDF statistic as a high-impact summary statistic for Large-Scale Structure analysis. Selected open questions that address fundamental mathematical extensions (anisotropy) and theoretical modeling failures (cross-clustering) in cosmology. Approved the Quijote simulations as a standard, recurring dataset in this field. Rejected the hybrid bias framework as it is a well-known existing method used here as a tool.

### Approved Concepts
- kNN-CDF Summary Statistics: kNN-CDFs offer a computationally efficient alternative to N-point correlation functions for capturing non-Gaussian clustering information and all-order statistics in large-scale structure data.

### Approved Open Questions
- Anisotropic kNN-CDF Formalism: Anisotropic modeling is required to fully exploit the signal from redshift-space distortions, which are a primary probe of gravity on cosmological scales.
- Redshift-Space Cross-Clustering Bottlenecks: Resolving these modeling discrepancies is vital for "3x2pt" joint analyses that combine galaxy clustering and weak lensing.

### Rejected Candidates
- [concept] Hybrid Lagrangian Bias Expansion (`hybrid-lagrangian-bias-expansion`) - not_novel: This is an established theoretical framework in cosmology rather than a novel contribution of this specific paper; the paper utilizes it as a modeling tool for its primary contribution (kNN-CDFs).
- [open_question] Higher-Order Bias for kNN-CDFs (`higher-order-bias-knn-cdfs`) - paper_local: This question is essentially a request for incremental model refinement (adding cubic terms) rather than a fundamental unresolved research bottleneck.

## Datasets

- [[Quijote simulations]]

## Links

- [Abstract](https://arxiv.org/abs/2610.32837)
- [PDF](https://arxiv.org/pdf/2610.32837)

