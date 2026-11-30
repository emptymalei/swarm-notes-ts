---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Measurement-Triggered Channel Memories for Irregularly Sampled Clinical and Wearable Time Series"
description: "The paper addresses classification of irregularly sampled multivariate time series, where the presence and timing of measurements carry information. The proposed model treats each record as a sequence of measurement events, with a per-channel slot updated only when that channel is observed, storing exact running statistics, a decaying value vector, and last-measurement time. A shared temporal state of decaying and rotating modes evolves over actual elapsed time between measurements, and per-channel learned thresholds are applied before cross-channel mixing. On the five standard splits of the P19 sepsis benchmark, the 62,681-parameter model achieves a test AUPRC of 63.9 ± 3.9 and AUROC of 91.6 ± 2.2, with ablations showing the temporal state and decaying value vectors contribute substantially to AUPRC. The model also outperforms gradient-boosted trees on per-channel statistics on most splits, and reaches competitive results on PAMAP2 activity recognition (97.8% accuracy) and P12 mortality (87.1 AUROC)."
resource: "https://arxiv.org/abs/2611.36001"
tags:
  - "irregular-time-series"
  - "multivariate-time-series"
  - "clinical-prediction"
  - "wearable-sensing"
  - "time-series-classification"
  - "healthcare"
  - "benchmark"
  - "state-space-models"
timestamp: "2026-11-30T04:20:50Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Tero Keski-Valkama"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36001"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "comparability-of-single-split-and-five-split-benchmarks"
    description: "It remains unresolved how to rank methods evaluated under different protocols on the same datasets, and whether single-split results with multiple seeds can be meaningfully compared with five-split results. Reconciling these settings would require standardised protocols or re-running methods under a shared setting."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:20:50Z"
created_at: "2026-11-30T04:20:50Z"
---

# Measurement-Triggered Channel Memories for Irregularly Sampled Clinical and Wearable Time Series

**Authors**: Tero Keski-Valkama
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36001](https://arxiv.org/abs/2611.36001)

## Summary

The paper addresses classification of irregularly sampled multivariate time series, where the presence and timing of measurements carry information. The proposed model treats each record as a sequence of measurement events, with a per-channel slot updated only when that channel is observed, storing exact running statistics, a decaying value vector, and last-measurement time. A shared temporal state of decaying and rotating modes evolves over actual elapsed time between measurements, and per-channel learned thresholds are applied before cross-channel mixing. On the five standard splits of the P19 sepsis benchmark, the 62,681-parameter model achieves a test AUPRC of 63.9 ± 3.9 and AUROC of 91.6 ± 2.2, with ablations showing the temporal state and decaying value vectors contribute substantially to AUPRC. The model also outperforms gradient-boosted trees on per-channel statistics on most splits, and reaches competitive results on PAMAP2 activity recognition (97.8% accuracy) and P12 mortality (87.1 AUROC).

## Key Contributions

- Per-channel measurement-triggered memory slots that update only when a channel is observed, preserving exact running statistics and last-measurement time.
- Channel-specific learned thresholds applied before cross-channel mixing, with a shared temporal state propagated over real elapsed time between measurements.
- On P19 sepsis prediction, achieves AUPRC 63.9 ± 3.9 (highest published under the protocol, next best 62.3) and AUROC 91.6 ± 2.2 with only 62,681 parameters.
- Outperforms gradient-boosted trees fitted to the same per-channel statistics by 2.1 ± 1.8 AUPRC points on four of five splits, with a second-host rerun leading on all five.
- Reports 97.8 ± 0.7 accuracy on PAMAP2 (46,316 parameters) and 87.1 AUROC on P12 mortality, both slightly behind the best published results.

## Limitations

All results are research benchmark results on public retrospective data.

## Open Questions & Future Work

- [[comparability-of-single-split-and-five-split-benchmarks]]

## Archivist Review

No concept candidates were proposed, and the measurement-triggered channel memory is specific to this paper, so none were approved. The comparability question is approved because it names a protocol gap that affects leaderboard claims across irregular time series papers. The per-split reporting question and the P19 and PAMAP2 datasets were rejected as reporting practice and routine benchmarks, respectively.

### Approved Open Questions
- Comparability of single-split and five-split benchmark results: State-of-the-art claims on P19 depend on which protocol a method follows, so leaderboard rankings can mislead unless the protocol gap is resolved.

### Rejected Candidates
- [open_question] Per-split reporting for paired baseline tests (`per-split-reporting-for-paired-baseline-tests`) - low_impact: Reporting per-split values is a practical reporting convention rather than a substantial unresolved research bottleneck.
- [dataset] P19 (`p19`) - generic: P19 is a routine, widely used sepsis benchmark whose use here is standard rather than a reusable standalone resource.
- [dataset] PAMAP2 (`pamap2`) - generic: PAMAP2 is a routine wearable activity recognition benchmark used only as a standard evaluation point.

## Links

- [Abstract](https://arxiv.org/abs/2611.36001)
- [PDF](https://arxiv.org/pdf/2611.36001)

