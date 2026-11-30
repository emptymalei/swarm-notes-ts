---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "21 cm Cosmology Sensitivity to the Primordial Power Spectrum"
description: "The paper forecasts how well future 21 cm power spectrum measurements from Cosmic Dawn and the Epoch of Reionisation can constrain deviations from a power-law primordial power spectrum, including running of the scalar spectral index and its running. The authors compare HERA and SKA AA4 forecasts with CMB experiments such as Planck and Simons Observatory. Combining HERA with Planck improves constraints on the running parameters by about 25% relative to Planck alone, and HERA can break degeneracies with the effective number of relativistic species N_eff. SKA AA4 gives further improvements on the spectral running parameters and the optical depth to reionisation, and the conclusions are judged robust to modelling and halo mass function uncertainties."
resource: "https://arxiv.org/abs/2611.35848"
tags:
  - "cosmology"
  - "21cm-cosmology"
  - "fisher-forecast"
  - "power-estimation"
  - "astrophysics"
  - "uncertainty-quantification"
timestamp: "2026-11-30T04:22:01Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Justus Schwagereit"
  - literal: "Laura Lopez-Honorez"
  - literal: "Vivian Poulin"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35848"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "minihalo-pop-iii-photon-conservation-tau-consistency"
    description: "Current photon conservation algorithms in 21cmFAST are not implemented when Population III stars in minihaloes are present, so a self-consistent computation of the optical depth to reionisation cannot be performed in such scenarios. Extending these algorithms to include minihalo sources is required to model the reionisation history self-consistently and to assess its effect on inferred cosmological parameters."
skill: "GeneralMLSkill"
processed_at: "2026-11-30T04:22:01Z"
created_at: "2026-11-30T04:22:01Z"
---

# 21 cm Cosmology Sensitivity to the Primordial Power Spectrum

**Authors**: Justus Schwagereit, Laura Lopez-Honorez, Vivian Poulin
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35848](https://arxiv.org/abs/2611.35848)

## Summary

The paper forecasts how well future 21 cm power spectrum measurements from Cosmic Dawn and the Epoch of Reionisation can constrain deviations from a power-law primordial power spectrum, including running of the scalar spectral index and its running. The authors compare HERA and SKA AA4 forecasts with CMB experiments such as Planck and Simons Observatory. Combining HERA with Planck improves constraints on the running parameters by about 25% relative to Planck alone, and HERA can break degeneracies with the effective number of relativistic species N_eff. SKA AA4 gives further improvements on the spectral running parameters and the optical depth to reionisation, and the conclusions are judged robust to modelling and halo mass function uncertainties.

## Key Contributions

- Forecasts that combining HERA with Planck improves projected constraints on the spectral index running alpha_s and beta_s by about 25% relative to Planck alone.
- Shows that Simons Observatory data dominate the alpha_s constraint, while HERA still improves beta_s constraints.
- Demonstrates that HERA can significantly break degeneracies between primordial power spectrum parameters and N_eff present in CMB data.
- Finds that SKA AA4 yields improved uncertainties on alpha_s, beta_s and the optical depth to reionisation relative to HERA forecasts.
- Assesses modelling uncertainties and halo mass function parametrisation, finding the conclusions qualitatively robust.

## Open Questions & Future Work

- [[minihalo-pop-iii-photon-conservation-tau-consistency]]

## Archivist Review

No concept or dataset candidates were proposed, so none were approved. Of the two open questions, I kept the minihalo Pop III photon conservation gap because it names a specific unresolved mechanism in a widely used reionisation code that affects tau consistency across analyses. I rejected the dark-radiation Neff degeneracy question as too tied to this paper's model choices and scope.

### Approved Open Questions
- Minihalo Pop III Photon Conservation: The optical depth to reionisation is degenerate with the primordial amplitude, and an unresolved self-consistency gap in a widely used simulation code affects forecasts that rely on its tau computation.

### Rejected Candidates
- [open_question] Dark Radiation Model Dependence of Neff Degeneracy (`dark-radiation-model-dependence-of-pps-neff-degeneracy`) - paper_local: The question is a model-specific extension of this paper's forecast scope and is not a broader unresolved bottleneck that future papers would track on its own.

## Links

- [Abstract](https://arxiv.org/abs/2611.35848)
- [PDF](https://arxiv.org/pdf/2611.35848)

