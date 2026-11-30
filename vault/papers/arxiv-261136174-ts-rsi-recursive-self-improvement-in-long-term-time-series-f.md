---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "TS-RSI: Recursive Self-Improvement in Long-Term Time Series Forecasting"
description: "The paper studies recursive self-improvement (RSI), where LLMs write forecasting programs and revise them using validation feedback, and introduces TS-RSI as a pre-registered testbed that compares each loop against a hand-built trivial competitor with the same structure. TS-RSI-Code uses an LLM-written feature generator to drive a ridge correction on top of a closed-form CycleNet-style learner, with gap-matched fitting and a per-horizon fallback against drift. On held-out PEMS datasets it reduces error by 14-27% relative to the CycleNet cycle, while costing at most 1% on other held-out datasets. However, the PEMS gain is largely explained by a weekly cycle that a validation-selected daily or weekly cycle without an LLM already matches, and further program iteration improves the median by at most 0.8%. TS-RSI-Struct lets the LLM search the cycle length from validation feedback and reaches the weekly cycle within three evaluations, beating random search by 4-7% and tying the trivial competitor at a cost of 0.24 CNY, but falls behind random search when the initial prior is wrong on two structural choices."
resource: "https://arxiv.org/abs/2611.36174"
tags:
  - "time-series-forecasting"
  - "long-term-forecasting"
  - "llm-agents"
  - "llm"
  - "feature-engineering"
  - "model-evaluation"
  - "benchmarking"
  - "traffic-forecasting"
  - "cycle-detection"
  - "llm-as-a-judge-for-time-series-explanations"
timestamp: "2026-11-30T04:19:19Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Xinhua Miao"
  - literal: "Bowei Yang"
  - literal: "Zhengong Cai"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.36174"
paper_source: "arxiv"
architectures:
  - "CycleNet"
concepts:
  []
datasets:
  []
open_questions:
  - name: "llm-search-under-misspecified-priors"
    description: "It remains open how feedback-driven LLM search can recover when its initial prior is wrong on several structural choices at once, in spaces larger than those studied so far. Whether adaptive exploration, explicit prior correction, or richer feedback can make such loops robust, and whether small-space results transfer to larger combinatorial spaces and longer loops, is not established."
skill: "TimeSeriesSkill"
processed_at: "2026-11-30T04:19:19Z"
created_at: "2026-11-30T04:19:19Z"
---

# TS-RSI: Recursive Self-Improvement in Long-Term Time Series Forecasting

**Authors**: Xinhua Miao, Bowei Yang, Zhengong Cai
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.36174](https://arxiv.org/abs/2611.36174)

## Summary

The paper studies recursive self-improvement (RSI), where LLMs write forecasting programs and revise them using validation feedback, and introduces TS-RSI as a pre-registered testbed that compares each loop against a hand-built trivial competitor with the same structure. TS-RSI-Code uses an LLM-written feature generator to drive a ridge correction on top of a closed-form CycleNet-style learner, with gap-matched fitting and a per-horizon fallback against drift. On held-out PEMS datasets it reduces error by 14-27% relative to the CycleNet cycle, while costing at most 1% on other held-out datasets. However, the PEMS gain is largely explained by a weekly cycle that a validation-selected daily or weekly cycle without an LLM already matches, and further program iteration improves the median by at most 0.8%. TS-RSI-Struct lets the LLM search the cycle length from validation feedback and reaches the weekly cycle within three evaluations, beating random search by 4-7% and tying the trivial competitor at a cost of 0.24 CNY, but falls behind random search when the initial prior is wrong on two structural choices.

## Key Contributions

- Introduces TS-RSI, a pre-registered testbed that pairs each LLM-driven self-improvement loop with a trivial hand-coded competitor of the same structure.
- TS-RSI-Code lowers error by 14-27% relative to the CycleNet cycle on held-out PEMS datasets and costs at most 1% on other held-out datasets using a ridge correction with gap-matched fitting and per-horizon drift fallback.
- Shows the PEMS gain is mainly a weekly cycle effect, since validation-selected daily or weekly cycles without an LLM perform at least as well, and iteration improves the median by at most 0.8%.
- TS-RSI-Struct lets an LLM search cycle length from validation feedback, reaching the weekly cycle within three evaluations, beating random search by 4-7% across three LLMs and tying the trivial competitor at 0.24 CNY.
- Identifies a failure mode: when the initial prior is wrong on two structural choices, the LLM-driven loop falls behind random search.

## Limitations

The PEMS gain is largely a weekly-cycle effect that a trivial validation-selected cycle matches, and the loop falls behind random search when the prior is wrong on structural choices.

## Open Questions & Future Work

- [[llm-search-under-misspecified-priors]]

## Archivist Review

The approval standard required a reusable, central concept or open question with a specific mechanism that future work would revisit, and the analysis supplied no concept candidates that met it. I approved one open question about LLM search under misspecified priors because it names a concrete failure mode that generalizes beyond this paper. I rejected the feedback-attribution question as overlapping with broader LLM-agent evaluation themes and the PEMS dataset as a family label already covered by the existing pems04 and pems08 notes.

### Approved Open Questions
- LLM Search Under Misspecified Priors: Practical deployments face large, multi-dimensional design spaces where the model's prior may be systematically wrong, and a loop that falls behind random search in that regime would negate its benefit.

### Rejected Candidates
- [concept] Recursive Self-Improvement (`recursive-self-improvement`) - generic: Broad umbrella term; the paper's use is a specific LLM program-revision loop better captured as paper-local methodology.
- [concept] TS-RSI Testbed (`ts-rsi-testbed`) - paper_local: Pre-registered testbed specific to this paper's evaluation design, not a reusable standalone idea yet.
- [open_question] Role of Validation Feedback in LLM Search (`feedback-vs-sequential-proposal-llm-search`) - not_reusable: The question concerns general LLM-agent methodology attribution rather than a forecasting-specific unresolved bottleneck, and is adequately captured by the approved misspecified-priors question's scope.
- [dataset] PEMS (`pems`) - duplicate_existing: PEMS is a dataset family label already covered by the existing pems04 and pems08 vault notes, so a separate entry would be a near-duplicate.

## Links

- [Abstract](https://arxiv.org/abs/2611.36174)
- [PDF](https://arxiv.org/pdf/2611.36174)

