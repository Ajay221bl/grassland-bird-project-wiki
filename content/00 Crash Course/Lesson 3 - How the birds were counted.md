---
title: "Lesson 3 - How the birds were counted"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 3"
description: "Where the data came from, how a point count works, and what can go wrong."
---

**Time: 15 minutes.**

## Where the data come from
You did not collect the data yourself. They come from a public [[USGS Data Release|USGS data release]] by Roberts, Berry and DeGregorio (2025). It supports a published paper, Berry et al. (2026) in the journal *Ecosphere*. Dr. Roberts, your instructor, is one of the authors.

The data release has two files you used:
1. **The bird file:** 7,742 records of 89 species at 416 points, counted in 2022 and 2023.
2. **The habitat file:** one row per point with tree cover, scrub cover and the satellite measures.

## How a point count works
A [[Point Count|point count]] is the standard way to count breeding birds:
1. An observer walks to a fixed spot, the [[Survey Point|survey point]].
2. They stand still for a set time and record every bird they see or hear.
3. For each species, they write down how many birds were at each distance: 0 to 50 m, 51 to 100 m, and 101 to 400 m. These are the [[Distance Band|distance bands]].
4. Birds seen only **flying over** are written in a separate column. A [[Fly-over|fly-over]] bird may just be passing through, so it says little about the habitat at the point.

Each point was visited about **three times** in one breeding season (a [[Point-Visit|point-visit]] is one point on one day). These are called [[Repeat Visits|repeat visits]].

## What one record looks like
One row in the bird file = **one species at one point on one visit**. So if an observer found 9 species on a visit, that visit takes 9 rows.

Example: "At point BK1001, on visit 1, 2 Barn Swallows were seen 0 to 50 m away, and 1 more flew over."

## Birds get missed
Here is the big catch. An observer does not detect every bird that is there. A bird might be quiet that morning, hidden in the grass, or drowned out by wind. This is called [[Imperfect Detection|imperfect detection]].

The data show this clearly: **on one visit an observer found 6 species on average, but all three visits together found 11.3**. Most species at a point were detected on only one of the three visits. So the number you count is the number of species **detected**, not the number truly present. Keep this in mind; it is your main limitation (Lesson 9).

## Wind and sky
At each visit the observer also wrote down:
- [[Wind (Beaufort Scale)|Wind]] on a 0 to 3 scale (0 = calm, 3 = gentle breeze). Wind makes birds harder to hear.
- [[Sky Code|Sky]] condition: 0 = clear, 1 = partly cloudy, 2 = cloudy, up to fog or drizzle.

These do not change which birds live at a point. They change how many the observer **detects**. That is why you put them in every model (Lesson 6). They are called [[Detection Covariate|detection covariates]].

## The design problem: property and year are tangled
Look at when each property was surveyed:

| Property | Year | Dates |
|:--|:-:|:--|
| Bald Knob, Dark Corner, Howell | 2022 | June 6 to July 12 |
| Camp Robinson | 2023 | May 16 to 22 |
| Holla Bend | 2023 | June 1 to 9 |

Each property was surveyed in **only one year** and on its **own dates**, and partly by different [[Observer|observers]]. So if Camp Robinson has more species, it could be because of the property itself, the 2023 weather, the mid-May dates (some migrating birds still passing through), or who counted. Statisticians call this [[Confounding|confounding]]: two things change together, so you cannot tell their effects apart. No statistics can fix it; only a different survey design could.

## Check yourself
> [!question]- What is one row in the bird file?
> One species at one point on one visit, with counts in each distance band and a fly-over count.

> [!question]- Why does observed richness underestimate true richness?
> Because of imperfect detection: some birds present are not seen or heard. One visit found 6 species on average; three visits found 11.3.

> [!question]- Why can't you separate the effect of property from the effect of year?
> Each property was surveyed in only one year, so property and year always change together (confounding).

Next: [[Lesson 4 - From raw records to one number per point]] · Back: [[Lesson 2 - Grasslands, trees and two kinds of birds]]
