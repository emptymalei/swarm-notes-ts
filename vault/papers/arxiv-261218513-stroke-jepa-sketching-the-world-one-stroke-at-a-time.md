---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Stroke-JEPA: Sketching the World One Stroke at a Time"
description: "Stroke-JEPA is a joint-embedding predictive architecture trained on the stroke sequences of sketches rather than on raster images, treating each sketch as a recorded rollout of a human predictive process. A causal context encoder reads strokes in drawing order, and a predictor conditioned only on the next stroke's start location regresses the embedding of a full-attention target encoder. Pre-trained on QuickDraw, it transfers to TU-Berlin and Sketchy with about a third of the parameters and under a sixth of the compute of raster JEPA baselines. It also performs better on tasks that depend on the drawing record, such as early recognition of unfinished sketches, foreign-stroke detection, cross-view stroke matching (96% vs. 79% Recall@1), and missing-stroke selection (17% vs. 6% Top-1)."
resource: "https://arxiv.org/abs/2612.18513"
tags:
  - "self-supervised-learning"
  - "representation-learning"
  - "computer-vision"
  - "generative-modeling"
  - "sequential-forecasting"
timestamp: "2026-12-14T04:22:00Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Chaitat Utintu"
  - literal: "Arkaprabha Basu"
  - literal: "Yi-Zhe Song"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18513"
paper_source: "arxiv"
architectures:
  - "JEPA"
concepts:
  []
datasets:
  - name: "QuickDraw"
    description: "Large-scale sketch stroke-sequence dataset used to pre-train Stroke-JEPA before transfer to downstream sketch tasks; central to the paper's transfer claims."
  - name: "Sketchy"
    description: "Sketch dataset with stroke-level records used for pen-jump part-boundary prediction, downstream transfer evaluation, cross-view stroke matching, and missing-stroke selection; central to the paper's evaluation claims."
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:22:00Z"
created_at: "2026-12-14T04:22:00Z"
---

# Stroke-JEPA: Sketching the World One Stroke at a Time

**Authors**: Chaitat Utintu, Arkaprabha Basu, Yi-Zhe Song
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18513](https://arxiv.org/abs/2612.18513)

## Summary

Stroke-JEPA is a joint-embedding predictive architecture trained on the stroke sequences of sketches rather than on raster images, treating each sketch as a recorded rollout of a human predictive process. A causal context encoder reads strokes in drawing order, and a predictor conditioned only on the next stroke's start location regresses the embedding of a full-attention target encoder. Pre-trained on QuickDraw, it transfers to TU-Berlin and Sketchy with about a third of the parameters and under a sixth of the compute of raster JEPA baselines. It also performs better on tasks that depend on the drawing record, such as early recognition of unfinished sketches, foreign-stroke detection, cross-view stroke matching (96% vs. 79% Recall@1), and missing-stroke selection (17% vs. 6% Top-1).

## Key Contributions

- Stroke-JEPA, a causal stroke-sequence JEPA that predicts next-stroke embeddings without sequence-position embeddings, so drawing order can be ablated on its own
- Coarse part-level predictor at pen-jump boundaries that forecasts the next part and the gist of the remaining sketch on Sketchy, without part labels
- Transfer from QuickDraw pre-training to TU-Berlin and Sketchy that beats raster JEPAs with roughly one third the parameters and under one sixth the compute per average sketch
- Cross-view stroke matching without training reaching 96% vs. 79% Recall@1 over raster JEPAs, and missing-stroke selection by prediction error reaching 17% vs. 6% Top-1

## Archivist Review

No concept candidates were supplied, so none could be approved. Both open questions were rejected: the generative-sketching question is paper-specific future work without a broader unresolved mechanism, and the hierarchy-timescale question substantially overlaps the existing automated-hierarchy-discovery open question. Both named datasets are specific, central to the evaluation, and absent from the vault, so they were approved within the two-dataset limit.

### Rejected Candidates
- [open_question] Generating sketches stroke by stroke (`stroke-level-generative-sketching`) - paper_local: The question is mainly a planned extension of this paper's stroke predictor to generation in one domain, not a substantial reusable bottleneck across papers.
- [open_question] Hierarchy timescale for short sequences (`hierarchy-timescale-short-sequences`) - duplicate_existing: It overlaps the existing automated-hierarchy-discovery open question on setting hierarchy structure and timescale automatically, so a separate note would be a near-duplicate.

## Datasets

- [[QuickDraw]]
- [[Sketchy]]

## Links

- [Abstract](https://arxiv.org/abs/2612.18513)
- [PDF](https://arxiv.org/pdf/2612.18513)

