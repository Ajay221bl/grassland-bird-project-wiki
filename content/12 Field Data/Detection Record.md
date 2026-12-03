---
title: "Detection Record"
type: atomic
tags:
  - atomic
  - field-data
aliases:
  - "Detection records"
  - "Record"
description: "One row of the raw bird file: one species at one point on one visit."
---

**In plain words:** A detection record is one line saying "this species was found here on this visit", with counts by distance.

## What it means
Raw data come in the shape that was easiest to write in the field. Analysis needs a different shape. Data cleaning ("wrangling") reshapes the records into the units the question needs.

## In this project
7,742 records at 416 points, 89 species. A visit with nine species takes nine rows. After removing fly-over-only records, 7,623 remain.

## Related
- **Read first:** [[Point Count]]
- **Read next:** [[Unit of Analysis]], [[Data Pipeline]], [[Tidy Data]]

---
*Map:* [[MOC - Field Data and Survey Design]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
