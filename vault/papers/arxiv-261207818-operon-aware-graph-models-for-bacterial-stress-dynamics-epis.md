---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking"
description: "Predicting bacterial gene-expression responses to unseen environments and newly sequenced genomes is hard because prokaryotic regulation couples promoter sequence with polycistronic operon structure. The authors build a zero-leakage benchmark over 29 bacterial strains and four external species, with phylogenetic, project, and stress holdouts, and compare a supervised operon graph attention network (OperonGAT) against a self-supervised joint-embedding predictive world model (Op-JEPA). Supervised OperonGAT removes basal-expression shortcuts, leads direct gene-level forecasting, keeps about three-quarters of its correlation when unstressed baseline RNA-seq is withheld, and gives cross-species gains on top of a frozen bacterial promoter language model. Op-JEPA instead captures structured latent geometry, avoids representation collapse, separates epistatic from additive effects, and localizes disrupted transcription-factor regulons without knockout training data. Controlled transfer audits show persistent limits in cross-compendium transfer, additive dominance on unseen media-treatment combinations, and RNA-seq to microarray transfer."
resource: "https://arxiv.org/abs/2612.07818"
tags:
  - "graph-neural-networks"
  - "self-supervised-learning"
  - "representation-learning"
  - "world-models"
  - "transfer-learning"
  - "benchmarking"
  - "model-generalization"
  - "distribution-shift"
  - "data-limited"
  - "latent-dynamics"
timestamp: "2026-12-07T04:17:30Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Asmidisha Ghosh"
  - literal: "Aditya Sharma"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07818"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "compositional-condition-generalization"
    description: "Neural condition-conditioning architectures fail to beat a parameter-free additive baseline on held-out combinations of medium and treatment, even though each factor was seen separately in training. An open problem is whether factorized compositional operators that default to additivity and admit interactions only when supported by evidence can close this gap."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:17:30Z"
created_at: "2026-12-07T04:17:30Z"
---

# Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking

**Authors**: Asmidisha Ghosh, Aditya Sharma
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07818](https://arxiv.org/abs/2612.07818)

## Summary

Predicting bacterial gene-expression responses to unseen environments and newly sequenced genomes is hard because prokaryotic regulation couples promoter sequence with polycistronic operon structure. The authors build a zero-leakage benchmark over 29 bacterial strains and four external species, with phylogenetic, project, and stress holdouts, and compare a supervised operon graph attention network (OperonGAT) against a self-supervised joint-embedding predictive world model (Op-JEPA). Supervised OperonGAT removes basal-expression shortcuts, leads direct gene-level forecasting, keeps about three-quarters of its correlation when unstressed baseline RNA-seq is withheld, and gives cross-species gains on top of a frozen bacterial promoter language model. Op-JEPA instead captures structured latent geometry, avoids representation collapse, separates epistatic from additive effects, and localizes disrupted transcription-factor regulons without knockout training data. Controlled transfer audits show persistent limits in cross-compendium transfer, additive dominance on unseen media-treatment combinations, and RNA-seq to microarray transfer.

## Key Contributions

- A zero-leakage multi-species benchmark over 29 bacterial strains and four harmonized external species that controls for basal-expression shortcuts and transcription-factor name leakage
- OperonGAT, a supervised operon graph attention network, retains nearly three-quarters of its predictive correlation when unstressed baseline RNA-seq is withheld
- Op-JEPA, a self-supervised joint-embedding predictive model, prevents representation collapse and separates epistatic genetic-by-environment interactions from additive shifts
- Op-JEPA localizes disrupted transcription-factor regulons across Gram-negative and Gram-positive clades without knockout training data
- Controlled transfer audits identify three persistent boundaries: cross-compendium negative transfer, additive dominance on unseen media-treatment combinations, and failure to transfer between RNA-seq and microarray platforms

## Limitations

Transfer fails across compendia, on unseen media-treatment combinations (additive dominance), and between RNA-seq and microarray platforms.

## Open Questions & Future Work

- [[compositional-condition-generalization]]

## Archivist Review

No concepts were approved because the only concept candidates were paper-local model names whose reusable idea is already covered by existing vault notes. One open question was approved because compositional generalization to unseen condition combinations is a distribution-shift bottleneck likely to recur beyond this paper. The cross-compendium transfer question overlaps an existing dataset-inconsistency note, and the epistasis magnitude question is too narrow to justify a standalone note, so both were rejected. No dataset candidates were supplied, so none were approved.

### Approved Open Questions
- Compositional generalization to unseen condition combinations: Generalizing to unseen combinations of experimental factors is central to predicting responses in new environments, and it is unresolved whether standard conditioning schemes can do this.

### Rejected Candidates
- [concept] OperonGAT (`operongat`) - paper_local: Model name specific to this paper's architecture without evidence of broader reuse yet.
- [concept] Op-JEPA (`op-jepa`) - paper_local: Paper-specific adaptation of joint-embedding predictive architectures whose reusable idea is already covered by the general JEPA concept.
- [open_question] Cross-compendium negative transfer in bacterial perturbation models (`cross-compendium-negative-transfer`) - duplicate_existing: Heterogeneous joint-training degradation overlaps substantially with the existing dataset-inconsistency-in-joint-training open question.
- [open_question] Forecasting signed magnitude of genetic-by-environment epistasis (`quantitative-epistasis-magnitude-forecasting`) - low_impact: The question is narrow to bacterial genetic-by-environment perturbation data and is mainly limited by data density rather than a broadly reusable mechanism.

## Links

- [Abstract](https://arxiv.org/abs/2612.07818)
- [PDF](https://arxiv.org/pdf/2612.07818)

