---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "FATES: Training-Free Multi-Scale Evidence Aggregation for Time-Series Anomaly Detection"
description: "Multivariate time-series anomaly detection is important for monitoring complex systems, but strong learning-based detectors typically require per-series gradient optimization, while classical training-free detectors trail them in accuracy. FATES scores sliding windows with three reference-relative statistics called witnesses: marginal variance deviation, the squared norm of the residual from a low-rank subspace estimated on reference windows, and subsequence-shape novelty. At each of four scales, the witness responses are smoothed and standardized, the two largest are averaged, and the scale scores are combined with fixed weights, requiring neither per-series optimization nor external pretraining. On the 180-series evaluation split of TSB-AD-M, FATES reaches a five-seed mean VUS-PR of 0.4968, the highest among 25 methods, with no statistically significant paired per-series difference from the training-based AxonAD. The reported result relies on transductive batch calibration, and cross-fitted reference-only calibration yields a lower score."
resource: "https://arxiv.org/abs/2612.18093"
tags:
  - "time-series-anomaly-detection"
  - "multivariate-time-series"
  - "anomaly-detection"
  - "multi-scale"
  - "residual-learning"
  - "evaluation-benchmark"
timestamp: "2026-12-14T04:24:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhixin Guo"
  - literal: "Hua Zhu"
  - literal: "Qi Shi"
  - literal: "Linqiang Ge"
  - literal: "Bendian Nie"
  - literal: "Yuanrui Zhao"
  - literal: "Xiaohan Li"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18093"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  - name: "TSB-AD-M"
    description: "Multivariate time-series anomaly detection benchmark with 17 source datasets; its 180-series evaluation split is the central evaluation resource for FATES, which reports five-seed mean VUS-PR against 25 methods, making it a specific, named, reusable benchmark for multivariate TSAD comparisons."
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:24:30Z"
created_at: "2026-12-14T04:24:30Z"
---

# FATES: Training-Free Multi-Scale Evidence Aggregation for Time-Series Anomaly Detection

**Authors**: Zhixin Guo, Hua Zhu, Qi Shi, Linqiang Ge, Bendian Nie, Yuanrui Zhao, Xiaohan Li
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18093](https://arxiv.org/abs/2612.18093)

## Summary

Multivariate time-series anomaly detection is important for monitoring complex systems, but strong learning-based detectors typically require per-series gradient optimization, while classical training-free detectors trail them in accuracy. FATES scores sliding windows with three reference-relative statistics called witnesses: marginal variance deviation, the squared norm of the residual from a low-rank subspace estimated on reference windows, and subsequence-shape novelty. At each of four scales, the witness responses are smoothed and standardized, the two largest are averaged, and the scale scores are combined with fixed weights, requiring neither per-series optimization nor external pretraining. On the 180-series evaluation split of TSB-AD-M, FATES reaches a five-seed mean VUS-PR of 0.4968, the highest among 25 methods, with no statistically significant paired per-series difference from the training-based AxonAD. The reported result relies on transductive batch calibration, and cross-fitted reference-only calibration yields a lower score.

## Key Contributions

- Introduces FATES, a training-free multi-scale detector that aggregates three reference-relative witnesses (marginal variance deviation, low-rank subspace residual norm, subsequence-shape novelty) without gradient optimization or pretraining.
- Achieves a five-seed mean VUS-PR of 0.4968 on the 180-series TSB-AD-M evaluation split, the highest among 25 compared methods.
- Reports no statistically significant paired per-series difference from the training-based AxonAD, indicating competitive accuracy without training.
- Reports a 9.9% higher mean VUS-PR than the strongest training-free baseline ExCal (0.4520), with the authors noting this margin is descriptive since ExCal lacks per-series results.
- Discloses that the headline result uses transductive batch calibration and that cross-fitted reference-only calibration yields a lower score.

## Limitations

The headline result relies on transductive batch calibration; cross-fitted reference-only calibration yields a lower score. The ExCal comparison is descriptive because ExCal has no per-series results, and the advantage over AxonAD is not statistically significant.

## Archivist Review

No concepts were approved because the analysis supplied none, and the paper's witness statistics and multi-scale aggregation are paper-specific design choices rather than broadly reusable concepts. Both open questions were rejected: label-free thresholding overlaps existing vault threshold-calibration questions, and sustained level-shift sensitivity is tied to a single weak result on one benchmark source. TSB-AD-M was approved as the single central named benchmark that supports the paper's headline evaluation claims and is not yet in the vault.

### Rejected Candidates
- [open_question] Label-free alarm thresholding for TSAD (`label-free-alarm-thresholding`) - duplicate_existing: Substantially overlaps existing vault open questions on anomaly thresholding (adaptive-thresholding-complex-dependence, automated-anomaly-thresholding-ran, adaptive-oracle-calibration), so it should reuse those rather than create a near-duplicate.
- [open_question] Detecting sustained level shifts without training (`sustained-level-shift-sensitivity`) - paper_local: The motivating evidence is a single weak per-source result (GHL) for this method, and the question is tied to FATES-specific witness design rather than a broader unresolved bottleneck.

## Datasets

- [[TSB-AD-M]]

## Links

- [Abstract](https://arxiv.org/abs/2612.18093)
- [PDF](https://arxiv.org/pdf/2612.18093)

