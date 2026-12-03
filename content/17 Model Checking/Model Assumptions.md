---
title: "Model Assumptions"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Assumptions"
description: "The conditions that must hold for a model's results to be trustworthy."
---

**In plain words:** Every model assumes certain things about the data. If those assumptions are badly wrong, the results can mislead.

## The six assumptions of your models
1. The spread of counts equals their average (Poisson). → Checked: data were tighter (underdispersed).
2. Effects are straight lines on the log scale. → Checked: slight hump for all species.
3. Points are independent once property is accounted for, including nearby points. → Checked: weak spatial similarity.
4. Property baselines follow a bell curve. → Can't really check with only five properties.
5. No single point drives the results. → Checked: no outlier problem.
6. The fit converged and is not singular. → Checked: all clean.

## Related
- **Read first:** [[Model Diagnostics]]
- **Read next:** [[Underdispersion]], [[Nonlinearity]], [[Spatial Autocorrelation]], [[Outlier Test]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
