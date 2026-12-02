---
title: "Why Poisson instead of a straight line"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Counts have rules a straight line breaks; a Poisson GLM obeys them."
---

## The question
Why model richness with a Poisson GLM rather than ordinary regression?

## Built from
- [[Count Data]]: the rules counts obey.
- [[Linear Model]]: the tool that breaks them.
- [[Poisson Distribution]]: a distribution born for counts.
- [[Log Link]]: keeps predictions positive and effects multiplicative.

## The reasoning
1. Richness is whole, non-negative, and spreads more as it grows.
2. A straight line can go negative, assumes equal spread everywhere, and assumes symmetric scatter.
3. The Poisson describes counts of independent events; its variance grows with its mean.
4. Link it to a line on the log scale: predictions are exp(line), always positive.
5. Adding on the log scale is multiplying on the count scale, so effects read as percentages.

## So in this project
Poisson GLMMs with a log link; effects reported as [[Rate Ratio|rate ratios]].

## What would go wrong otherwise
Negative predicted richness at strong edges, wrong standard errors, and effects in "species" that pretend a 2-species change means the same at 3 species as at 20.

> [!tip] The insight
> Choose the distribution that respects how your data are born. The rest is bookkeeping.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
