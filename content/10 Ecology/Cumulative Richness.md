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
description: "The number of different species detected at a point across its three visits."
---

**In one line:** List every species found on any visit, count each once.

## From first principles
Three visits to a point give three lists. Adding the lengths double-counts species seen more than once. Instead, merge the lists and count unique names. That is cumulative richness. It is larger than any single visit and smaller than the sum.

## In this project
Point BK1001 had 6, 7 and 6 species on its three visits, but its cumulative richness is 11, not 19, because Common Yellowthroat and Indigo Bunting were found every time. In R, `n_distinct(SpeciesCode)` does the merging. `CumRichness` counts all species; `CumFocalRichness` counts the six focal ones.

## Connections
- **Builds on:** [[Species Richness]], [[Repeat Visits]]
- **Leads to:** [[Sampling Unit]], [[ptClean]], [[n(), n_distinct() and first()]]

---
*Map:* [[MOC - Ecology and Birds]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
