---
title: "lme4 and glmer()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "glmer"
  - "lme4"
description: "The lme4 package (Bates et al. 2015) and its function for fitting mixed count models."
---

**In plain words:** `glmer()` (from the lme4 package) is the function that fitted your Poisson models with property baselines.

```r
glmer(f, family = "poisson", data = ptClean, control = glmerControl(optimizer = "bobyqa"))
```
Read: fit formula `f` as a Poisson count model using the `ptClean` table, with the bobyqa search method.

## Related
- **Read first:** [[GLMM]]
- **Read next:** [[glmerControl()]], [[Laplace Approximation]], [[isSingular()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
