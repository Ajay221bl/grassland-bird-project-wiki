---
title: "MOC - Measuring Habitat"
type: moc
tags:
  - moc
description: "From satellite pixels to spatial covariance, tree cover and scrub cover."
---

How do you turn a landscape into numbers a model can use? Two ways here: how much tree is next to the point (amount), and how trees and grass are arranged around it (spatial covariance).

## From space to numbers
- [[Remote Sensing]]: Measuring the land from a distance, usually with satellite or aircraft images.
- [[Rangeland Analysis Platform]]: Satellite-based maps of plant cover at 30 m resolution across U.S. rangelands.
- [[Pixel]]: The smallest square of a satellite map, here 30 m × 30 m.
- [[Percent Cover]]: The share of the ground covered by a plant group when seen from above.
- [[Perennial Forb and Grass Cover]]: The RAP layer for long-lived grasses and forbs; the grass side of spatial covariance.
- [[Flood Masking]]: Removing flooded pixels from satellite imagery, leaving missing values.

## Arrangement: spatial covariance
- [[Covariance]]: Whether two quantities rise and fall together: positive if they do, negative if one rises as the other falls.
- [[Window Size]]: The square block of pixels around a point over which spatial covariance is computed.
- [[Hectare]]: A unit of area: 100 m × 100 m, or 10,000 square meters.
- [[Spatial Covariance]]: Covariance between tree cover and grass cover among the pixels in a window around a point.
- [[Tree-Grass Boundary]]: A place where tree cover and grass cover are spatially separated; negative spatial covariance.
- [[Spatial Scale]]: The size of the area over which a pattern or process is measured.

## Amount: cover near the point
- [[Tree Cover]]: Percent woodland plus forest within 50 m of a point.
- [[Scrub Cover]]: Percent of the area within 50 m covered by shrubs.
- [[Field Vegetation Measurements]]: Vegetation measured by hand at the points; not used because missing at many roadside points.
- [[Habitat Covariate]]: A measured habitat variable used as a predictor.

## Insights
- [[How spatial covariance reads a landscape]]: From pixels to a single number describing tree-grass layout.
- [[Amount versus arrangement of trees]]: Tree cover and spatial covariance describe different things.
- [[Why the best scale differs between the two bird groups]]: Landscape for the community, small cores for specialists.

## Related maps
[[MOC - Ecology and Birds]] · [[MOC - Model Selection]] · [[Start Here]] · [[Learning Path]]
