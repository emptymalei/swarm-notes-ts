---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Critical slowing down in hive temperature does not provide actionable early warnings of honey bee colony collapse"
description: "The paper assesses whether critical slowing down (CSD)-based early warning signals (EWS), proposed as model-independent indicators of ecological regime shifts, can anticipate honeybee colony collapse. It combines structural analysis, mechanistic modeling, and longitudinal hive observations to test dynamical plausibility, detectability, and predictive accuracy. The models exhibit regime shifts accompanied by CSD, but detecting these signals in finite, noisy data requires longer and denser time series than typically available in practical monitoring. In empirical hive temperature records, CSD-like trends provided limited discrimination between collapsed and surviving colonies, while declining mean temperature was slightly more discriminative yet still modest in predictive value."
resource: "https://arxiv.org/abs/2611.27766"
tags:
  - "early-warning-systems"
  - "critical-slowing-down"
  - "time-series-analysis"
  - "regime-analysis"
  - "ecological-modeling"
  - "predictive-modeling"
  - "non-gaussianity"
  - "empirical-study"
timestamp: "2026-11-23T04:17:16Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Daniele Proverbio"
  - literal: "Els Weinans"
  - literal: "Davide Frizzera"
  - literal: "Desiderato Annoscia"
  - literal: "Francesco Nazzi"
  - literal: "Giulia Giordano"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27766"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "ews-under-correlated-non-gaussian-noise"
    description: "How correlated, non-Gaussian, red and state-dependent noise affects the reliability of variance, autocorrelation and spectral indicators, and how to correct or account for such noise before interpreting EWS, remains an open methodological question beyond the white-noise case."
  - name: "ews-under-non-quasi-static-forcing"
    description: "It is unresolved how EWS behave when the bifurcation parameter changes rapidly or irregularly, as in real ecological drivers such as food shortages, weather anomalies or infestation growth, and how to detect whether the quasi-steady assumption holds in observational data."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:17:16Z"
created_at: "2026-11-23T04:17:16Z"
---

# Critical slowing down in hive temperature does not provide actionable early warnings of honey bee colony collapse

**Authors**: Daniele Proverbio, Els Weinans, Davide Frizzera, Desiderato Annoscia, Francesco Nazzi, Giulia Giordano
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27766](https://arxiv.org/abs/2611.27766)

## Summary

The paper assesses whether critical slowing down (CSD)-based early warning signals (EWS), proposed as model-independent indicators of ecological regime shifts, can anticipate honeybee colony collapse. It combines structural analysis, mechanistic modeling, and longitudinal hive observations to test dynamical plausibility, detectability, and predictive accuracy. The models exhibit regime shifts accompanied by CSD, but detecting these signals in finite, noisy data requires longer and denser time series than typically available in practical monitoring. In empirical hive temperature records, CSD-like trends provided limited discrimination between collapsed and surviving colonies, while declining mean temperature was slightly more discriminative yet still modest in predictive value.

## Key Contributions

- Shows through structural analysis and mechanistic modeling that regime shifts accompanied by CSD are dynamically plausible for honeybee colony collapse models.
- Demonstrates that detecting CSD in finite, noisy observations requires longer and more densely sampled series than typically available for practical monitoring.
- Finds that CSD-like trends in empirical hive temperature provide limited discrimination between collapsed and surviving colonies.
- Reports that declining mean temperature discriminates slightly better than conventional CSD indicators, though its predictive value remains modest.
- Identifies non-Gaussian correlated noise and weak hive temperature-colony strength correspondence as constraints on EWS performance.

## Open Questions & Future Work

- [[ews-under-correlated-non-gaussian-noise]]
- [[ews-under-non-quasi-static-forcing]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. Of the three open questions, I approved the two that expose general, recurring bottlenecks for early warning methods (non-Gaussian correlated noise and rapid, non-quasi-static forcing) and rejected the narrower transcritical-bifurcation question to respect the cap of two open questions. The standard applied was that an open question must remain useful beyond this single honeybee case study.

### Approved Open Questions
- EWS under correlated non-Gaussian noise: Real ecological and biological time series commonly display red or non-Gaussian fluctuations, which can obscure or mimic critical slowing down and reduce the practical reliability of EWS.
- EWS under rapid parameter forcing: If the quasi-steady assumption fails in real systems, standard CSD indicators may lose validity, and this failure mode is hard to diagnose from observations alone.

### Rejected Candidates
- [open_question] Early warnings near transcritical bifurcations (`transcritical-bifurcation-ews-performance`) - low_impact: The question is valid but narrower than the two more broadly applicable EWS bottlenecks, and the approval cap of two open questions was reached.

## Links

- [Abstract](https://arxiv.org/abs/2611.27766)
- [PDF](https://arxiv.org/pdf/2611.27766)

