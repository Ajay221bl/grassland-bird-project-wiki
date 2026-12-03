---
title: "Why fit must pay rent for complexity"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Why a model with more terms can still lose: AIC charges a penalty for each term."
---

**Short answer:** Adding a term always makes a model fit the data a little better, even if the term is useless. AIC charges a penalty for every term, so a term has to improve the fit by more than its cost.

## Step by step
1. The fit score is the [[Log-Likelihood]]. Adding any term can only make it better or keep it the same.
2. Part of that gain is just fitting random noise in this particular sample. That is [[Overfitting]].
3. [[AIC]] adds a penalty of 2 points for every term. [[AICc]] adds a little more when the sample is small.
4. A term only "earns its place" if it improves the fit by more than its penalty.
5. Keeping models simple unless the data say otherwise is called [[Parsimony]].

## In this project
M2a (spatial covariance at the smallest scale) improved the fit by almost nothing, so after the penalty it did worse than M0, the model with no habitat at all.

## If someone asks
"AICc rewards fit but charges for every extra term, so a term only stays if it actually helps."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
