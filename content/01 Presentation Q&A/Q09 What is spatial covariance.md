---
title: "What is spatial covariance, in plain words?"
type: question
tags:
  - question
  - presentation-q-a
description: "The satellite measure of whether trees and grass are separated."
---

## Say this
> Take a square window of 30-meter satellite pixels around the point. In each pixel you know tree cover and grass cover. Spatial covariance asks whether they move together across the window. Negative means trees and grass are separated, like a woodland edge next to open grass. Near zero means no relationship, which can mean an open grassland core. Positive means trees and grass occur together, like a savanna.

## If they push
- Near zero has more than one cause: a pure grassland gives zero, but so would an unbroken forest. That is why the data release says near zero *can* indicate a core.
- Units are percent times percent, so values are big: mean −220 at 65.61 ha, SD 243.
- In my models, a lower value simply means a stronger tree-grass boundary in the window.

## Visual
![[fig_spcov_toy.png]]

## The chain underneath
[[Covariance]] → [[Pixel]] → [[Window Size]] → [[Spatial Covariance]] → [[Tree-Grass Boundary]] and [[Grassland Core]]. Full build in [[How spatial covariance reads a landscape]].

Related: [[Q10 Why both spatial covariance and tree cover]] · [[Q11 Why three window sizes]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
