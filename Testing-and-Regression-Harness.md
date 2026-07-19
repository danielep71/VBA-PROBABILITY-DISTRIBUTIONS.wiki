# Testing and Regression Harness

Source: [`tests/M_STATS_PROBDIST_TEST.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/tests/M_STATS_PROBDIST_TEST.bas)

## Public runners

```vba
Test_STATS_PROBDIST_RunAll
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
Test_STATS_PROBDIST_RunDiscrete
```

## Run order

`RunAll` executes suites in dependency order:

1. Core and reusable special functions;
2. Normal and Lognormal;
3. Student t, Chi-square, and F;
4. Gamma, Beta, Exponential, Weibull, and Uniform;
5. Binomial, Poisson, and Geometric.

## Coverage

The harness checks:

- independent known values;
- constants and support edges;
- symmetry and complement identities;
- direct survival tails;
- inverse round-trips and minimality for discrete quantiles;
- moment formulas;
- extreme parameters;
- valid underflow and guarded overflow;
- exact `#NUM!` versus `#VALUE!` classification;
- diagnostic-status behavior;
- named historical regressions.

## Final contract

A clean run ends with:

```text
RESULT: ALL TESTS PASSED
```

A green deterministic regression result is necessary but not sufficient for an accuracy claim. Numerical changes should also be compared against the external benchmark framework and an independent high-precision implementation.

## Release checklist

```text
[ ] Import current production modules
[ ] Debug → Compile VBAProject
[ ] Run Test_STATS_PROBDIST_RunAll
[ ] Confirm RESULT: ALL TESTS PASSED
[ ] Run or update affected external benchmark grids
[ ] Review accuracy_summary.md and numerical_limitations.csv
[ ] Re-export changed .bas modules
[ ] Review textual diffs
[ ] Update README and Wiki pages
[ ] Record release tag or commit SHA
```


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
