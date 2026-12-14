---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Event-Driven Operation Optimization of Off-Grid Hydrogen-Enabled Building Energy Systems from Natural-Language Announcements: An Agentic AI Framework"
description: "The paper addresses dispatch of off-grid hydrogen-enabled building energy systems (HBESs) when operators announce events in unstructured natural language, which alter energy demand and operating limits. It formulates event-driven operation optimization as a stochastic multi-energy scheduling problem with event-specific load adjustments and operating limits. The proposed method uses a multi-agent framework in which an orchestrator retrieves parameters for similar past events from a case-based memory, or invokes three LLM-based domain agents for new events, checks physical limits, and combines results with baseline forecasts from a prediction agent. A dispatch agent then applies event-adaptive model predictive control that extends the prediction horizon to anticipate scheduled events. Simulations on an evening gathering and a compound disruption (heat pump maintenance plus hydrogen price increase) demonstrate the effectiveness of the approach."
resource: "https://arxiv.org/abs/2612.18108"
tags:
  - "energy-systems"
  - "model-predictive-control"
  - "multi-agent-systems"
  - "llm-agents"
  - "energy-management"
  - "smart-grid"
  - "stochastic-optimization"
  - "agentic-workflow"
  - "hydrogen-energy"
  - "demand-response"
timestamp: "2026-12-14T04:24:13Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Hongwei Hu"
  - literal: "Liang Yu"
  - literal: "Dong Yue"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18108"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "GeneralMLSkill"
processed_at: "2026-12-14T04:24:13Z"
created_at: "2026-12-14T04:24:13Z"
---

# Event-Driven Operation Optimization of Off-Grid Hydrogen-Enabled Building Energy Systems from Natural-Language Announcements: An Agentic AI Framework

**Authors**: Hongwei Hu, Liang Yu, Dong Yue
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18108](https://arxiv.org/abs/2612.18108)

## Summary

The paper addresses dispatch of off-grid hydrogen-enabled building energy systems (HBESs) when operators announce events in unstructured natural language, which alter energy demand and operating limits. It formulates event-driven operation optimization as a stochastic multi-energy scheduling problem with event-specific load adjustments and operating limits. The proposed method uses a multi-agent framework in which an orchestrator retrieves parameters for similar past events from a case-based memory, or invokes three LLM-based domain agents for new events, checks physical limits, and combines results with baseline forecasts from a prediction agent. A dispatch agent then applies event-adaptive model predictive control that extends the prediction horizon to anticipate scheduled events. Simulations on an evening gathering and a compound disruption (heat pump maintenance plus hydrogen price increase) demonstrate the effectiveness of the approach.

## Key Contributions

- Formulates event-driven off-grid HBES operation as a stochastic multi-energy scheduling problem with event-specific load adjustments and operating limits
- Proposes an orchestrator-based multi-agent framework that combines case-based memory retrieval with LLM-based domain agents for parameterizing new natural-language events
- Introduces event-adaptive MPC that extends the prediction horizon to anticipate scheduled events and updates dispatch from measured system states
- Validates the approach in simulations of an evening gathering event and a compound disruption involving heat pump maintenance and a hydrogen price increase

## Links

- [Abstract](https://arxiv.org/abs/2612.18108)
- [PDF](https://arxiv.org/pdf/2612.18108)

