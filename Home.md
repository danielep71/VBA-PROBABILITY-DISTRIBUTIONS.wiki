# VBA Probability Distributions

A production-oriented, univariate probability library implemented entirely in Excel VBA.

The project provides native continuous and discrete probability functions, shared special-function kernels, direct survival APIs, safeguarded inverse solvers, explicit worksheet-error contracts, a consolidated regression harness, Excel-driven CI, and a committed external accuracy framework.

## Current scope

| Family | Implemented distributions |
|---|---|
| Normal family | Standard Normal, Normal, Lognormal |
| Test-statistic family | Student t, Chi-square, F |
| Other continuous | Gamma, Beta, Exponential, Weibull, continuous Uniform |
| Discrete | Binomial, Poisson, Geometric, Negative Binomial, Hypergeometric, Discrete Uniform |

The current source exposes **112 worksheet-callable functions** across six production modules.

## Design priorities

1. **Direct tails** — small right-tail probabilities are evaluated directly.
2. **Explicit contracts** — invalid domains, unsupported magnitudes, overflow, and non-convergence are classified deliberately.
3. **Reusable kernels** — beta, gamma, combinatorial, and elementary numerics are implemented once.
4. **Auditability** — algorithms, parameterization, failure behavior, and limitations are visible.
5. **Evidence-led development** — regression tests and independent accuracy contracts accompany the numerical implementation.
6. **Simple deployment** — no add-in, DLL, COM component, or external runtime is required.

## Current assurance snapshot

- Consolidated VBA regression harness: **743 assertions**
- Discrete test procedures: **25**
- Active external accuracy contracts: **116**
- Current generated benchmark verdict: **all active contracts PASS**
- Discrete Uniform: covered by VBA regression tests; external accuracy-grid coverage remains planned

The hosted accuracy workflow checks committed benchmark observations. A numerical source change requires a fresh Excel observation export before the benchmark evidence can be considered bound to that change.

## Start here

- [Getting Started](Getting-Started)
- [API Reference](API-Reference)
- [Architecture](Architecture)
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [Testing and Regression Harness](Testing-and-Regression-Harness)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)

## Distribution documentation

- [Normal and Lognormal Family](Normal-and-Lognormal-Family)
- [Student t, Chi-square, and F Family](StudentT-ChiSquare-and-F-Family)
- [Continuous Distributions](Continuous-Distributions)
- [Discrete Distributions](Discrete-Distributions)

## Engineering documentation

- [Module Reference](Module-Reference)
- [Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)
- [Error Handling and Diagnostics](Error-Handling-and-Diagnostics)
- [Excel VBA CI](Excel-VBA-CI)
- [Repository Structure](Repository-Structure)
- [Troubleshooting](Troubleshooting)

## Scope boundary

This repository is intentionally restricted to univariate probability distributions and scalar numerical infrastructure.

Matrices, vectors, decompositions, solvers, eigenvalue routines, and multivariate distributions are reserved for a separate future project using the `K_MAT_*` namespace. The probability repository will remain independently deployable and will not require that project.

Directional future work inside this repository includes random variates and array/range wrappers, implemented as separate layers rather than mixed into the deterministic scalar distribution modules.

---

[Home](Home) · [Next: Getting Started](Getting-Started)
