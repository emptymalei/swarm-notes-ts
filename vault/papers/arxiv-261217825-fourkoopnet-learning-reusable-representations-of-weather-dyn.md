---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "FourKoopNet: Learning Reusable Representations of Weather Dynamics with Koopman Evolution"
description: "FourKoopNet extends the FourCastNet weather model with a Koopman-theory evolution layer that moves a per-area latent weather-trend vector forward in time, enabling forecasts at any moment within the next 48 hours despite training only on 6-hourly data. The encoder stores local weather dynamics in a latent vector, the Koopman layer advances it linearly, and the decoder maps it back to forecasts. Retraining only the decoder extends forecasts to subseasonal-to-seasonal leads up to 44 days, and injecting climate-class knowledge into the latent transfers well to other tasks. Results show smaller skill loss than linear interpolation at intermediate hours for fast-changing variables such as geopotential and wind, and a small advantage over FourCastNet from day 2-5 to day 15, at the cost of 0.3% to 2.1% lower ACC at short leads."
resource: "https://arxiv.org/abs/2612.17825"
tags:
  - "weather-forecasting"
  - "dynamics-modeling"
  - "latent-dynamics"
  - "continuous-time-forecasting"
  - "representation-learning"
  - "physics-informed-learning"
  - "climate-modeling"
timestamp: "2026-12-14T04:26:28Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Liu Zai"
  - literal: "Iraklis Klampanos"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.17825"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "koopman-evolution-layer"
    description: "A latent-space layer that advances encoded weather states linearly in time, based on Koopman operator theory, so a single learned representation supports forecasts at arbitrary intermediate lead times."
datasets:
  []
open_questions:
  - name: "direct-measurement-of-latent-information-content"
    description: "It remains open how to directly measure what information a learned weather-trend latent encodes, for example its fast- and slow-moving components or its dependence on location, separately from task performance. Without such measurements, claims that a latent carries the weather trend and that the trend is reusable across tasks rest on indirect evidence and may be confounded by static inputs such as location."
skill: "GeneralMLSkill"
processed_at: "2026-12-14T04:26:28Z"
created_at: "2026-12-14T04:26:28Z"
---

# FourKoopNet: Learning Reusable Representations of Weather Dynamics with Koopman Evolution

**Authors**: Liu Zai, Iraklis Klampanos
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.17825](https://arxiv.org/abs/2612.17825)

## Summary

FourKoopNet extends the FourCastNet weather model with a Koopman-theory evolution layer that moves a per-area latent weather-trend vector forward in time, enabling forecasts at any moment within the next 48 hours despite training only on 6-hourly data. The encoder stores local weather dynamics in a latent vector, the Koopman layer advances it linearly, and the decoder maps it back to forecasts. Retraining only the decoder extends forecasts to subseasonal-to-seasonal leads up to 44 days, and injecting climate-class knowledge into the latent transfers well to other tasks. Results show smaller skill loss than linear interpolation at intermediate hours for fast-changing variables such as geopotential and wind, and a small advantage over FourCastNet from day 2-5 to day 15, at the cost of 0.3% to 2.1% lower ACC at short leads.

## Key Contributions

- Introduces a Koopman evolution layer within FourCastNet so the latent weather state can be advanced linearly to any intermediate time within 48 hours, despite training only on 6-hourly data.
- Shows that the Koopman latent loses less skill than linear interpolation at in-between hours for quickly changing variables such as geopotential and wind.
- Demonstrates that retraining only the decoder extends forecasts to subseasonal-to-seasonal leads, with a small ACC advantage over FourCastNet from day 2-5 to day 15.
- Shows that climate-class knowledge can be transferred into the latent with an ACC change of at most 0.001, at the cost of 0.3% to 2.1% lower short-lead ACC than FourCastNet.

## Limitations

Short-lead ACC is 0.3% to 2.1% lower than FourCastNet, and the model is only forecast-tested within a 48-hour horizon for intermediate times and up to 44 days after decoder retraining.

## Open Questions & Future Work

- [[direct-measurement-of-latent-information-content]]

## Key Concepts

- [[koopman-evolution-layer]]: A latent-space layer that advances encoded weather states linearly in time, based on Koopman operator theory, so a single learned representation supports forecasts at arbitrary intermediate lead times.

## Archivist Review

I approved only the Koopman evolution layer, which is the central architectural idea and is likely to recur in other latent dynamical forecasters. I approved one open question on measuring what latents encode, since reusability claims depend on it and it applies beyond this paper. I rejected the ensemble question as a deterministic-to-probabilistic extension that is not yet an established bottleneck, and approved no datasets because none were offered as candidates.

### Approved Concepts
- Koopman Evolution Layer: It is the core architectural contribution that lets the model forecast between training timesteps and reuse the latent for other lead times.

### Approved Open Questions
- Measuring Information Held in Latents: Reusability claims for latent representations in scientific forecasting depend on knowing what the latent encodes; confounding by static variables such as location affects how such claims should be interpreted across many models.

### Rejected Candidates
- [open_question] Ensemble Forecasting with Koopman Latents (`ensemble-extension-of-latent-koopman-forecasters`) - weak_evidence: The question is framed as a natural extension of a deterministic model rather than a specific, established unresolved bottleneck in this paper's evidence.

## Links

- [Abstract](https://arxiv.org/abs/2612.17825)
- [PDF](https://arxiv.org/pdf/2612.17825)

