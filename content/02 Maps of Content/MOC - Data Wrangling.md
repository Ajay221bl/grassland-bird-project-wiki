---
title: "MOC - Data Wrangling"
type: moc
tags:
  - moc
description: "How 7,742 raw records became 376 clean rows, and the reasoning behind each step."
---

Wrangling decides what a row means. Get that wrong and every model after it answers the wrong question.

## The shape of data
- [[Tidy Data]]: Each column one variable, each row one observation, each table one kind of observation.
- [[Unit of Analysis]]: The thing one row of a table describes.
- [[Data Pipeline]]: The chain of steps that turns raw files into the modeling table.
- [[ptClean]]: The final table: one row per survey point, the only table the models use.
- [[Join]]: Combining two tables by matching a shared column, the key.

## Cleaning decisions
- [[Ground Count]]: The sum of a species' counts in the three distance bands; above zero means it counts.
- [[Stray Spaces in Codes]]: Invisible spaces in text codes that make one category look like two.
- [[Missing Value (NA)]]: A blank where a value should be; R writes it NA.
- [[Complete-Case Analysis]]: Using only rows with no missing values in the variables analyzed.
- [[First-Visit Rule]]: Keep the earliest visit of each survey round so every point has exactly three visits.
- [[DC67 Extra Visit]]: Point DC67 was surveyed twice in round 1 (June 7 and 8, 2022).
- [[HO55 Data-Entry Fix]]: A mislabeled one-record "round 3" at HO55 was dropped so the real July 6 visit is kept.
- [[Sanity Check]]: A quick printed check that a step produced the expected numbers.
- [[Standardization (z-score)]]: Rescaling a variable to mean 0 and SD 1: z = (x − mean) / SD.

## Why one row per point
- [[Independence]]: Two observations are independent if knowing one tells you nothing extra about the other.
- [[Pseudoreplication]]: Treating non-independent observations as independent replicates (Hurlbert 1984).
- [[Sampling Unit]]: The independent unit your conclusions are about: here, the survey point.
- [[Why two layers of dependence need two fixes]]: Visits within points, points within properties: two problems, two tools.

## The code
- [[Wrangling Script Walkthrough]]: Every line of GrasslandBirdRichness_Wrangling.R, shown with real line numbers and explained.
- [[Full Wrangling Script]]: The complete final GrasslandBirdRichness_Wrangling.R, exactly as submitted (with the HO55 fix).

## Related maps
[[MOC - Field Data and Survey Design]] · [[MOC - R Code]] · [[Start Here]] · [[Learning Path]]
