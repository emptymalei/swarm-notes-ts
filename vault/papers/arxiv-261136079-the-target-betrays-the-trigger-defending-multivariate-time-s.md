---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks"
description: "The paper studies training-data backdoor attacks on multivariate time-series forecasters, where a trigger in the input causes attacker-chosen future predictions while clean accuracy is preserved. It observes that poisoned training targets leave evidence that exceeds phase-matched natural dynamics, even under adaptive attackers that diversify target shapes. The proposed defence, SafeTime, tests candidate target intervals against same-phase natural references and relabels suspicious channels before victim training, requiring no clean data, reference model, trigger, or labels. Across five datasets, six forecasting architectures, and four published attacks, SafeTime reduces implanted effects from up to 0.998 to at most 0.096 while usually lowering clean forecasting error."
resource: "https://arxiv.org/abs/2611.36079"
tags:
  - "time-series-forecasting"
  - "multivariate-time-series"
  - "robustness"
  - "adversarial-attacks"
  - "model-training"
timestamp: "2026-11-30T04:19:57Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Chibueze Peace Obioma"
  - literal: "Youcheng Sun"
  - literal: "Edoardo Manino"
  - literal: "Mustafa A. Mustafa"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36079"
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
processed_at: "2026-11-30T04:19:57Z"
created_at: "2026-11-30T04:19:57Z"
---

# The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks

**Authors**: Chibueze Peace Obioma, Youcheng Sun, Edoardo Manino, Mustafa A. Mustafa
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36079](https://arxiv.org/abs/2611.36079)

## Summary

The paper studies training-data backdoor attacks on multivariate time-series forecasters, where a trigger in the input causes attacker-chosen future predictions while clean accuracy is preserved. It observes that poisoned training targets leave evidence that exceeds phase-matched natural dynamics, even under adaptive attackers that diversify target shapes. The proposed defence, SafeTime, tests candidate target intervals against same-phase natural references and relabels suspicious channels before victim training, requiring no clean data, reference model, trigger, or labels. Across five datasets, six forecasting architectures, and four published attacks, SafeTime reduces implanted effects from up to 0.998 to at most 0.096 while usually lowering clean forecasting error.

## Key Contributions

- SafeTime, a data-level defence that relabels suspicious target intervals by comparing them against same-phase natural references before victim training, requiring no clean data, reference model, or trigger specification.
- Reduces attack implanted effects from up to 0.998 to at most 0.096 across five datasets, six forecasting architectures, and four published backdoor attacks, while lowering clean forecasting error in most configurations.
- Under a budgeted adaptive white-box search, full multichannel poisons retain implanted effects of 0.73 to 0.95 before defence but only 0.003 to 0.015 after relabelling and retraining.

## Archivist Review

Candidates were judged against the bar of permanent, reusable vault notes. No concepts were proposed as candidates for approval beyond the paper-specific SafeTime defence, which is a named method rather than a broadly recurring mechanism, so it was not approved. The two open questions are specific and tied to this paper's averaging argument and cross-channel redundancy, and they fall outside the reusable distribution-shift or long-horizon themes, so they were rejected as paper-local. No named datasets were central enough to justify standalone notes.

### Rejected Candidates
- [open_question] False flags on few-channel series (`false-flags-on-few-channel-series`) - paper_local: The issue is tied to this defence's relabelling rule and cross-channel reconstruction, and is too specific to this method to stand as a broader unresolved bottleneck.
- [open_question] Detecting zero-mean context-dependent backdoors (`context-dependent-zero-mean-backdoors`) - not_reusable: The question is defined by the averaging argument of this paper's detection principle and does not clearly extend beyond backdoor defence in a way that recurs across forecasting papers.
- [concept] SafeTime (`safetime`) - paper_local: SafeTime is a paper-specific defence method and its name is local to this work rather than a reusable forecasting mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2611.36079)
- [PDF](https://arxiv.org/pdf/2611.36079)

