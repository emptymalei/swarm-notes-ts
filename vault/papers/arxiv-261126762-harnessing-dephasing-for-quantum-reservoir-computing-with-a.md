---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Harnessing Dephasing for Quantum Reservoir Computing with a Minimum Complexity Architecture: Applications to Nonlinear Time-Series Prediction"
description: "This work proposes a minimum complexity quantum reservoir computing (QRC) model that uses pure dephasing within an open uniform XX spin chain as a computational resource. The authors show that under suitable input encoding, pure dephasing guarantees the echo state and fading memory properties even without amplitude damping, and that combined with amplitude damping it yields distinct stationary states per input that shape reservoir dynamics. Information processing capacity analysis demonstrates that jointly tuning the two decoherence mechanisms controls the trade-off between memory and nonlinearity. On synthetic benchmarks the model performs well, and its 6-qubit configuration outperforms three multi-reservoir echo state network baselines on over half of the real-world nonlinear time-series prediction tasks."
resource: "https://arxiv.org/abs/2611.26762"
tags:
  - "quantum-reservoir-computing"
  - "reservoir-computing"
  - "quantum-computing"
  - "echo-state-networks"
  - "time-series-forecasting"
  - "nonlinear-dynamics"
  - "quantum-machine-learning"
timestamp: "2026-11-23T04:22:49Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yicheng Song"
  - literal: "Zhipeng Yang"
  - literal: "Heng Fan"
  - literal: "Gouhei Tanaka"
issued:
  date-parts:
    - [2026, 11, 19]

# Domain-specific custom fields
paper_id: "2611.26762"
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
processed_at: "2026-11-23T04:22:49Z"
created_at: "2026-11-23T04:22:49Z"
---

# Harnessing Dephasing for Quantum Reservoir Computing with a Minimum Complexity Architecture: Applications to Nonlinear Time-Series Prediction

**Authors**: Yicheng Song, Zhipeng Yang, Heng Fan, Gouhei Tanaka
**Date**: 2026-11-19
**Paper ID**: [arxiv:2611.26762](https://arxiv.org/abs/2611.26762)

## Summary

This work proposes a minimum complexity quantum reservoir computing (QRC) model that uses pure dephasing within an open uniform XX spin chain as a computational resource. The authors show that under suitable input encoding, pure dephasing guarantees the echo state and fading memory properties even without amplitude damping, and that combined with amplitude damping it yields distinct stationary states per input that shape reservoir dynamics. Information processing capacity analysis demonstrates that jointly tuning the two decoherence mechanisms controls the trade-off between memory and nonlinearity. On synthetic benchmarks the model performs well, and its 6-qubit configuration outperforms three multi-reservoir echo state network baselines on over half of the real-world nonlinear time-series prediction tasks.

## Key Contributions

- A minimum complexity QRC model built on an open uniform XX chain in which pure dephasing serves as a resource rather than noise to be suppressed.
- Proof that pure dephasing with suitable input encoding ensures echo state and fading memory properties even without amplitude damping.
- Information processing capacity analysis showing joint control of dephasing and amplitude damping spans diverse memory-nonlinearity capacity profiles.
- A 6-qubit QRC configuration that outperforms three multi-reservoir echo state network baselines on over half of the real-world nonlinear time-series prediction tasks.

## Archivist Review

No standalone concepts or datasets accepted; the model is paper-specific and the benchmark datasets are not named in the abstract.

## Links

- [Abstract](https://arxiv.org/abs/2611.26762)
- [PDF](https://arxiv.org/pdf/2611.26762)

