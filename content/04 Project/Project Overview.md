---
title: "Project Overview"
type: project
tags:
  - project
  - project
aliases:
  - "Overview"
  - "The project in one page"
description: "The whole project on one page, in plain English."
---

**Title:** Bird Species Richness in Fragmented Arkansas Grasslands. BIOL580V Ecological Modeling, Dr. Caleb P. Roberts, Fall 2026.

## The question in plain words
Some survey points have more bird species than others. Is that mostly because of **which property** the point is on, or because of **the trees and grass right around the point**?

## The data
Bird surveys from a [[USGS Data Release]]: 7,742 records, 89 species, 416 points on 5 properties in Arkansas, surveyed in 2022 and 2023, three visits per point. Habitat measures: [[Tree Cover]] and [[Scrub Cover]] within 50 m (from the field) and [[Spatial Covariance]] (from satellite maps, at three scales).

## What was counted
For each point, the three visits were combined into one number: how many different species were seen on the ground ([[Sampling Unit]], [[Cumulative Richness]]). This was done twice: for all species, and for the six grassland specialists ([[Focal Species]]). 376 points had complete habitat data.

## The models
Eight Poisson [[GLMM|GLMMs]] for each count, all decided in advance. Every model includes average wind, average sky and a separate baseline for each property, `(1|Site)`. They were ranked once with [[AICc]].

## The answer
- Habitat explained species counts far better than property alone (by 29.5 and 42.7 AICc).
- **All species:** most species near tree-grass boundaries, and slightly more with more tree and scrub cover.
- **Grassland specialists:** about 35% fewer for each SD more tree cover.
- Adding habitat shrank the differences between properties by 52% (all species) and 58% (specialists), so about half of the "property effect" was really habitat.

## The caveats
Each property was surveyed in only one year and date window ([[Confounding]]); the count is species **detected**, not species present; counts vary less than Poisson expects, which makes the results cautious; nearby points are weakly alike; and some effects may curve.

## Related
[[Presentation Q&A Cheat Sheet]] · [[Results Tables]] · [[Limitations]] · [[Project History]]

---
*Map:* [[MOC - The Project]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
