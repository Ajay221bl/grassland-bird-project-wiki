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

![[RichnessBySite_Boxplot.png]]

## How to read it
Boxes show the median and quartiles; every dot is a survey point, jittered so they don't overlap. Left: all species. Right: focal species.

## What it says
The two panels mirror each other. Bald Knob has the fewest species overall (mean 9.0) and the most focal species (1.64). Camp Robinson has the most species overall (14.4). Holla Bend has the fewest focal species (0.35). Before any model, property differences line up with habitat ([[The Five Properties]]).

## Made by
`ggplot()` + `geom_boxplot(outlier.shape = NA)` + jittered points, saved with [[ggsave()]] (Analysis.R lines 462 to 482).

## Connections
[[Property]] · [[Cumulative Richness]] · [[Focal Species]] · [[Q46 Which property is best for grassland birds]]

---
*Map:* [[MOC - Figures and Results]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
