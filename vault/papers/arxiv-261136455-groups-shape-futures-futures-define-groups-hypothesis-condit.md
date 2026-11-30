---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting"
description: "The paper addresses collective motion forecasting, where models must predict both future agent trajectories and which agents will move together. Existing group-aware forecasters infer interaction structure from observed motion before generating hypotheses, whereas H$^2$Flow forms hypothesis-conditioned groups by building multi-scale hypergraphs from each hypothesis's evolving future estimate. The method integrates this into multi-hypothesis flow matching, using a scene hypergraph encoder for observed interactions, group tokens, and a group-factorized prediction head. A hyperedge-level winner-take-all objective selects a shared winning hypothesis for interacting agents without requiring group annotations. Experiments on basketball, American football, and soccer tracking datasets show improved trajectory accuracy and collective forecasting performance, with analyses attributing gains to groups formed from predicted futures."
resource: "https://arxiv.org/abs/2611.36455"
tags:
  - "trajectory-prediction"
  - "flow-matching"
  - "multi-modal"
  - "motion-prediction"
  - "graph-neural-networks"
  - "multi-agent-systems"
timestamp: "2026-11-30T04:18:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Rui Gan"
  - literal: "Jiaxi Liu"
  - literal: "Zheng Li"
  - literal: "Sixu Li"
  - literal: "Zihao Li"
  - literal: "Keshu Wu"
  - literal: "Yang Zhou"
  - literal: "Xiaopeng Li"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36455"
paper_source: "arxiv"
architectures:
  - "Transformer"
concepts:
  - name: "hypothesis-conditioned-groups"
    description: "Interaction groups that are formed separately for each predicted future hypothesis as it is generated, rather than inferred once from observed motion."
datasets:
  []
open_questions:
  - name: "latent-interactions-beyond-predicted-motion"
    description: "Groups inferred only from predicted motion may miss latent or implicit interactions, such as distant agents coordinating through shared intentions, and forecasting from trajectories alone cannot reveal the intentions and context that drive human motion."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:18:22Z"
created_at: "2026-11-30T04:18:22Z"
---

# Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting

**Authors**: Rui Gan, Jiaxi Liu, Zheng Li, Sixu Li, Zihao Li, Keshu Wu, Yang Zhou, Xiaopeng Li
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36455](https://arxiv.org/abs/2611.36455)

## Summary

The paper addresses collective motion forecasting, where models must predict both future agent trajectories and which agents will move together. Existing group-aware forecasters infer interaction structure from observed motion before generating hypotheses, whereas H$^2$Flow forms hypothesis-conditioned groups by building multi-scale hypergraphs from each hypothesis's evolving future estimate. The method integrates this into multi-hypothesis flow matching, using a scene hypergraph encoder for observed interactions, group tokens, and a group-factorized prediction head. A hyperedge-level winner-take-all objective selects a shared winning hypothesis for interacting agents without requiring group annotations. Experiments on basketball, American football, and soccer tracking datasets show improved trajectory accuracy and collective forecasting performance, with analyses attributing gains to groups formed from predicted futures.

## Key Contributions

- Introduces hypothesis-conditioned groups, where each predicted future forms its own interaction groups during generation rather than from observed motion alone.
- Proposes H$^2$Flow, a multi-hypothesis flow matching framework with per-hypothesis multi-scale hypergraphs, group tokens, and a group-factorized prediction head.
- Adds a hyperedge-level winner-take-all objective that selects a shared winning hypothesis for interacting agents without group annotations.
- Reports improved trajectory accuracy and collective forecasting performance on basketball, American football, and soccer tracking datasets.
- Provides analyses showing each hypothesis forms the groups of its own predicted future and that gains stem from scoring hypotheses on these groups.

## Open Questions & Future Work

- [[latent-interactions-beyond-predicted-motion]]

## Key Concepts

- [[hypothesis-conditioned-groups]]: Interaction groups that are formed separately for each predicted future hypothesis as it is generated, rather than inferred once from observed motion.

## Archivist Review

Approved only the hypothesis-conditioned groups concept, since it is the paper's central and reusable mechanism with no close vault duplicate. Approved one open question about latent interactions not visible in trajectories because it names a broadly relevant bottleneck for collective forecasting. Rejected the fixed-size group question as a near-duplicate of existing dynamic hypergraph work, and rejected the unnamed sports tracking datasets as generic.

### Approved Concepts
- Hypothesis-Conditioned Groups: The paper's central claim is that different futures involve different groups, so group structure should be coupled to the generated future.

### Approved Open Questions
- Latent Interactions Beyond Predicted Motion: Interactions driven by unobserved intent or distant coordination limit the fidelity of any trajectory-only group inference, a broadly relevant bottleneck for collective motion forecasting.

### Rejected Candidates
- [open_question] Dynamic-Size Group Formation in Forecasting (`fixed-group-sizes-dynamic-groups`) - duplicate_existing: Overlaps substantially with the existing dynamic-hypergraph-construction-for-traffic open question and is largely a restatement of fixed hyperedge size limitations.
- [dataset] Basketball, American Football, and Soccer Tracking Datasets (`basketball-american-football-soccer-tracking-datasets`) - generic: These are unnamed sports tracking dataset categories rather than a specific named dataset central to the evaluation claims.

## Links

- [Abstract](https://arxiv.org/abs/2611.36455)
- [PDF](https://arxiv.org/pdf/2611.36455)

