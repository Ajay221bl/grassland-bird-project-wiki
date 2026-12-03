---
title: "What is AICc, why AICc instead of AIC, and did it change anything?"
type: question
tags:
  - question
  - presentation-q-a
description: "The model score and its small-sample correction."
---

## Say this
> AICc is a score for each model: how badly it fits, plus a penalty for every extra ingredient. Lower is better. The "c" adds a correction for small samples, which grows when a model has many ingredients compared with the amount of data. Dr. Roberts asked for it. With 376 points and at most seven ingredients, the correction is tiny, 0.1 to 0.3 points, so AICc and AIC rank my models the same way. It costs nothing and protects you when data are scarce.

## Worked example, best all-species model (M3c)
AIC = −2 × (−938.385) + 2 × 7 = 1,890.770. Correction = 2 × 7 × 8 / (376 − 7 − 1) = 0.304. AICc = 1,891.074.

## Words to know
[[Log-Likelihood]] · [[AIC]] · [[AICc]] · [[Delta AICc]] · [[Akaike Weight]] · [[Why fit must pay rent for complexity]]

Related: [[Q21 Why not p-values or stepwise]] · [[Q23 What does a weight of 0.97 mean]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
