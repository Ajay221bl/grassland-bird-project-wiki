---
title: "How spatial covariance reads a landscape"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "How satellite tree and grass maps become one number describing the layout around a point."
---

**Short answer:** Spatial covariance is one number that says whether the area around a point is a tree-grass boundary (negative), plain grassland (near zero), or trees mixed through grass (positive).

## Step by step
1. Satellite maps give the percent of tree and grass cover in each 30 m square ([[Pixel]], [[Percent Cover]]).
2. Take the squares in a window around the point ([[Window Size]]).
3. For each square, check whether tree cover and grass cover are above or below their window averages, and multiply those two differences. Average the results. That is a [[Covariance]].
4. Read the sign:
   - **Negative:** where trees are high, grass is low. A sharp [[Tree-Grass Boundary]].
   - **Near zero:** trees barely change, as in an open [[Grassland Core]].
   - **Positive:** trees and grass rise together, as in mixed cover.
5. This was done at three window sizes to see which scale the birds respond to.

```mermaid
flowchart LR
  A[30 m satellite maps<br/>tree and grass cover] --> B[Window around the point<br/>3, 9 or 27 squares wide]
  B --> C[Do tree and grass rise and fall together?]
  C --> D{Sign}
  D -->|negative| E[Tree-grass boundary]
  D -->|near zero| F[Open grassland]
  D -->|positive| G[Trees mixed with grass]
```

![[fig_spcov_toy.png]]

## If someone asks
"Negative values mean a sharp boundary between trees and grass. Near zero means open grassland." See [[Spatial Covariance]].

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
