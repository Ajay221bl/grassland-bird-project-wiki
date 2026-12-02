---
title: "What does an Akaike weight of 0.97 mean?"
type: question
tags:
  - question
  - presentation-q-a
description: "Relative support within the candidate set."
---

## Say this
> Read it as the probability that M3c is the best model in my set for these data. It is computed from the AICc differences: each model gets e to the minus delta over two, and the weights are scaled to add to one. M3c is 66 times better supported than the runner-up, M3b. The weight is always relative to the set: a model I did not include gets no weight.

## If they push
- Lead over M0 of 29.5 AICc gives an evidence ratio of e^(29.5/2), in the millions.
- A high weight says nothing about whether the model fits well. That is the job of diagnostics.

## The chain underneath
[[Delta AICc]] → [[Akaike Weight]] → [[Evidence Ratio]]. Visual: [[Figure - AICc Weights]].

Related: [[Q22 Why is the focal best model unclear]] · [[Q29 Your data are underdispersed]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
