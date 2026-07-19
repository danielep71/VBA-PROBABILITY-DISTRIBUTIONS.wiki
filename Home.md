# VBA Probability Distributions Wiki

Welcome to the technical documentation for **VBA Probability Distributions**, a transparent, tail-aware numerical probability library implemented in pure Excel VBA.

> **Current documentation baseline:** repository `main` at [`e77d0a75f676439514c8ca5089b46160d144d6b3`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/commit/e77d0a75f676439514c8ca5089b46160d144d6b3).

## What the library provides

- continuous and discrete probability distributions;
- direct survival functions for numerically small upper tails;
- direct inverse-survival functions for the Normal and Lognormal families;
- shared incomplete-beta and incomplete-gamma kernels;
- stable `Log1p`, `Expm1`, log-gamma, log-beta, Stirling-error, and combinatorial primitives;
- guarded arithmetic and explicit worksheet-error contracts;
- a consolidated VBA regression harness;
- a self-hosted Windows/Excel GitHub Actions workflow;
- reproducible Python/mpmath accuracy contracts and dedicated numerical studies.

## Distribution families

| Family | Distributions |
|---|---|
| Normal family | Standard Normal, Normal, Lognormal |
| Test-statistic family | Student t, Chi-square, F |
| Other continuous | Gamma, Beta, Exponential, Weibull, continuous Uniform |
| Discrete | Binomial, Poisson, Geometric |

## Start here

| Page | Use it for |
|---|---|
| [Getting Started](Getting-Started) | Import order, compilation, first formulas, and VBA calls |
| [Architecture](Architecture) | Layering, dependencies, and design boundaries |
| [Module Reference](Module-Reference) | Responsibilities of every production and test module |
| [API Reference](API-Reference) | Complete worksheet-facing function catalogue |
| [Numerical Accuracy and Design](Numerical-Accuracy-and-Design) | Stability choices, supported domains, and provenance |
| [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts) | Reproducible external evidence and dedicated studies |
| [Testing and Regression Harness](Testing-and-Regression-Harness) | Manual and automated regression execution |
| [Excel VBA CI](Excel-VBA-CI) | Self-hosted Windows/Excel workflow and security model |
| [Repository Structure](Repository-Structure) | Exact current repository inventory |

## Important boundaries

The project is **production-oriented**, but it is not an independently certified numerical package. Accuracy claims apply only to the documented function, input regime, metric, test grid, and commit. Record the release tag or commit SHA in any governed or reproducible use.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
