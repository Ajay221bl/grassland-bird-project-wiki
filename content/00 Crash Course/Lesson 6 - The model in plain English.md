---
title: "Lesson 6 - The model in plain English"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 6"
description: "Why a Poisson count model, what the log scale does, and what a random intercept is."
---

**Time: 25 minutes.** This is the statistics lesson. No formulas are needed to present; the ideas are what matter.

## What a model is
A [[Statistical Model|statistical model]] is a recipe that says: "the number of species at a point is roughly *this*, based on *these* things, plus some randomness." You choose the ingredients (tree cover, wind, and so on). The computer finds the amounts of each ingredient that best match the data.

## Idea 1: counts need a count model
Your response (the thing you are predicting) is a **count**: 0, 1, 2, 3 species. Counts have three properties ([[Count Data]]):
- whole numbers only,
- never negative,
- bigger averages come with bigger spread.

An ordinary straight-line regression ([[Linear Model]]) ignores all three. It can even predict "−2 species". So you used a [[Poisson Distribution|Poisson]] model, the standard model for counts.

![[fig_poisson.png]]

The Poisson describes how counts scatter around their average. Its one quirk: it assumes the spread (the [[Variance|variance]]) equals the average. You will see in Lesson 9 that your data were a bit less spread out than that.

## Idea 2: the log scale turns effects into percentages
A Poisson model works on the **log scale** ([[Log Link]]). You do not need the math. What it means in practice:

> Effects **multiply** the expected count instead of adding to it.

So the model does not say "tree cover adds 0.4 species". It says "tree cover multiplies the number of species by 0.65", which is "35% fewer". This number is called a [[Rate Ratio|rate ratio]]:

| Rate ratio | Meaning |
|:-:|:--|
| 1.00 | no effect |
| 1.05 | 5% more species per step |
| 0.94 | 6% fewer species per step |
| 0.65 | 35% fewer species per step |

A "step" is one standard deviation of the habitat measure (Lesson 4), so "0.65 per SD of tree cover" means "35% fewer focal species for every 35 percentage points more tree cover" ([[Per-SD Effect]]).

Multiplying makes sense for counts: a point with 20 species can lose more species than a point with 2.

![[fig_loglink.png]]

## Idea 3: each property gets its own baseline (random intercept)
Points on the same property are more alike than points on different properties. They share management, soil, weather, survey year, survey dates and often observers. If you ignore this, the model thinks it has 376 fully independent points and becomes overconfident.

The fix: give each property its own **baseline** (starting level). This is a [[Random Intercept|random intercept]], written `(1|Site)` in R.

![[fig_random_intercepts.png]]

- "Intercept" = the starting level of species before habitat is considered.
- "Random" = the five baselines are treated as a sample from a bigger population of possible properties. The model estimates **how much properties differ in general**: one number called the [[Property Variance|property variance]].

This is the key to your question. If adding habitat to the model makes the property variance **shrink**, then part of what looked like a "property effect" was really habitat. Your result: it shrank by about half (Lesson 8).

## Why random and not fixed?
A [[Fixed Effect|fixed effect]] for property would give five separate numbers and answer "which property is best?". You are not asking that. You are asking "how much do properties differ, and how much of that does habitat explain?". A [[Random Effect|random effect]] gives exactly that one variance to watch.

## Idea 4: wind and sky in every model
Wind and sky change how many birds the observer **detects**, not which birds live there. Putting the mean wind and mean sky into every model means habitat is compared as if all points were surveyed in the same weather ([[Detection Covariate]]).

## Putting it together: the GLMM
All four ideas together are called a **generalized linear mixed model** ([[GLMM]]):
- **Generalized:** the response is a count (Poisson), not a straight line.
- **Linear:** the ingredients are added together on the log scale.
- **Mixed:** it mixes fixed effects (habitat, wind, sky) with a random effect (property baseline).

Your best all-species model, in words:
> Species at a point = (a property baseline) × (an effect of spatial covariance at the large window) × (an effect of tree cover) × (an effect of scrub cover) × (an effect of wind) × (an effect of sky), with Poisson randomness around that.

In R it looks like this:
```r
glmer(CumRichness ~ SpCov27_z + Tree50_z + Scrub50_z + WindMean + SkyMean + (1|Site),
      family = "poisson", data = ptClean)
```
`CumRichness` is species per point; `~` means "is predicted by"; `_z` means standardized; `(1|Site)` is the property baseline.

## Check yourself
> [!question]- Why not an ordinary straight-line regression?
> Richness is a count. A straight line can predict negative counts and assumes the spread is the same at all levels. A Poisson model fits counts.

> [!question]- What does a rate ratio of 0.65 mean?
> Each step (1 SD) up in the predictor multiplies the expected count by 0.65: 35% fewer.

> [!question]- What does the random intercept for property do, and why does it matter for your question?
> It gives each property its own baseline and estimates how much properties differ (the property variance). If habitat makes that variance shrink, habitat explains part of the property differences.

Next: [[Lesson 7 - How the models competed]] · Back: [[Lesson 5 - Measuring the habitat]]
