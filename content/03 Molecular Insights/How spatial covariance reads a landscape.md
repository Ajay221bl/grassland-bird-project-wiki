---
title: "How spatial covariance reads a landscape"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "From pixels to a single number describing tree-grass layout."
---

## The question
How does one number describe a landscape?

## Built from
- [[Pixel]], [[Percent Cover]], [[Window Size]], [[Covariance]], [[Spatial Covariance]], [[Tree-Grass Boundary]], [[Grassland Core]].

## The reasoning
1. Satellite maps give tree and grass cover per 30 m pixel.
2. Take the pixels in a window around the point.
3. For each pixel, ask whether tree and grass are above or below their window averages. Multiply the deviations.
4. Opposite signs dominate at a boundary → negative. No tree variation (pure grass) → zero. Rising together → positive.
5. Repeat at three window sizes to ask at what scale birds respond.

```mermaid
flowchart LR
  A[30 m cover maps<br/>tree, grass] --> B[Window around point<br/>3, 9, 27 pixels]
  B --> C[Covariance of tree and grass<br/>across pixels]
  C --> D{Sign}
  D -->|negative| E[Tree-grass boundary]
  D -->|near zero| F[No relationship<br/>possible core]
  D -->|positive| G[Trees and grass mixed]
```

![[fig_spcov_toy.png]]

> [!tip] The insight
> A good index compresses a picture into a number without losing the part that matters.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
