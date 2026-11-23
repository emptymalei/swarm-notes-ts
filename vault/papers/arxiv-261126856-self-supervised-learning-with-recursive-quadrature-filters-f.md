---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Self-Supervised Learning with Recursive Quadrature Filters for Neural Time Series"
description: "The paper develops self-supervised pretraining for Recursive Quadrature Filter (RQF) encoders, biologically motivated complex-valued diagonal state-space models whose band-pass selectivity is set by learnable tuning frequency and bandwidth. Two prediction-error objectives are introduced: a windowed mode that predicts a later window's summary from the current window, and a dense mode in which the current state predicts future log-power. Pretrained encoders are used with a frozen or fine-tuned readout, and for multichannel EEG a shared per-channel encoder is combined by a spatial readout that uses electrode locations. Across four neural benchmarks with scalp or intracranial EEG, the approach performs close to state of the art with far fewer parameters. A 110k-parameter RQF system reaches 0.9247 AUROC on 100-s TUAB segments, above SAMBA at the same context with about nine times more parameters."
resource: "https://arxiv.org/abs/2611.26856"
tags:
  - "self-supervised-learning"
  - "state-space-models"
  - "eeg"
  - "time-series"
  - "representation-learning"
  - "efficient-training"
  - "biomedical-signal-processing"
timestamp: "2026-11-23T04:21:49Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Mirko Morello"
  - literal: "Shivang Rawat"
  - literal: "David J. Heeger"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26856"
paper_source: "arxiv"
architectures:
  - "state-space-models"
concepts:
  - name: "recursive-quadrature-filters"
    description: "Complex-valued, biologically motivated band-pass temporal filters parameterized by tuning frequency and bandwidth that form a special class of diagonal state-space models."
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:21:49Z"
created_at: "2026-11-23T04:21:49Z"
---

# Self-Supervised Learning with Recursive Quadrature Filters for Neural Time Series

**Authors**: Mirko Morello, Shivang Rawat, David J. Heeger
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26856](https://arxiv.org/abs/2611.26856)

## Summary

The paper develops self-supervised pretraining for Recursive Quadrature Filter (RQF) encoders, biologically motivated complex-valued diagonal state-space models whose band-pass selectivity is set by learnable tuning frequency and bandwidth. Two prediction-error objectives are introduced: a windowed mode that predicts a later window's summary from the current window, and a dense mode in which the current state predicts future log-power. Pretrained encoders are used with a frozen or fine-tuned readout, and for multichannel EEG a shared per-channel encoder is combined by a spatial readout that uses electrode locations. Across four neural benchmarks with scalp or intracranial EEG, the approach performs close to state of the art with far fewer parameters. A 110k-parameter RQF system reaches 0.9247 AUROC on 100-s TUAB segments, above SAMBA at the same context with about nine times more parameters.

## Key Contributions

- Self-supervised windowed and dense prediction objectives for pretraining RQF encoders on unlabeled time series
- Spatial readout that combines per-channel RQF representations using electrode locations for multichannel EEG and intracranial recordings
- A 110k-parameter RQF system achieves 0.9247 +/- 0.0022 test AUROC on 100-s TUAB segments, above SAMBA (0.9054) with 9x more parameters
- On 10-s segments the RQF system reaches 0.9040 +/- 0.0019 AUROC, comparable to EEG foundation models with 3.2M-369M parameters

## Key Concepts

- [[recursive-quadrature-filters]]: Complex-valued, biologically motivated band-pass temporal filters parameterized by tuning frequency and bandwidth that form a special class of diagonal state-space models.

## Archivist Review

The approval standard favored reusable mechanisms over paper-specific pipelines and benchmark results. Recursive Quadrature Filters were approved as a distinct, likely-to-recur encoder family absent from the vault. The EEG foundation-model comparison question duplicates an existing vault entry, and the phase-target question is narrow, single-seed, and paper-local, so neither was approved; TUAB is a routine benchmark and was rejected.

### Approved Concepts
- Recursive Quadrature Filters: They are the core encoder of the paper and provide the compact parameterization behind the reported parameter efficiency.

### Rejected Candidates
- [open_question] Isolating Oscillatory Inductive Bias (`isolating-oscillatory-inductive-bias-in-eeg-encoders`) - duplicate_existing: This overlaps substantially with the existing vault question eeg-fm-vs-ts-fm-utility on whether EEG foundation models outperform time-series foundation models and what drives their gains.
- [open_question] Representing Phase in Predictive Targets (`representing-phase-in-predictive-ssl-targets`) - paper_local: The question rests on a single-seed ablation of one phase-increment head and lacks evidence that it is a broader unresolved bottleneck beyond this paper.
- [dataset] TUAB (`tuab`) - low_impact: TUAB is a routine scalp EEG abnormality benchmark used for evaluation rather than a distinctive reusable dataset worth a standalone note.

## Links

- [Abstract](https://arxiv.org/abs/2611.26856)
- [PDF](https://arxiv.org/pdf/2611.26856)

