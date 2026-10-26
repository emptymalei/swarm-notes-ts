---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Phase-based Edge Coupling: Modeling Overlapping Functional Architectures and High-Order Edge-to-Edge Interactions in EEG Networks"
description: "This paper introduces Phase-based Edge-centric Coupling (PEC), a novel framework for EEG network analysis that shifts the focus from nodal channels to the interactions between edges. By deriving edge time series from phase differences and quantifying their coupling via normalized inner products, PEC captures overlapping functional architectures and higher-order dynamics that node-centric models miss. Results indicate that PEC excels in individual identifiability and characterizing dynamic cognitive states, particularly in multi-brain dyadic coordination scenarios, provided sufficient signal length is available."
resource: "https://arxiv.org/abs/2610.32286"
tags:
  - "neuroscience"
  - "eeg"
  - "time-series-analysis"
  - "network-analysis"
  - "biomedical-signal-processing"
  - "spatiotemporal-modeling"
  - "complex-systems"
  - "signal-processing"
timestamp: "2026-10-26T04:32:22Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Chengcheng Wu"
  - literal: "Zichen Shi"
  - literal: "Jiayang Xu"
  - literal: "Shanbao Tong"
  - literal: "Xiaoli Guo"
issued:
  date-parts:
    - [2026, 10, 23]

# Domain-specific custom fields
paper_id: "2610.32286"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "phase-based-edge-centric-coupling"
    description: "An EEG network modeling framework that transforms nodal phase data into edge time series to quantify higher-order interactions between functional connections."
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-10-26T04:32:22Z"
created_at: "2026-10-26T04:32:22Z"
---

# Phase-based Edge Coupling: Modeling Overlapping Functional Architectures and High-Order Edge-to-Edge Interactions in EEG Networks

**Authors**: Chengcheng Wu, Zichen Shi, Jiayang Xu, Shanbao Tong, Xiaoli Guo
**Date**: 2026-10-23
**Paper ID**: [arxiv:2610.32286](https://arxiv.org/abs/2610.32286)

## Summary

This paper introduces Phase-based Edge-centric Coupling (PEC), a novel framework for EEG network analysis that shifts the focus from nodal channels to the interactions between edges. By deriving edge time series from phase differences and quantifying their coupling via normalized inner products, PEC captures overlapping functional architectures and higher-order dynamics that node-centric models miss. Results indicate that PEC excels in individual identifiability and characterizing dynamic cognitive states, particularly in multi-brain dyadic coordination scenarios, provided sufficient signal length is available.

## Key Contributions

- Proposed the Phase-based Edge-centric Coupling (PEC) algorithm to model higher-order interactions in EEG networks by deriving edge time series from instantaneous phase differences.
- Demonstrated that PEC achieves high accuracy (<10% relative error) and robustness (AUROC > 0.7) in detecting spurious couplings compared to traditional node-centric methods.
- Showed that PEC significantly improves individual neural fingerprinting and cognitive-state identifiability when data length exceeds 16 cycles.
- Established that PEC can identify overlapping modular structures and connector hubs in brain networks, providing a more flexible representation of multifunctional neural organization than hard-partitioned modules.

## Limitations

The PEC algorithm requires a minimum data length of approximately 16 cycles to consistently outperform traditional node-centric approaches.

## Key Concepts

- [[phase-based-edge-centric-coupling]]: An EEG network modeling framework that transforms nodal phase data into edge time series to quantify higher-order interactions between functional connections.

## Archivist Review

I approved the primary methodological contribution 'Phase-based Edge-centric Coupling' (PEC) as it represents a significant adaptation of edge-centric network theory to the phase dynamics of electrophysiological signals. This method provides a reusable way to capture overlapping functional architectures that standard node-centric models overlook. I rejected the 'edge-centric paradigm' as it is an existing, broader field of study mentioned for context rather than a novel development by the authors.

### Approved Concepts
- Phase-based Edge-centric Coupling: Traditional EEG analysis is node-centric; this method introduces the first phase-specific edge-centric approach for EEG, allowing for the detection of overlapping functional modules and higher-order dependencies in brain networks.

### Rejected Candidates
- [concept] Edge-centric Paradigm (`edge-centric-paradigm`) - not_novel: The edge-centric paradigm is a well-established framework in network neuroscience (specifically in fMRI and DTI research) and is not a novel contribution of this paper.

## Links

- [Abstract](https://arxiv.org/abs/2610.32286)
- [PDF](https://arxiv.org/pdf/2610.32286)

