---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Reanalysis-trainedpost-processing of AIweatherforecasts for heavy-rainfall warning incentral Viet Nam: validity horizon and hybrid strategies"
description: "The paper evaluates probabilistic post-processing for station-level daily heavy-rainfall exceedance (above the 95th percentile) across 44 synoptic stations in central Viet Nam. Perfect-prognosis post-processing trained on 21 seasons of ERA5 is compared against model output statistics trained on GraphCast_small forecasts, and four ways of combining the two are tested on held-out seasons and on Pangu-Weather and IFS HRES. Perfect-prognosis post-processing matches or outperforms two-season MOS up to a validity horizon of 5.5 days, while lead-dependent blending of the two approaches is never significantly worse than either component across all three forecast systems. During the October-November 2020 floods, both perfect-prognosis post-processing and the blend retain greater warning value than two-season MOS at 8-9 day leads."
resource: "https://arxiv.org/abs/2612.07289"
tags:
  - "weather-forecasting"
  - "probabilistic-forecasting"
  - "numerical-weather-prediction"
  - "extreme-weather-forecasting"
  - "era5"
  - "hybrid-modeling"
  - "statistical-modeling"
  - "data-limited"
  - "uncertainty-quantification"
  - "model-evaluation"
timestamp: "2026-12-07T04:23:53Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Dat Huu Nguyen"
  - literal: "Ngoan Thi Dang"
  - literal: "Tuan Anh Bui"
  - literal: "Phong Binh Nguyen"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07289"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "initialisation-shift-perfect-prognosis"
    description: "It is unresolved how much the shift between reanalysis-based and operational-analysis initialisation alters the skill and validity horizon of perfect-prognosis post-processing relative to forecast-trained methods, particularly for models that cannot be initialised from operational analyses without changing their required inputs."
skill: "GeneralMLSkill"
processed_at: "2026-12-07T04:23:53Z"
created_at: "2026-12-07T04:23:53Z"
---

# Reanalysis-trainedpost-processing of AIweatherforecasts for heavy-rainfall warning incentral Viet Nam: validity horizon and hybrid strategies

**Authors**: Dat Huu Nguyen, Ngoan Thi Dang, Tuan Anh Bui, Phong Binh Nguyen
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07289](https://arxiv.org/abs/2612.07289)

## Summary

The paper evaluates probabilistic post-processing for station-level daily heavy-rainfall exceedance (above the 95th percentile) across 44 synoptic stations in central Viet Nam. Perfect-prognosis post-processing trained on 21 seasons of ERA5 is compared against model output statistics trained on GraphCast_small forecasts, and four ways of combining the two are tested on held-out seasons and on Pangu-Weather and IFS HRES. Perfect-prognosis post-processing matches or outperforms two-season MOS up to a validity horizon of 5.5 days, while lead-dependent blending of the two approaches is never significantly worse than either component across all three forecast systems. During the October-November 2020 floods, both perfect-prognosis post-processing and the blend retain greater warning value than two-season MOS at 8-9 day leads.

## Key Contributions

- Quantifies a validity horizon of 5.5 days (90% interval 4.1-7.2 days) up to which ERA5-trained perfect-prognosis post-processing matches or outperforms two-season MOS for daily heavy-rainfall exceedance.
- Shows that lead-dependent blending of perfect-prognosis post-processing and MOS is never significantly worse than either component across GraphCast_small, Pangu-Weather and IFS HRES forecasts.
- Finds perfect-prognosis post-processing is not outperformed within nine days at ten stations, mostly on windward Truong Son slopes, while MOS overtakes it within 1-2.5 days at several coastal and island stations.
- Demonstrates that during the severe October-November 2020 floods both perfect-prognosis post-processing and the lead-dependent blend give greater warning value than two-season MOS at 8-9 day leads.

## Open Questions & Future Work

- [[initialisation-shift-perfect-prognosis]]

## Archivist Review

No concept candidates were supplied, so none were approved. The open-question bar was applied strictly: only the initialisation-shift question was kept because it names a general operational bottleneck (reanalysis versus real-time analysis initialisation) that recurs across data-driven weather papers. The degradation-mechanism question was rejected because it overlaps existing horizon-dependent error and drift entries and is tied to this paper's PP-adapt framing. The ERA5 dataset was rejected because the vault already has a canonical era5 note.

### Approved Open Questions
- Initialisation shift in perfect-prognosis models: Operational real-time use of reanalysis-trained post-processing depends on this shift, and horizon estimates obtained from reanalysis initialisation may be optimistic without a direct test.

### Rejected Candidates
- [open_question] Mechanism of perfect-prognosis degradation with lead (`pp-degradation-mechanism-lead-time`) - duplicate_existing: The question of how forecast error and variance loss drive skill decay overlaps existing horizon-dependent error reversal and long-horizon drift open questions, and its framing is tied to this paper's PP-adapt method.
- [dataset] ERA5 (`era5`) - duplicate_existing: ERA5 already exists in the vault as the canonical era5 dataset note.

## Links

- [Abstract](https://arxiv.org/abs/2612.07289)
- [PDF](https://arxiv.org/pdf/2612.07289)

