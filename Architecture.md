# Architecture

## Layered design

```mermaid
flowchart TD
    WS[Excel worksheet formulas]
    VBA[VBA analytical models]

    NF[M_STATS_PROBDIST_NORMALFAMILY]
    TF[M_STATS_PROBDIST_TFAMILY]
    CN[M_STATS_PROBDIST_CONTINUOUS]
    DS[M_STATS_PROBDIST_DISCRETE]

    SF[M_STATS_PROBDIST_SPECIALFUNCS]
    CORE[M_STATS_PROBDIST_CORE]
    TEST[M_STATS_PROBDIST_TEST]
    BENCH[benchmark pipeline]
    CI[Excel/VBA CI]

    WS --> NF
    WS --> TF
    WS --> CN
    WS --> DS
    VBA --> NF
    VBA --> TF
    VBA --> CN
    VBA --> DS

    NF --> CORE
    TF --> SF
    TF --> CORE
    CN --> SF
    CN --> CORE
    DS --> SF
    DS --> CORE
    SF --> CORE

    TEST --> CORE
    TEST --> SF
    TEST --> NF
    TEST --> TF
    TEST --> CN
    TEST --> DS

    CI --> TEST
    BENCH --> NF
    BENCH --> TF
    BENCH --> CN
    BENCH --> SF
```

## Layer responsibilities

### Core numerical infrastructure

[`M_STATS_PROBDIST_CORE.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_CORE.bas) owns constants, finiteness predicates, guarded arithmetic, stable elementary functions, the raw inverse-Normal seed, and diagnostics. `Option Private Module` hides this project-scoped layer from worksheet users.

### Reusable special functions

[`M_STATS_PROBDIST_SPECIALFUNCS.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_SPECIALFUNCS.bas) owns log-gamma, log-beta, stable gamma differences, Stirling error, log-combinations, incomplete-beta/gamma kernels, and their safeguarded inverses.

### Distribution modules

The four worksheet-facing modules own parameterization, validation, support edges, reconstruction, direct tails, and `CVErr` mapping:

- `M_STATS_PROBDIST_NORMALFAMILY`
- `M_STATS_PROBDIST_TFAMILY`
- `M_STATS_PROBDIST_CONTINUOUS`
- `M_STATS_PROBDIST_DISCRETE`

### Regression harness

`M_STATS_PROBDIST_TEST` owns assertions, suite orchestration, historical regression cases, and the final pass/fail verdict.

### External assurance

`benchmark/` is not part of the runtime library. It provides reproducible reference generation, Excel export macros, error computation, accuracy contracts, holdouts, seam studies, and measured operating envelopes.

## Boundary rules

- Distribution modules may depend on Core and Special Functions.
- Special Functions may depend on Core.
- Core must not depend on a distribution.
- Tests and benchmark exporters may call production surfaces, but production modules must not depend on them.
- Predictable failure is explicit; iterative kernels never return an unconverged partial result as though it were valid.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
