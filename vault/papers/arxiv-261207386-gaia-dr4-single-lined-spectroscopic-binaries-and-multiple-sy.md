---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Gaia DR4: Single-lined spectroscopic binaries and multiple systems"
description: "This paper presents the Gaia DR4 processing of radial velocity (RV) time series for roughly 40 million sources, aiming to separate true Keplerian orbital signals from pulsation and rotation signals. The authors introduce a new periodogram with an empirical false-alarm probability distribution, along with a jackknife resampling procedure to assess the reliability and stability of derived periods. Stringent filtering is applied to reject spurious solutions induced by stellar variability, and RV residuals are analysed to detect tertiary signals. The release expands the catalogue to 350 915 SB1 and 77 586 TrendSB1 solutions, raises combined astrometric-spectroscopic binary solutions to 263 193, and identifies 1 028 triple-star systems (SB1SB1) and 256 spectroscopic binaries with pulsating components."
resource: "https://arxiv.org/abs/2612.07386"
tags:
  - "astrophysics"
  - "time-series-analysis"
  - "spectral-analysis"
  - "statistical-analysis"
  - "robustness"
  - "stability"
  - "data processing"
timestamp: "2026-12-07T04:22:48Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Y. Damerdji"
  - literal: "E. Gosset"
  - literal: "L. Delchambre"
  - literal: "P. Gavras"
  - literal: "C. Babusiaux"
  - literal: "G. Sadowski"
  - literal: "D. Teyssier"
  - literal: "F. Arenou"
  - literal: "N. Leclerc"
  - literal: "P. Panuzzo"
  - literal: "W. Roux"
  - literal: "L. Mahy"
  - literal: "A. Barbier"
  - literal: "D. Mohamed"
  - literal: "A. Polidoro"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07386"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  - name: "gaia-dr4-radial-velocity-time-series"
    description: "Gaia DR4 radial velocity time series covering around 40 million sources, used as the input for periodogram-based detection of single-lined spectroscopic binaries and higher-order systems."
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:22:48Z"
created_at: "2026-12-07T04:22:48Z"
---

# Gaia DR4: Single-lined spectroscopic binaries and multiple systems

**Authors**: Y. Damerdji, E. Gosset, L. Delchambre, P. Gavras, C. Babusiaux, G. Sadowski, D. Teyssier, F. Arenou, N. Leclerc, P. Panuzzo, W. Roux, L. Mahy, A. Barbier, D. Mohamed, A. Polidoro
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07386](https://arxiv.org/abs/2612.07386)

## Summary

This paper presents the Gaia DR4 processing of radial velocity (RV) time series for roughly 40 million sources, aiming to separate true Keplerian orbital signals from pulsation and rotation signals. The authors introduce a new periodogram with an empirical false-alarm probability distribution, along with a jackknife resampling procedure to assess the reliability and stability of derived periods. Stringent filtering is applied to reject spurious solutions induced by stellar variability, and RV residuals are analysed to detect tertiary signals. The release expands the catalogue to 350 915 SB1 and 77 586 TrendSB1 solutions, raises combined astrometric-spectroscopic binary solutions to 263 193, and identifies 1 028 triple-star systems (SB1SB1) and 256 spectroscopic binaries with pulsating components.

## Key Contributions

- Introduces a new periodogram with an empirical false-alarm probability distribution to isolate Keplerian RV signals across Gaia DR4 time series
- Applies jackknife resampling to quantify the reliability and stability of derived orbital periods
- Expands the single-lined spectroscopic binary inventory to 350 915 SB1 and 77 586 TrendSB1 solutions
- Increases combined astrometric-spectroscopic binary solutions from 33 467 to 263 193
- Identifies 1 028 triple-star systems (SB1SB1) and 256 spectroscopic binaries featuring pulsating stars via residual analysis

## Archivist Review

No candidate concepts were proposed, and the periodogram and jackknife procedure are paper-local methods rather than reusable standalone concepts. Both open questions concern astrophysical pulsation modelling and sparse-survey spurious solutions, which fall outside the forecasting-focused scope of the vault, so neither was approved. The Gaia DR4 radial velocity time series is a specific named dataset central to the paper's evaluation claims, so it was approved as the single dataset.

### Rejected Candidates
- [open_question] Keplerian Modelling of Stellar Pulsations (`keplerian-model-for-pulsation-signals`) - not_reusable: The question is specific to pulsating-star radial velocity modelling in binary surveys and does not expose a time-series mechanism that recurs across forecasting work.
- [open_question] Spurious Solutions in Sparse Time Series (`spurious-solutions-in-sparse-rv-series`) - not_reusable: Overfitting of orbit fits to sparse astronomical radial velocity samples is tied to this survey pipeline and is not a general unresolved bottleneck for the vault's forecasting and uncertainty themes.

## Datasets

- [[gaia-dr4-radial-velocity-time-series]]

## Links

- [Abstract](https://arxiv.org/abs/2612.07386)
- [PDF](https://arxiv.org/pdf/2612.07386)

