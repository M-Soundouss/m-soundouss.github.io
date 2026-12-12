---
layout: page
title: SPACR
description: Training regressors whose prediction intervals are valid at any confidence level, in a single pass.
importance: 1
category: research
---

**Paper:** *SPACR: Single-Pass Adaptive Training of Uncertainty-Aware Conformal Regressors*, with Sylvain Rousseau and Sébastien Destercke. Transactions on Machine Learning Research (TMLR), 2026.
[OpenReview](https://openreview.net/forum?id=dScMsfkwoC) · [arXiv](https://arxiv.org/abs/2606.10734)

**Code:** [github.com/M-Soundouss/SPACR](https://github.com/M-Soundouss/SPACR)

Conformal prediction is usually applied after a model has been trained, so the training objective is not aligned with the goal of producing narrow prediction intervals. SPACR (Single-Pass Adaptive Conformal Regressor) trains uncertainty-aware regressors directly.

- Accuracy, efficiency (narrow intervals) and validity are combined in one differentiable loss.
- The uncertainty estimate is decoupled from the target confidence level during training, so a single trained model gives valid intervals at several confidence levels at inference time. Methods such as DOICR need to be retrained for each level.
- On diverse datasets, SPACR gives tighter intervals and better coverage–efficiency trade-offs than standard conformal prediction and DOICR, at a much lower computational cost.
