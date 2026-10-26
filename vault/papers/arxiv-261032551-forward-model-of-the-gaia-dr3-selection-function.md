---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Forward model of the Gaia DR3 selection function"
description: "This paper introduces a hierarchical Bayesian forward model to characterize the selection function (completeness) of the Gaia DR3 source catalogue. By jointly modeling the scanning law and detection efficiency using Markov chain Monte Carlo (MCMC) on 1.8 billion sources, the authors provide a high-resolution map of completeness that accounts for celestial position and source brightness. Their analysis confirms Gaia's high completeness between magnitudes 5 and 19.5 while identifying and correcting for artifacts at the faint end (G > 21) caused by extended source contamination, as verified by Euclid Q1 data."
resource: "https://arxiv.org/abs/2610.32551"
tags:
  - "astrophysics"
  - "bayesian-methods"
  - "statistical-modeling"
  - "monte-carlo-methods"
  - "uncertainty-quantification"
  - "parameter-inference"
  - "cosmology"
timestamp: "2026-10-26T04:28:53Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Alfred Castro-Ginard"
  - literal: "Anthony G. A. Brown"
  - literal: "Eduardo Belotto Evangelista"
  - literal: "Jordi Portell"
  - literal: "Andrew R. Casey"
  - literal: "Ronald Drimmel"
  - literal: "Elena Sellentin"
  - literal: "Tristan Cantat-Gaudin"
  - literal: "Morgan Fouesneau"
  - literal: "Shourya Khanna"
  - literal: "Evgeny P. Kurbatov"
  - literal: "Adrian M. Price-Whelan"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32551"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "selection-function-modeling"
    description: "The process of quantifying the probability that an object with specific properties is included in a dataset based on the survey's design, instrumental limits, and observing conditions."
  - name: "hierarchical-bayesian-selection-function-inference"
    description: "A statistical framework that jointly models instrument scanning patterns and detection probabilities using hierarchical priors to characterize survey completeness."
datasets:
  []
open_questions:
  - name: "bright-end-selection-function-quantification"
    description: "Standard binning or kernel-based approaches for estimating survey completeness struggle in low-occupancy regimes (e.g., the bright end of the magnitude range) where there is insufficient data to statistically constrain parameters at high spatial resolutions. Novel methods are needed to pool information—potentially via hierarchical coupling or physics-informed priors—to estimate detection efficiency without sacrificing spatial detail."
skill: "GeneralMLSkill"
processed_at: "2026-10-26T04:28:53Z"
created_at: "2026-10-26T04:28:53Z"
---

# Forward model of the Gaia DR3 selection function

**Authors**: Alfred Castro-Ginard, Anthony G. A. Brown, Eduardo Belotto Evangelista, Jordi Portell, Andrew R. Casey, Ronald Drimmel, Elena Sellentin, Tristan Cantat-Gaudin, Morgan Fouesneau, Shourya Khanna, Evgeny P. Kurbatov, Adrian M. Price-Whelan
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32551](https://arxiv.org/abs/2610.32551)

## Summary

This paper introduces a hierarchical Bayesian forward model to characterize the selection function (completeness) of the Gaia DR3 source catalogue. By jointly modeling the scanning law and detection efficiency using Markov chain Monte Carlo (MCMC) on 1.8 billion sources, the authors provide a high-resolution map of completeness that accounts for celestial position and source brightness. Their analysis confirms Gaia's high completeness between magnitudes 5 and 19.5 while identifying and correcting for artifacts at the faint end (G > 21) caused by extended source contamination, as verified by Euclid Q1 data.

## Key Contributions

- Developed a hierarchical Bayesian forward model to map the Gaia DR3 selection function across the entire sky and full magnitude range.
- Eliminated the need for explicit crowding corrections by treating the scanning law as an inferred parameter anchored to all sources on a fine-grained grid.
- Identified a median completeness turnover at G ~ 19.5 and explained an anomalous completeness increase at G > 21 as an artifact of extended sources.
- Integrated the resulting global selection function into the open-source GaiaUnlimited Python package for community use.

## Limitations

The model relies on the nominal scanning law provided by the Gaia Observation Forecast Tool, and while it adjusts for scan counts, it may still be sensitive to small-scale instrumental variations not captured in the metadata.

## Open Questions & Future Work

- [[bright-end-selection-function-quantification]]

## Key Concepts

- [[selection-function-modeling]]: The process of quantifying the probability that an object with specific properties is included in a dataset based on the survey's design, instrumental limits, and observing conditions.
- [[hierarchical-bayesian-selection-function-inference]]: A statistical framework that jointly models instrument scanning patterns and detection probabilities using hierarchical priors to characterize survey completeness.

## Archivist Review

I approved the two core methodological concepts: selection function modeling (the task) and hierarchical Bayesian selection function inference (the specific forward-modeling approach). These are highly reusable for interpreting biased survey data in astronomy and beyond. I also approved the open question regarding bright-end modeling, as it addresses a fundamental statistical bottleneck in sparse data regimes. I rejected specific datasets and software packages as they are domain-routine or implementation-specific.

### Approved Concepts
- Selection Function Modeling: Accurately characterizing the selection function is essential for statistical inference in any survey-based science to prevent observational biases from being misinterpreted as physical properties of the population.
- Hierarchical Bayesian Selection Function Inference: This approach allows for the self-consistent estimation of survey completeness and coverage using internal catalog data, reducing reliance on external 'ground truth' datasets which are often limited.

### Approved Open Questions
- Bright-End Selection Function Modeling: Population synthesis and Galactic modeling require accurate completeness estimates across all magnitudes; current limitations at the bright end introduce significant uncertainties in our understanding of local stellar populations.

### Rejected Candidates
- [concept] GaiaUnlimited (`gaiaunlimited`) - other: This is a specific software package/Python library rather than a general scientific or mathematical concept.
- [concept] Extended Source Completeness Artifact (`extended-sources-artifact`) - paper_local: This is a paper-specific finding concerning the Gaia DR3 dataset rather than a reusable methodological concept.
- [dataset] Gaia DR3 (`gaia-dr3`) - other: While significant, this is a routine domain-specific astronomical catalog rather than a foundational ML benchmark dataset.
- [dataset] Euclid Q1 (`euclid-q1`) - other: A specific astronomical survey release used primarily for validation in this study.
- [open_question] Extended Source Photometric Bias (`extended-source-photometric-bias`) - paper_local: This is largely an instrument-specific engineering and pipeline calibration issue (point-source vs. extended source photometry) rather than a fundamental research bottleneck in machine learning.

## Links

- [Abstract](https://arxiv.org/abs/2610.32551)
- [PDF](https://arxiv.org/pdf/2610.32551)

