---
title: "Lesson 1 - The whole story in five minutes"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 1"
description: "The project from start to finish in plain words, before any details."
---

**Time: 10 minutes.** Read this twice. Everything else in the course fills in the details of this one page.

## The problem
Grassland birds are birds that live and nest in open grass, like the Dickcissel and the Eastern Meadowlark. In North America they have declined faster than almost any other group of birds. One big reason is that **trees and shrubs are spreading into grasslands**. Many grassland birds avoid trees, so every new patch of trees takes away some of their home.

## The question
Researchers counted birds at 376 spots (called **survey points**) on five wildlife areas in Arkansas. Some areas had more bird species than others. Your question was:

> Does the number of bird species at a point depend mostly on **which property (wildlife area) it is on**, or on **the habitat right around that point**?

You wrote this as two competing ideas:
- **H1, property:** each property is different in its own way (management, history, and so on), so the property matters most.
- **H2, habitat:** what matters is the habitat around each point, such as how many trees are nearby. Properties only look different because their habitat is different.

## Two ways of counting species
You counted species in two ways at each point:
1. **All species:** every bird species found there.
2. **Focal species:** only six declining grassland specialists (Dickcissel, Eastern Meadowlark, Northern Bobwhite, Scissor-tailed Flycatcher, Eastern Kingbird, Loggerhead Shrike).

You did both because trees help some birds and hurt others, and one number would hide that.

## What you did
1. You took a public bird data set from the U.S. Geological Survey (USGS). Each point was visited three times in one summer.
2. You combined the three visits into **one number per point**: how many different species were found on the ground across the visits.
3. For each point you had habitat measurements: tree cover within 50 m, scrub cover within 50 m, and a satellite measure of how trees and grass are arranged around the point (called **spatial covariance**).
4. You built **8 statistical models**, from "property only" to "property plus habitat". You wrote all 8 down before looking at the results.
5. You ranked the models with a score called **AICc**. A lower score means a better model, and the score punishes models that use extra ingredients without good reason.

## What you found
- **Habitat won clearly.** The best habitat model got 97% of the support (a "weight" of 0.97). The property-only model was far behind.
- **Trees push the two bird groups in opposite directions.**
  - All species: slightly **more** species where there were more trees and shrubs nearby and where trees and grass met in a clear edge. Edges bring in woodland birds on top of the grassland birds.
  - Grassland specialists: about **35% fewer** for every step up in tree cover (one step = 35 percentage points of tree cover). With no trees nearby the model predicts about 1.2 focal species per point; with full tree cover, about 0.35.
- **Habitat explained about half of the differences between properties** (52% for all species, 58% for the specialists).

## What it means
If you want to help declining grassland birds, **keep grasslands open and remove encroaching trees**, even though that may lower the total number of species a little. The total number of species is the wrong goal, because the extra species at edges are common woodland birds.

## The honest limits
- Each property was surveyed in only **one year** and on its own dates, so "property" and "year" are mixed up. You cannot say why the leftover property differences exist.
- You counted species **detected**, not species truly present. Some birds are missed. The gold-standard fix is an **occupancy model**, your next step.

> [!tip] Say it like this (one minute)
> "Grassland birds are declining, partly because trees are spreading into grasslands. I asked whether the number of bird species at a survey point depends more on the habitat around the point or on which of five Arkansas properties it is on. I combined three visits per point, used a count model with a separate baseline for each property, and compared eight models chosen in advance. Habitat won clearly. All species together were slightly higher near trees and edges, but the six declining grassland species dropped by about a third for each step of tree cover. Habitat explained about half of the differences between properties."

## Words from this lesson
Each has its own short note: [[Species Richness]] · [[Focal Species]] · [[Woody Encroachment]] · [[Survey Point]] · [[Spatial Covariance]] · [[AICc]] · [[Akaike Weight]] · [[Confounding]] · [[Occupancy Model]]

## Check yourself
> [!question]- What are the two hypotheses?
> H1: the property matters most. H2: the habitat around each point matters most, and properties only differ because their habitat differs.

> [!question]- Why two ways of counting species?
> Because trees add some species (woodland and edge birds) and remove others (grassland specialists). One total would hide the specialists' decline.

> [!question]- Which hypothesis won?
> H2, habitat. The best habitat model had a weight of 0.97 and habitat explained about half of the property differences.

Next: [[Lesson 2 - Grasslands, trees and two kinds of birds]] · Back to [[Crash Course]]
