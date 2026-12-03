---
title: "Lesson 8 - The results, number by number"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 8"
description: "Every result on your slides, explained in plain words with the real numbers."
---

**Time: 25 minutes.** All numbers come from your final R run (after the HO55 fix).

## 1. What the raw data look like
![[RichnessBySite_Boxplot.png]]

Each box shows species per point at one property. The middle line is the median (the middle point).

| Property | Points | All species (mean) | Focal species (mean) |
|:--|:-:|:-:|:-:|
| Bald Knob (BK) | 94 | 9.0 | 1.64 |
| Camp Robinson (CR) | 35 | 14.4 | 0.63 |
| Dark Corner (DC) | 93 | 12.5 | 0.72 |
| Holla Bend (HB) | 62 | 12.4 | 0.35 |
| Howell (HO) | 92 | 10.3 | 1.09 |

Notice the two columns go in nearly **opposite** directions. Bald Knob has the fewest species overall but the most grassland specialists. Bald Knob also had the least tree cover (15% on average within 50 m). That already hints at the story.

## 2. Which model won
| | All species | Focal species |
|:--|:-:|:-:|
| Best model | M3c (pattern at 810 m window + tree + scrub) | M3a (pattern at 90 m window + tree + scrub) |
| Its weight | 0.97 | 0.58 (M1, cover only, close behind at 0.24) |
| Property only, how far behind | 29.5 AICc | 42.7 AICc |

**In words:** habitat beat property-only by a huge margin for both groups. For all species one model won clearly. For focal species two models share the support, but every model with tree cover was more than 30 AICc ahead of every model without it. Tree cover is the focal story.

Dr. Roberts' own summary sentence for all species: *"Tree-grass boundary strength at 65.61 ha, percent tree cover, and percent shrub cover best explained patterns in all-species richness."* Use it.

## 3. The effects (rate ratios)
Reminder: 1 = no effect; below 1 = fewer species; above 1 = more. The range in brackets is the 95% [[Confidence Interval|confidence interval]]: the range of values consistent with the data. If the whole range is on one side of 1, the effect is clear.

![[TopModel_RateRatios_Dotplot.png]]

**All species (best model M3c):**

| Predictor | Rate ratio (95% range) | Plain meaning |
|:--|:-:|:--|
| Spatial covariance, 810 m window | 0.94 (0.91–0.97) | 6% fewer species per step toward "no boundary". Flip it: **more species where trees and grass meet in a clear edge** |
| Tree cover within 50 m | 1.05 (1.01–1.08) | 5% more species per 35 points of tree cover |
| Scrub cover within 50 m | 1.05 (1.02–1.09) | 5% more species per 20 points of scrub |
| Wind | 0.83 (0.77–0.90) | 17% fewer species **detected** per step of wind |
| Sky | 1.05 (0.98–1.13) | no clear effect (range includes 1) |

**Focal species (best model M3a):**

| Predictor | Rate ratio (95% range) | Plain meaning |
|:--|:-:|:--|
| Tree cover within 50 m | **0.65 (0.56–0.75)** | **35% fewer grassland specialists per 35 points of tree cover.** The strongest effect in the project |
| Spatial covariance, 90 m window | 1.15 (0.99–1.34) | maybe more where there is no edge (open core), but the range touches 1, so not clear |
| Scrub, wind, sky | ranges include 1 | no clear effect |

The cover-only model M1 gives almost the same tree effect (0.63), so the tree result does not depend on which model you pick.

Note: the two panels of the dot plot have different x-axis scales. Compare the numbers, not the distances.

## 4. Predicted richness: the picture of the effect
![[TopModel_PredictedRichness.png]]

The lines show what the model predicts as one habitat measure changes and everything else stays average. The dots are the real points.

- **All species:** from about **14 species** at the strongest edges to about **10** where trees and grass are not separated (spatial covariance).
- **Focal species:** from about **1.2 species** with no trees within 50 m to about **0.35** with complete tree cover.

## 5. How much of the property differences habitat explains
In the property-only model, the property variance (how much properties differ) was 0.0169 for all species. After adding habitat it fell to 0.0081. That is a **52% drop**. For focal species it fell from 0.216 to 0.090, a **58% drop**.

**In words:** about half of what looked like "the property" was really the habitat at the points. The other half remains, but it cannot be explained, because property is tangled up with year and dates (Lesson 3).

Say "roughly half", not "exactly 52%". A variance estimated from only five properties is rough ([[Why five properties make the variance rough]]).

## 6. The verdict
| Question | Answer |
|:--|:--|
| H1 or H2? | **H2, habitat**, strongly supported |
| All species higher at edges? | Yes |
| All species higher with more trees? | Yes, slightly (and with more scrub) |
| Grassland specialists lower with more trees? | **Yes, strongly** (35% fewer per step) |
| Grassland specialists higher in open cores? | Suggested, not clear |
| Best window size? | Largest (810 m) for all species; smallest (90 m) for focal species, weakly |

Why do the two groups react oppositely? Trees and edges bring in woodland and shrub birds, which raise the total. Grassland specialists avoid trees, so they drop ([[Why total richness misleads conservation]]).

## Check yourself
> [!question]- Say the focal tree result in one sentence with real units.
> For every 35 percentage points more tree cover within 50 m, there were about 35% fewer grassland specialist species; from about 1.2 with no trees to about 0.35 with full tree cover.

> [!question]- Why does a rate ratio of 0.94 for spatial covariance mean MORE species at edges?
> Lower spatial covariance means a stronger tree-grass boundary. The ratio says richness falls as values rise toward "no boundary", so richness is higher where values are low, at strong edges.

> [!question]- What does "habitat explained 52% of the property variance" mean?
> Adding habitat shrank the estimated differences between properties by about half, so about half of the "property effect" was really habitat.

Next: [[Lesson 9 - Checking the model and the limitations]] · Back: [[Lesson 7 - How the models competed]]
