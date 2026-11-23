---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Hidden Semi-Markov Models for Fully Functional Time Series"
description: "Functional time series such as EEG signals contain latent states that govern system behavior, and the standard hidden Markov model restricts state persistence to geometrically decaying durations. This paper introduces hidden semi-Markov models for fully functional time series, allowing each hidden state to persist for a data-driven sojourn time parametrized by a discrete distribution such as the negative binomial or left non-parametric. Efficient fitting is achieved by embedding the hidden semi-Markov chain into a larger state-space Markov chain so that classic Baum-Welch and Viterbi algorithms apply. The framework is formulated for Gaussian measures in locally convex topological vector spaces. The approach is demonstrated on a pediatric EEG dataset collected via overnight polysomnography."
resource: "https://arxiv.org/abs/2611.26838"
tags:
  - "hidden-markov-models"
  - "time-series"
  - "latent-state-modeling"
  - "functional data analysis"
  - "eeg"
  - "stochastic-modeling"
timestamp: "2026-11-23T04:22:23Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jake Hoover"
  - literal: "Adam B Kashlak"
  - literal: "Giseon Heo"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26838"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "covariates-in-hsmm-embedded-hmm"
    description: "Extending hidden semi-Markov models, implemented through state-aggregate embedding into a larger Markov chain, to include covariates in either the state-dependent emission process or the latent semi-Markov process. The open issue is how covariate effects should be specified and estimated when sojourn-time distributions are non-geometric and the embedded chain must remain tractable for Baum-Welch and Viterbi-type inference."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:22:23Z"
created_at: "2026-11-23T04:22:23Z"
---

# Hidden Semi-Markov Models for Fully Functional Time Series

**Authors**: Jake Hoover, Adam B Kashlak, Giseon Heo
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26838](https://arxiv.org/abs/2611.26838)

## Summary

Functional time series such as EEG signals contain latent states that govern system behavior, and the standard hidden Markov model restricts state persistence to geometrically decaying durations. This paper introduces hidden semi-Markov models for fully functional time series, allowing each hidden state to persist for a data-driven sojourn time parametrized by a discrete distribution such as the negative binomial or left non-parametric. Efficient fitting is achieved by embedding the hidden semi-Markov chain into a larger state-space Markov chain so that classic Baum-Welch and Viterbi algorithms apply. The framework is formulated for Gaussian measures in locally convex topological vector spaces. The approach is demonstrated on a pediatric EEG dataset collected via overnight polysomnography.

## Key Contributions

- Hidden semi-Markov model formulation for fully functional time series with negative-binomial or non-parametric sojourn-time distributions
- Embedding of the hidden semi-Markov chain into an augmented Markov chain enabling standard Baum-Welch and Viterbi fitting
- General treatment of functional time series as Gaussian measures in locally convex topological vector spaces
- Application to pediatric overnight polysomnography EEG signals

## Open Questions & Future Work

- [[covariates-in-hsmm-embedded-hmm]]

## Archivist Review

Approval required a concept or question that is central, reusable beyond this paper, and distinct from existing vault entries. No concepts or datasets were offered as candidates, and none were approved. Of the two open questions, the covariate extension for semi-Markov latent models addresses a broadly applicable modeling gap, so it was approved. The dwell-family selection question was rejected as too tied to this model's initialization workflow.

### Approved Open Questions
- Covariates in Semi-Markov Latent Models: Covariate dependence is central to many applied latent-state analyses, and the embedding route offers a potential path to it that is not yet developed for semi-Markov dwell structures.

### Rejected Candidates
- [open_question] Automatic Dwell-Time Family Selection (`automatic-sojourn-family-selection`) - not_reusable: The question concerns manual per-state dwell-family choice in this model's initialization, which is narrower than a substantial unresolved bottleneck that would recur across the broader literature.

## Links

- [Abstract](https://arxiv.org/abs/2611.26838)
- [PDF](https://arxiv.org/pdf/2611.26838)

