---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "pyconformal: Exact and Fast Conformal Prediction for Tabular Data and Time Series"
description: "The paper audits thirteen Python and R conformal prediction packages against the exact split-conformal coverage guarantee and finds about thirty faults, including forecasting libraries covering only 63% at a 90% target with default two calibration windows, and a library whose prediction sets cover 45% under one-at-a-time prediction. It finds that basic split-conformal routines of major libraries met their target, while two adaptive conformal inference implementations clip the working level and lose their guarantee. The authors present pyconformal, an MIT-licensed package implementing about thirty conformal methods for regression, classification, probability calibration, predictive distributions, time series and panel data behind a single interface, with every method tested against its definition, reference code, and guarantee. Algorithmic contributions include an exact integer-arithmetic Venn-Abers kernel, rank trees for online methods, closed-form conformal predictive distributions, memory-efficient CV+ and a repaired conformal interquantile regression rule. Reported benchmarks show Venn-Abers calibration on a million points in 0.37 seconds versus 75 seconds in the reference implementation, and conformal predictive intervals for a million test points in 0.01 seconds versus 79 seconds in crepes."
resource: "https://arxiv.org/abs/2611.36063"
tags:
  - "conformal-prediction"
  - "uncertainty-quantification"
  - "time-series"
  - "tabular-data"
  - "calibration"
  - "model-evaluation"
  - "probabilistic-forecasting"
  - "open-source-software"
  - "benchmarking"
timestamp: "2026-11-30T04:20:31Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Valery Manokhin"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36063"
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
processed_at: "2026-11-30T04:20:31Z"
created_at: "2026-11-30T04:20:31Z"
---

# pyconformal: Exact and Fast Conformal Prediction for Tabular Data and Time Series

**Authors**: Valery Manokhin
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36063](https://arxiv.org/abs/2611.36063)

## Summary

The paper audits thirteen Python and R conformal prediction packages against the exact split-conformal coverage guarantee and finds about thirty faults, including forecasting libraries covering only 63% at a 90% target with default two calibration windows, and a library whose prediction sets cover 45% under one-at-a-time prediction. It finds that basic split-conformal routines of major libraries met their target, while two adaptive conformal inference implementations clip the working level and lose their guarantee. The authors present pyconformal, an MIT-licensed package implementing about thirty conformal methods for regression, classification, probability calibration, predictive distributions, time series and panel data behind a single interface, with every method tested against its definition, reference code, and guarantee. Algorithmic contributions include an exact integer-arithmetic Venn-Abers kernel, rank trees for online methods, closed-form conformal predictive distributions, memory-efficient CV+ and a repaired conformal interquantile regression rule. Reported benchmarks show Venn-Abers calibration on a million points in 0.37 seconds versus 75 seconds in the reference implementation, and conformal predictive intervals for a million test points in 0.01 seconds versus 79 seconds in crepes.

## Key Contributions

- Audit of thirteen conformal prediction packages finding about thirty faults, including forecasting libraries that undercover at a 90% target (63%) under default calibration windows
- pyconformal, an MIT-licensed unified package implementing about thirty conformal methods across regression, classification, calibration, predictive distributions, time series and panel data
- Exact Venn-Abers kernel in integer arithmetic plus rank trees for online methods, achieving 0.37 s versus 75 s for a million calibration points against the reference implementation
- Closed-form conformal predictive distributions and a memory-light CV+ implementation using 3 MB where MAPIE needs 3 GB
- Repaired rule for conformal interquantile regression and fixes to adaptive conformal inference clipping that otherwise breaks its guarantee

## Archivist Review

No concepts or datasets were supplied as candidates, so none could be approved. Both open questions were rejected: the coverage-under-dependence question near-duplicates the existing time-series-conformal-coverage-guarantees entry, and the Venn-Abers tangent-walk worst-case bound is a narrow complexity question tied to this paper's implementation rather than a reusable bottleneck. The standard applied was to approve only substantial, reusable unresolved questions that are not already in the vault.

### Rejected Candidates
- [open_question] Conformal coverage under temporal dependence (`time-series-conformal-under-dependence`) - duplicate_existing: This question substantially overlaps the existing vault open question time-series-conformal-coverage-guarantees and related dependence-robust conformal questions.
- [open_question] Worst-case cost of Venn-Abers tangent search (`venn-abers-tangent-walk-worst-case`) - paper_local: The worst-case complexity of this specific tangent-walk implementation is a narrow, implementation-level question with limited reuse beyond this paper.

## Links

- [Abstract](https://arxiv.org/abs/2611.36063)
- [PDF](https://arxiv.org/pdf/2611.36063)

