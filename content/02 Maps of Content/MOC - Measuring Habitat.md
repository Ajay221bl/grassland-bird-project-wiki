---
title: "MOC - Measuring Habitat"
type: moc
tags:
  - moc
description: "From satellite pixels to spatial covariance, tree cover and scrub cover."
---

How do you turn a landscape into numbers a model can use? Two ways here: how much tree is next to the point (amount), and how trees and grass are arranged around it (spatial covariance).

## From space to numbers
- [[Remote Sensing]]: Measuring the land from far away, usually with satellite or airplane images.
- [[Rangeland Analysis Platform]]: Satellite-based maps of plant cover, in 30 m squares, across U.S. rangelands.
- [[Pixel]]: The smallest square of a satellite map, here 30 m by 30 m.
- [[Percent Cover]]: How much of the ground a plant type covers, seen from above.
- [[Perennial Forb and Grass Cover]]: The satellite map layer for long-lived grasses and wildflowers; the "grass" in spatial covariance.
- [[Flood Masking]]: Blanking out flooded areas in satellite images, which leaves missing values.

## Arrangement: spatial covariance
- [[Covariance]]: A number that says whether two things go up and down together.
- [[Window Size]]: The square of pixels around a point used to calculate spatial covariance.
- [[Hectare]]: A unit of area: a square 100 m on each side.
- [[Spatial Covariance]]: Covariance between tree cover and grass cover across the pixels in a window around a point.
- [[Tree-Grass Boundary]]: A place where trees and grass are clearly separated; shows up as negative spatial covariance.
- [[Spatial Scale]]: The size of the area you look at when you measure something.

## Amount: cover near the point
- [[Tree Cover]]: Percent of the area within 50 m of a point covered by woodland or forest.
- [[Scrub Cover]]: Percent of the area within 50 m covered by shrubs.
- [[Field Vegetation Measurements]]: Vegetation measured by hand at the points; not used because they are missing at many points.
- [[Habitat Covariate]]: A measured habitat number used as a predictor in a model.

## Insights
- [[How spatial covariance reads a landscape]]: How satellite tree and grass maps become one number describing the layout around a point.
- [[Amount versus arrangement of trees]]: Tree cover is how many trees are close by; spatial covariance is how trees and grass are laid out over a wider area.
- [[Why the best scale differs between the two bird groups]]: All species respond to the wider landscape; specialists respond to what's right next to them.

## Related maps
[[MOC - Ecology and Birds]] · [[MOC - Model Selection]] · [[Start Here]] · [[Learning Path]]
