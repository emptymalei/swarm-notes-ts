---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "COMPASS: Cross-modal Observation with Multi-Path Adaptive Stopping and Selection for Early Time Series Classification"
description: "COMPASS addresses early time-series classification in multimodal settings, where modality-specific and fused branches may differ in predictive ability at the same observed prefix. The framework preserves two modality-associated temporal branches and one fusion branch, trained with cross-modal feature exchange, gated fusion, and branch-wise supervision at every prefix. A second stage learns a shared four-action controller that either continues observation or terminates through one of the frozen branches, jointly deciding when to stop and which branch predicts. Evaluated on six physiological and wearable datasets against multimodal adaptations of five ETSC baselines, COMPASS achieves the best average ranks in accuracy-earliness harmonic mean, AUROC, and earliness within that comparison set. At identical stopping times, branch selection improves mean accuracy over fusion readout on five of six datasets, with gains of 2.35 and 2.16 points on ISRUC-Sleep and UCDDB."
resource: "https://arxiv.org/abs/2611.27065"
tags:
  - "time-series-classification"
  - "multi-modal-learning"
  - "multimodal"
  - "early-warning-systems"
  - "wearable-sensing"
  - "clinical-data"
  - "multi-objective-optimization"
  - "reinforcement-learning"
  - "attention-mechanism"
timestamp: "2026-11-23T04:20:13Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Cheng-En Chung"
  - literal: "Yujia Wu"
  - literal: "Oscar Tai-Yuan Chen"
  - literal: "Vincent S. Tseng"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27065"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "adaptive-waiting-early-decisions"
    description: "How should an early classifier learn to deliberately wait, i.e., to defer commitment until later prefixes carry sufficient evidence, when stopping policies collapse to the first decision point? Open issues include designing objectives or controller structures that reward informed delays, and determining whether such adaptive waiting improves the accuracy-earliness balance in multimodal settings where modalities become informative at different times."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:20:13Z"
created_at: "2026-11-23T04:20:13Z"
---

# COMPASS: Cross-modal Observation with Multi-Path Adaptive Stopping and Selection for Early Time Series Classification

**Authors**: Cheng-En Chung, Yujia Wu, Oscar Tai-Yuan Chen, Vincent S. Tseng
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27065](https://arxiv.org/abs/2611.27065)

## Summary

COMPASS addresses early time-series classification in multimodal settings, where modality-specific and fused branches may differ in predictive ability at the same observed prefix. The framework preserves two modality-associated temporal branches and one fusion branch, trained with cross-modal feature exchange, gated fusion, and branch-wise supervision at every prefix. A second stage learns a shared four-action controller that either continues observation or terminates through one of the frozen branches, jointly deciding when to stop and which branch predicts. Evaluated on six physiological and wearable datasets against multimodal adaptations of five ETSC baselines, COMPASS achieves the best average ranks in accuracy-earliness harmonic mean, AUROC, and earliness within that comparison set. At identical stopping times, branch selection improves mean accuracy over fusion readout on five of six datasets, with gains of 2.35 and 2.16 points on ISRUC-Sleep and UCDDB.

## Key Contributions

- A two-stage COMPASS framework with two modality-associated temporal branches and one gated fusion branch, trained with branch-wise supervision at every prefix
- A shared four-action controller that jointly learns when to stop and which frozen branch provides the final prediction
- Best average ranks in accuracy-earliness harmonic mean, AUROC, and earliness against multimodal adaptations of five ETSC baselines across six physiological and wearable datasets
- At identical stopping times, branch selection improves mean accuracy over fusion readout on five of six datasets, with gains of 2.35 pp on ISRUC-Sleep and 2.16 pp on UCDDB

## Open Questions & Future Work

- [[adaptive-waiting-early-decisions]]

## Archivist Review

No concept candidates were supplied by the analysis, so none could be approved. The adaptive-waiting question was approved because it names a recurring failure mode of learned stopping policies (early commitment) that extends beyond this paper's framework. The progress-gate and branch-selection interaction was rejected as paper-local, and the ISRUC-Sleep and UCDDB datasets were rejected as routine evaluation datasets without a reusable standalone rationale.

### Approved Open Questions
- Adaptive Waiting in Early Classification: In multimodal physiological settings, most learned decisions occur at the first decision point, so low earliness can reflect early commitment rather than informed observation. Whether adaptive waiting improves the trade-off is a central unresolved question for early classification policies.

### Rejected Candidates
- [open_question] Progress Gating and Branch Selection Interaction (`progress-gate-branch-selection-interaction`) - paper_local: The question concerns the specific interaction between this paper's progress gate and its branch controller, which is a paper-local design detail rather than a broader unresolved bottleneck.
- [dataset] ISRUC-Sleep (`ISRUC-Sleep`) - low_impact: ISRUC-Sleep is a routine physiological sleep benchmark used here only as one of six evaluation datasets, with no distinct reusable note value.
- [dataset] UCDDB (`UCDDB`) - low_impact: UCDDB is a routine wearable/physiological evaluation dataset used here only for a reported accuracy gain, offering no standalone reusable note value.

## Links

- [Abstract](https://arxiv.org/abs/2611.27065)
- [PDF](https://arxiv.org/pdf/2611.27065)

