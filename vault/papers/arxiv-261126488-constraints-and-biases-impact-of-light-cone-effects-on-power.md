---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Constraints and biases: impact of light-cone effects on power spectrum and bispectrum forecasts"
description: "Next-generation galaxy surveys aim to constrain primordial non-Gaussianity (fNL) and detect relativistic effects on the largest scales, where light-cone and relativistic effects mimic the scale dependence of local-type PNG. The authors present joint power spectrum and bispectrum forecasts including these effects, using a multi-tracer bispectrum covariance with odd-parity multipoles and leading non-Gaussian terms. Neglecting light-cone effects biases local fNL by about 2 sigma for a Euclid-like H-alpha survey and more than 10 sigma for a MegaMapper-like LBG survey, mostly via lensing. Marginalising over evolution and magnification biases without informative priors inflates fNL uncertainties by roughly 50-60%, but odd-parity multipoles and multi-tracer power spectra break much of this degeneracy."
resource: "https://arxiv.org/abs/2611.26488"
tags:
  - "cosmology"
  - "large-scale-structure"
  - "non-gaussianity"
  - "galaxy-surveys"
  - "gravitational-lensing"
  - "statistical-analysis"
  - "bayesian-inference"
timestamp: "2026-11-23T04:24:07Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Chris Addis"
  - literal: "Chris Clarkson"
  - literal: "Dionysios Karagiannis"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26488"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "non-universal-png-halo-bias"
    description: "Forecasts commonly hold the PNG bias parameters fixed at universal mass-function predictions. Quantifying how non-universal PNG halo biases, calibrated to a specific selected sample, degrade f_NL constraints and how they can be broken from f_NL with priors or multi-tracer information remains an open problem."
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:24:07Z"
created_at: "2026-11-23T04:24:07Z"
---

# Constraints and biases: impact of light-cone effects on power spectrum and bispectrum forecasts

**Authors**: Chris Addis, Chris Clarkson, Dionysios Karagiannis
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26488](https://arxiv.org/abs/2611.26488)

## Summary

Next-generation galaxy surveys aim to constrain primordial non-Gaussianity (fNL) and detect relativistic effects on the largest scales, where light-cone and relativistic effects mimic the scale dependence of local-type PNG. The authors present joint power spectrum and bispectrum forecasts including these effects, using a multi-tracer bispectrum covariance with odd-parity multipoles and leading non-Gaussian terms. Neglecting light-cone effects biases local fNL by about 2 sigma for a Euclid-like H-alpha survey and more than 10 sigma for a MegaMapper-like LBG survey, mostly via lensing. Marginalising over evolution and magnification biases without informative priors inflates fNL uncertainties by roughly 50-60%, but odd-parity multipoles and multi-tracer power spectra break much of this degeneracy.

## Key Contributions

- Joint power spectrum and bispectrum forecasts that include light-cone and relativistic effects for Euclid-like and MegaMapper-like surveys
- Shows neglecting light-cone effects biases local fNL by ~2 sigma (Euclid-like H-alpha) and >10 sigma (MegaMapper-like LBG), mostly through lensing
- Odd-parity bispectrum multipoles and multi-tracer power spectrum break much of the evolution/magnification bias degeneracy, while marginalisation alone inflates fNL uncertainty by ~60%
- A bright-faint split of the MegaMapper-like survey improves joint equilateral and orthogonal shape constraints by a factor of ~2
- Local relativistic effects detectable at SNR ~13 with a bright-faint split of a DESI-like BGS survey if magnification bias is known to a few per cent

## Limitations

Constraints depend on knowing magnification bias to a few per cent; local relativistic effects are only marginally detectable (SNR <= 2.5) for higher-redshift surveys and not with the single-tracer bispectrum dipole.

## Open Questions & Future Work

- [[non-universal-png-halo-bias]]

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. The standard applied was to approve only open questions that expose a substantial, reusable unresolved bottleneck across PNG forecasting rather than paper-specific results. The magnification-bias question was rejected because it substantially overlaps the existing kiler-magnification-bias-mitigation entry.

### Approved Open Questions
- Non-universal scale-dependent PNG bias: Because the PNG biases carry much of the information on f_NL, especially for non-local shapes, unmodelled non-universality could bias or overstate constraints across all Stage IV and V PNG forecasts.

### Rejected Candidates
- [open_question] Determining magnification bias for relativistic effects (`magnification-bias-determination-light-cone`) - duplicate_existing: Overlaps substantially with the existing kiler-magnification-bias-mitigation open question on magnification bias handling.

## Links

- [Abstract](https://arxiv.org/abs/2611.26488)
- [PDF](https://arxiv.org/pdf/2611.26488)

