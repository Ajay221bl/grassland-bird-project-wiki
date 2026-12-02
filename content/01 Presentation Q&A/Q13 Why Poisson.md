---
title: "Why a Poisson model and not ordinary regression?"
type: question
tags:
  - question
  - presentation-q-a
description: "Counts need a count distribution."
---

## Say this
> Richness is a count. Counts are whole numbers, never negative, and their spread grows with their mean. A straight-line regression can predict negative counts and assumes constant spread. A Poisson GLM uses a count distribution and a log link, so predictions stay positive and effects act as percentages.

## If they push
- The log link turns effects into multipliers, which is how counts naturally change: "6% fewer species", not "0.7 fewer species" at every starting point.
- Poisson assumes variance equals mean. My data were less variable than that. See [[Q29 Your data are underdispersed]].

## The chain underneath
[[Count Data]] → [[Linear Model]] fails → [[Generalized Linear Model]] = [[Poisson Distribution]] + [[Linear Predictor]] + [[Log Link]] → [[Rate Ratio]]. See [[How LM, GLM and GLMM are one family]].

Related: [[Q17 How do you read a rate ratio]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
