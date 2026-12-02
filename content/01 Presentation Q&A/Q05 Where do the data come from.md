---
title: "Where do your data come from?"
type: question
tags:
  - question
  - presentation-q-a
description: "The USGS data release behind the project."
---

## Say this
> From a public U.S. Geological Survey data release by Roberts, Berry and DeGregorio (2025), which supports the Berry et al. (2026) paper in Ecosphere. It has 7,742 detection records of 89 species at 416 survey points on five Arkansas properties, counted in 2022 and 2023, plus a habitat file with tree cover, scrub cover and satellite spatial covariance for each point.

## If they push
- Berry et al. used Bayesian multi-species occupancy models on six declining species. My project asks a simpler, complementary question with the raw counts.
- Each point was visited three times in one breeding season. See [[Point Count]] and [[Survey Round]].

## The chain underneath
[[USGS Data Release]] → [[Detection Record]] rows → [[Point-Visit]] → [[Survey Point]]. Habitat comes from the [[Rangeland Analysis Platform]] maps and land-cover data within 50 m.

Related: [[Q06 Why one row per point]] · [[Data Pipeline]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
