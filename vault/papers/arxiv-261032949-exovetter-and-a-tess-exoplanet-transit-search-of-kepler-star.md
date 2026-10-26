---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "ExoVetter and a TESS Exoplanet Transit Search of Kepler Stars as Ground Truth"
description: "This paper introduces exoVetter, a modular Python framework designed for the automated vetting of transiting exoplanet candidates in high-cadence photometry. By leveraging overlapping observations from the TESS and Kepler missions, the authors establish a 'ground truth' to define and validate baseline performance thresholds for various vetting metrics, including flux-level and centroid-offset analysis. The study demonstrates the effectiveness of these metrics on over 324,000 TESS light curves, showing that reliable planet catalogs can be produced even for dim targets (>13.5 Tmag) for short-period events, effectively bridging the gap between mission-specific pipelines and general-purpose vetting tools."
resource: "https://arxiv.org/abs/2610.32949"
tags:
  - "astrophysics"
  - "time-series-analysis"
  - "open-source-software"
  - "signal-processing"
  - "photometry"
  - "exoplanets"
  - "benchmarking"
timestamp: "2026-10-26T04:24:44Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Matthew M. Dallas"
  - literal: "Susan E. Mullally"
  - literal: "Fergal Mullally"
  - literal: "Michelle Kunimoto"
  - literal: "Te Han"
  - literal: "Timothy D. Brandt"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32949"
paper_source: "arxiv"
architectures:
  []
concepts:
  []
datasets:
  []
open_questions:
  - name: "automated-centroid-offset-reliability"
    description: "Statistically significant centroid offsets detected at sub-pixel scales are frequently identified as spurious artifacts caused by instrumental noise, stellar crowding, or low-quality difference images. Developing robust automated methods to distinguish these noise-driven detections from real astrophysical offsets remains a challenge, as current automated pipelines often require manual inspection of diagnostic plots to confirm the validity of measurements below certain thresholds (e.g., 0.2 pixels in TESS data)."
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:24:44Z"
created_at: "2026-10-26T04:24:44Z"
---

# ExoVetter and a TESS Exoplanet Transit Search of Kepler Stars as Ground Truth

**Authors**: Matthew M. Dallas, Susan E. Mullally, Fergal Mullally, Michelle Kunimoto, Te Han, Timothy D. Brandt
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32949](https://arxiv.org/abs/2610.32949)

## Summary

This paper introduces exoVetter, a modular Python framework designed for the automated vetting of transiting exoplanet candidates in high-cadence photometry. By leveraging overlapping observations from the TESS and Kepler missions, the authors establish a 'ground truth' to define and validate baseline performance thresholds for various vetting metrics, including flux-level and centroid-offset analysis. The study demonstrates the effectiveness of these metrics on over 324,000 TESS light curves, showing that reliable planet catalogs can be produced even for dim targets (>13.5 Tmag) for short-period events, effectively bridging the gap between mission-specific pipelines and general-purpose vetting tools.

## Key Contributions

- Introduced exoVetter, an open-source, modular Python package for automated vetting of exoplanet candidates across different photometric missions.
- Established quantitative baseline thresholds for several flux-level and centroid-offset vetting metrics using Kepler-observed stars as a ground truth.
- Processed 324,530 TESS light curves to demonstrate the pipeline's ability to distinguish real events from noise and false positives.
- Demonstrated that exoplanet catalogs for dim targets (>13.5 Tmag) can achieve similar reliability to bright targets for short-period events.

## Limitations

The demonstration is primarily focused on short-period events and requires existing mission data (Kepler) to establish ground truth thresholds, which may not be available for all survey fields.

## Open Questions & Future Work

- [[automated-centroid-offset-reliability]]

## Archivist Review

The paper introduces ExoVetter, an open-source framework for exoplanet signal validation. While the tool is a valuable resource for the astrophysics community, the core methodology relies on established heuristic metrics rather than novel machine learning concepts. The identified open question regarding the reliability of automated centroid-offset measurements highlights a significant and unresolved technical bottleneck in astronomical time-series processing.

### Approved Open Questions
- Automated Centroid Offset Reliability: Improving the reliability of automated sub-pixel centroid measurements is critical for maximizing the purity of exoplanet catalogs from wide-field surveys without requiring labor-intensive manual inspection.

### Rejected Candidates
- [concept] ExoVetter (`exovetter`) - paper_local: ExoVetter is a specific software package/implementation rather than a novel, reusable ML or signal processing concept.
- [concept] Exoplanet Vetting (`exoplanet-vetting`) - generic: Exoplanet vetting is a general domain task/field in astrophysics rather than a specific algorithmic mechanism.
- [dataset] TESS-Light-Curves (`tess-light-curves`) - duplicate_existing: This refers to the general mission data from TESS, which is already represented in the vault through broader entries.
- [dataset] Kepler-Ground-Truth (`kepler-ground-truth`) - paper_local: This describes a validation methodology (cross-matching TESS with Kepler) rather than a standalone, named benchmark dataset.

## Links

- [Abstract](https://arxiv.org/abs/2610.32949)
- [PDF](https://arxiv.org/pdf/2610.32949)

