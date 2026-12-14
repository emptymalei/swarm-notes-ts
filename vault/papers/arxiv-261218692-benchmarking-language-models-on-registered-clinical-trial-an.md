---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Benchmarking Language Models on Registered Clinical Trial Analyses"
description: "This paper introduces a benchmark for predicting the statistical significance of individual registered analyses in clinical trials, labeling each analysis positive when the sponsor-posted p-value falls below 0.05 or, failing that, when the reported confidence interval excludes the null. The test set consists of analyses with results submitted in 2026, on which frontier language models reading registry text alone, fine-tuned open checkpoints of several sizes, and a TF-IDF gradient-boosting baseline are compared. Three of 25 models beat the baseline under a paired trial-clustered bootstrap with Holm correction, though a difference-in-differences analysis attributes no advantage to their knowledge-cutoff overlap with the test window, and the median model performs level with the baseline. Errors are mostly significant results predicted as non-significant, and the authors caution that pooled accuracy across label strata reflects mixture composition and that the scores are retrospective rather than forecasts."
resource: "https://arxiv.org/abs/2612.18692"
tags:
  - "clinical-prediction"
  - "large-language-models"
  - "benchmarking"
  - "clinical-data"
  - "statistical-validation"
  - "model-evaluation"
  - "evaluation-benchmarks"
  - "healthcare-ai"
timestamp: "2026-12-14T04:20:39Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Denis Sidorenko"
  - literal: "Vladimir Naumov"
  - literal: "Maksim Kuznetsov"
  - literal: "Stefan Pushkov"
  - literal: "Diana Zagirova"
  - literal: "Jianjiu Chen"
  - literal: "Chengchen Duan"
  - literal: "Vladimir Aladinskiy"
  - literal: "Alex Aliper"
  - literal: "Frank W. Pun"
  - literal: "Alex Zhavoronkov"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18692"
paper_source: "arxiv"
architectures:
  - "Transformer"
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-14T04:20:39Z"
created_at: "2026-12-14T04:20:39Z"
---

# Benchmarking Language Models on Registered Clinical Trial Analyses

**Authors**: Denis Sidorenko, Vladimir Naumov, Maksim Kuznetsov, Stefan Pushkov, Diana Zagirova, Jianjiu Chen, Chengchen Duan, Vladimir Aladinskiy, Alex Aliper, Frank W. Pun, Alex Zhavoronkov
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18692](https://arxiv.org/abs/2612.18692)

## Summary

This paper introduces a benchmark for predicting the statistical significance of individual registered analyses in clinical trials, labeling each analysis positive when the sponsor-posted p-value falls below 0.05 or, failing that, when the reported confidence interval excludes the null. The test set consists of analyses with results submitted in 2026, on which frontier language models reading registry text alone, fine-tuned open checkpoints of several sizes, and a TF-IDF gradient-boosting baseline are compared. Three of 25 models beat the baseline under a paired trial-clustered bootstrap with Holm correction, though a difference-in-differences analysis attributes no advantage to their knowledge-cutoff overlap with the test window, and the median model performs level with the baseline. Errors are mostly significant results predicted as non-significant, and the authors caution that pooled accuracy across label strata reflects mixture composition and that the scores are retrospective rather than forecasts.

## Key Contributions

- Defines a narrow, registry-derived label for each registered statistical analysis (posted p-value below 0.05, else CI excluding null), avoiding curator judgment of whole-trial success
- Evaluates 25 models including frontier LLMs, fine-tuned open checkpoints, and a TF-IDF gradient-boosting baseline on 2026-submitted analyses
- Finds only 3 of 25 models beat the baseline under paired trial-clustered bootstrap with Holm correction, with median model level with the baseline
- Shows that apparent advantage of models with knowledge cutoffs overlapping the test window disappears under difference-in-differences analysis
- Identifies that dominant errors are significant results called non-significant, and that error location depends on how the label is read from the record

## Limitations

Scores are retrospective since models were queried after results were posted, pooled accuracy across label strata may reflect mixture composition rather than prediction quality, and apparent knowledge-cutoff advantages are not confirmed by difference-in-differences analysis.

## Archivist Review

No candidate met the bar for a permanent standalone note. The approval standard was to accept only reusable concepts, substantial open bottlenecks, and specific named datasets central to evaluation claims. The paper's label construction and registry snapshot are paper-local, and the leakage-free forecasting question closely overlaps the existing memorization-versus-reasoning open question, so it was not approved.

### Rejected Candidates
- [concept] Registry-derived analysis label (`registry-derived-analysis-label`) - paper_local: The labeling rule is specific to this benchmark's construction and is not a broadly reusable concept.
- [open_question] Leakage-free prospective trial outcome forecasting (`exposure-free-forecasting-of-trial-outcomes`) - duplicate_existing: This overlaps closely with the existing llm-forecasting-memorization-vs-reasoning-bottleneck and leakage-audited-evaluation entries on contamination versus genuine forecasting skill.
- [open_question] Label provenance drives shared model errors (`shared-error-label-provenance-bias`) - paper_local: The question concerns whether this benchmark's own label-reading conventions cause the observed false negatives, which is specific to this paper's data rather than a broader unresolved bottleneck.
- [dataset] ClinicalTrials.gov registered trial analyses (2026 test set) (`clinicaltrials-gov-registered-analyses-2026-test-set`) - paper_local: This is a single registry snapshot used only for this paper's test set, not a standalone reusable named dataset.

## Links

- [Abstract](https://arxiv.org/abs/2612.18692)
- [PDF](https://arxiv.org/pdf/2612.18692)

