---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Do LLM-derived text features improve electricity price forecasts beyond document activity? Evidence from Australia's National Electricity Market"
description: "This paper investigates whether the improvements in electricity price forecasting attributed to LLM-derived text features are due to semantic content or simply the timing of document arrival. Using LightGBM and gpt-6-luna on Australian National Electricity Market data, the authors compare LLM features against a 'document activity reference' that uses only document counts and metadata. Their findings reveal that for news, document arrival frequency accounts for nearly all performance gains, while for operator notices, LLM features provide only marginal improvements beyond activity-based signals."
resource: "https://arxiv.org/abs/2610.32379"
tags:
  - "electricity-price-forecasting"
  - "time-series-forecasting"
  - "llm-adaptation"
  - "feature-extraction"
  - "model-evaluation"
  - "energy-forecasting"
  - "forecasting-accuracy"
timestamp: "2026-10-26T04:30:23Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Fanxing Ning"
  - literal: "Jianguo Zhu"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32379"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "document-activity-reference"
    description: "A baseline methodology for multimodal forecasting that uses document arrival counts and metadata to isolate the marginal value of semantic information from text-derived features."
datasets:
  - name: "Australia National Electricity Market (NEM) Notices"
    description: "A dataset of short-term market notices and operator-generated forecasts used for evaluating the impact of textual information on high-frequency electricity price predictions."
open_questions:
  - name: "forecast-sensitivity-to-extraction-errors"
    description: "How do different categories of LLM extraction errors (e.g., misidentified asset capacities vs. incorrect event timestamps) map to specific increases in downstream forecast loss? Understanding this sensitivity is crucial for designing robust error-correction layers or setting reliability thresholds for automated text-to-feature pipelines."
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:30:23Z"
created_at: "2026-10-26T04:30:23Z"
---

# Do LLM-derived text features improve electricity price forecasts beyond document activity? Evidence from Australia's National Electricity Market

**Authors**: Fanxing Ning, Jianguo Zhu
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32379](https://arxiv.org/abs/2610.32379)

## Summary

This paper investigates whether the improvements in electricity price forecasting attributed to LLM-derived text features are due to semantic content or simply the timing of document arrival. Using LightGBM and gpt-6-luna on Australian National Electricity Market data, the authors compare LLM features against a 'document activity reference' that uses only document counts and metadata. Their findings reveal that for news, document arrival frequency accounts for nearly all performance gains, while for operator notices, LLM features provide only marginal improvements beyond activity-based signals.

## Key Contributions

- Introduces the 'document activity reference' baseline to isolate the predictive value of text arrival timing from its semantic content in forecasting models.
- Quantifies that document counts alone capture approximately 83% of the MAE reduction achieved by LLM features in news-based electricity forecasting.
- Demonstrates that while semantic signals from operator notices provide marginal gains (0.14-0.52% MAE reduction) beyond activity counts, they still underperform relative to traditional price history benchmarks.
- Proposes that text-augmentation gains in time-series forecasting should always be reported against both a no-text model and an activity-controlled baseline to avoid overstating LLM utility.

## Limitations

The study finds that text-augmented models still underperform compared to operator pre-dispatch forecasts and simple price-history benchmarks in the Australian market.

## Open Questions & Future Work

- [[forecast-sensitivity-to-extraction-errors]]

## Key Concepts

- [[document-activity-reference]]: A baseline methodology for multimodal forecasting that uses document arrival counts and metadata to isolate the marginal value of semantic information from text-derived features.

## Archivist Review

The review focused on the paper's methodological contribution to attribution in multimodal forecasting. The 'document activity reference' was approved as a vital control concept for distinguishing between timing and content signals. An open question regarding the propagation of extraction errors to forecast loss was approved as it addresses a key bottleneck in hybrid system design. The Australian NEM notices dataset was approved as a specific named resource, while generic deployment questions and specific model versions were rejected to maintain vault focus.

### Approved Concepts
- Document Activity Reference: It establishes a necessary control to determine if the predictive power of text features comes from their semantic content or simply the timestamp/frequency of information arrival (event signals).

### Approved Open Questions
- Forecast Sensitivity to Extraction Errors: Quantifying sensitivity allows researchers to prioritize specific semantic improvements that yield the highest numerical forecasting accuracy rather than just improving general LLM extraction metrics.

### Rejected Candidates
- [concept] gpt-6-luna (`gpt-6-luna-extractor`) - paper_local: The specific model name is an implementation detail and does not represent a new reusable architecture or methodology.
- [open_question] Real-Time Validation of Text Features (`real-time-operational-validation-of-text-features`) - duplicate_existing: General deployment concerns such as latency and data revisions are already covered by existing open questions like 'real-world-forecasting-deployment' and 'leakage-audited-evaluation'.
- [dataset] WattClarity news (`wattclarity-news`) - low_impact: This appears to be a niche, domain-specific news source rather than a widely recognized benchmark dataset for the forecasting community.

## Datasets

- [[Australia National Electricity Market (NEM) Notices]]

## Links

- [Abstract](https://arxiv.org/abs/2610.32379)
- [PDF](https://arxiv.org/pdf/2610.32379)

