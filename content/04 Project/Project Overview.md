---
title: "Project Overview"
type: project
tags:
  - project
  - project
aliases:
  - "Overview"
  - "The project in one page"
description: "The whole project on one page."
---

**Title:** Bird Species Richness in Fragmented Arkansas Grasslands. BIOL580V Ecological Modeling, Dr. Caleb P. Roberts, Fall 2026.

## The question
At a survey point, how much of the variation in bird richness is explained by the habitat around it, and how much of the difference among five properties does that habitat account for?

## The data
[[USGS Data Release]]: 7,742 records, 89 species, 416 points, 5 properties, 2022 and 2023, three visits per point. Habitat: [[Tree Cover]], [[Scrub Cover]], [[Spatial Covariance]].

## The design
Visits combined: one row per point ([[Sampling Unit]]). Two responses: all species and the six [[Focal Species]]. 376 complete points.

## The models
Eight Poisson [[GLMM|GLMMs]] per response, specified in advance, each with mean wind, mean sky and `(1|Site)`, ranked once by [[AICc]].

## The answer
Habitat explained richness far better than property alone. All species: highest near tree-grass boundaries, rising slightly with tree and scrub cover. Focal: 35% fewer per SD of tree cover. Habitat removed 52% and 58% of the property variance.

## The caveats
Property confounded with year and dates; richness counts detections; underdispersion (conservative intervals); weak spatial autocorrelation; a hump suggesting nonlinearity.

> [!tip] Key idea
> "Property" is a bundle. Habitat is a specific, testable explanation. The models ask how much of the bundle the specific explanation can replace.

## Connections
[[Presentation Q&A Cheat Sheet]] · [[Results Tables]] · [[Limitations]] · [[Project History]]

---
*Map:* [[MOC - The Project]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
