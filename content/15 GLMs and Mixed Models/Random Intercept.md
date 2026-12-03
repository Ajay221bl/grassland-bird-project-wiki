---
title: "Random Intercept"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "(1"
description: "Site); Random intercept for property"
---

**In plain words:** A random intercept gives each property its own baseline number of species. All properties share the same habitat effects.

## What it means
"Intercept" means the starting level. "Random" means the five baselines are treated as a sample from a bell curve of possible properties. In R, `(1|Site)`: "1" means the intercept, "|Site" means "a different one for each property". On the count scale, each property's baseline multiplies the expected number of species up or down.

![[fig_random_intercepts.png]]

## In this project
After adding habitat, the all-species baselines range from 0.89 times average (Bald Knob) to 1.11 times (Camp Robinson). For focal species: from 0.65 times (Holla Bend) to 1.44 times (Bald Knob).

## Related
- **Read first:** [[Random Effect]], [[Intercept]]
- **Read next:** [[Property Variance]], [[Why the random intercept moved from point to property]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
