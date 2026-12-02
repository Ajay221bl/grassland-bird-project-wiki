---
title: "Why did you switch from a point random intercept to (1"
type: question
tags:
  - question
  - presentation-q-a
aliases:
  - "Site)?"
---

## Say this
> In the Project Report each visit was a row and I used a random intercept for point to handle repeat visits. Dr. Roberts pointed out that this ignored a bigger problem: points on the same property are more alike than points on different properties. So I combined each point's visits into one row, which removes the visit layer completely, and put the random intercept on property. Now habitat is tested beyond whatever makes a whole property different.

## If they push
- The old point intercept also caused singular fits: for all-species richness its variance was estimated at zero. Combining visits removed that problem; all 16 final models converged with no singular fits.
- Property shares management, landscape, survey year, dates and partly observers. The random intercept absorbs all of it at once.

## The chain underneath
[[Independence]] → [[Pseudoreplication]] → [[Random Intercept]] → [[Property Variance]]. See [[Why the random intercept moved from point to property]].

Related: [[Q15 Why random not fixed]] · [[Q16 Are five levels enough]] · [[Project History]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
