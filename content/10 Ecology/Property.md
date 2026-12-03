---
title: "Property"
type: atomic
tags:
  - atomic
  - ecology
aliases:
  - "Properties"
  - "Site"
  - "Study area"
description: "One of the five wildlife areas where points were surveyed; called Site in the R code."
---

**In plain words:** A property is one of the five wildlife areas in the study. In the R code it is called `Site`.

## What it means
A property name stands for many things at once: its habitat, how it is managed, the year it was surveyed, the survey dates, and who did the counting. Saying "Camp Robinson has more species" does not tell you which of these is the reason.

## In this project
The codes are BK, CR, DC, HB and HO, in the `Site` column. Every model gives each property its own baseline, a [[Random Intercept]], written `(1|Site)`. Your project asks how much of the "property" difference is really measured habitat. See [[The Five Properties]].

## Related
- **Read next:** [[The Five Properties]], [[Random Intercept]], [[Confounding]], [[H1 Property Identity]]

---
*Map:* [[MOC - Ecology and Birds]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
