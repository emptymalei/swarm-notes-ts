---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Holographic Quantum Recurrent Neural Networks for Single-Shot Generative Modeling"
description: "The paper introduces the holographic quantum recurrent neural network (HQRNN), a parameterized quantum circuit that partitions qubits into data and hidden registers coupled by cross-register Ising-ZZ interactions. Partial measurement of the data register induces a non-unitary update of the hidden register, providing an intrinsic recurrent memory without explicit time encoding or measurement feedback loops. In noiseless simulation the HQRNN achieves the best novelty-coverage balance among six classical generative models with matched parameter budgets, and on IBM hardware it generates downsampled MNIST digits 0 and 1 using 14 qubits without classical post-processing. For time-series forecasting, binary encodings of rates of change are mapped to computational basis states, enabling single-shot inference with a depth-1 circuit of 78 trainable parameters that attains the highest total return and directional accuracy on two financial series among classical statistical baselines."
resource: "https://arxiv.org/abs/2612.18058"
tags:
  - "quantum-computing"
  - "generative-modeling"
  - "quantum-machine-learning"
  - "recurrent-depth"
  - "time-series-forecasting"
  - "financial-time-series"
timestamp: "2026-12-14T04:25:01Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Jiwon Choi"
  - literal: "Chae-Yeun Park"
issued:
  date-parts:
    - [2026, 12, 11]

# Domain-specific custom fields
paper_id: "2612.18058"
paper_source: "arxiv"
architectures:
  - "quantum-neural-networks"
concepts:
  - name: "holographic-quantum-recurrent-neural-network"
    description: "A parameterized quantum circuit that splits qubits into data and hidden registers coupled by cross-register Ising-ZZ interactions, where partial measurement of the data register non-unitarily updates the hidden register to give intrinsic recurrent memory."
datasets:
  []
open_questions:
  []
skill: "TimeSeriesSkill"
processed_at: "2026-12-14T04:25:01Z"
created_at: "2026-12-14T04:25:01Z"
---

# Holographic Quantum Recurrent Neural Networks for Single-Shot Generative Modeling

**Authors**: Jiwon Choi, Chae-Yeun Park
**Date**: 2026-12-11
**Paper ID**: [arxiv:2612.18058](https://arxiv.org/abs/2612.18058)

## Summary

The paper introduces the holographic quantum recurrent neural network (HQRNN), a parameterized quantum circuit that partitions qubits into data and hidden registers coupled by cross-register Ising-ZZ interactions. Partial measurement of the data register induces a non-unitary update of the hidden register, providing an intrinsic recurrent memory without explicit time encoding or measurement feedback loops. In noiseless simulation the HQRNN achieves the best novelty-coverage balance among six classical generative models with matched parameter budgets, and on IBM hardware it generates downsampled MNIST digits 0 and 1 using 14 qubits without classical post-processing. For time-series forecasting, binary encodings of rates of change are mapped to computational basis states, enabling single-shot inference with a depth-1 circuit of 78 trainable parameters that attains the highest total return and directional accuracy on two financial series among classical statistical baselines.

## Key Contributions

- Introduces HQRNN, a data/hidden register quantum circuit with cross-register ZZ coupling that yields intrinsic recurrent memory via partial measurement
- Achieves the best novelty-coverage balance among six classical generative baselines under matched parameter budgets in noiseless simulation
- Generates downsampled MNIST digits 0 and 1 on real IBM hardware using 14 qubits without classical post-processing
- Extends HQRNN to financial time-series forecasting with single-shot inference using a depth-1 circuit of 78 trainable parameters
- Reports highest total return and directional accuracy on two financial time series versus classical statistical baselines

## Key Concepts

- [[holographic-quantum-recurrent-neural-network]]: A parameterized quantum circuit that splits qubits into data and hidden registers coupled by cross-register Ising-ZZ interactions, where partial measurement of the data register non-unitarily updates the hidden register to give intrinsic recurrent memory.

## Archivist Review

The approval standard required a concept to be central to the paper's contribution and reusable as a distinct mechanism, which the HQRNN partial-measurement recurrence meets. The open question on scaling NISQ quantum recurrent models was rejected because it is mostly paper-local (tied to the authors' noise-normalized entry rule) and overlaps the existing quantum-computational-overhead-scalability question. The MNIST subset was rejected as a routine benchmark dataset, and no dataset was approved.

### Approved Concepts
- Holographic Quantum Recurrent Neural Network (HQRNN): It is the central architecture proposed by the paper and its measurement-induced recurrence mechanism is the claimed novelty.

### Rejected Candidates
- [open_question] Scaling Quantum Recurrent Models on NISQ Hardware (`nisq-hardware-quantum-recurrent-scaling`) - duplicate_existing: The question is largely paper-local, tied to the authors' noise-normalized entry rule, and overlaps the existing quantum-computational-overhead-scalability open question.
- [dataset] MNIST (`mnist`) - generic: MNIST is a routine, widely used benchmark and its downsampled digit-0/1 subset is not a reusable standalone dataset note.

## Links

- [Abstract](https://arxiv.org/abs/2612.18058)
- [PDF](https://arxiv.org/pdf/2612.18058)

