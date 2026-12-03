---
title: "Singular Fit"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Singular"
  - "isSingular"
description: "A fit where a variance comes out as exactly zero (or another edge value)."
---

**In plain words:** A singular fit means the model asked for something the data couldn't support, such as a group variance that came out as exactly zero.

## What it means
A variance cannot be negative. If the best estimate is zero, that random effect adds nothing and the fit sits right at the edge. It usually means the model is more complicated than the data can handle.

## In this project
In the Project Report, the point-level baseline had a variance of zero for all species, and it cost half a point. In the Final Draft there were no singular fits.

## Related
- **Read first:** [[Convergence]], [[Random Effect]]
- **Read next:** [[isSingular()]], [[Why the random intercept moved from point to property]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
