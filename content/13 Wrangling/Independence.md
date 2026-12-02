---
title: "Independence"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Independent"
  - "Independence assumption"
description: "Two observations are independent if knowing one tells you nothing extra about the other."
---

**In one line:** Independent data points each bring new information.

## From first principles
Standard errors assume each observation is fresh evidence. If two observations share a cause, the second one partly repeats the first. Treating them as independent overstates how much you know, and intervals come out too narrow.

## In this project
Visits to a point share habitat and territorial birds. Points on a property share management, year, dates and observers. Nearby points share landscape. Three sources of dependence; three responses: combine visits, [[Random Intercept]] for property, check [[Spatial Autocorrelation]].

## Connections
- **Leads to:** [[Pseudoreplication]], [[Sampling Unit]], [[Spatial Autocorrelation]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
