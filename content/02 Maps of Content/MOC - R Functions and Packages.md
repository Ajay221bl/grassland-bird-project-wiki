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
- [[librarian and shelf()]]: Installs (if needed) and loads packages in one call.
- [[source()]]: Run another R script from this one.
- [[dir.create()]]: Create a folder if it does not exist.
- [[Random Seed]]: Fixes R's random number generator so simulations repeat exactly.
- [[Session Info]]: A record of the R and package versions used.
- [[Reproducibility]]: Anyone can rerun the analysis and get the same numbers.

## Reading and reshaping (tidyverse)
- [[read_csv() and write_csv()]]: Read a CSV into a tibble; save a tibble as CSV. read_csv trims spaces at ends by default.
- [[mutate()]]: Add new columns or change existing ones.
- [[filter()]]: Keep the rows that meet a condition.
- [[select() and rename()]]: Keep, order or rename columns.
- [[group_by() and summarize()]]: Collapse each group of rows into one summary row.
- [[n(), n_distinct() and first()]]: Number of rows; number of different values; first value in the group.
- [[left_join()]]: Add matching columns from a second table, keeping every row of the first.
- [[semi_join()]]: Keep rows of the first table that have a match in the second, adding no columns.
- [[distinct()]]: Keep only the first row for each unique combination of named columns.
- [[arrange()]]: Sort rows.
- [[across()]]: Apply the same function to several columns.
- [[replace_na() and coalesce()]]: Replace missing values.
- [[str_trim() and str_extract()]]: Trim spaces from text; pull out the part of text matching a pattern.
- [[bind_rows()]]: Stack tables on top of each other.
- [[pivot_longer()]]: Turn several columns into rows (wide to long).
- [[recode()]]: Rename values.
- [[rownames_to_column()]]: Turn row names into an ordinary column.
- [[tibble()]]: Make a new table.
- [[as.Date()]]: Convert date text into a real date.
- [[scale()]]: Subtract the mean and divide by the SD.
- [[table()]]: Count how often each value occurs.

## Modeling
- [[lme4 and glmer()]]: The lme4 package (Bates et al. 2015) and its function for fitting GLMMs.
- [[glmerControl()]]: Settings for glmer, such as the optimizer.
- [[isSingular()]]: TRUE if a fitted model's variance sits at a boundary.
- [[VarCorr()]]: Extracts random-effect variances from a fitted model.
- [[ranef()]]: Extracts each group's predicted random effect.
- [[summary() and coefficients]]: summary() prints estimates, SEs, z and p; vcov() gives the coefficient covariance matrix.
- [[model.sel()]]: MuMIn function that builds a model-selection table ranked by AICc.
- [[glmmTMB]]: Package (Brooks et al. 2017) used for the generalized Poisson refit.

## Checking
- [[check_overdispersion()]]: performance-package test of the dispersion ratio.
- [[DHARMa Functions]]: The DHARMa calls used: simulateResiduals, testDispersion, testSpatialAutocorrelation, plot.

## Plotting
- [[ggplot2]]: Builds plots layer by layer: data, aesthetics, geometric layers, panels.
- [[ggsave()]]: Save a ggplot to a file.
- [[png() and dev.off()]]: Open an image file, draw into it, then close and save it.

## Related maps
[[MOC - R Language Basics]] · [[MOC - R Code]] · [[Start Here]] · [[Learning Path]]
