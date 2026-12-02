---
title: "lme4 and glmer()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "glmer"
  - "lme4"
description: "The lme4 package (Bates et al. 2015) and its function for fitting GLMMs."
---

**In one line:** glmer fits the project's Poisson mixed models.

```r
glmer(f, family = "poisson", data = ptClean, control = glmerControl(optimizer = "bobyqa"))
```

## Connections
- **Builds on:** [[GLMM]]
- **Leads to:** [[glmerControl()]], [[Laplace Approximation]], [[isSingular()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
