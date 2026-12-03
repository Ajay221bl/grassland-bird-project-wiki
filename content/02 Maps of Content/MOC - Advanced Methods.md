---
title: "MOC - Advanced Methods"
type: moc
tags:
  - moc
description: "Occupancy, Bayesian, GAM and other next steps."
---

What the Discussion names as next steps. Each one fixes a specific known weakness.

## Detection
- [[Occupancy Model]]: A model that separates the chance a species is present from the chance it is detected.
- [[Occupancy Probability (psi)]]: The chance that a species really is present at a site.
- [[Detection History]]: The pattern of found (1) and not found (0) across visits.
- [[Multi-Species Occupancy Model]]: An occupancy model for all species at once.
- [[Abundance]]: How many individual birds of a species are present.
- [[N-Mixture Model]]: A model that estimates how many animals are present from repeated counts, allowing for missed ones (Royle 2004).

## Bayesian
- [[Bayesian Statistics]]: An approach where every unknown gets a probability distribution: prior belief updated by the data.
- [[Bayes' Theorem]]: Updated belief is proportional to (how well it predicted the data) × (prior belief).
- [[Prior]]: What seems plausible about a number before seeing the data.
- [[Posterior]]: What seems plausible about a number after combining the prior and the data.
- [[MCMC]]: A method that draws thousands of samples from the posterior.
- [[Credible Interval]]: A Bayesian range with a 95% probability of containing the true value.

## Curves and space
- [[Generalized Additive Model]]: A GLM whose effects can be smooth curves instead of straight lines.
- [[Smooth Term]]: A flexible curve estimated from the data, kept from wiggling too much.
- [[Hierarchical GAM]]: A GAM where the curves can differ between groups, like a shared habitat curve plus property differences (Pedersen et al. 2019).

## Other count distributions
- [[Conway-Maxwell-Poisson Distribution]]: Another count distribution whose spread can be tighter or looser than Poisson.

## Insight
- [[Every weakness points to its next method]]: Each limitation of the project, and the more advanced method that would fix it.

## Related maps
[[MOC - Model Checking]] · [[MOC - Presentation Q&A]] · [[Start Here]] · [[Learning Path]]
