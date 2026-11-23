---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Are Calibrated Decision Models Calibrated on Markets? Geolocated News, Markov Switching and a System One Model for Nasdaq-100 Allocation"
description: "The paper asks whether Jev, a decision model that outputs probabilities for yes/no questions, is calibrated against realised Nasdaq-100 outcomes, evaluating weekly four-week-ahead decline probabilities over 88 weeks from January 2025 when the model's knowledge is out of sample. It compares a two-regime Markov-switching model estimated on 1990-2026 data, Jev applied to weekly headlines and PostGIS-based geolocated news features, and their combination. No model beats the historical base rate on direction, but raw Jev overestimates declines (mean forecast 0.48 vs observed 0.38, ECE 0.10). Shifting Jev's forecasts toward the historical base rate reduces ECE to 0.015 and raises half-Kelly allocation returns to 14.5% per year versus 3.1% for raw Jev, though buy-and-hold QQQ returns 15.3%. The Markov model predicts large declines well (AUC 0.81) and has the highest Sharpe ratio over 1999-2026."
resource: "https://arxiv.org/abs/2611.26716"
tags:
  - "calibration"
  - "probabilistic-forecasting"
  - "financial-forecasting"
  - "regime-analysis"
  - "decision-making"
  - "evaluation-metrics"
  - "distribution-shift"
  - "financial-time-series"
  - "portfolio-optimization"
  - "hidden-markov-model"
timestamp: "2026-11-23T04:23:08Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jakub Zając"
  - literal: "Michał Dyrek"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26716"
paper_source: "arxiv"
architectures:
  - "Markov-switching model"
concepts:
  []
datasets:
  []
open_questions:
  - name: "decision-model-knowledge-cutoff-backtesting"
    description: "When a model's training cut-off is unknown, its forecasts for earlier periods may reflect information it has already seen, so historical evaluation and training of recalibration maps become unreliable. Measuring the cut-off with a knowledge probe can bound the usable period, but it leaves short test windows. Open decision models with a documented training cut-off would allow long, look-ahead-free backtests, and a pre-registered live evaluation would avoid the issue altogether."
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:23:08Z"
created_at: "2026-11-23T04:23:08Z"
---

# Are Calibrated Decision Models Calibrated on Markets? Geolocated News, Markov Switching and a System One Model for Nasdaq-100 Allocation

**Authors**: Jakub Zając, Michał Dyrek
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26716](https://arxiv.org/abs/2611.26716)

## Summary

The paper asks whether Jev, a decision model that outputs probabilities for yes/no questions, is calibrated against realised Nasdaq-100 outcomes, evaluating weekly four-week-ahead decline probabilities over 88 weeks from January 2025 when the model's knowledge is out of sample. It compares a two-regime Markov-switching model estimated on 1990-2026 data, Jev applied to weekly headlines and PostGIS-based geolocated news features, and their combination. No model beats the historical base rate on direction, but raw Jev overestimates declines (mean forecast 0.48 vs observed 0.38, ECE 0.10). Shifting Jev's forecasts toward the historical base rate reduces ECE to 0.015 and raises half-Kelly allocation returns to 14.5% per year versus 3.1% for raw Jev, though buy-and-hold QQQ returns 15.3%. The Markov model predicts large declines well (AUC 0.81) and has the highest Sharpe ratio over 1999-2026.

## Key Contributions

- Shows raw Jev overestimates Nasdaq-100 decline probability (mean 0.48 vs observed 0.38, ECE 0.10) on 88 out-of-sample weeks from 2025.
- Demonstrates that a base-rate prior shift without test-period outcomes lowers ECE to 0.015, while Platt scaling, isotonic regression and Markov combination degrade forecasts.
- Reports half-Kelly allocation returns of 14.5% per year after prior shift versus 3.1% for raw Jev and 15.3% for QQQ buy-and-hold.
- Finds the Markov-switching model achieves AUC 0.81 for declines exceeding 10% and the highest Sharpe ratio over 1999-2026.

## Open Questions & Future Work

- [[decision-model-knowledge-cutoff-backtesting]]

## Archivist Review

No concept or dataset candidates were supplied, so nothing was approved in those categories. The approval standard required an open question to describe a substantial, reusable unresolved bottleneck that is distinct from existing vault entries. The knowledge cut-off question was approved because it addresses contamination in LLM-based forecasting evaluation, which recurs across papers, while the base-rate shift question was rejected as a near-duplicate of existing calibration-extremes entries.

### Approved Open Questions
- Backtesting Decision Models Under Knowledge Cut-offs: Without a known cut-off, long-horizon backtests of closed decision models cannot separate genuine predictive skill from memorised outcomes, which limits the evidence available for any such model in financial applications.

### Rejected Candidates
- [open_question] Calibration Under Base-Rate Shift (`prevalence-shift-decision-model-calibration`) - duplicate_existing: It overlaps substantially with the existing open questions on calibration for extremes and probabilistic forecast calibration, so it would create a near-duplicate note.

## Links

- [Abstract](https://arxiv.org/abs/2611.26716)
- [PDF](https://arxiv.org/pdf/2611.26716)

