---
title: "R Building Blocks in the Scripts"
type: code
tags:
  - code
  - r-code
description: "The R syntax and tidyverse verbs used in the two scripts, with links to an atomic note for each."
---

Every piece of R syntax that appears in the scripts. Each has its own atomic note in [[MOC - R Language Basics]] and [[MOC - R Functions and Packages]].


R is a programming language for statistics; RStudio is the program in which you write and run it. These are the building blocks your scripts use.

| Building block | Example from your scripts | What it means |
|:---|:---|:---|
| Assignment `<-` | `DataPath <- "GrasslandBirdRichness_Data"` | Store a value under a name. The named thing is an **object** |
| Function call | `read_csv(...)` | A named action. Its inputs go in parentheses |
| Argument | `quiet = TRUE` | A named input to a function |
| `c()` | `c("DICK", "NOBO", "EAME")` | Combine values into a **vector**, an ordered set of values |
| Data frame or tibble | `rawDat`, `ptClean` | A table: columns are variables, rows are observations |
| `$` | `ptClean$Site` | Take one column from a table |
| `[[ ]]` | `fitsRich[["M0_Null"]]`, `ptClean[[v]]` | Take one element by name, including a name stored in another object |
| `%in%` | `SpeciesCode %in% focalSpecies` | TRUE where a value is one of a set |
| `!`, `&` | `!is.na(SpCov3)`, `PtNum == "HO55" & ...` | NOT, and AND |
| `==` | `Survey == "3"` | "Is equal to" (one `=` sets an argument; two compare) |
| `NA` | `replace_na(Richness, 0)` | A missing value |
| `#` | `# Load data` | A comment: R ignores the rest of the line |
| The pipe `%>%` | `rawDat %>% mutate(...)` | Pass the result on the left into the function on the right. Read it as "then" |
| A function you write | `fitCandidates <- function(response) {...}` | Package steps so they can be reused with different inputs |
| `lapply()`, `sapply()` | `lapply(mods, function(f) ...)` | Apply a function to every element of a list; `sapply()` simplifies the result to a vector |
| Model formula `~` | `CumRichness ~ WindMean + SkyMean + (1\|Site)` | "Response explained by predictors" |
| Factor | `factor(Site)` | A categorical variable with fixed levels |
| `paste()` | `paste(response, "~", habTerms, ...)` | Join pieces of text |
| `tryCatch()` | in `getNum()` | Try some code, and do something else if it fails |

The **tidyverse** is a family of packages (dplyr, readr, tidyr, stringr, ggplot2 and others) that share a style. These are the verbs your scripts use.

| Verb | What it does |
|:---|:---|
| `read_csv()` / `write_csv()` | Read a CSV file into a tibble, or save a tibble as CSV. `read_csv()` trims spaces at the ends of text by default |
| `mutate()` | Add new columns or change existing ones |
| `filter()` | Keep the rows that meet a condition |
| `select()`, `rename()` | Keep, order or rename columns |
| `group_by()` + `summarize()` | Collapse each group of rows into one summary row |
| `n()`, `n_distinct()`, `first()` | Number of rows; number of different values; first value in the group |
| `left_join()` | Add matching columns from a second table, keeping every row of the first |
| `semi_join()` | Keep rows of the first table that have a match in the second, without adding columns |
| `distinct()` | Keep only the first row for each unique combination of the named columns |
| `arrange()` | Sort rows |
| `across()` | Apply the same function to several columns |
| `replace_na()`, `coalesce()` | Replace missing values |
| `str_trim()`, `str_extract()` | Trim spaces from text; pull out the part of text that matches a pattern |
| `bind_rows()` | Stack tables on top of each other |
| `pivot_longer()` | Turn several columns into rows (wide to long) |
| `recode()` | Rename values |
| `rownames_to_column()` | Turn row names into an ordinary column |
| `tibble()` | Make a new table |
| `ggplot()`, `aes()`, `geom_...()`, `facet_wrap()`, `ggsave()` | Build a plot layer by layer, split it into panels, save it |


---
*Map:* [[MOC - R Code]] · [[Full Wrangling Script]] · [[Full Analysis Script]] · [[Start Here]]
