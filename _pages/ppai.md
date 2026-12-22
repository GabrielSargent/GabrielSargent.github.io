---
permalink: /publications/ppai/
title: "Prediction-Powered Adaptive Inference with Pretrained AI Models for Contextual Bandits"
layout: single
author_profile: true
scholar_paper:
  authors:
    - Gabriel Sargent
    - Will Wei Sun
    - Zhengwu Zhang
    - Yufeng Liu
  date: "2026/07"
  pdf: /files/PPAI.pdf
  conference: "Proceedings of the 43rd International Conference on Machine Learning"
  volume: "306"
  firstpage: "107642"
  lastpage: "107669"
  publisher: PMLR
---

**Gabriel Sargent**, Will Wei Sun, Zhengwu Zhang, and Yufeng Liu.

*International Conference on Machine Learning (ICML), 2026. PMLR 306, pp. 107642–107669.*

[PDF](/files/PPAI.pdf) &nbsp;·&nbsp; [PMLR proceedings](https://proceedings.mlr.press/v306/sargent26a.html)

## Abstract

In adaptive experiments, statistical inference is essential for reliable decision-making and scientific discovery. Often in these settings, collecting labeled data is expensive, but decision-makers have access to large unlabeled datasets and strong pretrained AI models that can predict outcomes. Effectively leveraging these predictions in online experiments poses fundamental challenges: AI predictions may be inaccurate, and data collected under adaptive policies are inherently non-i.i.d., invalidating classical inference techniques. To address these challenges, we propose a Prediction-Powered Adaptive Inference (PPAI) estimator that integrates unlabeled data, predicted labels, and adaptively collected labeled data. We establish asymptotic normality of the PPAI estimator under mild conditions on the data-collection policy, enabling valid confidence intervals and hypothesis tests for a broad class of Z-functionals. The estimator incorporates a data-driven tuning mechanism that weights AI predictions according to their informativeness, guaranteeing that the asymptotic variance is no worse than that of the labeled-only baseline, and is strictly smaller when predictions are informative. Numerical experiments and a movie recommendation application further support the theory, illustrating efficiency gains with informative AI predictions and robust performance with inaccurate predictions.
