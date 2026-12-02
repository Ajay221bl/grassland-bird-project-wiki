---
title: "Why the models were written down before fitting"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "A priori candidate sets versus stepwise selection."
---

## The question
Why specify all eight models in advance?

## Built from
- [[Candidate Model Set]], [[Stepwise Selection]], [[Exploration, Inference and Prediction]], [[Writing Functions]].

## The reasoning
1. Every comparison on the same data contains some luck.
2. Stepwise: the winner of round one becomes an ingredient in round two. Round two inherits round one's luck.
3. The final model looks better than it is: the Report's weight of 1.00.
4. Writing all models first, fitting them with one function, and comparing once removes the chain of luck.
5. One function (`fitCandidates()`) guarantees every model has the same structure.

## So in this project
Eight models per response, one AICc table each. Code lines 126 to 156 are where the fix lives.

> [!tip] The insight
> Decide what counts as winning before the game starts.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
