---
title: "MOC - R Language Basics"
type: moc
tags:
  - moc
description: "Just enough R to read every line of the two scripts."
---

R from zero. Every symbol in the scripts has a note.

## Core ideas
- [[R and RStudio]]: R is a programming language for statistics; RStudio is the program you write and run it in.
- [[Object]]: A named thing stored in R: a number, a table, a model.
- [[Assignment Operator]]: `<-` stores a value under a name.
- [[Function]]: A named action that takes inputs and returns an output.
- [[Argument]]: A named input to a function.
- [[Vector]]: An ordered set of values of one type, made with c().
- [[Data Frame and Tibble]]: A table: columns are variables, rows are observations. A tibble is the tidyverse version.
- [[Package]]: A bundle of R functions written by others, installed once and loaded each session.
- [[tidyverse]]: A family of packages (dplyr, readr, tidyr, stringr, ggplot2...) sharing one style.

## Symbols
- [[Dollar Operator]]: Takes one column from a table.
- [[Double Bracket Indexing]]: Takes one element by name, including a name stored in another object.
- [[Membership Operator]]: TRUE where a value is one of a set.
- [[Logical Operators]]: `!` means NOT, `&` means AND.
- [[Comparison Operators]]: `==` asks "is equal to?"; one `=` sets an argument.
- [[Comment]]: Text after # is ignored by R; notes for humans.
- [[Pipe Operator]]: Passes the result on the left into the function on the right. Read it as "then".
- [[Model Formula]]: "Response ~ predictors": the model's structure written as text.
- [[Regular Expression]]: A pattern language for matching text.

## Writing and reusing code
- [[Writing Functions]]: Packaging steps into your own function so they can be reused.
- [[lapply() and sapply()]]: Apply a function to every element of a list; sapply simplifies to a vector.
- [[paste() and as.formula()]]: paste() joins text; as.formula() turns text into a model formula.
- [[tryCatch()]]: Try some code; do something else if it fails.

## Related maps
[[MOC - R Functions and Packages]] · [[MOC - R Code]] · [[Start Here]] · [[Learning Path]]
