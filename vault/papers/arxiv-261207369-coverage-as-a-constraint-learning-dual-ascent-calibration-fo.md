---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Coverage as a Constraint: Learning Dual-Ascent Calibration for Conformal Quantile Forecasting"
description: "Probabilistic time-series forecasting requires prediction intervals with distribution-free coverage guarantees, which split conformal prediction supplies through a frozen calibration constant that cannot adapt across horizons, variables, or drift. The paper introduces LaCQF, which formulates the two one-sided coverage requirements as constraints of a stochastic program whose exact penalties are per-side pinball objectives. From this formulation it derives a calibration-aware Lagrangian training loss, asymmetric per-(horizon, variable) margins warm-started by split conformal, and a pooled multiplier-type online margin update. The authors prove that the training loss is minimized at the nominal per-side quantiles, that the online update equals gradient descent after step-size rescaling, and that coverage tracking holds with an O(1/(γT)) bound under arbitrary shift. On eight benchmarks, LaCQF reaches near-nominal coverage (0.897) with the best Winkler score, and its intervals are narrower at matched coverage."
resource: "https://arxiv.org/abs/2612.07369"
tags:
  - "conformal-prediction"
  - "probabilistic-forecasting"
  - "quantile-forecasting"
  - "distribution-shift"
  - "uncertainty-quantification"
  - "calibration"
  - "online-learning"
  - "time-series-forecasting"
timestamp: "2026-12-07T04:23:29Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhijin Wang"
  - literal: "Senzhen Wu"
  - literal: "Jing Cao"
  - literal: "Ruyu Liu"
  - literal: "Xiufeng Liu"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07369"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "lagrangian-conformal-quantile-forecasting"
    description: "A framework that treats one-sided conformal coverage requirements as constraints of a stochastic program with per-side pinball penalties, yielding a calibration-aware training loss and a pooled multiplier-type online margin update for quantile forecasts."
datasets:
  []
open_questions:
  - name: "pooled-update-dilution-localized-shifts"
    description: "How should an online conformal update be structured so that shifts confined to a small subset of variables or horizons are corrected without the noise of fully per-cell updates? The tradeoff between grouped, hierarchical, or sparse updates and pooled updates has not been characterized."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:23:29Z"
created_at: "2026-12-07T04:23:29Z"
---

# Coverage as a Constraint: Learning Dual-Ascent Calibration for Conformal Quantile Forecasting

**Authors**: Zhijin Wang, Senzhen Wu, Jing Cao, Ruyu Liu, Xiufeng Liu
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07369](https://arxiv.org/abs/2612.07369)

## Summary

Probabilistic time-series forecasting requires prediction intervals with distribution-free coverage guarantees, which split conformal prediction supplies through a frozen calibration constant that cannot adapt across horizons, variables, or drift. The paper introduces LaCQF, which formulates the two one-sided coverage requirements as constraints of a stochastic program whose exact penalties are per-side pinball objectives. From this formulation it derives a calibration-aware Lagrangian training loss, asymmetric per-(horizon, variable) margins warm-started by split conformal, and a pooled multiplier-type online margin update. The authors prove that the training loss is minimized at the nominal per-side quantiles, that the online update equals gradient descent after step-size rescaling, and that coverage tracking holds with an O(1/(γT)) bound under arbitrary shift. On eight benchmarks, LaCQF reaches near-nominal coverage (0.897) with the best Winkler score, and its intervals are narrower at matched coverage.

## Key Contributions

- LaCQF derives a calibration-aware Lagrangian training loss whose miss weight 2/α is proven unique for minimization at nominal per-side quantiles.
- A pooled, multiplier-type online margin update is shown to equal gradient descent on the training loss after explicit step-size rescaling.
- Across eight benchmarks with three seeds, LaCQF reaches 0.897 coverage versus 0.855-0.879 for no calibration, split conformal, and ACI on identical backbones.
- At matched coverage, LaCQF produces narrower intervals, with its Winkler score advantage growing with forecast horizon and number of variables.
- An ACI-type coverage-tracking bound of order O(1/(γT)) is established under arbitrary distribution shift for the deployed projected update.

## Open Questions & Future Work

- [[pooled-update-dilution-localized-shifts]]

## Key Concepts

- [[lagrangian-conformal-quantile-forecasting]]: A framework that treats one-sided conformal coverage requirements as constraints of a stochastic program with per-side pinball penalties, yielding a calibration-aware training loss and a pooled multiplier-type online margin update for quantile forecasts.

## Archivist Review

Approved only the core reusable framework concept (LaCQF as a Lagrangian coverage-constrained calibration template) and one open question about pooled conformal updates diluting localized drift, which bears on distribution shift in high-dimensional forecasting. The per-cell conditional coverage question was rejected as near-duplicative of existing conformal coverage questions in the vault. Datasets and the remaining concepts were rejected as paper-local, generic, or subcomponents of the overarching mechanism.

### Approved Concepts
- Lagrangian Conformal Quantile Forecasting (LaCQF): It unifies training-time calibration and online conformal margin adaptation under one Lagrangian derivation, a reusable template for coverage-constrained probabilistic forecasting.

### Approved Open Questions
- Pooled Updates Diluting Localized Drift: In high-dimensional forecasting, drift often affects only a few channels, and a calibration rule that cannot respond to localized shifts limits reliability where many variables are monitored.

### Rejected Candidates
- [open_question] Per-Cell Conditional Coverage Guarantees (`per-cell-conditional-conformal-coverage`) - duplicate_existing: Substantially overlaps with existing vault questions on conformal coverage guarantees and joint multi-step conformal coverage.

## Links

- [Abstract](https://arxiv.org/abs/2612.07369)
- [PDF](https://arxiv.org/pdf/2612.07369)

