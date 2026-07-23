# Testing and Regression Harness

The authoritative regression module is:

```text
tests/M_STATS_PROBDIST_TEST.bas
```

## Public entry points

```vba
Test_STATS_PROBDIST_RunAll
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
Test_STATS_PROBDIST_RunDiscrete
```

## Suite order

`RunAll` executes in dependency order:

1. Core and reusable special functions
2. Normal and Lognormal
3. Student t, Chi-square, and F
4. Gamma, Beta, Exponential, Weibull, continuous Uniform
5. Binomial, Poisson, Geometric, Negative Binomial, Hypergeometric, Discrete Uniform

## Current snapshot

- Assertions: **743**
- Discrete test procedures: **25**
- Discrete Uniform public functions covered: **8**
- Shared consolidated counters: one authoritative result

These counts are a snapshot, not a compatibility promise.

## What is tested

- known values;
- exact constants;
- support edges;
- density and mass identities;
- CDF/SF complements;
- direct-tail behavior;
- inverse-CDF minimality;
- inverse round-trips;
- cross-family identities;
- moment formulas;
- extreme parameters;
- full finite-range Uniform cases;
- valid underflow;
- guarded overflow;
- `#NUM!` versus `#VALUE!`;
- `Status` clearing and population;
- named historical regressions.

## Assertion policy

- exact equality for intentionally exact binary results;
- absolute tolerance for order-one values and support boundaries;
- relative tolerance for tails and values across many orders of magnitude;
- explicit worksheet-error-code assertions;
- no weakening of tolerances merely to make a failing implementation pass.

## Running the complete suite

```vba
Test_STATS_PROBDIST_RunAll
```

Expected final line:

```text
RESULT: ALL TESTS PASSED
```

Passing assertions are silent. Failures print detailed lines and contribute to the consolidated summary.

## Adding a distribution test

A new distribution should add:

1. known-value PMF/PDF cases;
2. CDF and survival values;
3. complement identities;
4. inverse minimality or round-trip tests;
5. support-edge behavior;
6. moments;
7. invalid-domain checks;
8. exact error-code checks;
9. `Status` behavior;
10. historical regressions for any corrected defect.

The suite driver must call every new test procedure. An unregistered private test is dead code.

## Test tier versus accuracy tier

The VBA suite is a deterministic regression and public-contract harness. It does not replace the high-precision benchmark.

- VBA tests answer: did current behavior regress?
- Accuracy contracts answer: how close are committed observations to independent references?
- Excel CI answers: does the current source compile and pass in desktop Excel?

---

[Home](Home) · [Previous: Error Handling](Error-Handling-and-Diagnostics) · [Next: Excel VBA CI](Excel-VBA-CI)
