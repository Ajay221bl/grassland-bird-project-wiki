---
title: "Why two diagnostic problems partly cancel"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "One problem makes the error bars too wide, the other makes them slightly too narrow."
---

**Short answer:** Two small problems push the error bars in opposite directions, so they partly cancel. The main conclusions hold either way.

## Step by step
1. [[Underdispersion]]: the counts vary less than Poisson expects, so the error bars are too **wide** (cautious). See [[Conservative Inference]].
2. [[Spatial Autocorrelation]]: nearby points are slightly alike, so there's a bit less independent evidence than the model assumes, and the error bars are slightly too **narrow**. Measured with [[Moran's I]].
3. The two effects push in opposite directions, so they partly cancel.
4. A [[Generalized Poisson Distribution|generalized Poisson]] model, which fixes the first problem, gave the same rankings.
5. The main effects are well away from 1 (no effect): 0.91 to 0.97 for spatial covariance (all species) and 0.56 to 0.75 for tree cover (focal).

## If someone asks
"The counts are underdispersed, which makes my intervals cautious, and nearby points are weakly alike, which makes them slightly narrow, so the two partly cancel. A generalized Poisson refit gave the same rankings, so the conclusions hold, though a spatial model would be the next step."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
