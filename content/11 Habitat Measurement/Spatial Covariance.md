---
title: "Spatial Covariance"
type: atomic
tags:
  - atomic
  - habitat-measurement
aliases:
  - "SpCov"
  - "SpCov3"
  - "SpCov9"
  - "SpCov27"
  - "Tree-grass covariance"
description: "Covariance between tree cover and grass cover among the pixels in a window around a point."
---

**In one line:** Spatial covariance says whether trees and grass are separated, unrelated, or mixed in the window.

## From first principles
Build it in three steps. Cover maps give tree and grass cover per 30 m [[Pixel]]. A [[Window Size|window]] gathers the pixels around a point. [[Covariance]] across those pixels tells you how the two are arranged.

| Value | Meaning (data release) |
|:--|:--|
| Negative | Trees and grass spatially separated: a [[Tree-Grass Boundary]] |
| Near zero | No relationship; can indicate a [[Grassland Core]] |
| Positive | Trees and grass co-occur |

![[fig_spcov_toy.png]]

## In this project
Across 376 points: SpCov3 mean −56 (SD 132), SpCov9 −149 (218), SpCov27 −220 (243). Most points are negative, more so in larger windows. SpCov3 is strongly [[Skewness|skewed]], down to −934. All-species richness fell 6% per SD of SpCov27 (rate ratio 0.94): more species where boundaries were stronger.

## The insight
> Amount tells you how many trees. Arrangement tells you where the edge is. Birds care about both.

## Connections
- **Builds on:** [[Covariance]], [[Pixel]], [[Window Size]], [[Perennial Forb and Grass Cover]]
- **Leads to:** [[How spatial covariance reads a landscape]], [[Amount versus arrangement of trees]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
