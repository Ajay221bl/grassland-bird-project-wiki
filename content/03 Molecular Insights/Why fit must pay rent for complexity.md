---
title: "Why fit must pay rent for complexity"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "The logic of AIC and parsimony."
---

## The question
Why does a model with more terms sometimes lose?

## Built from
- [[Log-Likelihood]]: fit always improves with more parameters.
- [[Overfitting]]: some of that improvement is noise.
- [[AIC]] and [[AICc]]: 2 units of rent per parameter.
- [[Parsimony]].

## The reasoning
1. Add any term and the fit can only improve or stay equal.
2. Part of that gain is fitting this sample's noise.
3. AIC charges 2 units per parameter, the expected noise gain.
4. A term must improve −2 log L by more than 2 to earn its place.
5. M2a improved log L by only 0.16. It lost to M0.

> [!tip] The insight
> Fit is cheap. Fit that survives a penalty is knowledge.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
