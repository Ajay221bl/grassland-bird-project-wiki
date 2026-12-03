---
title: "What exactly is a GLMM, and what is your model?"
type: question
tags:
  - question
  - presentation-q-a
description: "The model in words, symbols and R."
---

## Say this
> A generalized linear mixed model. "Generalized" because the response is a count, modeled with a Poisson. "Mixed" because it mixes fixed effects, the habitat, wind and sky, with a random effect, the property baseline. My best all-species model says: the expected number of species depends on spatial covariance at the largest square, tree cover and scrub cover, plus average wind and sky, plus a baseline for each property.

## In symbols
Species ~ Poisson(λ); log(λ) = β0 + β1·SpCov27_z + β2·Tree50_z + β3·Scrub50_z + β4·WindMean + β5·SkyMean + property baseline. Seven estimated numbers in total.

## In R
```r
glmer(CumRichness ~ SpCov27_z + Tree50_z + Scrub50_z + WindMean + SkyMean + (1|Site),
      family = "poisson", data = ptClean,
      control = glmerControl(optimizer = "bobyqa"))
```

## Words to know
[[GLMM]] · [[Fixed Effect]] · [[Random Effect]] · [[lme4 and glmer()]] · [[Laplace Approximation]] · [[How LM, GLM and GLMM are one family]]

Related: [[Q13 Why Poisson]] · [[Q38 Did all models converge]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
