---
title: "MOC - Molecular Insights"
type: moc
tags:
  - moc
description: "The big \"why\" questions, each answered in plain steps."
---

Each of these notes answers one "why" question about the project in plain steps, and ends with a sentence you can say if someone asks. Reread these before the presentation, after the [[Crash Course]].

## Design
- [[Why two layers of dependence need two fixes]]: Visits repeat within points, and points cluster within properties; each repetition needs its own fix.
- [[Why the random intercept moved from point to property]]: The design change between the Project Report and the Final Draft.
- [[Why every model must use the same rows]]: AICc can only compare models fitted to exactly the same points.
- [[Why no statistics can separate property from year]]: Each property was surveyed in only one year and one date window, so their effects are tangled together.

## Modeling
- [[Why Poisson instead of a straight line]]: Species counts are whole numbers that can't go below zero; a Poisson model respects that and a straight line doesn't.
- [[How LM, GLM and GLMM are one family]]: A straight line, a straight line for counts, and a straight line for counts with group baselines: one idea built up in steps.
- [[Why competing hypotheses become competing models]]: How the two ideas (property versus habitat) were turned into a fair contest between models.
- [[Why fit must pay rent for complexity]]: Why a model with more terms can still lose: AIC charges a penalty for each term.
- [[Why the models were written down before fitting]]: All eight models were planned in advance instead of adding terms one at a time.
- [[Why a clear effect can live inside an unclear model ranking]]: For focal species the best model is a near tie, but every top model agrees about tree cover.

## Property and habitat
- [[How the shrinking property variance answers the property question]]: If adding habitat shrinks the differences between properties, those differences were partly habitat.
- [[Why five properties make the variance rough]]: With only five properties, the "52%" is a rough estimate.
- [[How spatial covariance reads a landscape]]: How satellite tree and grass maps become one number describing the layout around a point.
- [[Amount versus arrangement of trees]]: Tree cover is how many trees are close by; spatial covariance is how trees and grass are laid out over a wider area.
- [[Why the best scale differs between the two bird groups]]: All species respond to the wider landscape; specialists respond to what's right next to them.

## Diagnostics and detection
- [[Why species richness is underdispersed]]: A species can only be counted once, so the count can't spread out as much as Poisson expects.
- [[Why two diagnostic problems partly cancel]]: One problem makes the error bars too wide, the other makes them slightly too narrow.
- [[Why wind is a detection effect not a habitat effect]]: Wind doesn't remove birds; it makes them harder to hear and see.
- [[Why observed richness is not true richness]]: The count is the species you noticed, which is fewer than the species actually there.

## Meaning
- [[Why total richness misleads conservation]]: More trees add common edge birds but push out the grassland specialists that are in trouble.
- [[Every weakness points to its next method]]: Each limitation of the project, and the more advanced method that would fix it.

## Related maps
[[MOC - Presentation Q&A]] · [[MOC - The Project]] · [[Start Here]] · [[Learning Path]]
