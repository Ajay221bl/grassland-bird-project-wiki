---
title: "Lesson 5 - Measuring the habitat"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 5"
description: "Tree cover, scrub cover and spatial covariance, explained from zero with a picture."
---

**Time: 20 minutes.** Spatial covariance is the hardest idea in the project. Take your time here.

## The three kinds of habitat measure
For each point you have:
1. **[[Tree Cover|Tree cover]] within 50 m:** what percent of the circle around the point (50 m radius) is woodland or forest. Average 15% at Bald Knob, higher elsewhere.
2. **[[Scrub Cover|Scrub cover]] within 50 m:** what percent is shrubs.
3. **[[Spatial Covariance|Spatial covariance]]:** a satellite measure of **how trees and grass are arranged** in a square around the point, at three sizes.

Tree and scrub cover tell you **how much** woody plant is right next to the point. Spatial covariance tells you **how trees and grass are arranged** over a wider area. Different questions, so you can use both ([[Amount versus arrangement of trees]]).

## Satellite pixels
Satellites photograph the ground in small squares called [[Pixel|pixels]]. Here each pixel is 30 m by 30 m. A mapping project called the [[Rangeland Analysis Platform]] estimates, for every pixel, what percent is tree and what percent is grass and wildflowers. This is [[Remote Sensing|remote sensing]]: measuring the land from above.

## What "covariance" means
[[Covariance]] measures whether two things go up and down **together**.
- **Positive:** when one is high, the other tends to be high (height and weight in people).
- **Negative:** when one is high, the other tends to be low (hours of TV and exam scores, maybe).
- **Near zero:** no pattern.

## Spatial covariance, step by step
Take a square window of pixels around the point. For each pixel you know two numbers: % tree and % grass. Now ask: across the pixels in this window, do tree and grass go up and down together?

![[fig_spcov_toy.png]]

- **Strongly negative:** pixels with lots of tree have little grass, and the reverse. Trees and grass are **separated**, like a block of woods next to an open field. This is a strong [[Tree-Grass Boundary|tree-grass boundary]], an edge.
- **Near zero:** no relationship. This can mean an open grassland core where there are almost no trees at all.
- **Positive:** trees and grass rise together, mixed like a savanna.

> [!tip] The one rule to remember
> In your models, a **lower (more negative) value means a stronger tree-grass boundary** in the window. A value near zero can mean an open core.

The numbers are big (for example, average −220 at the largest window) because they multiply percent by percent. Do not worry about the units; think "more negative = sharper edge".

## Three window sizes
Birds may respond to habitat at different distances, and you did not know which distance matters. So spatial covariance was measured in three window sizes ([[Window Size]], [[Spatial Scale]]):

| Window | Pixels | Side length | Area |
|:--|:-:|:-:|:-:|
| Small | 3 × 3 | 90 m | 0.81 ha |
| Medium | 9 × 9 | 270 m | 7.29 ha |
| Large | 27 × 27 | 810 m | 65.61 ha |

A [[Hectare|hectare]] (ha) is 100 m × 100 m, about two football fields. The large window reaches about 400 m from the point, which matches the 400 m distance to which birds were counted.

## Why not put all three sizes in one model?
The windows overlap (the big one contains the small ones), so their values are correlated. Putting correlated measures in one model makes them fight over the same information and the results become unstable. This is called [[Collinearity|collinearity]]. So each model uses **one** window size, and the model comparison tells you which size fits best.

Tree cover and spatial covariance, on the other hand, were only weakly related (correlations −0.24 to −0.39), so they can share a model.

## Check yourself
> [!question]- What does a strongly negative spatial covariance mean?
> Trees and grass are separated in the window: a clear edge between woods and open grass.

> [!question]- What is the difference between tree cover and spatial covariance?
> Tree cover is how much tree is within 50 m. Spatial covariance is how trees and grass are arranged across a wider window.

> [!question]- What are the three window sizes?
> 90 m, 270 m and 810 m squares: 0.81, 7.29 and 65.61 hectares.

Next: [[Lesson 6 - The model in plain English]] · Back: [[Lesson 4 - From raw records to one number per point]]
