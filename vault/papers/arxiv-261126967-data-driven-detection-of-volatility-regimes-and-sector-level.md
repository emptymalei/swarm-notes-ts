---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Data-Driven Detection of Volatility Regimes and Sector-Level Asymmetry During Sovereign Default"
description: "The paper presents a data-driven framework that detects volatility regimes directly from historical stock returns using dynamic programming, validated with a sup-F test and a Markov-switching model. It is applied to 1,559 trading days of the Sri Lankan All Share Price Index and 13 sector indices spanning pre-COVID, COVID-19, sovereign default, and recovery periods. Within each regime, Student-t EGARCH models quantify volatility response, persistence, and asymmetry between positive and negative shocks. Negative-shock asymmetry appears in 9 of 14 series during the sovereign default but in none during COVID-19 despite 2.6 times higher volatility, while ASPI persistence drops from 0.936 to 0.647; cross-sector correlations largely vanish after variance adjustment, and macroeconomic variables explain under 4% of 30-day ASPI forecast-error variance."
resource: "https://arxiv.org/abs/2611.26967"
tags:
  - "time-series-analysis"
  - "volatility forecasting"
  - "regime-analysis"
  - "changepoint-detection"
  - "hidden-markov-model"
  - "financial-time-series"
  - "econometrics"
  - "structural-breaks"
  - "statistical-analysis"
  - "explainable-ai"
timestamp: "2026-11-23T04:21:01Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "M. J. S. Ahamed"
  - literal: "M. R. Hatheem"
  - literal: "M. A. H. Ahamed"
  - literal: "U. I. Jayasekara"
  - literal: "H. Y. Ahamed"
  - literal: "Madara Mendis"
  - literal: "Nevidu Jayatilleke"
  - literal: "Nisansa de Silva"
  - literal: "Sandareka Wickramanayake"
issued:
  date-parts:
    - [2026, 11, 20]

# Domain-specific custom fields
paper_id: "2611.26967"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "sovereign-default-leverage-effect-mechanism"
    description: "Negative volatility asymmetry can arise from rising financial leverage as equity falls, volatility feedback, or loss aversion, and these mechanisms all produce the same negative EGARCH gamma. Reduced-form EGARCH estimates cannot distinguish among them, so it is unresolved which mechanism drives asymmetry that appears during a sovereign default but not during other high-volatility stress periods such as a pandemic."
skill: "TimeSeriesSkill"
processed_at: "2026-11-23T04:21:01Z"
created_at: "2026-11-23T04:21:01Z"
---

# Data-Driven Detection of Volatility Regimes and Sector-Level Asymmetry During Sovereign Default

**Authors**: M. J. S. Ahamed, M. R. Hatheem, M. A. H. Ahamed, U. I. Jayasekara, H. Y. Ahamed, Madara Mendis, Nevidu Jayatilleke, Nisansa de Silva, Sandareka Wickramanayake
**Date**: 2026-11-20
**Paper ID**: [arxiv:2611.26967](https://arxiv.org/abs/2611.26967)

## Summary

The paper presents a data-driven framework that detects volatility regimes directly from historical stock returns using dynamic programming, validated with a sup-F test and a Markov-switching model. It is applied to 1,559 trading days of the Sri Lankan All Share Price Index and 13 sector indices spanning pre-COVID, COVID-19, sovereign default, and recovery periods. Within each regime, Student-t EGARCH models quantify volatility response, persistence, and asymmetry between positive and negative shocks. Negative-shock asymmetry appears in 9 of 14 series during the sovereign default but in none during COVID-19 despite 2.6 times higher volatility, while ASPI persistence drops from 0.936 to 0.647; cross-sector correlations largely vanish after variance adjustment, and macroeconomic variables explain under 4% of 30-day ASPI forecast-error variance.

## Key Contributions

- A dynamic-programming regime detection framework for stock-market volatility, validated with a sup-F test and Markov-switching model on 1,559 ASPI trading days.
- Student-t EGARCH analysis showing significant negative-shock asymmetry in 9 of 14 series during the sovereign default, versus none during COVID-19 despite 2.6 times higher volatility.
- Evidence that ASPI volatility persistence falls from 0.936 (COVID-19) to 0.647 (sovereign default).
- Finding that cross-sector correlation increases during default but largely disappears after variance adjustment, indicating little stronger shock propagation.
- Finding that macroeconomic variables explain less than 4% of ASPI forecast-error variance at a 30-day horizon.

## Open Questions & Future Work

- [[sovereign-default-leverage-effect-mechanism]]

## Archivist Review

Approval required a reusable mechanism, a substantial unresolved bottleneck, or a specific named dataset central to claims. Only the default-period leverage-effect question met the bar, as it identifies an unresolved identification problem that generalizes beyond this paper. The joint regime-volatility estimation question was rejected as a methodological refinement, and the single ASPI series is a paper-local dataset rather than a reusable standalone note.

### Approved Open Questions
- Mechanism of Default-Period Leverage Effect: Identifying the mechanism would determine whether sovereign-default asymmetry reflects balance-sheet channels, feedback dynamics, or investor preferences, which carries different implications for risk management and forecasting in frontier markets.

### Rejected Candidates
- [open_question] Joint Regime and Volatility Estimation (`joint-regime-volatility-estimation`) - low_impact: Joint estimation is a standard methodological refinement with no specific unresolved mechanism identified beyond this paper's two-stage design choice.
- [dataset] Sri Lankan All Share Price Index (`sri-lankan-all-share-price-index`) - paper_local: A single national index used as the paper's primary series is paper-local and not a reusable benchmark for future evaluations.

## Links

- [Abstract](https://arxiv.org/abs/2611.26967)
- [PDF](https://arxiv.org/pdf/2611.26967)

