---
title: "Lesson 7 - How the models competed"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 7"
description: "The eight models, how AICc ranks them, and what a weight means."
---

**Time: 20 minutes.**

## Hypotheses become models
Instead of testing one effect at a time with p-values, you turned each idea into a model and let the models compete ([[Why competing hypotheses become competing models]]).
- [[H1 Property Identity|H1 (property)]] becomes the "property only" model, M0.
- [[H2 Local Habitat|H2 (habitat)]] becomes every model that adds habitat.

## The eight models
Every model has the property baseline, mean wind and mean sky. They differ only in the habitat they add ([[Candidate Model Set]]):

| Model | Adds | Plain name |
|:--|:--|:--|
| [[Null Model (M0)]] | nothing | Property only |
| [[Model M1 Cover]] | tree + scrub cover | Cover |
| [[Models M2a to M2c]] | spatial covariance at small, medium or large window | Pattern only |
| [[Models M3a to M3c]] | spatial covariance (small, medium or large) + tree + scrub cover | Pattern + cover |

You fit these 8 models twice, once for all species and once for focal species: 16 models in total. All 16 fitted without problems ([[Convergence]], no [[Singular Fit|singular fits]]).

**Important:** you wrote all eight down **before** fitting them and compared them **once**. In your earlier Project Report you picked models in two steps (choosing a winner, then building on it). Dr. Roberts pointed out that this "stepwise" approach makes the final model look better than it really is ([[Stepwise Selection]]). You fixed it.

## AICc: the score
[[AICc]] is a score for each model. Think of it as:

> **AICc = how badly the model fits + a penalty for each extra ingredient.**

- Lower AICc = better.
- Adding an ingredient always improves the fit a little, but costs about 2 points of penalty. An ingredient only "pays for itself" if it improves the fit by more than it costs ([[Why fit must pay rent for complexity]]). This stops you from building over-complicated models ([[Overfitting]]).
- The "c" means "corrected for small samples". Dr. Roberts asked for AICc instead of plain AIC. With 376 points the correction is tiny (0.1 to 0.3), so the ranking is the same either way.

## ΔAICc: distance from the best
Only differences between scores matter. [[Delta AICc|ΔAICc]] ("delta AICc") is how far each model is behind the best one:
- Δ = 0: the best model.
- Δ under 2: about as good as the best.
- Δ over 10: essentially no support.

Your property-only model was **29.5** behind for all species and **42.7** behind for focal species. That is enormous.

## Weights: share of the support
An [[Akaike Weight|Akaike weight]] turns the ΔAICc values into shares that add up to 1. Read a weight as **"the chance that this model is the best one in the set"**.

![[fig_aicc_weights.png]]

- All species: M3c has weight **0.97**. That means 97% of the support goes to one model.
- Focal species: M3a has **0.58** and M1 has **0.24**. The support is split, so there is no single clear winner. But both contain tree cover, and tree cover's effect is almost identical in both (Lesson 8).

A weight is only relative to the models you included. It does not say the model is perfect; that is what the checks in Lesson 9 are for.

## A strange-looking result explained
M2a (small-window pattern only) scored slightly **worse** than property only (1,922.3 versus 1,920.5). How can adding something make a model worse? Because the new ingredient improved the fit by less than its 2-point penalty. That is AICc working as designed ([[Parsimony]]).

## Check yourself
> [!question]- What does AICc reward and what does it punish?
> It rewards fitting the data well and punishes extra ingredients (parameters).

> [!question]- What does a weight of 0.97 mean?
> About a 97% chance that M3c is the best model among the eight for these data.

> [!question]- Why is "property only was 29.5 AICc behind" strong evidence for H2?
> A gap above 10 means essentially no support. 29.5 means the habitat model is overwhelmingly better.

Next: [[Lesson 8 - The results, number by number]] · Back: [[Lesson 6 - The model in plain English]]
