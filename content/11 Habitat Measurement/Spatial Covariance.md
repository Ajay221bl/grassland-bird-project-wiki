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
description: "Covariance between tree cover and grass cover across the pixels in a window around a point."
---

**In plain words:** Spatial covariance tells you whether trees and grass around a point are **separated** (an edge), **unrelated** (often an open grassland), or **mixed together**.

## What it means
Three steps:
1. Satellite maps give tree cover and grass cover for every 30 m [[Pixel]].
2. A square [[Window Size|window]] collects the pixels around a point.
3. [[Covariance]] across those pixels shows how trees and grass are arranged.

| Value | Meaning |
|:--|:--|
| Strongly negative | Trees and grass separated, like woods next to a field: a [[Tree-Grass Boundary]] (edge) |
| Near zero | No pattern; can mean an open [[Grassland Core]] with almost no trees |
| Positive | Trees and grass mixed together, like a savanna |

![[fig_spcov_toy.png]]

**Rule to remember:** more negative = sharper woods-grass edge.

## In this project
Across your 376 points, the averages were −56 (small window), −149 (medium) and −220 (large). Most points are negative, especially in the larger windows. The small-window values are lopsided, with a few very negative points (down to −934).

Result: all-species richness was 6% lower for each step (243 units) toward zero at the large window (rate ratio 0.94). In other words, **more species where edges were sharper**.

## Related
- **Read first:** [[Covariance]], [[Pixel]], [[Window Size]], [[Perennial Forb and Grass Cover]]
- **Read next:** [[How spatial covariance reads a landscape]], [[Amount versus arrangement of trees]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
