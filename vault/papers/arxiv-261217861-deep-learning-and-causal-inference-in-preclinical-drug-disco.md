---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Deep Learning and Causal Inference in Preclinical Drug Discovery: From Prediction to Causal Evidence"
description: "This critical narrative review argues that predicting a phenotype, forecasting a perturbation response, estimating an intervention effect, and identifying a biological mechanism are distinct scientific tasks that deep learning models do not automatically resolve. It introduces causal inference concepts and surveys deep learning, causal representations, single-cell perturbation experiments, dose-response modeling, and biological knowledge graphs in preclinical drug discovery. An illustrative purposive assessment of eight studies and methodological benchmarks informs an estimand-first framework linking scientific questions, experimental design, identification assumptions, model comparisons, and validation, though the sample is not a systematic search or validated scoring instrument. The authors conclude that predictive performance does not establish causal identification, and that independent biological validation, uncertainty assessment, and prospective comparisons of model-guided interventions are priorities for reliable preclinical decisions."
resource: "https://arxiv.org/abs/2612.17861"
tags:
  - "causal-inference"
  - "deep-learning"
  - "scientific-machine-learning"
  - "causal-discovery"
  - "model-evaluation"
  - "uncertainty-quantification"
  - "machine-learning-applications"
timestamp: "2026-12-14T04:26:10Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Siddhesh Kulkarni"
  - literal: "Carter Allen"
  - literal: "Miles Xi"
  - literal: "Leon Shi"
  - literal: "Yushi Liu"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.17861"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "achieved-knockdown-vs-assigned-guide-effects"
    description: "Randomized guide assignment identifies an intention-to-treat style effect of the assigned guide on expression, but the effect of realized knockdown depth on downstream expression remains confounded by cell state such as cell-cycle phase, chromatin context, and baseline expression. Identifying the causal effect of achieved knockdown intensity requires instrumental-variable style assumptions, which can be violated by off-target guide activity and CRISPR machinery effects, or alternative designs such as randomizing guide strength across attenuated guide libraries. Open work includes determining whether flexible estimators can improve inference on knockdown intensity without conflating it with randomized assignment, under defensible and replicate-aware assumptions."
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:26:10Z"
created_at: "2026-12-14T04:26:10Z"
---

# Deep Learning and Causal Inference in Preclinical Drug Discovery: From Prediction to Causal Evidence

**Authors**: Siddhesh Kulkarni, Carter Allen, Miles Xi, Leon Shi, Yushi Liu
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.17861](https://arxiv.org/abs/2612.17861)

## Summary

This critical narrative review argues that predicting a phenotype, forecasting a perturbation response, estimating an intervention effect, and identifying a biological mechanism are distinct scientific tasks that deep learning models do not automatically resolve. It introduces causal inference concepts and surveys deep learning, causal representations, single-cell perturbation experiments, dose-response modeling, and biological knowledge graphs in preclinical drug discovery. An illustrative purposive assessment of eight studies and methodological benchmarks informs an estimand-first framework linking scientific questions, experimental design, identification assumptions, model comparisons, and validation, though the sample is not a systematic search or validated scoring instrument. The authors conclude that predictive performance does not establish causal identification, and that independent biological validation, uncertainty assessment, and prospective comparisons of model-guided interventions are priorities for reliable preclinical decisions.

## Key Contributions

- Proposes an estimand-first framework linking scientific questions, experimental design, identification assumptions, model comparisons, and validation for preclinical deep learning studies
- Distinguishes prediction of phenotypes and perturbation responses from estimation of intervention effects and identification of biological mechanisms
- Reviews causal representation learning, single-cell perturbation modeling, dose-response modeling, and biological knowledge graphs through an illustrative assessment of eight studies
- Argues that model choice should depend on the intended experimental decision, credible alternatives, and evidence appropriate to the claim

## Limitations

The evidence sample is an illustrative purposive assessment rather than a systematic literature search or validated scoring instrument.

## Open Questions & Future Work

- [[achieved-knockdown-vs-assigned-guide-effects]]

## Archivist Review

No concepts or datasets were proposed for this paper, so none were approved. The one open question that passed the bar is a specific, unresolved causal identification bottleneck (realized versus assigned perturbation effects in pooled screens) that is reusable beyond this review. The knowledge-graph question was rejected because it overlaps with existing vault questions on graph construction and is not distinct enough to warrant a new note.

### Approved Open Questions
- Assigned Guide Versus Achieved Knockdown: Many perturbation analyses treat guide assignment as the intervention of interest, so separating assigned-guide effects from realized-knockdown effects determines which causal claims pooled screens can support.

### Rejected Candidates
- [open_question] Knowledge Graph Contribution to Perturbation Prediction (`knowledge-graph-contribution-to-perturbation-models`) - duplicate_existing: It overlaps substantially with existing vault open questions on graph construction and evaluation of alternative graphs, and is bounded to biomedical knowledge-graph priors.

## Links

- [Abstract](https://arxiv.org/abs/2612.17861)
- [PDF](https://arxiv.org/pdf/2612.17861)

