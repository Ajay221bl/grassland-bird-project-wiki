---
title: "Why did you combine the three visits into one row per point?"
type: question
tags:
  - question
  - presentation-q-a
description: "The sampling unit question, and the switch after the Project Report."
---

## Say this
> Because the survey point is my sampling unit. Habitat is measured once per point, and three visits to the same point share the same habitat and the same territorial birds, so they are not independent. Treating 1,128 visits as independent would pretend I had three times more information than I do. Combining them removes that layer of pseudoreplication completely, and it also catches more species, because one visit misses many.

## If they push
- One visit found 6.0 species on average; three visits together found 11.3.
- Dr. Roberts flagged this after the Project Report: using visits as units ignored the clustering of points within properties. Combining visits lets the random intercept handle the layer that matters, points within properties.
- The cost: I lose visit-level information about detection. An [[Occupancy Model]] would keep it.

## The chain underneath
[[Independence]] → [[Pseudoreplication]] → [[Sampling Unit]] → [[Cumulative Richness]]. Two layers of dependence, two fixes: combine visits, then a [[Random Intercept]] for property. See [[Why two layers of dependence need two fixes]].

Related: [[Q14 Why switch to a property random intercept]] · [[Figure - Detections per Visit]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
