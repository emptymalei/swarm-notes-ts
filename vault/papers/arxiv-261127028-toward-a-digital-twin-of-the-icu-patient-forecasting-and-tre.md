---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Toward a digital twin of the ICU patient: Forecasting and treatment response in a generative event model"
description: "The paper trains TWICE, a 79M-parameter decoder-only transformer, on ICU electronic health records from one academic health system (127,332 training patients, 1.57 billion tokens) to continue patient event sequences as a generative event model. Reading 19 clinical outcomes from 50 simulated futures with no task-specific training, TWICE reaches a mean AUROC of 0.836 on held-out patients, matching the best of 144 supervised configurations (0.834), and leads on events that change care within a day but trails on death. Generation fidelity, individual trajectory specificity, and pre-specified controls show that it reproduces drug side effects and is barely moved by an inert drug, while an opposite treatment shifts its forecasts in the direction of the correct one on treatment-targeted values. The authors position these results as a step toward a digital twin of the ICU patient."
resource: "https://arxiv.org/abs/2611.27028"
tags:
  - "digital-twin"
  - "clinical-prediction"
  - "icu-forecasting"
  - "ehr-analysis"
  - "transformer"
  - "generative-models"
  - "healthcare"
  - "clinical-data"
  - "causal-inference"
timestamp: "2026-11-23T04:20:46Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Zhuoyang Lyu"
  - literal: "Yiming Li"
  - literal: "Peter C. Hou"
  - literal: "Pengyu Hong"
  - literal: "Li Zhou"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.27028"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "generative-event-model"
    description: "A model trained to continue a patient's electronic health record as a sequence of clinical events, which can then be sampled to simulate possible futures and forecast outcomes."
datasets:
  []
open_questions:
  - name: "readout-compute-and-censoring-in-simulation"
    description: "Whether budget censoring is informative remains unresolved: futures that decide within a short budget may be biased toward early death or discharge. It is open how to set the token budget for long-horizon questions and how to correct censoring rather than merely lengthening the budget."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:20:46Z"
created_at: "2026-11-23T04:20:46Z"
---

# Toward a digital twin of the ICU patient: Forecasting and treatment response in a generative event model

**Authors**: Zhuoyang Lyu, Yiming Li, Peter C. Hou, Pengyu Hong, Li Zhou
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.27028](https://arxiv.org/abs/2611.27028)

## Summary

The paper trains TWICE, a 79M-parameter decoder-only transformer, on ICU electronic health records from one academic health system (127,332 training patients, 1.57 billion tokens) to continue patient event sequences as a generative event model. Reading 19 clinical outcomes from 50 simulated futures with no task-specific training, TWICE reaches a mean AUROC of 0.836 on held-out patients, matching the best of 144 supervised configurations (0.834), and leads on events that change care within a day but trails on death. Generation fidelity, individual trajectory specificity, and pre-specified controls show that it reproduces drug side effects and is barely moved by an inert drug, while an opposite treatment shifts its forecasts in the direction of the correct one on treatment-targeted values. The authors position these results as a step toward a digital twin of the ICU patient.

## Key Contributions

- TWICE, a 79M-parameter decoder-only generative event model trained on 1.57 billion tokens of ICU records, forecasts 19 clinical outcomes with mean AUROC 0.836 versus 0.834 for the best of 144 supervised configurations.
- Without task-specific training, simulated futures lead on events that change care within a day, while the model trails on in-hospital death.
- With fixed training data, more and longer simulated futures improve accuracy more than a 6.8-fold larger model does.
- Pre-specified controls show the model reproduces known drug side effects and is barely moved by an inert drug, supporting counterfactual plausibility.
- An opposite treatment moves forecasts of treatment-targeted values in the same direction as the correct treatment, a step toward patient-level treatment response simulation.

## Open Questions & Future Work

- [[readout-compute-and-censoring-in-simulation]]

## Key Concepts

- [[generative-event-model]]: A model trained to continue a patient's electronic health record as a sequence of clinical events, which can then be sampled to simulate possible futures and forecast outcomes.

## Archivist Review

The approval standard required a central, reusable concept or a substantial unresolved mechanism that is not already covered in the vault. Generative event models were approved as a distinct EHR forecasting framing that is central to the paper. The readout-censoring question was approved as a specific unresolved mechanism, while the counterfactual validity question was rejected as a near-duplicate of existing counterfactual forecasting evaluation notes; no datasets were approved because the training data is an unnamed institutional corpus.

### Approved Concepts
- Generative Event Model: The paper frames generative event models as the proposed path toward ICU digital twins and builds its evaluation around them.

### Approved Open Questions
- Readout budget and informative censoring: Sampling-based readout is the main inference cost of generative event models, and informative censoring can bias long-horizon risk estimates in ways that scaling the model alone does not reveal.

### Rejected Candidates
- [open_question] Counterfactual validity of generative event models (`counterfactual-validation-of-generative-event-models`) - duplicate_existing: It substantially overlaps with existing vault questions on counterfactual forecasting evaluation limitations and assumptions validation in causal forecasting.

## Links

- [Abstract](https://arxiv.org/abs/2611.27028)
- [PDF](https://arxiv.org/pdf/2611.27028)

