---
title: "What is spatial covariance, in plain words?"
type: question
tags:
  - question
  - presentation-q-a
description: "The satellite measure of whether trees and grass are separated."
---

## Say this
> Take a square of 30-meter satellite pixels around the point. For each pixel you know the percent tree and percent grass. Spatial covariance asks whether those two go up and down together across the square. Strongly negative means trees and grass are separated, like a block of woods next to an open field: a sharp edge. Near zero means no pattern, which can mean an open grassland with hardly any trees. Positive means trees and grass are mixed together, like a savanna.

## If they ask more
- Near zero has more than one cause: pure grassland gives zero, but so would solid forest. That is why the data release says near zero *can* mean a grassland core.
- The numbers are large because they multiply percent by percent: average −220 at the largest window, with a standard deviation of 243.
- In my models, a lower value simply means a stronger tree-grass edge in the window.

## Picture
![[fig_spcov_toy.png]]

## Words to know
[[Covariance]] · [[Pixel]] · [[Window Size]] · [[Spatial Covariance]] · [[Tree-Grass Boundary]] · [[Grassland Core]] · [[How spatial covariance reads a landscape]]

Related: [[Q10 Why both spatial covariance and tree cover]] · [[Q11 Why three window sizes]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
