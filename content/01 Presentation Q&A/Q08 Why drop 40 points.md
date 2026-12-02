---
title: "Why did you drop 40 points, and does it bias the results?"
type: question
tags:
  - question
  - presentation-q-a
description: "Complete-case analysis and the same-rows rule."
---

## Say this
> Forty of the 416 points were missing a habitat value: 39 where flooded pixels were masked out of the satellite imagery and two missing land cover. AICc can only compare models fit to exactly the same rows, so every model uses the same 376 complete points. The risk is that flooded areas differ, so the sample may lean slightly toward drier points. Holla Bend lost the most, 22 of 84 points. I state this as a limitation.

## If they push
- Dropped per property: Bald Knob 2, Camp Robinson 12, Dark Corner 0, Holla Bend 22, Howell 4.
- Imputing the missing covariates was possible but would invent habitat values for points that were flooded, a different habitat altogether.

## The chain underneath
[[Flood Masking]] → [[Missing Value (NA)]] → [[Complete-Case Analysis]] → [[Why every model must use the same rows]].

Related: [[Q36 Other limitations]] · [[Limitations]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
