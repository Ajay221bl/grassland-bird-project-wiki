---
title: "MOC - Advanced Methods"
type: moc
tags:
  - moc
description: "Occupancy, Bayesian, GAM and other next steps."
---

What the Discussion names as next steps. Each one fixes a specific known weakness.

## Detection
- [[Occupancy Model]]: Separates the probability a species is present (ψ) from the probability it is detected (p).
- [[Occupancy Probability (psi)]]: The probability that a site is occupied by a species.
- [[Detection History]]: The sequence of detections (1) and non-detections (0) across visits.
- [[Multi-Species Occupancy Model]]: An occupancy model fitted to all species together.
- [[Abundance]]: How many individuals of a species are present.
- [[N-Mixture Model]]: Estimates abundance from repeated counts while accounting for detection (Royle 2004).

## Bayesian
- [[Bayesian Statistics]]: Parameters get probability distributions: prior × likelihood gives the posterior.
- [[Bayes' Theorem]]: posterior ∝ likelihood × prior.
- [[Prior]]: What is plausible about a parameter before seeing the data.
- [[Posterior]]: What is plausible about a parameter after combining prior and data.
- [[MCMC]]: An algorithm that draws thousands of samples from the posterior.
- [[Credible Interval]]: A Bayesian interval: 95% posterior probability that the parameter lies inside.

## Curves and space
- [[Generalized Additive Model]]: A GLM whose effects can be smooth curves, f(x), with penalized wiggliness.
- [[Smooth Term]]: A flexible curve f(x) estimated from the data with a penalty against wiggles.
- [[Hierarchical GAM]]: A GAM whose smooths can differ among groups, e.g. a shared habitat curve plus property deviations (Pedersen et al. 2019).

## Other count distributions
- [[Conway-Maxwell-Poisson Distribution]]: Another count distribution allowing under- or overdispersion; available in glmmTMB.

## Insight
- [[Every weakness points to its next method]]: Limitations mapped to the advanced methods that fix them.

## Related maps
[[MOC - Model Checking]] · [[MOC - Presentation Q&A]] · [[Start Here]] · [[Learning Path]]
