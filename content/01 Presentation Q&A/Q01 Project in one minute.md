---
title: "What is your project about, in one minute?"
type: question
tags:
  - question
  - presentation-q-a
description: "The one-minute story of the whole project, ready to say out loud."
---

## Say this
> Grassland birds are declining, partly because trees are spreading into grasslands. I asked whether the number of bird species at a survey point depends more on the habitat around that point or on which of five Arkansas properties it sits on. I combined three visits per point into one record, fit Poisson mixed models with a random intercept for property, and ranked eight models, chosen in advance, with AICc. Habitat won clearly. Total richness was highest near tree-grass edges, while the six declining grassland species dropped by about a third for each standard deviation of tree cover. Habitat explained about half of the differences among properties.

## If they push
- The rest of the property differences cannot be explained, because each property was surveyed in one year, on its own dates. See [[Q34 Can you say anything about properties]].
- The management message: total richness is the wrong target. See [[Q41 What should managers do]].

## The chain underneath
A count of species is a [[Count Data|count]]. Counts call for a [[Poisson Distribution]]. Points on one property are alike, so they need a [[Random Intercept]]. Competing explanations become competing models, and [[AICc]] ranks them. The drop in [[Property Variance]] says how much of "property" was really habitat.

## Numbers to have ready
376 points · 5 properties · 8 models per response · M3c weight 0.97 · beats M0 by 29.5 AICc · focal tree cover rate ratio 0.65 · 52% and 58% of property variance removed.

Related: [[Q02 Why does this matter]] · [[Q03 What were your hypotheses]] · [[Q04 What is the main finding]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
