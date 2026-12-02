---
title: "Is your analysis reproducible?"
type: question
tags:
  - question
  - presentation-q-a
description: "The R project structure."
---

## Say this
> Yes. It is one R project: open the .Rproj, run the analysis script, and it sources the wrangling script, fits all models, and writes 11 results files and 5 figures. File paths are built with here(), so it runs on any computer. A random seed fixes the simulations, and the script writes the R and package versions to SessionInfo.txt. The final run matched an independent re-run to six decimal places.

## The chain underneath
[[Reproducibility]] · [[RProject]] · [[here()]] · [[Random Seed]] · [[Session Info]]. Code: [[MOC - R Code]].

Related: [[Q44 How did the project change]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
