---
title: "MOC - Statistics Foundations"
type: moc
tags:
  - moc
description: "From an average to likelihood: the statistics underneath everything else."
---

Statistics from zero. Each note builds on the one before. If a later note confuses you, the missing piece is almost always here.

## What a model is
- [[Statistical Model]]: A description of how data are produced: an expected part plus random scatter.
- [[Deterministic Part]]: The part of a model that says what you expect to see given the conditions.
- [[Stochastic Part]]: The part of a model that says how observations scatter around the expectation.
- [[Parameter]]: An unknown number in a model, estimated from data.
- [[Estimate]]: The value of a parameter calculated from one data set.
- [[Sample and Population]]: The data you have versus the larger world you want to learn about.

## Describing numbers
- [[Mean]]: The sum of values divided by how many there are.
- [[Variance]]: The average squared distance from the mean, a measure of spread.
- [[Standard Deviation]]: The square root of the variance: spread in the original units.
- [[Skewness]]: Asymmetry in a distribution: a long tail on one side.
- [[Correlation]]: A standardized covariance from −1 to 1 measuring how strongly two variables move together.
- [[Spearman's Rank Correlation]]: Correlation computed on ranks, robust to skew and outliers.

## Probability and counts
- [[Probability]]: A number from 0 to 1 describing how likely something is.
- [[Random Variable]]: A quantity whose value is unknown until observed.
- [[Probability Distribution]]: A rule saying how likely each possible value of a random variable is.
- [[Continuous and Discrete]]: Continuous values can be any number; discrete values come in steps, like counts.
- [[Normal Distribution]]: The symmetric bell curve, described by a mean and an SD.
- [[Count Data]]: Data that are whole numbers from zero up.
- [[Poisson Distribution]]: The basic count distribution; one parameter λ is both its mean and its variance.
- [[Lambda (Expected Count)]]: The Poisson parameter: the expected count, equal to the mean and the variance.
- [[Factorial]]: k! = 1 × 2 × ... × k; the number of ways to order k things.
- [[Exponential and e]]: e ≈ 2.718; exp(x) = eˣ is always positive and turns adding into multiplying.
- [[Logarithm]]: The inverse of exp: log(eˣ) = x; turns multiplying into adding.

## Spread that breaks the rules
- [[Dispersion Ratio]]: Observed spread divided by the spread the model expects; 1 for a perfect Poisson.
- [[Overdispersion]]: More spread than a Poisson expects.
- [[Underdispersion]]: Less spread than a Poisson expects.
- [[Negative Binomial Distribution]]: A count distribution with an extra parameter allowing more spread than Poisson.

## Lines and fitting
- [[Linear Model]]: y = β0 + β1x + ε, with normal, constant-variance residuals.
- [[Intercept]]: The expected value of the linear predictor when all predictors are 0.
- [[Slope]]: How much the response changes per one-unit increase in a predictor.
- [[Residual]]: The difference between an observation and the model's expectation.
- [[Least Squares]]: Choosing the line that minimizes the sum of squared residuals.
- [[Response Variable]]: The variable a model tries to explain.
- [[Covariate]]: A variable used to explain the response.
- [[Likelihood]]: The probability of the observed data under particular parameter values.
- [[Log-Likelihood]]: The logarithm of the likelihood; higher (less negative) is better.
- [[Maximum Likelihood]]: Choosing parameter values that make the observed data most probable.

## Uncertainty
- [[Standard Error]]: How much an estimate would vary from sample to sample.
- [[z-value]]: Estimate divided by its standard error.
- [[p-value]]: z
- [[Confidence Interval]]: A range of values reasonably consistent with the data.
- [[Wald Interval]]: A confidence interval built as estimate ± 1.96 SE.

## Related maps
[[MOC - GLMs and Mixed Models]] · [[MOC - Model Selection]] · [[Start Here]] · [[Learning Path]]
