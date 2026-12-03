---
title: "Four-Letter Alpha Code"
type: atomic
tags:
  - atomic
  - ecology
aliases:
  - "Alpha code"
  - "Species code"
  - "SpeciesCode"
description: "A four-letter short code for a bird species, such as DICK for Dickcissel."
---

**In plain words:** Bird surveyors write each species as a four-letter code, like NOBO for Northern Bobwhite.

## What it means
Writing "Northern Bobwhite" two hundred times a morning is slow, so bird biologists use codes made from the name: the first letters of each word, NOBO. Each code means exactly one species. To a computer, a code is just text, so it must be typed exactly the same every time.

## In this project
The column `SpeciesCode` holds these codes. Two codes in the raw file had stray spaces (" FISP" and "EUST "), so the computer saw 91 codes instead of 89 species. The cleaning script fixes this. See [[Stray Spaces in Codes]].

## Related
- **Read first:** [[Species and Scientific Names]]
- **Read next:** [[Stray Spaces in Codes]], [[str_trim() and str_extract()]]

---
*Map:* [[MOC - Ecology and Birds]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
