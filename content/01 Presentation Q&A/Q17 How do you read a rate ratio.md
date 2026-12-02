---
title: "How do you read a rate ratio?"
type: question
tags:
  - question
  - presentation-q-a
description: "Turning a log-scale coefficient into a percentage."
---

## Say this
> The model works on the log scale, so I exponentiate each coefficient to get a rate ratio, the factor by which expected richness is multiplied per unit of the predictor. One means no effect. 0.94 means 6% fewer species per standard deviation. 0.65 means 35% fewer. Effects compound: two standard deviations of tree cover give 0.65 times 0.65, about 0.42, so 58% fewer focal species.

## Worked example
Spatial covariance in M3c: β = −0.0611. e^−0.0611 = 0.94. At an average point, predicted richness goes from 11.29 to 10.62 species per SD (243 covariance units).

## The chain underneath
[[Linear Predictor]] → [[Log Link]] → [[Exponential and e]] → [[Rate Ratio]] → [[Per-SD Effect]]. Visual: [[Figure - The Log Link]].

Related: [[Q18 Why standardize]] · [[Figure - Rate Ratio Dot Plot]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
