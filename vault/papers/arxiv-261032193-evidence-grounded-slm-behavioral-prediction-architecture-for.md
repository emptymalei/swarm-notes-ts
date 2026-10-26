---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Evidence-Grounded SLM Behavioral Prediction Architecture for Future Assistance Use"
description: "This paper addresses the difficulty of using Small Language Models (SLMs) for reliable, on-device prediction of user assistance needs. The authors introduce ELBP, a four-layer architecture that transforms raw interaction events into structured dual-view representations to facilitate SLM reasoning. Experimental results using Qwen2.5-3B demonstrate that ELBP significantly outperforms traditional prompting and XGBoost baselines while improving model calibration and reliability through a dedicated evidence-verification and abstention layer."
resource: "https://arxiv.org/abs/2610.32193"
tags:
  - "large-language-models"
  - "sequential-forecasting"
  - "reliability"
  - "human-behavior-analysis"
  - "computational-efficiency"
  - "decision-support"
  - "uncertainty-quantification"
  - "time-series-forecasting"
timestamp: "2026-10-26T04:33:25Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Adeyemi Adeseye"
  - literal: "Aisvarya Adeseye"
  - literal: "Hannu Tenhunen"
  - literal: "Jouni Isoaho"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32193"
paper_source: "arxiv"
architectures:
  - "transformer"
concepts:
  - name: "elbp"
    description: "A four-layer architecture for on-device Small Language Models that combines deterministic event processing with dual-view representations and evidence-based verification for reliable behavioral forecasting."
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:33:25Z"
created_at: "2026-10-26T04:33:25Z"
---

# Evidence-Grounded SLM Behavioral Prediction Architecture for Future Assistance Use

**Authors**: Adeyemi Adeseye, Aisvarya Adeseye, Hannu Tenhunen, Jouni Isoaho
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32193](https://arxiv.org/abs/2610.32193)

## Summary

This paper addresses the difficulty of using Small Language Models (SLMs) for reliable, on-device prediction of user assistance needs. The authors introduce ELBP, a four-layer architecture that transforms raw interaction events into structured dual-view representations to facilitate SLM reasoning. Experimental results using Qwen2.5-3B demonstrate that ELBP significantly outperforms traditional prompting and XGBoost baselines while improving model calibration and reliability through a dedicated evidence-verification and abstention layer.

## Key Contributions

- Proposed the Evidence-Grounded Local Behavioral Prediction (ELBP) architecture, specifically designed for running on-device behavioral forecasting using Small Language Models (SLMs) of 3B parameters or fewer.
- Achieved a 15.9% relative F1-score improvement over raw-event prompting and outperforming XGBoost by 17.6% using a structured dual-view behavioral representation.
- Implemented an evidence verification and abstention mechanism that reduced Expected Calibration Error (ECE) by 43.2% and increased selective F1-score to 0.84 at 91% coverage.

## Limitations

The study evaluates models up to 3B parameters; it is unclear how the ELBP architecture scales to larger models or more complex multi-device interaction environments.

## Key Concepts

- [[elbp]]: A four-layer architecture for on-device Small Language Models that combines deterministic event processing with dual-view representations and evidence-based verification for reliable behavioral forecasting.

## Archivist Review

I approved ELBP as a central architectural contribution that addresses the specific challenges of using Small Language Models for behavioral forecasting, such as reliability and calibration. The architecture's use of dual-view representations and verification layers is a distinct, reusable design pattern. I rejected the open question regarding generalizability as it represents a standard request for more diverse data/experiments without identifying a unique technical bottleneck. No datasets were approved as none were specifically named in the provided text.

### Approved Concepts
- Evidence-Grounded Local Behavioral Prediction (ELBP): It addresses the reliability and calibration of Small Language Models (SLMs) in on-device behavioral forecasting, which is critical for privacy-preserving assistance systems in high-stakes environments.

### Rejected Candidates
- [open_question] ELBP Generalizability Across Behavioral Domains (`elbp-cross-domain-generalizability`) - generic: This candidate asks for more experiments across different datasets and domains, which is considered boilerplate future work rather than a specific unresolved technical mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2610.32193)
- [PDF](https://arxiv.org/pdf/2610.32193)

