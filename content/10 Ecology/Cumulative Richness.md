---
title: "Cumulative Richness"
type: atomic
tags:
  - atomic
  - ecology
aliases:
  - "CumRichness"
  - "CumFocalRichness"
  - "Cumulative focal richness"
description: "The number of different species found at a point across all three visits."
---

**In plain words:** Make one list of every species found on any of the three visits, and count each species once.

## What it means
Three visits give three species lists. If you just add the three list lengths, species seen on more than one visit get counted twice. Instead you merge the lists and count the different names. The result is bigger than any single visit and smaller than the sum.

## In this project
Point BK1001 had 6, 7 and 6 species on its three visits. Its cumulative richness is 11, not 19, because some species (like Common Yellowthroat and Indigo Bunting) were found every time. In R, `n_distinct(SpeciesCode)` counts the different species. `CumRichness` counts all species; `CumFocalRichness` counts only the six focal species.

## Related
- **Read first:** [[Species Richness]], [[Repeat Visits]]
- **Read next:** [[Sampling Unit]], [[ptClean]], [[n(), n_distinct() and first()]]

---
*Map:* [[MOC - Ecology and Birds]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
