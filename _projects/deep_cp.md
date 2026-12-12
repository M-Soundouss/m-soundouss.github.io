---
layout: page
title: Deep conformal prediction for robust models
description: Making deep classifiers reliable with conformal prediction sets, including on noisy and atypical data.
importance: 4
category: research
---

**Paper:** *Deep Conformal Prediction for Robust Models*, with Sylvain Rousseau and Sébastien Destercke. 18th International Conference on Information Processing and Management of Uncertainty in Knowledge-Based Systems (IPMU 2020), Lisbon.
[DOI](https://doi.org/10.1007/978-3-030-50146-4_39) · [PDF](https://hal.science/hal-02944875/file/IPMU_Paper_conformal.pdf)

**French version:** *Prédiction conformelle profonde pour des modèles robustes*, EGC 2020, Brussels. [PDF](https://hal.science/hal-02469294/file/1002585%20%281%29.pdf)

**Code:** [github.com/M-Soundouss/density_based_conformal_prediction](https://github.com/M-Soundouss/density_based_conformal_prediction)

Deep models are used everywhere, so making them robust and reliable matters, especially for critical decisions. This experimental paper studies conformal prediction on top of deep models.

- Conformal prediction outputs a set of classes that contains the true class with a user-defined frequency.
- For atypical examples, the conformal predictor can return the empty set, which signals that the model should not be trusted on that input.
- The experiments show good behaviour of the conformal approach, especially when the data are noisy.
