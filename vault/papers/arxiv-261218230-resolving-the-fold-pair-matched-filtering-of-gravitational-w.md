---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Resolving the fold pair: matched filtering of gravitational waves lensed near caustics"
description: "The paper studies when a matched-filter search can resolve the two images of a gravitational wave that merge at a fold caustic, analogous to the Rayleigh and Sparrow resolution criteria in optics. The resolution is governed by a single parameter R, the fold time delay in units of the matched-filter autocorrelation width of the source, and the signal-to-noise time series splits into two peaks at R_c of about 0.65 to 0.70, nearly independent of lens mass. The threshold is derived analytically as a Sparrow-type criterion via pitchfork and cusp bifurcations, with the threshold scaling as r^(2/3) in the amplitude asymmetry r of the images. Below threshold, an unlensed template recovers the pair with biased source parameters, while a two-geometric-optics-image doublet misses the diffraction effects and returns biased lens parameters for R less than about 2."
resource: "https://arxiv.org/abs/2612.18230"
tags:
  - "gravitational-waves"
  - "gravitational-lensing"
  - "gravitational-wave-analysis"
  - "statistical-inference"
  - "signal-processing"
  - "astrophysics"
timestamp: "2026-12-14T04:23:09Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Anna Moreso Serra"
  - literal: "Oleg Bulashenko"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18230"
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
processed_at: "2026-12-14T04:23:09Z"
created_at: "2026-12-14T04:23:09Z"
---

# Resolving the fold pair: matched filtering of gravitational waves lensed near caustics

**Authors**: Anna Moreso Serra, Oleg Bulashenko
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18230](https://arxiv.org/abs/2612.18230)

## Summary

The paper studies when a matched-filter search can resolve the two images of a gravitational wave that merge at a fold caustic, analogous to the Rayleigh and Sparrow resolution criteria in optics. The resolution is governed by a single parameter R, the fold time delay in units of the matched-filter autocorrelation width of the source, and the signal-to-noise time series splits into two peaks at R_c of about 0.65 to 0.70, nearly independent of lens mass. The threshold is derived analytically as a Sparrow-type criterion via pitchfork and cusp bifurcations, with the threshold scaling as r^(2/3) in the amplitude asymmetry r of the images. Below threshold, an unlensed template recovers the pair with biased source parameters, while a two-geometric-optics-image doublet misses the diffraction effects and returns biased lens parameters for R less than about 2.

## Key Contributions

- Shows the signal-to-noise time series splits into two peaks at R_c of about 0.65 to 0.70, well below R=1, nearly independent of lens mass.
- Derives an analytic Sparrow-type resolution threshold via pitchfork (equal images) and cusp (unequal images) bifurcations, with threshold scaling as r^(2/3).
- Identifies a complex response with a relative Morse phase of pi/2 between the two fold images, unlike optics.
- Demonstrates that a geometric-optics doublet and unlensed templates yield biased lens or source parameters for R less than about 2 and that the uniform Airy approximation is needed for R approximately 0.4 to 4.4 and loud events.

## Archivist Review

No concept or dataset candidates were supplied, so none could be approved. Both open questions are tied to the specific fold-caustic lensing setup and specific future-work plans in this paper, so I rejected them as paper-local rather than broadly unresolved bottlenecks. The standard applied was to approve only items that are substantial, reusable beyond this paper, and not near-duplicates of existing vault entries.

### Rejected Candidates
- [open_question] Waveform model crossover near caustics (`waveform-model-crossover-caustics`) - paper_local: The crossover is computed for one source, one lens and one detector sensitivity, and its general map is a narrow, lensed-GW-specific question outside the vault's time-series focus.
- [open_question] Physically constrained two-image search statistic (`physically-constrained-two-image-statistic`) - weak_evidence: The question rests on the paper's stated future-work plans rather than a demonstrated, broadly recurring bottleneck, and it is specific to lensed gravitational-wave search statistics.

## Links

- [Abstract](https://arxiv.org/abs/2612.18230)
- [PDF](https://arxiv.org/pdf/2612.18230)

