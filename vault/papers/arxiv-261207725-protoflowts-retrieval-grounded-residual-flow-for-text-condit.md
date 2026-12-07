---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "ProtoFlowTS: Retrieval-Grounded Residual Flow for Text-Conditioned Time Series Generation"
description: "ProtoFlowTS generates time series from natural-language descriptions using a three-stage route-retrieve-refine pipeline. A VQ-VAE latent space is first learned from time series alone, then a frozen training-only prototype repository is built. Each text query is routed to semantic prototype families, a family-aware latent start state is retrieved, and a learnable residual latent flow models the query-specific correction on top of that initialization. Across six benchmarks, the method improves the alignment-fidelity trade-off over recent text-conditioned time series generators, and embedding-space, transfer, and anti-copy analyses indicate the gains come from better latent localization rather than direct memorization."
resource: "https://arxiv.org/abs/2612.07725"
tags:
  - "time-series-generation"
  - "flow-matching"
  - "latent-space-modeling"
  - "retrieval-augmented-generation"
  - "multimodal-learning"
  - "generative-modeling"
  - "time-series"
timestamp: "2026-12-07T04:18:06Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Wei Li"
  - literal: "Jingge Xiao"
  - literal: "Xiaofan Li"
  - literal: "Li Sheng"
  - literal: "Meng Li"
  - literal: "Haipeng Dai"
  - literal: "Guihai Chen"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07725"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "adaptive-prototype-repository-shifted-domains"
    description: "Designing repositories that adapt over time, for example by incrementally updating prototype families, re-clustering, or re-anchoring to new data, so that retrieval-grounded generators remain effective on evolving data collections and sparse or shifted target domains where a static training-split bank may be poorly matched."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:18:06Z"
created_at: "2026-12-07T04:18:06Z"
---

# ProtoFlowTS: Retrieval-Grounded Residual Flow for Text-Conditioned Time Series Generation

**Authors**: Wei Li, Jingge Xiao, Xiaofan Li, Li Sheng, Meng Li, Haipeng Dai, Guihai Chen
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07725](https://arxiv.org/abs/2612.07725)

## Summary

ProtoFlowTS generates time series from natural-language descriptions using a three-stage route-retrieve-refine pipeline. A VQ-VAE latent space is first learned from time series alone, then a frozen training-only prototype repository is built. Each text query is routed to semantic prototype families, a family-aware latent start state is retrieved, and a learnable residual latent flow models the query-specific correction on top of that initialization. Across six benchmarks, the method improves the alignment-fidelity trade-off over recent text-conditioned time series generators, and embedding-space, transfer, and anti-copy analyses indicate the gains come from better latent localization rather than direct memorization.

## Key Contributions

- Introduces a route-retrieve-refine framework that separates semantic grounding, prototype localization, and waveform synthesis instead of learning a single direct text-to-signal mapping.
- Builds a frozen, training-only prototype repository in a VQ-VAE latent space and uses semantic prototype families to retrieve a family-aware latent start state for each query.
- Treats the retrieved prototype as an initialization and learns a residual latent flow that models the remaining query-specific correction.
- Reports improved alignment-fidelity trade-offs over recent text-conditioned time series generators across six benchmarks.
- Provides embedding-space, transfer, and anti-copy analyses showing that routing-guided retrieval improves latent localization without collapsing into memorization.

## Open Questions & Future Work

- [[adaptive-prototype-repository-shifted-domains]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. The single open-question candidate was approved because it names a specific mechanism (incremental updating, re-clustering, or re-anchoring of a frozen retrieval repository) and targets distribution shift, which is a recurring unresolved issue. It is distinct from the existing adaptive-prototype-allocation-strategies question, which concerns allocation rather than repository maintenance under shift.

### Approved Open Questions
- Adaptive Prototype Repository for Shifted Domains: Frozen retrieval banks built from training splits may fail when data distributions drift or target domains are sparse, and the authors identify adaptive repository construction as a key unresolved direction.

## Links

- [Abstract](https://arxiv.org/abs/2612.07725)
- [PDF](https://arxiv.org/pdf/2612.07725)

