---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Sound-Horizon-Agnostic Forecast for Constraints on $H_0$ and $Σm_ν$ from BAO, CMB Lensing, Supernovae and LSST-like Galaxy Lensing"
description: "This paper presents a sound-horizon-agnostic forecasting framework to constrain the Hubble constant ($H_0$) and the sum of neutrino masses ($Σm_ν$) using a multi-probe approach. By treating the sound horizon at baryon drag ($r_d$) as a free parameter, the authors decouple late-Universe geometry from early-Universe physics, providing a robust consistency test for the $Λ$CDM model. The study utilizes synthetic datasets from LSST-like galaxy lensing, Simons Observatory-like CMB lensing, and DESI BAO, demonstrating that high-precision $H_0$ constraints (0.7-1.5 km/s/Mpc) are possible even without $r_d$ calibration. However, validation tests reveal that the method's accuracy is sensitive to the underlying physics of the early Universe, particularly failing to provide unbiased results in Early Dark Energy scenarios."
resource: "https://arxiv.org/abs/2610.31660"
tags:
  - "astrophysics"
  - "cosmology"
  - "parameter-estimation"
  - "statistical-analysis"
  - "bayesian-inference"
  - "fisher-forecast"
  - "uncertainty-quantification"
  - "asymptotic-analysis"
timestamp: "2026-10-26T04:41:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Seyed Hamidreza Mirpoorian"
  - literal: "Helena García Escudero"
  - literal: "Levon Pogosian"
  - literal: "Amy Wayland"
  - literal: "David Alonso"
issued:
  date-parts:
    - [2026, 10, 22]

# Domain-specific custom fields
paper_id: "2610.31660"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "sound-horizon-agnostic-cosmology"
    description: "A cosmological inference framework that treats the sound horizon scale as a free nuisance parameter to derive H0 constraints independent of early-Universe calibration."
datasets:
  []
open_questions:
  - name: "agnostic-inference-ede-robustness"
    description: "Current agnostic frameworks typically assume a standard LCDM mapping between early-time physics and late-time matter clustering and lensing observables. This fails to produce unbiased results for extensions such as Early Dark Energy, which modify the broadband shape and turnover scale of the matter power spectrum in addition to the sound horizon. A generalized inference method that remains sound-horizon agnostic while accounting for modifications to the matter transfer function is an unresolved challenge."
skill: "GeneralMLSkill"
processed_at: "2026-10-26T04:41:30Z"
created_at: "2026-10-26T04:41:30Z"
---

# Sound-Horizon-Agnostic Forecast for Constraints on $H_0$ and $Σm_ν$ from BAO, CMB Lensing, Supernovae and LSST-like Galaxy Lensing

**Authors**: Seyed Hamidreza Mirpoorian, Helena García Escudero, Levon Pogosian, Amy Wayland, David Alonso
**Date**: 2026-10-22
**Paper ID**: [arxiv:2610.31660](https://arxiv.org/abs/2610.31660)

## Summary

This paper presents a sound-horizon-agnostic forecasting framework to constrain the Hubble constant ($H_0$) and the sum of neutrino masses ($Σm_ν$) using a multi-probe approach. By treating the sound horizon at baryon drag ($r_d$) as a free parameter, the authors decouple late-Universe geometry from early-Universe physics, providing a robust consistency test for the $Λ$CDM model. The study utilizes synthetic datasets from LSST-like galaxy lensing, Simons Observatory-like CMB lensing, and DESI BAO, demonstrating that high-precision $H_0$ constraints (0.7-1.5 km/s/Mpc) are possible even without $r_d$ calibration. However, validation tests reveal that the method's accuracy is sensitive to the underlying physics of the early Universe, particularly failing to provide unbiased results in Early Dark Energy scenarios.

## Key Contributions

- Introduces a forecasting framework that treats the sound horizon ($r_d$) as a free parameter to constrain $H_0$ and $Σm_ν$ using combined late-Universe probes.
- Demonstrates that a combination of LSST-like lensing, Simons-Observatory-like CMB lensing, and DESI BAO can achieve $H_0$ precision as low as 0.7 km/s/Mpc without early-Universe $r_d$ calibration.
- Explicitly marginalizes over complex galaxy lensing systematics including photometric-redshift calibration, multiplicative shear biases, and baryonic feedback.
- Identifies a fundamental limitation of the sound-horizon-agnostic approach: it fails to recover unbiased $H_0$ constraints in Early Dark Energy (EDE) scenarios while succeeding in modified recombination models.

## Limitations

The agnostic approach remains dependent on specific assumptions about early-Universe physics, as evidenced by its inability to recover unbiased $H_0$ values in Early Dark Energy models.

## Open Questions & Future Work

- [[agnostic-inference-ede-robustness]]

## Key Concepts

- [[sound-horizon-agnostic-cosmology]]: A cosmological inference framework that treats the sound horizon scale as a free nuisance parameter to derive H0 constraints independent of early-Universe calibration.

## Archivist Review

Approved only the sound-horizon-agnostic inference framework as a reusable cross-check methodology and one open question on its bias under modified power spectrum shapes, since it identifies a specific unresolved limitation rather than generic future work. Rejected the synthetic LSST-like and Simons-Observatory-like survey descriptions as routine forecast inputs rather than named reusable datasets, and rejected the paper-local validation case. Approval standard: only reusable methods and substantive unresolved bottlenecks in reliability, with scarce approvals.

### Approved Concepts
- Sound-Horizon-Agnostic Cosmology: It addresses the H0 tension by decoupling late-time measurements from early-time physics assumptions, offering a model-independent consistency test of LCDM.

### Approved Open Questions
- Agnostic Inference Robustness to EDE: If agnostic consistency tests are biased against specific models like EDE, they cannot reliably distinguish between different physical solutions to the Hubble tension.

### Rejected Candidates
- [dataset] LSST-like galaxy lensing (`lsst-like-galaxy-lensing`) - not_reusable: It is a synthetic forecast input specification rather than a specific named dataset with standalone reuse value.
- [dataset] Simons-Observatory-like CMB lensing (`simons-observatory-like-cmb-lensing`) - not_reusable: It is a synthetic mock-data configuration based on an existing survey specification, not a standalone reusable dataset note.
- [concept] Modified Recombination Validation (`modified-recombination-validation`) - paper_local: This is a specific validation test case rather than a reusable machine learning or statistical concept.

## Links

- [Abstract](https://arxiv.org/abs/2610.31660)
- [PDF](https://arxiv.org/pdf/2610.31660)

