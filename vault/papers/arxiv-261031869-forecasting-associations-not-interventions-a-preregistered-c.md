---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Forecasting Associations, Not Interventions: A Preregistered Causal Audit of Covariate-Aware Time Series Foundation Models"
description: "This paper presents a causal audit of covariate-aware time-series foundation models (TSFMs), investigating whether they predict interventional effects or mere associative correlations. Through theoretical derivation and empirical testing of models like Chronos-2 and TimesFM-2.5, the author finds that TSFMs consistently fail to distinguish between association and intervention, tracking a derived 'confounding gap' more closely than statistical baselines. However, probing experiments reveal that the models' internal representations do capture true causal effects, leading to a proposed interventional post-training method that significantly reduces causal bias with minimal loss in forecasting accuracy."
resource: "https://arxiv.org/abs/2610.31869"
tags:
  - "time-series"
  - "foundation-models"
  - "causal-inference"
  - "in-context-learning"
  - "forecasting"
  - "theory"
  - "model-evaluation"
  - "distribution-shift"
  - "control-theory"
timestamp: "2026-10-26T04:38:32Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zong-Han Bai"
issued:
  date-parts:
    - [2026, 10, 22]

# Domain-specific custom fields
paper_id: "2610.31869"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "confounding-gap"
    description: "The difference between a model's estimated effect under observational training distributions versus its response under randomized (interventional) contexts."
  - name: "interventional-post-training"
    description: "A fine-tuning phase using synthetic interventional data to align foundation models from associative correlation-tracking to causal effect estimation."
datasets:
  - name: "DoTime"
    description: "A benchmark dataset specifically designed to evaluate the causal reasoning and forecasting capabilities of time-series models, often used to test if models can distinguish between correlation and causation."
open_questions:
  - name: "causal-response-scale-calibration"
    description: "How can the absolute scale of a model's predicted response to an intervention be calibrated across diverse physical dynamics without sacrificing generalized forecasting accuracy on non-interventional data?"
  - name: "large-magnitude-causal-extrapolation"
    description: "What mechanisms allow time-series foundation models to generalize causal reasoning to large-magnitude interventions (e.g., >4 standard deviations) that lie far outside the range of observed historical perturbations?"
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:38:32Z"
created_at: "2026-10-26T04:38:32Z"
---

# Forecasting Associations, Not Interventions: A Preregistered Causal Audit of Covariate-Aware Time Series Foundation Models

**Authors**: Zong-Han Bai
**Date**: 2026-10-22
**Paper ID**: [arxiv:2610.31869](https://arxiv.org/abs/2610.31869)

## Summary

This paper presents a causal audit of covariate-aware time-series foundation models (TSFMs), investigating whether they predict interventional effects or mere associative correlations. Through theoretical derivation and empirical testing of models like Chronos-2 and TimesFM-2.5, the author finds that TSFMs consistently fail to distinguish between association and intervention, tracking a derived 'confounding gap' more closely than statistical baselines. However, probing experiments reveal that the models' internal representations do capture true causal effects, leading to a proposed interventional post-training method that significantly reduces causal bias with minimal loss in forecasting accuracy.

## Key Contributions

- Proves theoretically that Bayes-optimal observational predictors respond to interventional queries associationally unless specific adjustment sets are used, deriving a 'confounding gap' reference line.
- Conducts a causal audit of major TSFMs (Chronos-2, TiRex-2, TabPFN-TS, TimesFM-2.5), revealing they track associative slopes ($R^2$ 0.90-1.00) and are often more confounded than simple regression.
- Uses linear probing to demonstrate that TSFM embeddings latentley capture the data-generating regime and true causal effects, even when the model's decoded forecasts ignore them.
- Develops an interventional post-training recipe using LoRA on synthetic data that reduces the confounding gap by ~60% while maintaining forecasting performance on the DoTime benchmark.

## Limitations

The interventional post-training requires a replay-distribution strategy to avoid significant degradation in general forecasting performance (MASE).

## Open Questions & Future Work

- [[causal-response-scale-calibration]]
- [[large-magnitude-causal-extrapolation]]

## Key Concepts

- [[confounding-gap]]: The difference between a model's estimated effect under observational training distributions versus its response under randomized (interventional) contexts.
- [[interventional-post-training]]: A fine-tuning phase using synthetic interventional data to align foundation models from associative correlation-tracking to causal effect estimation.

## Archivist Review

I have approved the two primary concepts (confounding-gap and interventional-post-training) as they represent the core theoretical and methodological contributions of the paper, providing both a metric for causal audits and a remediation strategy. I have also approved the two open questions regarding response scale calibration and extrapolation to large interventions, as these address fundamental bottlenecks in moving foundation models toward reliable physical control. The DoTime benchmark was approved as it is a recognized and critical benchmark for this sub-field.

### Approved Concepts
- Confounding Gap: It provides a formal theoretical and empirical metric for quantifying the degree to which a predictive model relies on spurious associations rather than causal mechanisms when answering 'what-if' queries.
- Interventional Post-Training: It establishes an alignment strategy specifically for time-series models, shifting them from associative prediction to causal reasoning without requiring massive retraining on real-world interventional data.

### Approved Open Questions
- Causal Response Scale Calibration: In applications like medical dosing or industrial control, the magnitude of the effect is as critical as the direction; uncalibrated scales prevent foundation models from being used as reliable policy simulators.
- Large-Magnitude Causal Extrapolation: Robustness to extreme 'what-if' scenarios is required for strategic planning and stress-testing systems against unprecedented shocks or major policy changes.

## Datasets

- [[DoTime]]

## Links

- [Abstract](https://arxiv.org/abs/2610.31869)
- [PDF](https://arxiv.org/pdf/2610.31869)

