---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Who Should Verify? Reviewer Selection with Partial Information and Outcome Audits"
description: "The paper studies how to choose between an AI reviewer and the original answers on a fixed batch of items, asking what it costs to certify that the chosen procedure is within a specified number of correct answers of the best available procedure under every completion of unobserved evidence. With all reviews available and only verified answer keys costly, the authors give an exact stopping rule and an integer program for the cheapest certificate in hindsight. When reviews and keys both have prices, a polynomial-time completed-record algorithm approximates the minimum certificate cost within a logarithmic factor in the number of procedures, a dependence shown to be tight unless P equals NP. The authors also show finding certificates can be much more expensive, with a two-procedure family where the exact minimax expected search cost is (n+1)/2 despite one hindsight purchase sufficing, and give a five-count optimal policy for two binary procedures under an i.i.d. item law. Replays on 2,000 MMLU questions, 896 numerical reports, and 48 Singapore electricity forecast reports show a targeted audit using 6.9% fewer keys on MMLU than a development-selected fixed order, and selection gains of 2.94 points on held-out MMLU."
resource: "https://arxiv.org/abs/2611.26770"
tags:
  - "benchmarking"
  - "decision-making"
  - "evaluation-framework"
  - "model-evaluation"
  - "statistical-inference"
timestamp: "2026-11-23T04:22:42Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "The Viet Bui"
  - literal: "Tien Mai"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26770"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "online-search-policy-categorical-guarantee"
    description: "Whether a search policy can match a cost guarantee relative to the cheapest hindsight certificate when answers are categorical, several reviewers are available, and decisions are made online under a stated population model. The known guarantees cover the hindsight certificate problem, and the binary two-procedure case under an exchangeable law is solved by dynamic programming, but the general case remains unresolved."
skill: "GeneralMLSkill"
processed_at: "2026-11-23T04:22:42Z"
created_at: "2026-11-23T04:22:42Z"
---

# Who Should Verify? Reviewer Selection with Partial Information and Outcome Audits

**Authors**: The Viet Bui, Tien Mai
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26770](https://arxiv.org/abs/2611.26770)

## Summary

The paper studies how to choose between an AI reviewer and the original answers on a fixed batch of items, asking what it costs to certify that the chosen procedure is within a specified number of correct answers of the best available procedure under every completion of unobserved evidence. With all reviews available and only verified answer keys costly, the authors give an exact stopping rule and an integer program for the cheapest certificate in hindsight. When reviews and keys both have prices, a polynomial-time completed-record algorithm approximates the minimum certificate cost within a logarithmic factor in the number of procedures, a dependence shown to be tight unless P equals NP. The authors also show finding certificates can be much more expensive, with a two-procedure family where the exact minimax expected search cost is (n+1)/2 despite one hindsight purchase sufficing, and give a five-count optimal policy for two binary procedures under an i.i.d. item law. Replays on 2,000 MMLU questions, 896 numerical reports, and 48 Singapore electricity forecast reports show a targeted audit using 6.9% fewer keys on MMLU than a development-selected fixed order, and selection gains of 2.94 points on held-out MMLU.

## Key Contributions

- Exact stopping rule and integer program for the cheapest hindsight certificate when only answer keys carry cost and all reviews are observed.
- Polynomial-time completed-record algorithm approximating minimum certificate cost within a logarithmic factor in the number of procedures, shown tight unless P equals NP.
- Two-procedure family with n unresolved items where one purchase suffices in hindsight but exact minimax expected search cost is (n+1)/2, showing certificate finding can be far costlier.
- Five-count optimal search policy for two binary procedures under a known i.i.d. item law.
- Empirical replay showing a targeted audit uses 6.9% fewer keys on MMLU and 2.94 percentage points higher held-out accuracy from selection on 2,000 MMLU questions.

## Open Questions & Future Work

- [[online-search-policy-categorical-guarantee]]

## Archivist Review

No concept candidates were supplied, so none were approved. I approved only the open question on online search guarantees for categorical answers, since it names a substantive unresolved cost-guarantee bottleneck that extends beyond this paper's binary setting. I rejected the greedy key-selection question as a narrow heuristic-specific issue and rejected MMLU as a routine, widely used benchmark rather than a standalone reusable dataset note.

### Approved Open Questions
- Online evidence-search policy with guarantees: Hindsight certificate costs can be far below what any valid search policy must spend, so a general search guarantee would determine how much evidence a team must pay to find before deciding.

### Rejected Candidates
- [open_question] Approximation ratio for greedy key selection (`approximation-ratio-for-greedy-key-selection`) - low_impact: The question concerns a single probability-weighted greedy heuristic for key purchasing and is too narrow to warrant a permanent standalone note.
- [dataset] MMLU (`mmlu`) - low_impact: MMLU is a routine, widely used multiple-choice benchmark whose role here is only as a replay substrate, not a reusable standalone evaluation resource.

## Links

- [Abstract](https://arxiv.org/abs/2611.26770)
- [PDF](https://arxiv.org/pdf/2611.26770)

