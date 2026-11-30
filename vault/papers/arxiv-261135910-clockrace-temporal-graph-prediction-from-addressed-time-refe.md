---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "ClockRace: Temporal Graph Prediction from Addressed Time-Referenced Records"
description: "ClockRace is a temporal graph predictor whose state is a set of sparse records addressed by the entities, pairs, and relations that queries name, with each record holding a few numerical history values and a time reference. An interaction updates only the records it addresses, and a query brings the source's and candidates' records forward to the query time. Candidate-specific causes read these records, a small learned map turns each read into a hazard, and the prediction is a softmax over log-hazards, i.e., the probability that each candidate's clock fires first. Training draws each race's competitors using the same negative-sampling rule as the benchmark, and the model uses no per-node embeddings. On 14 TGB and TGB 2.0 datasets spanning node affinity, link prediction, heterogeneous, and knowledge-graph forecasting, the five-seed mean test score exceeds the best posted leaderboard score on every dataset, with margins from +0.002 MRR (tkgl-polecat) to +0.46 MRR (thgl-myket) using only 2,039 to 81,178 parameters."
resource: "https://arxiv.org/abs/2611.35910"
tags:
  - "temporal-modeling"
  - "continuous-time-modeling"
  - "sparse-data-modeling"
  - "evaluation-benchmark"
  - "irregular-time-series"
  - "graph-theory"
timestamp: "2026-11-30T04:21:38Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Tero Keski-Valkama"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35910"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "cold-start-entities-temporal-graphs"
    description: "Record-based temporal predictors that store no per-entity parameters can in principle apply to entities first seen during evaluation, but their accuracy on such entities depends on whether the addressed history is informative when no prior interactions exist. It is unresolved how to score candidates created during the evaluation period so that they are ranked well, and whether a model without learned identity can close the gap to methods that handle such entities on heterogeneous graphs with rapid entity creation."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:21:38Z"
created_at: "2026-11-30T04:21:38Z"
---

# ClockRace: Temporal Graph Prediction from Addressed Time-Referenced Records

**Authors**: Tero Keski-Valkama
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35910](https://arxiv.org/abs/2611.35910)

## Summary

ClockRace is a temporal graph predictor whose state is a set of sparse records addressed by the entities, pairs, and relations that queries name, with each record holding a few numerical history values and a time reference. An interaction updates only the records it addresses, and a query brings the source's and candidates' records forward to the query time. Candidate-specific causes read these records, a small learned map turns each read into a hazard, and the prediction is a softmax over log-hazards, i.e., the probability that each candidate's clock fires first. Training draws each race's competitors using the same negative-sampling rule as the benchmark, and the model uses no per-node embeddings. On 14 TGB and TGB 2.0 datasets spanning node affinity, link prediction, heterogeneous, and knowledge-graph forecasting, the five-seed mean test score exceeds the best posted leaderboard score on every dataset, with margins from +0.002 MRR (tkgl-polecat) to +0.46 MRR (thgl-myket) using only 2,039 to 81,178 parameters.

## Key Contributions

- Proposes a state representation of sparse, addressed time-referenced records updated only by the interactions a query names, avoiding per-node embeddings entirely.
- Formulates temporal graph prediction as a race among candidate clocks, where the prediction is a softmax over log-hazards derived from learned maps of record reads.
- Trains each race with competitors drawn by the benchmark's own negative-sampling rule, aligning training with evaluation.
- Reports a five-seed mean test score above the best posted TGB and TGB 2.0 leaderboard score on all 14 evaluated datasets, with every seed exceeding it, margins ranging from +0.002 MRR on tkgl-polecat to +0.46 MRR on thgl-myket.
- Uses 2,039 to 81,178 trainable parameters and runs on one CPU thread per seed, or one GPU for the 1.2-million-entity tkgl-wikidata dataset.

## Open Questions & Future Work

- [[cold-start-entities-temporal-graphs]]

## Archivist Review

No concept candidates were supplied, so none could be approved. The single open question was approved because unseen-entity handling in temporal graphs is a recurring, substantial bottleneck that goes beyond this paper's specific results. Both named datasets were rejected as routine TGB benchmark instances whose use is not a reusable standalone contribution.

### Approved Open Questions
- Predicting Entities Created During Evaluation: Entity creation during evaluation is common in heterogeneous and streaming graphs, and a systematic gap on such entities limits the reliability of otherwise strong state-based models across benchmarks.

### Rejected Candidates
- [dataset] tkgl-wikidata (`tkgl-wikidata`) - low_impact: It is a routine large-scale TGB 2.0 benchmark instance used only to show single-GPU scalability, not a reusable standalone dataset note.
- [dataset] thgl-myket (`thgl-myket`) - low_impact: It is a routine TGB 2.0 heterogeneous benchmark whose reported margin is a result of this paper rather than a reusable dataset contribution.

## Links

- [Abstract](https://arxiv.org/abs/2611.35910)
- [PDF](https://arxiv.org/pdf/2611.35910)

