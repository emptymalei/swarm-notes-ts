---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "MiSTR: Adaptively Mixing Spatiotemporal Resolution for Satellite Image Time Series"
description: "Earth Observation satellites collect image time series at multiple spatial and temporal scales, yet current transformer models encode these inputs at a single fixed spatiotemporal resolution, which is inefficient for some tasks and inaccurate for others. The proposed Mixed Spatiotemporal Resolution (MiSTR) method first runs a full low-resolution pass to produce coarse features and predictions and to select where and when higher resolution is needed. A sparse high-resolution pass then adds tokens only at the selected spatiotemporal points to refine predictions. Across five datasets covering crop-type segmentation, biomass and yield regression, and flood detection, MiSTR gives a better computation-performance tradeoff than fixed-resolution processing and outperforms token merging, adaptive tokenization, and feature upsampling baselines. On long-series flood tracking it matches or exceeds fixed-resolution accuracy with 7x less computation."
resource: "https://arxiv.org/abs/2611.36536"
tags:
  - "spatiotemporal"
  - "time-series"
  - "transformers"
  - "efficient-training"
  - "computer-vision"
  - "remote-sensing"
  - "spatio-temporal-modeling"
  - "efficiency"
timestamp: "2026-11-30T04:18:05Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Tim G. Zhou"
  - literal: "Anthony Fuller"
  - literal: "Avery Ma"
  - literal: "Geoff Pleiss"
  - literal: "Evan Shelhamer"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36536"
paper_source: "arxiv"
architectures:
  - "transformer"
concepts:
  - name: "mixed-spatiotemporal-resolution"
    description: "A two-pass transformer scheme that adaptively allocates high-resolution tokens to selected spatiotemporal locations after a coarse low-resolution pass over satellite image time series."
datasets:
  []
open_questions:
  - name: "adaptive-spatiotemporal-resolution-selection"
    description: "Heuristic selectors based on predictive uncertainty and attention scores are cheap and effective, but better or learned selectors (possibly encoding domain expertise or trained end-to-end with new parameters) could widen the accuracy-compute advantage; it remains open whether such selectors outperform heuristics and how to learn them without added cost."
  - name: "multi-level-and-resolution-selection-adaptive-tokens"
    description: "Extending two-level coarse-to-fine re-encoding to more than two levels of spatiotemporal resolution, and selecting not only where and when but also at which resolution or which sensor to encode, is an unresolved extension of the approach."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:18:05Z"
created_at: "2026-11-30T04:18:05Z"
---

# MiSTR: Adaptively Mixing Spatiotemporal Resolution for Satellite Image Time Series

**Authors**: Tim G. Zhou, Anthony Fuller, Avery Ma, Geoff Pleiss, Evan Shelhamer
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36536](https://arxiv.org/abs/2611.36536)

## Summary

Earth Observation satellites collect image time series at multiple spatial and temporal scales, yet current transformer models encode these inputs at a single fixed spatiotemporal resolution, which is inefficient for some tasks and inaccurate for others. The proposed Mixed Spatiotemporal Resolution (MiSTR) method first runs a full low-resolution pass to produce coarse features and predictions and to select where and when higher resolution is needed. A sparse high-resolution pass then adds tokens only at the selected spatiotemporal points to refine predictions. Across five datasets covering crop-type segmentation, biomass and yield regression, and flood detection, MiSTR gives a better computation-performance tradeoff than fixed-resolution processing and outperforms token merging, adaptive tokenization, and feature upsampling baselines. On long-series flood tracking it matches or exceeds fixed-resolution accuracy with 7x less computation.

## Key Contributions

- Two-pass adaptive transformer that runs a full low-resolution pass and then a sparse high-resolution pass at selected spatiotemporal tokens for satellite image time series.
- Outperforms token merging, adaptive tokenization, and feature upsampling methods designed for RGB images and videos across PASTIS, PLANTEUR, BioMassters, YieldSAT, and GEOID-Flood.
- On long-series flood tracking on GEOID-Flood, outperforms fixed-resolution processing with 7x less computation.

## Open Questions & Future Work

- [[adaptive-spatiotemporal-resolution-selection]]
- [[multi-level-and-resolution-selection-adaptive-tokens]]

## Key Concepts

- [[mixed-spatiotemporal-resolution]]: A two-pass transformer scheme that adaptively allocates high-resolution tokens to selected spatiotemporal locations after a coarse low-resolution pass over satellite image time series.

## Archivist Review

The approval standard was scarce: only the central mechanism was accepted as a standalone concept, and only open questions exposing a shared bottleneck in adaptive token selection and multi-level resolution were kept. Datasets were rejected because PASTIS and GEOID-Flood are routine named benchmarks rather than reusable standalone notes in this vault context. Other candidates were omitted or rejected as paper-local or overlapping with existing vault entries.

### Approved Concepts
- Mixed Spatiotemporal Resolution (MiSTR): It is the paper's central mechanism for adaptive computation over EO inputs that vary in spatial and temporal detail needs.

### Approved Open Questions
- Learned Adaptive Spatiotemporal Token Selection: Selection quality determines how much computation adaptive resolution can save, and the authors state that better selectors could widen the advantage, making this a shared bottleneck for adaptive transformers in dense prediction.
- Multi-Level and Sensor-Aware Adaptive Resolution: Generalizing beyond two resolution levels and choosing among sensors would turn a two-pass scheme into a general multi-resolution policy, a substantive design question for remote sensing and video transformers.

### Rejected Candidates
- [dataset] PASTIS (`pastis`) - not_reusable: Routine crop-type segmentation benchmark used only as an evaluation testbed here, not a distinctive reusable dataset note.
- [dataset] GEOID-Flood (`geoid-flood`) - low_impact: Flood dataset is used for evaluation in this paper without a clearly reusable standalone contribution beyond the method's results.

## Links

- [Abstract](https://arxiv.org/abs/2611.36536)
- [PDF](https://arxiv.org/pdf/2611.36536)

