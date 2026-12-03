---
title: "MOC - R Language Basics"
type: moc
tags:
  - moc
description: "Just enough R to read every line of the two scripts."
---

R from zero. Every symbol in the scripts has a note.

## Core ideas
- [[R and RStudio]]: R is a programming language for statistics; RStudio is the program you write and run R code in.
- [[Object]]: Anything stored in R under a name: a number, a table, a fitted model.
- [[Assignment Operator]]: The arrow <- stores a value under a name.
- [[Function]]: A named command that takes inputs and gives back a result.
- [[Argument]]: An input or setting you give to a function.
- [[Vector]]: A list of values of the same type, made with c().
- [[Data Frame and Tibble]]: A table in R: columns are variables, rows are observations. A tibble is the tidyverse version.
- [[Package]]: A bundle of extra R functions written by others.
- [[tidyverse]]: A family of R packages for reading, cleaning and plotting data, all in one style.

## Symbols
- [[Dollar Operator]]: Picks one column out of a table.
- [[Double Bracket Indexing]]: Picks one item by name, even when the name is stored in another object.
- [[Membership Operator]]: Asks whether each value is in a given set.
- [[Logical Operators]]: ! means NOT and & means AND.
- [[Comparison Operators]]: == asks "is it equal?"; a single = sets an argument.
- [[Comment]]: Text after # is ignored by R; it is a note for people.
- [[Pipe Operator]]: Sends the result on the left into the function on the right. Read it as "then".
- [[Model Formula]]: "Response ~ predictors": the model's structure written as text.
- [[Regular Expression]]: A pattern language for finding text.

## Writing and reusing code
- [[Writing Functions]]: Making your own function so a set of steps can be reused.
- [[lapply() and sapply()]]: Do the same thing to every item in a list.
- [[paste() and as.formula()]]: paste() joins pieces of text; as.formula() turns text into a model formula.
- [[tryCatch()]]: Try some code, and do something else if it fails.

## Related maps
[[MOC - R Functions and Packages]] · [[MOC - R Code]] · [[Start Here]] · [[Learning Path]]
