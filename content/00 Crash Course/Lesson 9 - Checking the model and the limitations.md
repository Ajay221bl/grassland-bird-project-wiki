---
title: "Lesson 9 - Checking the model and the limitations"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 9"
description: "The model checks in plain words, and how to talk about weaknesses honestly."
---

**Time: 15 minutes.** A good presenter knows the weak spots and can explain why the main result still stands.

## Check 1: is the spread right? (dispersion)
The Poisson model assumes the spread of the counts equals their average. You can test this with a [[Dispersion Ratio|dispersion ratio]]: about 1 is perfect, above 1 means too spread out, below 1 means too tight.

Your ratios: **0.73** (all species) and **0.61** (focal). The data were **less spread out** than Poisson expects. This is called [[Underdispersion|underdispersion]].

Why? Richness is a sum of yes/no outcomes: each species is either found or not. That kind of sum is naturally less variable than Poisson. Example: 20 species each found half the time gives an average of 10 species but a variance of only 5 ([[Why species richness is underdispersed]]).

Does it matter? Underdispersion makes the Poisson model **too cautious**: its uncertainty ranges are wider than they need to be. So your clear effects are, if anything, even clearer ([[Conservative Inference]]). To be safe you refit all models with a [[Generalized Poisson Distribution|generalized Poisson]], which can handle tighter spread. The rankings were the same (M3c still won with weight 0.99).

You do **not** use a negative binomial model, because that fixes the opposite problem (too much spread).

## Check 2: do the leftovers look random? (DHARMa)
[[DHARMa]] is an R package that checks a model by simulating fake data from it and comparing them with the real data. If the model is right, the real points should look like typical fakes.

![[DHARMa_Residuals_Richness.png]]

Your results:
- Overall the fit was acceptable for all species (test p = 0.11), a bit off for focal (p = 0.02).
- The leftovers bunched toward the middle. That is the underdispersion again.
- For all species there was a slight **hump**: the model under-predicts middle-range points and over-predicts at the extremes. This suggests some effect levels off instead of changing at a constant rate. A more flexible model (a [[Generalized Additive Model|GAM]]) could capture that.

## Check 3: are nearby points too similar? (spatial autocorrelation)
Nearby things tend to be alike. If nearby points share something the model missed, their leftovers will be similar. That is [[Spatial Autocorrelation|spatial autocorrelation]], measured with [[Moran's I]] (0 = none).

Your values: **0.050** (all species) and **0.042** (focal), statistically clear (p < 0.001) but **small**. It makes the uncertainty ranges slightly too narrow, the opposite of underdispersion, so the two partly cancel ([[Why two diagnostic problems partly cancel]]).

## The limitations, and how to say them
For each one, say what it could do and what you did or would do about it.

| Limitation | What it means | What you did / would do |
|:--|:--|:--|
| Property tangled with year and dates | You cannot explain the leftover property differences | Random intercept absorbs them; habitat varies within each property, so habitat effects are safer. Future: survey every property in both years |
| Detected, not true, richness | Some birds are missed | Combined 3 visits; wind and sky in every model. Next step: occupancy models |
| Only 5 properties | The property variance is rough | Say "roughly half". A Bayesian model would show the uncertainty |
| 40 points dropped (flooding) | Sample may lean toward drier points | Same 376 points in every model; stated as a limitation |
| Underdispersion, hump, weak spatial autocorrelation | Small model misfits | Checked with generalized Poisson; GAM would fix the hump and spatial pattern |

## The gold standard: occupancy models
An [[Occupancy Model|occupancy model]] uses the pattern of detections across repeat visits to separate two things: the chance a species **is there** and the chance it is **detected** if it is there. Dr. Roberts wrote on your Final Draft that occupancy is the gold standard and that your course approach was acceptable (no points taken off). Say it is your clear next step ([[Every weakness points to its next method]]).

## Check yourself
> [!question]- Your data are underdispersed. Is that a problem?
> Not for the conclusions. It makes the Poisson model too cautious, so the clear effects are, if anything, stronger. A generalized Poisson check gave the same rankings.

> [!question]- What is the biggest limitation and why can't statistics fix it?
> Each property was surveyed in one year on its own dates, so property and year are confounded. Things that always change together cannot be separated by any analysis; only the survey design could.

> [!question]- What is your next step?
> Occupancy models, which separate whether a species is present from whether it was detected.

Next: [[Lesson 10 - Giving the talk and answering questions]] · Back: [[Lesson 8 - The results, number by number]]
