---
layout: page
title: Ellipsoidal conformal multi-target regression
description: Ellipsoidal prediction regions based on the Mahalanobis distance, adapted to the shape of the errors.
importance: 3
category: research
---

**Paper:** *Ellipsoidal conformal inference for Multi-Target Regression*, with Sébastien Destercke and Sylvain Rousseau. 11th Symposium on Conformal and Probabilistic Prediction with Applications (COPA 2022), Brighton, UK.
[Slides](https://cml.rhul.ac.uk/copa2022/presentations/soundouss.pdf)

**Code:** [github.com/M-Soundouss/EllipsoidalConformalMTR](https://github.com/M-Soundouss/EllipsoidalConformalMTR)

Copula-based regions are still hyper-rectangles, which fit the real shape of multivariate errors poorly. This work uses ellipsoids instead.

- The non-conformity score is a Mahalanobis distance computed with a local estimate of the covariance matrix of the errors.
- The ellipsoids adapt to the correlations between targets and to how hard each example is, so the regions have a better-fitting volume than copula-based rectangles.
- The coverage guarantees of conformal prediction are kept.
- The method is compared with the copula-based approach on real datasets.
