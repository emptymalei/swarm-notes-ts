---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Motion-Native Predictive Beam Shaping via Geometric Entities for Near-Field XL-MIMO"
description: "The paper addresses near-field XL-MIMO beam management, where spherical-wave focusing is highly sensitive to user motion, finite beam update rates, and execution delays. It proposes geometrically parameterized beamshaping (GPBS), which uses a continuous-time geometric entity to fuse complex pilots with delayed point and interval sensing, enabling single-pass pilot likelihood refinement and quadratic motion forecasting. GPBS coherently combines predicted spherical responses through a cross-window activation kernel with handoff phase alignment at O(MQ) complexity. The authors provide theoretical characterizations of resolvable spatial directions, conditions under which fusing pilots with interval reports reduces forecast variance, and conditions for normalized beam transitions to exceed constituent gains. Simulations report improved spectral efficiency and rate continuity over causal tracking and beam-shaping baselines, with millisecond-level beam synthesis across mobility profiles and near-field multipath channels."
resource: "https://arxiv.org/abs/2611.35780"
tags:
  - "control-systems"
  - "forecasting"
  - "real-time-modeling"
  - "continuous-time-modeling"
  - "wireless-communications"
  - "predictive-modeling"
timestamp: "2026-11-30T04:22:17Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Yuheng Fan"
  - literal: "Chuang Yang"
  - literal: "Mugen Peng"
issued:
  date-parts:
    - [2026, 11, 26]

# Domain-specific custom fields
paper_id: "2611.35780"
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
processed_at: "2026-11-30T04:22:17Z"
created_at: "2026-11-30T04:22:17Z"
---

# Motion-Native Predictive Beam Shaping via Geometric Entities for Near-Field XL-MIMO

**Authors**: Yuheng Fan, Chuang Yang, Mugen Peng
**Date**: 2026-11-26
**Paper ID**: [arxiv:2611.35780](https://arxiv.org/abs/2611.35780)

## Summary

The paper addresses near-field XL-MIMO beam management, where spherical-wave focusing is highly sensitive to user motion, finite beam update rates, and execution delays. It proposes geometrically parameterized beamshaping (GPBS), which uses a continuous-time geometric entity to fuse complex pilots with delayed point and interval sensing, enabling single-pass pilot likelihood refinement and quadratic motion forecasting. GPBS coherently combines predicted spherical responses through a cross-window activation kernel with handoff phase alignment at O(MQ) complexity. The authors provide theoretical characterizations of resolvable spatial directions, conditions under which fusing pilots with interval reports reduces forecast variance, and conditions for normalized beam transitions to exceed constituent gains. Simulations report improved spectral efficiency and rate continuity over causal tracking and beam-shaping baselines, with millisecond-level beam synthesis across mobility profiles and near-field multipath channels.

## Key Contributions

- GPBS fuses asynchronous complex pilots with delayed point and interval sensing via a continuous-time geometric entity that supplies terminal derivatives for quadratic forecasting.
- A cross-window activation kernel coherently integrates predicted spherical responses with constructive handoff phase alignment in O(MQ) operations.
- Theoretical analysis of spatial directions resolved by gain-profiled pilots and conditions under which pilot-interval fusion lowers forecast variance below single-source fits.
- Derivation of the exact condition under which normalized beam transitions exceed both constituent gains, mitigating handoff notches.
- Simulations show improved spectral efficiency and rate continuity over causal tracking baselines with millisecond-level beam synthesis across mobility profiles.

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. Both open-question candidates were rejected because they rest on a single future-work sentence and are specific to near-field beam management rather than unresolved forecasting bottlenecks that recur across the vault. The approval bar requires a substantial, reusable unresolved mechanism, and neither candidate meets it.

### Rejected Candidates
- [open_question] Beam-Dependent Pilot Acquisition Design (`beam-dependent-pilot-acquisition`) - weak_evidence: The question is supported only by a single future-work sentence and is confined to pilot scheduling for held-beam synthesis in wireless systems.
- [open_question] Multi-User Predictive Beam Scheduling (`multi-user-predictive-beam-scheduling`) - generic: Extending a single-user method to multiple users is routine future-work boilerplate with no specific unresolved mechanism identified.

## Links

- [Abstract](https://arxiv.org/abs/2611.35780)
- [PDF](https://arxiv.org/pdf/2611.35780)

