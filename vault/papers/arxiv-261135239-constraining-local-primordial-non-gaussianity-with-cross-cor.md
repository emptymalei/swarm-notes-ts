---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Constraining Local Primordial Non-Gaussianity with Cross Correlations Alone"
description: "This paper forecasts how well the local primordial non-Gaussianity parameter f_NL can be constrained using cross-correlations of galaxies with external tracers, discarding the large-scale galaxy auto-spectrum that is sensitive to systematic errors in galaxy clustering. The authors focus on cross-correlations of galaxies with kSZ velocity reconstruction and with CMB gravitational lensing, combining SPHEREx or LSST galaxy samples with a Simons-Observatory-like CMB survey. Forecasts show competitive kSZ-derived constraints of sigma(f_NL) of roughly 0.9-1.9 for LSST and 1.0-1.35 for SPHEREx, depending on the uncertain kSZ amplitude. Combining lensing and kSZ cross-correlations yields sigma(f_NL) around 1.35 for LSST and 1.15 for SPHEREx even at low kSZ amplitude, approaching the threshold distinguishing single-field from multi-field inflation."
resource: "https://arxiv.org/abs/2611.35239"
tags:
  - "cosmology"
  - "non-gaussianity"
  - "large-scale-structure"
  - "galaxy-surveys"
  - "gravitational-lensing"
  - "fisher-forecast"
  - "parameter-estimation"
timestamp: "2026-11-30T04:25:12Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Guanming Liang"
  - literal: "Fiona McCarthy"
  - literal: "Blake D. Sherwin"
  - literal: "Frank J. Qu"
issued:
  date-parts:
    - [2026, 11, 25]

# Domain-specific custom fields
paper_id: "2611.35239"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-11-30T04:25:12Z"
created_at: "2026-11-30T04:25:12Z"
---

# Constraining Local Primordial Non-Gaussianity with Cross Correlations Alone

**Authors**: Guanming Liang, Fiona McCarthy, Blake D. Sherwin, Frank J. Qu
**Date**: 2026-11-25
**Paper ID**: [arxiv:2611.35239](https://arxiv.org/abs/2611.35239)

## Summary

This paper forecasts how well the local primordial non-Gaussianity parameter f_NL can be constrained using cross-correlations of galaxies with external tracers, discarding the large-scale galaxy auto-spectrum that is sensitive to systematic errors in galaxy clustering. The authors focus on cross-correlations of galaxies with kSZ velocity reconstruction and with CMB gravitational lensing, combining SPHEREx or LSST galaxy samples with a Simons-Observatory-like CMB survey. Forecasts show competitive kSZ-derived constraints of sigma(f_NL) of roughly 0.9-1.9 for LSST and 1.0-1.35 for SPHEREx, depending on the uncertain kSZ amplitude. Combining lensing and kSZ cross-correlations yields sigma(f_NL) around 1.35 for LSST and 1.15 for SPHEREx even at low kSZ amplitude, approaching the threshold distinguishing single-field from multi-field inflation.

## Key Contributions

- Forecasts that kSZ velocity-reconstruction cross-correlations with LSST yield sigma(f_NL) of about 0.9-1.9 and with SPHEREx about 1.0-1.35, depending on kSZ amplitude
- Shows that combining kSZ and CMB lensing cross-correlations gives sigma(f_NL) around 1.35 (LSST) and 1.15 (SPHEREx) even for a low kSZ amplitude
- Demonstrates that cross-correlations alone, without the galaxy auto-spectrum, can reach the sigma(f_NL) of about 1 needed to discriminate single-field from multi-field inflation, offering a path with different systematics than galaxy clustering

## Limitations

The forecasts depend on the uncertain amplitude of the kSZ signal and on analysis choices; results are forecasts rather than measurements.

## Archivist Review

No candidates met the bar for permanent vault notes. The paper's contribution is a specific Fisher-style forecast, and the open questions are either a single nuisance-parameter calibration for this forecast or overlap heavily with existing vault questions on foreground and systematic residuals in cosmology. No concepts or datasets were proposed, and the survey names are routine rather than standalone evaluation resources.

### Rejected Candidates
- [open_question] kSZ velocity bias at high redshift (`ksz-velocity-bias-high-redshift`) - low_impact: Calibrating the kSZ velocity bias in higher-redshift bins is a specific input-parameter gap for this forecast rather than a broadly unresolved mechanism that will recur across papers.
- [open_question] Residual systematics in cross-correlation covariance (`residual-systematics-in-cross-correlation-covariance`) - duplicate_existing: It substantially overlaps existing vault open questions on foreground impact in cross-correlations and integrating cosmological observational systematics.

## Links

- [Abstract](https://arxiv.org/abs/2611.35239)
- [PDF](https://arxiv.org/pdf/2611.35239)

