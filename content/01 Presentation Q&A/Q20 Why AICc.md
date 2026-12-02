---
title: "Why AICc instead of AIC, and did it change anything?"
type: question
tags:
  - question
  - presentation-q-a
description: "The small-sample correction."
---

## Say this
> AICc is AIC with a correction for small samples: it adds a penalty that grows when the number of parameters is large relative to the sample size. Dr. Roberts asked for it. With 376 points and at most seven parameters the correction is tiny, 0.11 to 0.30 units, so AICc and AIC rank my models the same way. Using AICc costs nothing and protects you when data are scarce.

## Worked example, M3c
AIC = −2 × (−938.385) + 2 × 7 = 1,890.770. Correction = 2 × 7 × 8 / (376 − 7 − 1) = 0.304. AICc = 1,891.074.

## The chain underneath
[[Log-Likelihood]] → [[AIC]] → [[AICc]] → [[Delta AICc]] → [[Akaike Weight]]. See [[Why fit must pay rent for complexity]].

Related: [[Q21 Why not p-values or stepwise]] · [[Q23 What does a weight of 0.97 mean]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
