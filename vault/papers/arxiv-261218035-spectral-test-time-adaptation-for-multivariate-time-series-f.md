---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Spectral Test-Time Adaptation for Multivariate Time Series Forecasting"
description: "Deep learning for time series forecasting often degrades under non-stationary distribution shifts, and existing test-time adaptation methods are typically limited to local time-domain affine transformations. The paper identifies two challenges: spectral entanglement, where trend and seasonal structural shifts mix with noise in the time domain, and spatial maladaptation, where channel-independent adaptation ignores dynamic inter-variate correlations. It proposes FreTA, a parameter-efficient plug-and-play frequency-domain adapter combining a Legendre Trend Adapter, a Spectrum Shaper, and a low-rank Spectral Cross-Variate Mixer applied to frozen pre-trained forecasters. Across 144 experimental configurations, FreTA reduces MSE by 9.70% on average relative to frozen backbones and consistently outperforms existing TSF-TTA baselines at negligible computational overhead."
resource: "https://arxiv.org/abs/2612.18035"
tags:
  - "time-series-forecasting"
  - "multivariate-time-series"
  - "distribution-shift"
  - "adaptation"
  - "inference-time-adaptation"
  - "spectral-analysis"
  - "parameter-efficient-learning"
timestamp: "2026-12-14T04:25:09Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Boshi Gao"
  - literal: "Yianan Li"
  - literal: "Yian Zha"
  - literal: "Chenyu Jiang"
  - literal: "Chunyu Wei"
  - literal: "Xin Wang"
  - literal: "Yueguo Chen"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18035"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:25:09Z"
created_at: "2026-12-14T04:25:09Z"
---

# Spectral Test-Time Adaptation for Multivariate Time Series Forecasting

**Authors**: Boshi Gao, Yianan Li, Yian Zha, Chenyu Jiang, Chunyu Wei, Xin Wang, Yueguo Chen
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18035](https://arxiv.org/abs/2612.18035)

## Summary

Deep learning for time series forecasting often degrades under non-stationary distribution shifts, and existing test-time adaptation methods are typically limited to local time-domain affine transformations. The paper identifies two challenges: spectral entanglement, where trend and seasonal structural shifts mix with noise in the time domain, and spatial maladaptation, where channel-independent adaptation ignores dynamic inter-variate correlations. It proposes FreTA, a parameter-efficient plug-and-play frequency-domain adapter combining a Legendre Trend Adapter, a Spectrum Shaper, and a low-rank Spectral Cross-Variate Mixer applied to frozen pre-trained forecasters. Across 144 experimental configurations, FreTA reduces MSE by 9.70% on average relative to frozen backbones and consistently outperforms existing TSF-TTA baselines at negligible computational overhead.

## Key Contributions

- FreTA, a parameter-efficient frequency-domain test-time adapter for frozen multivariate forecasting backbones
- Legendre Trend Adapter and Spectrum Shaper that separately model low-order trend corrections and frequency-specific seasonal patterns
- Low-rank Spectral Cross-Variate Mixer that captures inter-channel dependencies at minimal overhead
- Reports a 9.70% average MSE reduction over frozen backbones across 144 configurations, outperforming existing TSF-TTA baselines

## Archivist Review

No concepts or datasets accepted; the spectral adapter components are paper-local method names rather than broadly reusable concepts, and no specific named datasets are stated in the abstract.

## Links

- [Abstract](https://arxiv.org/abs/2612.18035)
- [PDF](https://arxiv.org/pdf/2612.18035)

