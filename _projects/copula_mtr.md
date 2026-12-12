---
layout: page
title: Copula-based conformal multi-target regression
description: Valid and efficient joint prediction regions for models with several outputs, using copulas.
importance: 2
category: research
---

**Paper:** *Copula-based conformal prediction for multi-target regression*, with Sébastien Destercke and Sylvain Rousseau. Pattern Recognition, vol. 120, 2021.
[DOI](https://doi.org/10.1016/j.patcog.2021.108101) · [arXiv](https://arxiv.org/abs/2101.12002)

**Also presented as:** a poster at the ICML 2021 Workshop on Distribution-Free Uncertainty Quantification, and in French at EGC 2022.

**Code:** [github.com/M-Soundouss/CopulaConformalMTR](https://github.com/M-Soundouss/CopulaConformalMTR)

In multi-target regression a model predicts several outputs at once, and the prediction region must contain all of them with a guaranteed global confidence level. The naive solution, a hyper-rectangle with independent targets and a Bonferroni-type correction, is valid but very conservative.

- The dependence between the targets is modelled with a copula, which links the marginal confidence levels to the global one.
- The empirical copula gives much smaller regions than the independence assumption, while keeping validity.
- The method is tested on several real datasets and builds on a neural network and random forests as the underlying predictors.

This work on conformal prediction for multi-target regression was later extended with ellipsoidal regions and to object detection.
