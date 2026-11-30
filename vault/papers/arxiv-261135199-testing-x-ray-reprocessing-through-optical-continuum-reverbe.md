---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Testing X-ray reprocessing through optical continuum reverberation mapping of the X-ray weak AGN Mrk 304"
description: "The authors test whether standard X-ray reprocessing can explain optical variability in the X-ray weak AGN Mrk 304, using simultaneous ugriz photometry from the Zowada Observatory and archival NuSTAR X-ray data. Inter-band time lags measured with PyCCF and JAVELIN increase with wavelength and broadly follow the thin disk tau proportional to lambda^(4/3) relation, with excess lags in the i-band (attributed to H-alpha contamination) and u-band. The broad-band X-ray to variable optical/UV disk luminosity ratio of about 0.19 indicates the corona is energetically insufficient to drive the variability through reprocessing alone. Frequency-resolved lags become consistent with zero above 0.03 per day, implying a reprocessing region beyond about 30 light-days and motivating EUV irradiation of the BLR or an alternative origin for the reverberation signal."
resource: "https://arxiv.org/abs/2611.35199"
tags:
  - "astrophysics"
  - "time-series-analysis"
  - "time-series-dynamics"
  - "photometry"
  - "spectral-analysis"
  - "time-lag-analysis"
timestamp: "2026-11-30T04:25:31Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Marcin Marculewicz"
  - literal: "Edward M. Cackett"
  - literal: "Russell W. Carroll"
issued:
  date-parts:
    - [2026, 11, 25]

# Domain-specific custom fields
paper_id: "2611.35199"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "origin-optical-variability-x-ray-weak-agn"
    description: "It is unresolved whether the optical/UV continuum lags in X-ray weak AGN arise from X-ray irradiation of the disk, from EUV radiation reprocessed in the broad-line region or a wind, from intrinsic propagating disk fluctuations, or from other mechanisms that do not require central irradiation. Distinguishing these requires simultaneous X-ray and UV/optical monitoring of additional X-ray weak sources, together with energetics and lag-spectrum comparisons against models."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:25:31Z"
created_at: "2026-11-30T04:25:31Z"
---

# Testing X-ray reprocessing through optical continuum reverberation mapping of the X-ray weak AGN Mrk 304

**Authors**: Marcin Marculewicz, Edward M. Cackett, Russell W. Carroll
**Date**: 2026-11-25
**Paper ID**: [arxiv:2611.35199](https://arxiv.org/abs/2611.35199)

## Summary

The authors test whether standard X-ray reprocessing can explain optical variability in the X-ray weak AGN Mrk 304, using simultaneous ugriz photometry from the Zowada Observatory and archival NuSTAR X-ray data. Inter-band time lags measured with PyCCF and JAVELIN increase with wavelength and broadly follow the thin disk tau proportional to lambda^(4/3) relation, with excess lags in the i-band (attributed to H-alpha contamination) and u-band. The broad-band X-ray to variable optical/UV disk luminosity ratio of about 0.19 indicates the corona is energetically insufficient to drive the variability through reprocessing alone. Frequency-resolved lags become consistent with zero above 0.03 per day, implying a reprocessing region beyond about 30 light-days and motivating EUV irradiation of the BLR or an alternative origin for the reverberation signal.

## Key Contributions

- Measures wavelength-dependent inter-band optical lags (PyCCF and JAVELIN) that broadly follow tau proportional to lambda^(4/3) with excess lags in the i- and u-bands.
- Attributes the i-band excess lag to H-alpha emission-line contamination.
- Estimates L_X/L_disk approximately 0.19 over 0.03-200 keV, showing the X-ray corona is energetically insufficient to drive the optical/UV variability through reprocessing alone.
- Shows frequency-resolved lags are timescale-dependent and vanish above 0.03 per day, implying a reprocessing region beyond about 30 light-days.

## Open Questions & Future Work

- [[origin-optical-variability-x-ray-weak-agn]]

## Archivist Review

The approval standard required a reusable, cross-paper research question that exposes an unresolved mechanism, with concepts and datasets held to a high bar. The origin of optical variability in X-ray weak AGN is a substantial, recurring bottleneck that goes beyond this single paper, so it was approved. The low-frequency lag dependence question was rejected as largely a duplicate of the broader reverberation-mapping framing and a monitoring-length limitation rather than a distinct mechanism. No concepts or datasets were approved because the candidate list was empty and the Mrk 304 observational campaign is paper-local.

### Approved Open Questions
- Origin of Optical Variability in X-ray Weak AGN: Determines whether the standard X-ray reverberation paradigm applies across the AGN population, which affects the interpretation of accretion disk size measurements and coronal geometry.

### Rejected Candidates
- [open_question] Low-Frequency Continuum Lag Dependence (`low-frequency-lag-dependence-continuum-rm`) - low_impact: The question mainly reduces to needing longer monitoring baselines, which is boilerplate future work rather than a distinct unresolved mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2611.35199)
- [PDF](https://arxiv.org/pdf/2611.35199)

