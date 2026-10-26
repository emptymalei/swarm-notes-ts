---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Systematic Slopes in NIRSpec BOTS Observations"
description: "This empirical study characterizes systematic temporal slopes in JWST NIRSpec Bright Object Time Series (BOTS) observations using a sample of 24 transit light curves. The researchers found that systematic drift on the NRS1 detector correlates with stellar brightness and integration parameters, while also exhibiting time-variance between pre- and post-transit windows. A key finding is a significant chromatic (wavelength-dependent) slope signature localized between 3.0 and 3.4 microns in NRS1 and Prism data, which is absent in the NRS2 detector. These results provide critical constraints for researchers modeling non-stationary noise in high-precision spectroscopic time-series."
resource: "https://arxiv.org/abs/2610.32746"
tags:
  - "astrophysics"
  - "time-series-analysis"
  - "time-series-dynamics"
  - "empirical-study"
  - "non-stationary"
  - "statistical-modeling"
  - "benchmarking"
timestamp: "2026-10-26T04:27:39Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Munazza K. Alam"
  - literal: "Leonardo Ubeda"
  - literal: "Sophie von Coelln"
  - literal: "Ceiligh Cacho-Nagrete"
  - literal: "Nestor Espinoza"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32746"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:27:39Z"
created_at: "2026-10-26T04:27:39Z"
---

# Systematic Slopes in NIRSpec BOTS Observations

**Authors**: Munazza K. Alam, Leonardo Ubeda, Sophie von Coelln, Ceiligh Cacho-Nagrete, Nestor Espinoza
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32746](https://arxiv.org/abs/2610.32746)

## Summary

This empirical study characterizes systematic temporal slopes in JWST NIRSpec Bright Object Time Series (BOTS) observations using a sample of 24 transit light curves. The researchers found that systematic drift on the NRS1 detector correlates with stellar brightness and integration parameters, while also exhibiting time-variance between pre- and post-transit windows. A key finding is a significant chromatic (wavelength-dependent) slope signature localized between 3.0 and 3.4 microns in NRS1 and Prism data, which is absent in the NRS2 detector. These results provide critical constraints for researchers modeling non-stationary noise in high-precision spectroscopic time-series.

## Key Contributions

- Quantified temporal systematic slopes in JWST NIRSpec BOTS observations across G395H and Prism modes, identifying a correlation between NRS1 detector slopes and host star magnitude.
- Discovered a distinct wavelength-dependent (chromatic) slope signature in NRS1 and Prism data, with the most significant drift occurring between 3.0 and 3.4 microns.
- Demonstrated that systematic slopes are non-stationary over the course of an observation, typically appearing steeper during pre-transit phases compared to post-transit.

## Limitations

The study notes that trends identified in NRS1 are not apparent in NRS2 or Prism white light curves, and the physical cause of the 3-3.4 micron chromaticity remains to be fully modeled.

## Archivist Review

The paper is a domain-specific empirical study of instrument noise (systematic slopes) in JWST NIRSpec time-series data. It does not introduce new machine learning architectures, generalizable temporal modeling techniques, or benchmark datasets suitable for a general ML knowledge vault. The open questions identified are physical/engineering questions about telescope hardware rather than unresolved bottlenecks in ML research.

### Rejected Candidates
- [open_question] Origin of NIRSpec BOTS Systematic Slopes (`nirspec-bots-systematic-slope-origin`) - paper_local: This question concerns the physical and instrumental mechanisms of a specific telescope instrument (JWST NIRSpec) rather than a general machine learning research problem.
- [open_question] Repeatability and Linearity of BOTS Systematic Drifts (`nirspec-bots-slope-repeatability-linearity`) - paper_local: This is a domain-specific inquiry into the noise characteristics of astronomical data rather than a reusable temporal modeling challenge.
- [concept] NIRSpec BOTS Systematics (`nirspec-bots-systematics`) - paper_local: Refers to hardware-specific noise characteristics of a specific telescope instrument rather than a reusable ML architecture or technique.
- [concept] Chromatic Slope Signature (`chromatic-slope-signature`) - paper_local: This is a descriptive term for a specific physical artifact in spectroscopic data, not a novel ML methodology.

## Links

- [Abstract](https://arxiv.org/abs/2610.32746)
- [PDF](https://arxiv.org/pdf/2610.32746)

