---
title: "What exactly is a GLMM, and what is your model?"
type: question
tags:
  - question
  - presentation-q-a
description: "The model written out."
---

## Say this
> A generalized linear mixed model. "Generalized" because the response is a Poisson count with a log link. "Mixed" because it mixes fixed effects, the habitat, wind and sky slopes, with a random effect, the property intercept. My best all-species model says: log expected richness equals an intercept, plus spatial covariance, tree cover and scrub cover, plus mean wind and sky, plus a property deviation drawn from a normal distribution.

## In symbols
CumRichness ~ Poisson(λ); log(λ) = β0 + β1·SpCov27_z + β2·Tree50_z + β3·Scrub50_z + β4·WindMean + β5·SkyMean + u_property; u ~ Normal(0, σ²). Seven parameters.

## In R
```r
glmer(CumRichness ~ SpCov27_z + Tree50_z + Scrub50_z + WindMean + SkyMean + (1|Site),
      family = "poisson", data = ptClean,
      control = glmerControl(optimizer = "bobyqa"))
```

## The chain underneath
[[GLMM]] · [[Fixed Effect]] · [[Random Effect]] · [[lme4 and glmer()]] · [[Laplace Approximation]]. See [[How LM, GLM and GLMM are one family]].

Related: [[Q13 Why Poisson]] · [[Q38 Did all models converge]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
