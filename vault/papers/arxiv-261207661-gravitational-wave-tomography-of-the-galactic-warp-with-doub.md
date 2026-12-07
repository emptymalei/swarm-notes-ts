---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Gravitational-wave tomography of the Galactic warp with double white dwarfs"
description: "The paper forecasts how a future network of space-based gravitational-wave detectors (LISA, TianQin, and Taiji) could reconstruct the Galactic warp using double white dwarf binaries as tracers, which can probe obscured regions without electromagnetic counterparts. The analysis accounts for position uncertainties and source selection effects within a controlled catalogue. In that setting the network recovers the prescribed warp and distinguishes midplane bending from symmetric thickening. The warp amplitude is constrained to a relative 68% credible half-width of 4.4% near 12 kpc, while in a simulated Milky Way analogue the relative half-width degrades to 11% with two vertical components and 25% with one."
resource: "https://arxiv.org/abs/2612.07661"
tags:
  - "gravitational-waves"
  - "astrophysics"
  - "galactic-dynamics"
  - "statistical-inference"
  - "simulation-study"
  - "forecasting"
timestamp: "2026-12-07T04:19:19Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Wen-Fan Feng"
  - literal: "Yang Huang"
  - literal: "Ziming Wang"
  - literal: "Han Wang"
  - literal: "Ruo-Yu Guan"
  - literal: "Yong Yuan"
  - literal: "Yan Wang"
  - literal: "Lijing Shao"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07661"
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
processed_at: "2026-12-07T04:19:19Z"
created_at: "2026-12-07T04:19:19Z"
---

# Gravitational-wave tomography of the Galactic warp with double white dwarfs

**Authors**: Wen-Fan Feng, Yang Huang, Ziming Wang, Han Wang, Ruo-Yu Guan, Yong Yuan, Yan Wang, Lijing Shao
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07661](https://arxiv.org/abs/2612.07661)

## Summary

The paper forecasts how a future network of space-based gravitational-wave detectors (LISA, TianQin, and Taiji) could reconstruct the Galactic warp using double white dwarf binaries as tracers, which can probe obscured regions without electromagnetic counterparts. The analysis accounts for position uncertainties and source selection effects within a controlled catalogue. In that setting the network recovers the prescribed warp and distinguishes midplane bending from symmetric thickening. The warp amplitude is constrained to a relative 68% credible half-width of 4.4% near 12 kpc, while in a simulated Milky Way analogue the relative half-width degrades to 11% with two vertical components and 25% with one.

## Key Contributions

- Demonstrates that a LISA-TianQin-Taiji network can reconstruct the Galactic warp from double white dwarf binaries, independent of electromagnetic counterparts.
- Shows the network distinguishes midplane bending of the warp from symmetric disk thickening (flaring) in a controlled catalogue.
- Achieves a 4.4% relative 68% credible half-width on the warp amplitude near Galactocentric radius 12 kpc in the controlled catalogue.
- Quantifies degradation in a simulated Milky Way analogue: 11% relative half-width with two vertical components and 25% with one at 12 kpc.

## Limitations

Results are forecasts from a controlled catalogue and a simulated Milky Way analogue rather than observed data; constraints degrade substantially when only one vertical component is available.

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. Both open-question candidates were judged against the requirement of a substantial, reusable unresolved bottleneck beyond this single forecast paper. The source-confusion question duplicates the existing overlapping-signals question in the vault, and the cross-tracer comparison is specific to Galactic warp and flare studies, so neither was approved.

### Rejected Candidates
- [open_question] Source confusion in galactic GW foreground (`gw-source-confusion-near-1mhz`) - duplicate_existing: This overlaps substantially with the existing vault open question handling-overlapping-gravitational-wave-signals, so it would create a near-duplicate.
- [open_question] Comparing warp traced by different tracers (`cross-tracer-warp-flare-comparison`) - paper_local: The question is tied to Galactic warp and flare geometry across specific tracer populations and is not a broadly reusable ML or methodological bottleneck.

## Links

- [Abstract](https://arxiv.org/abs/2612.07661)
- [PDF](https://arxiv.org/pdf/2612.07661)

