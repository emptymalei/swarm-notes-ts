---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models"
description: "RuleCast addresses the gap between language-model judgments about real-world rules governing a forecasting task (e.g., closed stores sell nothing, running totals never decrease) and frozen time series foundation models (TSFMs) that only see numeric inputs. The method first drops any law refuted by the history, then translates remaining laws via one of three generic operators (projecting outputs, re-representing inputs, or adding a driving covariate effect) chosen per model interface. A translation is kept only if it improves a backtest that ends before the forecast period, requiring no training and at most one language-model call per task and model. On fev-bench's 100 tasks, the approach lowers average error of Chronos-2, TimesFM-2.5 and TiRex by 0.8-0.9%, 2.5-3.2% and 1.0-2.3% respectively, with gains of up to 52% on single tasks."
resource: "https://arxiv.org/abs/2612.07602"
tags:
  - "time-series-forecasting"
  - "foundation-models"
  - "large-language-models"
  - "benchmark"
  - "model-agnostic"
  - "uncertainty-aware"
timestamp: "2026-12-07T04:21:41Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Xihao Piao"
  - literal: "Zheng Chen"
  - literal: "Yasuko Matsubara"
  - literal: "Yasushi Sakurai"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07602"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "gate-blind-to-turning-points"
    description: "A backtest that ends before the forecast period cannot detect a regime change that begins inside the forecast period. A translation that forecasts the increments of a running total can extend a surge at a turning point, and the gate then selects it because it helped earlier windows. Open question: how a translation selection procedure can anticipate turning points, or identify when a validated gain is unlikely to hold after a structural change, without using the future."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:21:41Z"
created_at: "2026-12-07T04:21:41Z"
---

# RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models

**Authors**: Xihao Piao, Zheng Chen, Yasuko Matsubara, Yasushi Sakurai
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07602](https://arxiv.org/abs/2612.07602)

## Summary

RuleCast addresses the gap between language-model judgments about real-world rules governing a forecasting task (e.g., closed stores sell nothing, running totals never decrease) and frozen time series foundation models (TSFMs) that only see numeric inputs. The method first drops any law refuted by the history, then translates remaining laws via one of three generic operators (projecting outputs, re-representing inputs, or adding a driving covariate effect) chosen per model interface. A translation is kept only if it improves a backtest that ends before the forecast period, requiring no training and at most one language-model call per task and model. On fev-bench's 100 tasks, the approach lowers average error of Chronos-2, TimesFM-2.5 and TiRex by 0.8-0.9%, 2.5-3.2% and 1.0-2.3% respectively, with gains of up to 52% on single tasks.

## Key Contributions

- Proposes RuleCast, a training-free framework that translates language-model-derived real-world laws into the interface of a frozen TSFM, using history refutation and backtest gating.
- Introduces three generic translation operators (output projection, input re-representation, driving-covariate effect) selected per model interface.
- Shows that projections provably never increase quantile loss when the law holds, and that translated forecasts obey the laws the original TSFMs violate.
- Reduces average error on fev-bench's 100 tasks by 0.8-0.9% for Chronos-2, 2.5-3.2% for TimesFM-2.5 and 1.0-2.3% for TiRex, with up to 52% gains on single tasks.
- Halves the error of two univariate TSFMs on German electricity prices via the driver operator and lifts univariate TimesFM-2.5 above covariate-reading Chronos-2 on the fev-bench leaderboard.

## Open Questions & Future Work

- [[gate-blind-to-turning-points]]

## Archivist Review

No concept or dataset candidates were supplied, so none were approved. The open-question standard required a substantial unresolved bottleneck that remains useful beyond this paper, covering distribution shift and regime change. The gating-under-turning-points question meets that bar, while the meaning-dependent benchmark question overlaps existing vault entries on hard-task benchmarks and knowledge integration and was rejected as a near-duplicate.

### Approved Open Questions
- Backtest Gating Under Turning Points: Any method that selects forecast adjustments by backtest inherits this blind spot, and the resulting errors are large and concentrated at the moments that matter most for planning.

### Rejected Candidates
- [open_question] Benchmark for Meaning-Dependent Forecasting (`benchmark-for-meaning-dependent-forecasting`) - duplicate_existing: Overlaps existing vault entries on benchmark-hard-task-expansion and unstructured-knowledge-integration-for-forecasting, so it would create a near-duplicate note.

## Links

- [Abstract](https://arxiv.org/abs/2612.07602)
- [PDF](https://arxiv.org/pdf/2612.07602)

