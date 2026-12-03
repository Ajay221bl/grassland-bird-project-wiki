---
title: "Lesson 10 - Giving the talk and answering questions"
type: guide
tags:
  - guide
  - crash-course
aliases:
  - "Lesson 10"
description: "Your talk slide by slide, the ten questions most likely to come up, and what to do when you don't know."
---

**Time: 15 minutes.** Read this last, then practice out loud once.

## Your talk, slide by slide
Your current deck has 8 slides plus a backup. Here is what each one says and which lesson explains it.

| Slide | What you say (short version) | Lesson |
|:--|:--|:-:|
| Title | Bird species richness in fragmented Arkansas grasslands | |
| The problem | Grassland birds are declining fast; trees spreading into grassland is a big reason; here are my 6 focal species | 2 |
| My question | Property or habitat? H1 property, H2 habitat | 1 |
| Data | USGS surveys 2022–2023, 376 points, about 3 visits each; species counted on the ground; properties look different, but is it the property or the habitat? | 3, 4 |
| Method | Poisson model (counts); each property its own baseline; wind and sky in every model; 8 models chosen in advance; ranked with AICc | 6, 7 |
| Result: habitat won | Best model weight 0.97; property only 29.5 behind (42.7 for specialists); habitat explained about half of the property differences | 7, 8 |
| Result: trees help some, hurt others | All species slightly up with trees; specialists from about 1.2 to 0.35; about 35% fewer per step of tree cover | 8 |
| So what, limitations | Keep grassland cores open; property and year mixed up; detected not true richness; next step occupancy models | 9 |

## The ten questions you are most likely to get
Short answers. Each links to a fuller answer.

1. **"Why a Poisson model?"** Richness is a count: whole numbers, never negative. Poisson is the standard model for counts, and its effects read as percentages. ([[Q13 Why Poisson]])
2. **"What is a random intercept and why use it?"** Each property gets its own baseline, because points on the same property are alike. It also lets me measure how much properties differ, and how much that shrinks when habitat is added. ([[Q15 Why random not fixed]])
3. **"What is spatial covariance?"** Whether tree cover and grass cover rise and fall together across the satellite pixels around a point. Strongly negative means a sharp woods-grass edge; near zero can mean an open core. ([[Q09 What is spatial covariance]])
4. **"What is AICc?"** A score for each model: fit plus a penalty for extra ingredients. Lower is better. The c corrects for small samples. ([[Q20 Why AICc]])
5. **"Why did you combine the three visits?"** Visits to the same point are not independent, and together they catch more species (11.3 versus 6.0). ([[Q06 Why one row per point]])
6. **"Why do all species and focal species respond oppositely to trees?"** Trees and edges add common woodland birds, raising the total. Grassland specialists avoid trees, so they decline. ([[Q27 Why do the two responses react oppositely to trees]])
7. **"Your richness ignores missed birds. Why not occupancy models?"** Correct, I counted detected species. Occupancy models are the gold standard and my next step. I reduced the problem with three visits and wind and sky in every model. ([[Q32 Why not occupancy models]])
8. **"Can you say anything about the properties themselves?"** Not causally. Each was surveyed in one year on its own dates, so property, year and date are tangled. ([[Q34 Can you say anything about properties]])
9. **"Why is the best window size different for the two groups?"** All species respond to the wider landscape (woodland several hundred meters away adds woodland birds). Specialists seem to respond to small open patches, but that result is weak; tree cover is the clear focal story. ([[Q28 Why does the best scale differ]])
10. **"What should managers do?"** Keep grassland cores open and remove encroaching trees, even if total species count drops, because the specialists are the ones in trouble. ([[Q41 What should managers do]])

## When you don't know the answer
This will happen, and it is fine. Use one of these:
- "That's a good question. My data can't answer it directly, because [each property was surveyed in one year / I counted detections, not true presence]. It would need [a different design / occupancy models]."
- "I didn't test that, but my guess would be ... and I'd check it by ..."
- "I'm not sure. I'd want to look at that before giving you a wrong answer."

Never make up a number. "Roughly half" and "about a third" are fine when you are unsure of the exact figure.

## Five numbers to know cold
1. **376** points on **5** properties, about **3 visits** each.
2. Best all-species model weight **0.97**; property only **29.5** AICc behind.
3. Focal: **35% fewer** per 35 points of tree cover (**1.2 → 0.35** species).
4. Habitat explained about **half** of the property differences (52% and 58%).
5. **8** models chosen in advance, ranked by **AICc**.

## Last step
Read the [[Presentation Q&A Cheat Sheet]] once, out loud. Then you are ready.

Back: [[Lesson 9 - Checking the model and the limitations]] · [[Crash Course]]
