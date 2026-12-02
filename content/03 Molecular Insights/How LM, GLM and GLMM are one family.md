---
title: "How LM, GLM and GLMM are one family"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Three models, one idea, each adding one fix."
---

## The question
Are linear models, GLMs and GLMMs different tools or one tool growing up?

## Built from
- [[Linear Model]]: a line plus normal noise.
- [[Generalized Linear Model]]: a line plus any suitable distribution, through a link.
- [[Random Intercept]]: a line whose starting point varies by group.
- [[GLMM]]: both fixes at once.

## The reasoning
1. Start with y = β0 + β1x + normal noise.
2. Counts aren't normal: swap the noise for Poisson and connect with a log link. That's a GLM.
3. Points cluster in properties: let the intercept vary by property, drawn from a normal distribution. That's a mixed model.
4. Do both: a GLMM. The linear predictor is still the same sum of β × x.

```mermaid
flowchart LR
  LM[Linear model<br/>line + normal noise] -->|count data| GLM[GLM<br/>line + Poisson + log link]
  GLM -->|grouped data| GLMM[GLMM<br/>+ random intercept for property]
  GLMM -->|curved effects| GAM[GAM / HGAM<br/>smooths]
  GLMM -->|detection| OCC[Occupancy model]
```

## So in this project
Every one of the 16 models is the same family member: Poisson GLMM with `(1|Site)`.

> [!tip] The insight
> Learn the line deeply. Every model in this project is a line wearing different clothes.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
