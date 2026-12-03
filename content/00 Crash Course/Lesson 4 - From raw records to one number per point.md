---
title: "Lesson 4 - From raw records to one number per point"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 4"
description: "How the wrangling script turned 7,742 raw records into one tidy row per point."
---

**Time: 15 minutes.**

"Wrangling" means cleaning and reshaping raw data so a model can use it. Your wrangling script (in R) does it in a fixed order, a [[Data Pipeline|data pipeline]]. Here are the steps in plain words.

![[fig_pipeline.png]]

## Step 1: count only birds on the ground
A species counts at a visit only if at least one bird was in a distance band (0 to 400 m), not only flying over. This is the [[Ground Count|ground count]] rule. It removed 119 records that were fly-overs only, mostly Chimney Swifts, Turkey Vultures, crows and swallows.

Why not just delete every row with a fly-over? Because 90 records had a species both on the ground **and** overhead. Deleting them would throw away real ground birds.

## Step 2: fix messy codes
- Some codes had stray spaces, like " FISP" instead of "FISP". To a computer those are different species. The script trims the spaces ([[Stray Spaces in Codes]]).
- One point, DC67, was visited twice in round 1. The script keeps the first visit of each round ([[First-Visit Rule]]).
- One record at point HO55 was labeled as the third visit but was really a data-entry mistake: a single Chimney Swift fly-over on the same day as visit 2. The real third visit was July 6. The script drops the bad record so the real visit is kept ([[HO55 Data-Entry Fix]]). You found this in the final audit, and it changed the all-species numbers slightly.

## Step 3: drop points with missing habitat
40 of the 416 points were missing a habitat value, mostly because flooded areas were blanked out of the satellite images ([[Flood Masking]]). The script drops them, leaving **376 points**. Every model uses the same 376 points, because the model-ranking score (AICc) can only compare models fit to exactly the same data ([[Complete-Case Analysis]]).

Points dropped per property: Bald Knob 2, Camp Robinson 12, Dark Corner 0, Holla Bend 22, Howell 4.

## Step 4: combine the three visits into one row per point
For each point, the script counts how many **different** species were found on the ground across its three visits. That is [[Cumulative Richness|cumulative richness]]. It does the same for the six focal species.

Why combine the visits? Two reasons:
1. **The visits are not independent.** Three visits to the same point share the same habitat and the same birds. Treating 1,128 visits as 1,128 separate pieces of evidence would pretend you had three times more information than you really do. That mistake is called [[Pseudoreplication|pseudoreplication]]. The point is the real unit of study, the [[Sampling Unit|sampling unit]].
2. **Three visits catch more species** than one (11.3 versus 6.0 on average).

It also takes the **mean wind** and **mean sky** across the three visits.

## Step 5: put the habitat numbers on the same scale
The habitat numbers are on very different scales: tree cover goes from 0 to 100%, spatial covariance from about −1,200 to +185. The script turns each into a **z-score**: how many standard deviations above or below average a point is ([[Standardization (z-score)]]). A z-score of +1 means "one step above average", where one step = one standard deviation (SD).

The SDs you need to know:
- Tree cover: 1 SD = **35 percentage points**
- Scrub cover: 1 SD = **20 percentage points**
- Spatial covariance at the largest window: 1 SD = **243 units**

So when the results say "per SD of tree cover", read it as "per 35 percentage points more tree cover".

## The final table
The result is a table called [[ptClean]]: **376 rows, one per point**, with:
- all-species richness (3 to 22, mean 11.3)
- focal richness (0 to 4, mean 0.97)
- property, mean wind, mean sky
- the habitat values (standardized)

That one table is all the models ever see.

## Check yourself
> [!question]- Why were fly-over-only records removed?
> A bird flying over may just be passing through, so it says nothing about the habitat at the point. The question is about habitat.

> [!question]- Why combine three visits into one row?
> Visits to the same point are not independent (pseudoreplication), and three visits together detect more species.

> [!question]- What does "1 SD of tree cover" mean in real units?
> 35 percentage points of tree cover within 50 m.

Next: [[Lesson 5 - Measuring the habitat]] · Back: [[Lesson 3 - How the birds were counted]]
