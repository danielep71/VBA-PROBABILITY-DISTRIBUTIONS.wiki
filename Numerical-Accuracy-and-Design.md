# Numerical Accuracy and Design

## Design objective

The library targets reliable IEEE-754 Double results within **explicitly documented and tested numerical domains**. It does not claim arbitrary precision or universal error bounds.

## Stability patterns

| Numerical risk | Treatment |
|---|---|
| Small `Log(1+x)` increments | compensated `PROB_Log1p` |
| Small `Exp(x)-1` differences | compensated `PROB_Expm1` |
| Tiny right tails | direct survival functions |
| Tiny exceedance inputs | direct inverse-survival functions where implemented |
| Large central Binomial/Poisson masses | Loader deviance and Stirling-error arrangements |
| Large Gamma-function normalization | log-gamma and stable difference paths |
| Unbalanced Beta shapes | stable log-gamma-difference branch selected by a validated seam |
| Inverse special functions | safeguarded Newton with bisection fallback |
| Extreme F ratios | log-ratio logistic pair and log-domain reconstruction |
| Full-range Uniform bounds | scaled coordinates and convex combinations |
| Predictable overflow | guarded Try-contract and `#NUM!` |
| Valid exponential underflow | zero |

## Accuracy is regime-aware

A single tolerance is inappropriate for every probability computation. The benchmark framework distinguishes:

- central output error;
- relative small-tail error;
- quantile error;
- inverse probability residual;
- absolute log-space error;
- exact support/error behavior.

## Current measured limitation and mitigation

The incomplete-beta path used by the F CDF, survival, and inverse loses contract-level accuracy for sufficiently large degrees of freedom even when the local continued-fraction convergence check passes. Dedicated envelope studies locate the operational boundary. The production surface now rejects either degree of freedom above `100,000` for those three functions. The limitation is recorded as mitigated in [`benchmark/numerical_limitations.csv`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/numerical_limitations.csv).

## Provenance

The implementation integrates established public numerical methods—Hart/West, Acklam, Lanczos, modified Lentz, Wilson–Hilferty, Carter/AS 109, Loader, Kahan-style compensation—into a consistent VBA architecture. Consult source headers and committed benchmark studies for the method used by each routine.

## Interpreting claims

An accuracy statement is meaningful only together with:

1. the exact function;
2. the input regime;
3. the error metric;
4. the reference precision and data set;
5. the contract threshold;
6. the source commit or release.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
