---
# OKF Required Field
type: "paper"

# OKF Recommended Core Fields
title: "Reservoir Computing Architectures with Rational Readouts: Enhanced Expressivity at Linear-Regression Cost"
description: "Reservoir computing (RC) is a machine learning paradigm for time-series forecasting of dynamical systems, where training reduces to linear regression on fixed nonlinear reservoir features. This work extends standard RC by introducing a rational readout inspired by Padé approximants, which is rational in the features yet still trained via linear regression. The rational readout increases model expressivity while preserving RC's efficient training. Across several reservoir architectures and nonlinear dynamical systems, the approach improves short-term forecast accuracy, better reproduces statistical properties of the dynamics, and yields more stable long-term rollouts."
resource: "https://arxiv.org/abs/2612.07610"
tags:
  - "reservoir-computing"
  - "dynamical-systems"
  - "chaotic-systems"
  - "time-series-forecasting"
  - "linear-models"
  - "nonlinear-dynamics"
  - "efficient-training"
timestamp: "2026-12-07T04:21:09Z"

# CSL-compatible fields (Retained as custom)
author:
  - literal: "Joel Steinegger"
  - literal: "Christoph Räth"
  - literal: "Michael A. Klatt"
issued:
  date-parts:
    - [2026, 12, 4]

# Domain-specific custom fields
paper_id: "2612.07610"
paper_source: "arxiv"
architectures:
  []
concepts:
  - name: "rational-readout"
    description: "A reservoir computing readout that forms a rational function of the reservoir features (Padé-inspired) while remaining trainable by linear regression."
datasets:
  []
open_questions:
  - name: "rational-readout-equation-error-bias"
    description: "Equation-error linearization of rational readouts does not minimize the true one-step prediction error, and the squared-denominator weighting biases the fit. Open questions include whether iterative reweighting by the previous iteration's denominator, or direct minimization of the output error with Levenberg–Marquardt-type methods, can remove this bias while keeping training efficient. It also remains open whether such remedies help configurations where the linearized rational fit does not outperform the linear readout, such as cases where optimal regularization effectively switches off the denominator."
skill: "TimeSeriesSkill"
processed_at: "2026-12-07T04:21:09Z"
created_at: "2026-12-07T04:21:09Z"
---

# Reservoir Computing Architectures with Rational Readouts: Enhanced Expressivity at Linear-Regression Cost

**Authors**: Joel Steinegger, Christoph Räth, Michael A. Klatt
**Date**: 2026-12-04
**Paper ID**: [arxiv:2612.07610](https://arxiv.org/abs/2612.07610)

## Summary

Reservoir computing (RC) is a machine learning paradigm for time-series forecasting of dynamical systems, where training reduces to linear regression on fixed nonlinear reservoir features. This work extends standard RC by introducing a rational readout inspired by Padé approximants, which is rational in the features yet still trained via linear regression. The rational readout increases model expressivity while preserving RC's efficient training. Across several reservoir architectures and nonlinear dynamical systems, the approach improves short-term forecast accuracy, better reproduces statistical properties of the dynamics, and yields more stable long-term rollouts.

## Key Contributions

- Introduces a rational readout for reservoir computing inspired by Padé approximants that is nonlinear in the features yet trainable by linear regression
- Demonstrates improved short-term forecasting accuracy over standard linear readouts across multiple reservoir architectures
- Shows improved reproduction of statistical properties of chaotic dynamics and more stable long-term rollouts

## Open Questions & Future Work

- [[rational-readout-equation-error-bias]]

## Key Concepts

- [[rational-readout]]: A reservoir computing readout that forms a rational function of the reservoir features (Padé-inspired) while remaining trainable by linear regression.

## Archivist Review

The approval standard favored reusable mechanisms central to the paper's contribution, so the rational readout was approved as a distinct, transferable concept. The equation-error bias question was approved because it names a specific, general estimation bottleneck in rational fitting rather than boilerplate future work. No datasets were named in the analysis, so none were approved.

### Approved Concepts
- Rational Readout: Core novelty of the paper, changing the readout from linear to rational to increase expressivity without losing linear-regression training.

### Approved Open Questions
- Equation-Error Bias in Rational Fitting: Rational readouts gain expressivity from the denominator, but a biased fit limits how well that expressivity translates into accurate predictions. Removing the bias while keeping closed-form or cheap training would make the approach more reliable across reservoir architectures and systems.

## Links

- [Abstract](https://arxiv.org/abs/2612.07610)
- [PDF](https://arxiv.org/pdf/2612.07610)

