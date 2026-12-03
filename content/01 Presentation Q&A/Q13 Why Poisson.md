---
title: "Why a Poisson model and not ordinary regression?"
type: question
tags:
  - question
  - presentation-q-a
description: "Counts need a count model."
---

## Say this
> The number of species is a count. Counts are whole numbers, never negative, and they spread out more as the average gets bigger. An ordinary straight-line regression can predict negative counts and assumes the spread is always the same. A Poisson model is built for counts: its predictions stay positive and its effects come out as percentages.

## If they ask more
- Percentages are how counts naturally change: "6% fewer species", not "0.7 fewer species" no matter where you start.
- A Poisson model assumes the spread equals the average. My data were a bit tighter than that. See [[Q29 Your data are underdispersed]].

## Words to know
[[Count Data]] · [[Linear Model]] · [[Generalized Linear Model]] · [[Poisson Distribution]] · [[Log Link]] · [[Rate Ratio]] · [[How LM, GLM and GLMM are one family]]

Related: [[Q17 How do you read a rate ratio]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
