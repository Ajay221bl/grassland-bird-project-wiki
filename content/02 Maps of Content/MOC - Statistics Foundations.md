---
title: "MOC - Statistics Foundations"
type: moc
tags:
  - moc
description: "From an average to likelihood: the statistics underneath everything else."
---

Statistics from zero. Each note builds on the one before. If a later note confuses you, the missing piece is almost always here.

## What a model is
- [[Statistical Model]]: A description of how data come about: an expected pattern plus random scatter.
- [[Deterministic Part]]: The part of a model that says what you expect to see under given conditions.
- [[Stochastic Part]]: The part of a model that says how real observations scatter around the expected value.
- [[Parameter]]: An unknown number in a model that is estimated from the data.
- [[Estimate]]: The value of a parameter calculated from your data.
- [[Sample and Population]]: The data you have versus the bigger world you want to learn about.

## Describing numbers
- [[Mean]]: Add up the values and divide by how many there are.
- [[Variance]]: A measure of how spread out values are: the average squared distance from the mean.
- [[Standard Deviation]]: The square root of the variance: the typical distance from the average, in the original units.
- [[Skewness]]: A lopsided distribution with a long tail on one side.
- [[Correlation]]: A number from −1 to 1 that says how strongly two things move together.
- [[Spearman's Rank Correlation]]: A correlation calculated on ranks, so a few extreme values don't dominate.

## Probability and counts
- [[Probability]]: A number from 0 to 1 that says how likely something is.
- [[Random Variable]]: A quantity whose value is not known until you measure it.
- [[Probability Distribution]]: A rule that says how likely each possible value is.
- [[Continuous and Discrete]]: Continuous values can be any number; discrete values come in steps, like counts.
- [[Normal Distribution]]: The symmetric bell-shaped curve, described by an average and an SD.
- [[Count Data]]: Data that are whole numbers from zero up, like the number of species.
- [[Poisson Distribution]]: The standard distribution for counts; one number, λ, is both its average and its variance.
- [[Lambda (Expected Count)]]: The Poisson's one number: the expected (average) count.
- [[Factorial]]: k! means 1 × 2 × ... × k.
- [[Exponential and e]]: e is about 2.718; exp(x) means e to the power x, which is always positive and turns adding into multiplying.
- [[Logarithm]]: The opposite of exp: it turns multiplying into adding.

## Spread that breaks the rules
- [[Dispersion Ratio]]: The actual spread divided by the spread the model expects; 1 means a perfect Poisson.
- [[Overdispersion]]: Counts that are more spread out than a Poisson model expects.
- [[Underdispersion]]: Counts that are less spread out than a Poisson model expects.
- [[Negative Binomial Distribution]]: A count distribution with extra spread, used when counts are more variable than Poisson.

## Lines and fitting
- [[Linear Model]]: Fitting a straight line: y = starting value + slope × x + random error.
- [[Intercept]]: The model's starting value: the prediction when all predictors are zero.
- [[Slope]]: How much the prediction changes for each one-unit increase in a predictor.
- [[Residual]]: The difference between what was observed and what the model expected.
- [[Least Squares]]: Picking the line that makes the squared leftovers as small as possible.
- [[Response Variable]]: The thing a model tries to explain or predict.
- [[Covariate]]: A variable used to explain the response.
- [[Likelihood]]: How probable the observed data are, if certain parameter values were true.
- [[Log-Likelihood]]: The log of the likelihood; higher (closer to zero) means a better fit.
- [[Maximum Likelihood]]: Choosing the parameter values that make the observed data most likely.

## Uncertainty
- [[Standard Error]]: How much an estimate would change from one sample to another.
- [[z-value]]: The estimate divided by its standard error.
- [[p-value]]: z
- [[Confidence Interval]]: A range of values that are reasonably consistent with the data.
- [[Wald Interval]]: A confidence interval calculated as estimate ± 1.96 standard errors.

## Related maps
[[MOC - GLMs and Mixed Models]] · [[MOC - Model Selection]] · [[Start Here]] · [[Learning Path]]
