---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Prospects of Detecting Cosmological Domain Walls in the Cosmic Microwave Background"
description: "This paper investigates the detection of dark, gravitationally interacting domain walls through their imprint on the Cosmic Microwave Background (CMB). The authors analytically derive the photon deflection field produced by planar walls, revealing distinct non-Gaussian signatures that are anisotropic and localized. To evaluate detection prospects, they implement Simulation-Based Inference (SBI) using Neural Posterior Estimators (NPE) and Neural Ratio Estimators (NRE), comparing them against traditional wavelet/curvelet decompositions. Results indicate that neural estimators effectively utilize full map morphology to reach the fundamental noise floor of experiments like the South Pole Telescope, significantly outperforming standard statistical methods."
resource: "https://arxiv.org/abs/2610.31761"
tags:
  - "cosmology"
  - "astrophysics"
  - "simulation-based-inference"
  - "parameter-inference"
  - "non-gaussianity"
  - "wavelet-analysis"
  - "statistical-inference"
  - "bayesian-inference"
  - "simulation"
timestamp: "2026-10-26T04:40:48Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Berkin Gürbüz"
  - literal: "Robert Brandenberger"
  - literal: "Yitian Sun"
issued:
  date-parts:
    - [2026, 10, 22]

# Domain-specific custom fields
paper_id: "2610.31761"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "domain-wall-isw-modeling"
    description: "While the gravitational lensing of photons by domain wall networks is characterized for walls aligned with the line of sight, the ISW contribution—resulting from the time-varying gravitational potential as photons traverse the wall—remains a neglected component in current simulation-based inference models. Since the ISW effect is expected to dominate the signal for walls oriented face-on to the observer, a complete treatment of the time-dependent gravitational potential is required to characterize domain wall signatures across all inclinations."
  - name: "domain-wall-21cm-signatures"
    description: "These density perturbations are hypothesized to leave unique imprints on the redshifted 21 cm brightness temperature of neutral hydrogen. Quantifying these 21 cm signatures would provide an observational window into domain wall networks during the epoch of reionization and the cosmic dawn, serving as a complementary probe to cosmic microwave background lensing."
skill: "GeneralMLSkill"
processed_at: "2026-10-26T04:40:48Z"
created_at: "2026-10-26T04:40:48Z"
---

# Prospects of Detecting Cosmological Domain Walls in the Cosmic Microwave Background

**Authors**: Berkin Gürbüz, Robert Brandenberger, Yitian Sun
**Date**: 2026-10-22
**Paper ID**: [arxiv:2610.31761](https://arxiv.org/abs/2610.31761)

## Summary

This paper investigates the detection of dark, gravitationally interacting domain walls through their imprint on the Cosmic Microwave Background (CMB). The authors analytically derive the photon deflection field produced by planar walls, revealing distinct non-Gaussian signatures that are anisotropic and localized. To evaluate detection prospects, they implement Simulation-Based Inference (SBI) using Neural Posterior Estimators (NPE) and Neural Ratio Estimators (NRE), comparing them against traditional wavelet/curvelet decompositions. Results indicate that neural estimators effectively utilize full map morphology to reach the fundamental noise floor of experiments like the South Pole Telescope, significantly outperforming standard statistical methods.

## Key Contributions

- Derived an analytical photon deflection field for planar domain walls aligned or inclined to the line of sight, accounting for relativistic matter repulsion.
- Identified a characteristic non-Gaussian 'two-peak' signature in CMB temperature maps that traditional two-point statistics fail to capture.
- Developed a Simulation-Based Inference (SBI) pipeline using Neural Posterior Estimation (NPE) and Neural Ratio Estimation (NRE) for parameter recovery of domain wall energy scales and redshifts.
- Demonstrated that NRE achieves 1.3-1.9x higher sensitivity in energy scale detection compared to traditional wavelet-based matched filters, reaching the instrumental noise floor.

## Limitations

The study assumes idealized planar domain walls and does not yet account for the complex dynamics of a scaling network of walls or the impact of foreground contamination on neural estimators.

## Open Questions & Future Work

- [[domain-wall-isw-modeling]]
- [[domain-wall-21cm-signatures]]

## Archivist Review

Approved open questions related to domain-specific modeling gaps (ISW and 21cm signatures) that represent the critical next steps for the application of simulation-based inference in topological defect detection. Rejected concepts that describe standard ML tools (NPE/NRE) or pure physical phenomena as they do not meet the criteria for reusable ML methodological artifacts.

### Approved Open Questions
- Domain Wall ISW Effect Modeling: Lensing-based detection vanishes for face-on walls; incorporating ISW effects is necessary for a robust, orientation-agnostic detection framework for topological defects.
- Domain Wall 21cm Signatures: Observing domain walls in 21 cm data would offer independent verification of topological defects and potentially explore a higher redshift range than CMB lensing.

### Rejected Candidates
- [concept] Neural Posterior Estimation (NPE) (`neural-posterior-estimation`) - not_novel: NPE is an established method in simulation-based inference and is not a novel contribution of this paper.
- [concept] Neural Ratio Estimation (NRE) (`neural-ratio-estimation`) - not_novel: NRE is already a standard technique in likelihood-free inference; the paper applies it to a specific domain without structural innovation.
- [concept] Relativistic Repulsion Voids (`relativistic-repulsion-voids`) - other: This is a physical phenomenon in general relativity/cosmology rather than a machine learning technique or architecture.

## Links

- [Abstract](https://arxiv.org/abs/2610.31761)
- [PDF](https://arxiv.org/pdf/2610.31761)

