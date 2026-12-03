---
title: "MOC - Data Wrangling"
type: moc
tags:
  - moc
description: "How 7,742 raw records became 376 clean rows, and the reasoning behind each step."
---

Wrangling decides what a row means. Get that wrong and every model after it answers the wrong question.

## The shape of data
- [[Tidy Data]]: A table where each column is one variable and each row is one observation.
- [[Unit of Analysis]]: What one row of a table stands for.
- [[Data Pipeline]]: The chain of steps that turns the raw files into the table the models use.
- [[ptClean]]: The final table: one row per survey point. It is the only table the models use.
- [[Join]]: Combining two tables by matching rows on a shared column (the key).

## Cleaning decisions
- [[Ground Count]]: The total of a species' counts in the three distance bands; if it is above zero, the species counts.
- [[Stray Spaces in Codes]]: Invisible spaces in text codes that make one category look like two.
- [[Missing Value (NA)]]: A blank where a value should be; R writes it as NA.
- [[Complete-Case Analysis]]: Using only the rows that have no missing values.
- [[First-Visit Rule]]: Keep the earliest visit of each survey round, so every point has exactly three visits.
- [[DC67 Extra Visit]]: Point DC67 was visited twice in round 1 (June 7 and 8, 2022).
- [[HO55 Data-Entry Fix]]: A wrongly labeled "round 3" record at HO55 was removed so the real July 6 visit is kept.
- [[Sanity Check]]: A quick printed check that a step gave the expected numbers.
- [[Standardization (z-score)]]: Rescaling a variable so its average is 0 and its standard deviation is 1.

## Why one row per point
- [[Independence]]: Two observations are independent if knowing one tells you nothing extra about the other.
- [[Pseudoreplication]]: Treating repeated or linked measurements as if they were independent (Hurlbert 1984).
- [[Sampling Unit]]: The independent unit your conclusions are about; here, the survey point.
- [[Why two layers of dependence need two fixes]]: Visits repeat within points, and points cluster within properties; each repetition needs its own fix.

## The code
- [[Wrangling Script Walkthrough]]: Every line of GrasslandBirdRichness_Wrangling.R, shown with real line numbers and explained.
- [[Full Wrangling Script]]: The complete final GrasslandBirdRichness_Wrangling.R, exactly as submitted (with the HO55 fix).

## Related maps
[[MOC - Field Data and Survey Design]] · [[MOC - R Code]] · [[Start Here]] · [[Learning Path]]
