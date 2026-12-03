---
title: "MOC - R Functions and Packages"
type: moc
tags:
  - moc
description: "Every function and package used in the scripts."
---

Grouped by job: read, reshape, model, check, plot, reproduce.

## Project setup
- [[RProject]]: A file that tells RStudio "this folder is the project".
- [[here()]]: Builds file paths starting from the project folder.
- [[librarian and shelf()]]: Installs packages if needed and loads them, in one line.
- [[source()]]: Run another R script from inside this one.
- [[dir.create()]]: Create a folder if it doesn't exist yet.
- [[Random Seed]]: Fixes R's random numbers so simulations come out the same every time.
- [[Session Info]]: A record of the R and package versions used.
- [[Reproducibility]]: Anyone can re-run the analysis and get the same numbers.

## Reading and reshaping (tidyverse)
- [[read_csv() and write_csv()]]: Read a CSV file into a table; save a table as a CSV file.
- [[mutate()]]: Add new columns or change existing ones.
- [[filter()]]: Keep only the rows that meet a condition.
- [[select() and rename()]]: Choose, reorder or rename columns.
- [[group_by() and summarize()]]: Split rows into groups and make one summary row per group.
- [[n(), n_distinct() and first()]]: Count rows; count different values; take the first value.
- [[left_join()]]: Add matching columns from a second table, keeping every row of the first.
- [[semi_join()]]: Keep rows of the first table that have a match in the second, without adding columns.
- [[distinct()]]: Keep only the first row for each unique combination of chosen columns.
- [[arrange()]]: Sort rows.
- [[across()]]: Apply the same change to several columns at once.
- [[replace_na() and coalesce()]]: Replace missing values with a chosen value.
- [[str_trim() and str_extract()]]: Remove spaces from the ends of text; pull out the part of text matching a pattern.
- [[bind_rows()]]: Stack tables on top of each other.
- [[pivot_longer()]]: Turn several columns into rows (wide to long format).
- [[recode()]]: Replace values with new labels.
- [[rownames_to_column()]]: Turn row names into a normal column.
- [[tibble()]]: Make a new table.
- [[as.Date()]]: Turn date text into a real date R can sort.
- [[scale()]]: Subtract the average and divide by the standard deviation.
- [[table()]]: Count how often each value appears.

## Modeling
- [[lme4 and glmer()]]: The lme4 package (Bates et al. 2015) and its function for fitting mixed count models.
- [[glmerControl()]]: Settings for glmer(), such as which search method to use.
- [[isSingular()]]: TRUE if a model's variance came out at an edge value such as zero.
- [[VarCorr()]]: Pulls the random-effect variances out of a fitted model.
- [[ranef()]]: Pulls out each group's estimated baseline shift.
- [[summary() and coefficients]]: summary() prints a model's estimates, standard errors, z and p; vcov() gives the uncertainty table.
- [[model.sel()]]: A MuMIn function that makes a ranking table of models by AICc.
- [[glmmTMB]]: An R package (Brooks et al. 2017) used for the generalized Poisson check.

## Checking
- [[check_overdispersion()]]: A test from the performance package of whether the spread matches Poisson.
- [[DHARMa Functions]]: The DHARMa commands used: simulate, test spread, test nearby similarity, plot.

## Plotting
- [[ggplot2]]: The tidyverse package for making plots, built up in layers.
- [[ggsave()]]: Save a ggplot graph to a file.
- [[png() and dev.off()]]: Open an image file, draw into it, then close and save it.

## Related maps
[[MOC - R Language Basics]] · [[MOC - R Code]] · [[Start Here]] · [[Learning Path]]
