---
title: "Model Diagnostics"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Diagnostics"
description: "Checks of whether the best model's assumptions hold."
---

**In plain words:** Model diagnostics are checks that the winning model is actually a reasonable fit, not just better than the others.

## What it means
AICc only ranks models against each other. A poor model can still win if all the others are worse. Diagnostics test the winner against its own assumptions.

## In this project
For each best model you checked: did it fit cleanly (convergence), is the spread right (dispersion), do the leftovers look random (DHARMa), are nearby points too similar (spatial autocorrelation), and does a different count model give the same answer (generalized Poisson). See [[Figure - DHARMa Residuals]] and [[Results Tables]].

## Related
- **Read next:** [[Model Assumptions]], [[Dispersion Ratio]], [[DHARMa]], [[Moran's I]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
