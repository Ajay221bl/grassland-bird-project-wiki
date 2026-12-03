---
title: "Figure - Richness by Property"
type: result
tags:
  - result
  - figures-and-results
aliases:
  - "Figure 1"
  - "RichnessBySite_Boxplot"
description: "Boxplots of cumulative richness per point by property, for all species and focal species (paper Figure 1)."
---

**In plain words:** How many species each survey point had, grouped by property. Left: all species. Right: the six grassland specialists.

![[RichnessBySite_Boxplot.png]]

## How to read it
The thick line in each box is the middle value (median); the box holds the middle half of the points. Every dot is one survey point, spread sideways a little so the dots don't overlap. Left: all species. Right: focal species.

## What it says
The two panels are almost mirror images. Bald Knob has the fewest species overall (mean 9.0) and the most focal species (1.64). Camp Robinson has the most species overall (14.4). Holla Bend has the fewest focal species (0.35). So even before any model, properties with more species overall had fewer specialists. See [[The Five Properties]].

## Made by
`ggplot()` + `geom_boxplot(outlier.shape = NA)` + jittered points, saved with [[ggsave()]] (Analysis.R lines 462 to 482).

## Related
[[Property]] · [[Cumulative Richness]] · [[Focal Species]] · [[Q46 Which property is best for grassland birds]]

---
*Map:* [[MOC - Figures and Results]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
