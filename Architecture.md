# Architecture

The library uses a strict one-way dependency model. Numerical primitives and special functions are separated from worksheet-facing distribution modules, and the regression harness sits above the complete production stack.

```mermaid
flowchart TD
    WS[Worksheet formulas]
    VBA[VBA models]

    NF[M_STATS_PROBDIST_NORMALFAMILY]
    TF[M_STATS_PROBDIST_TFAMILY]
    CT[M_STATS_PROBDIST_CONTINUOUS]
    DS[M_STATS_PROBDIST_DISCRETE]

    SF[M_STATS_PROBDIST_SPECIALFUNCS]
    CORE[M_STATS_PROBDIST_CORE]
    TEST[M_STATS_PROBDIST_TEST]

    EXCELCI[Excel regression workflow]
    GRID[Committed benchmark observations]
    ACC[Hosted accuracy gate]

    WS --> NF
    WS --> TF
    WS --> CT
    WS --> DS

    VBA --> NF
    VBA --> TF
    VBA --> CT
    VBA --> DS

    NF --> CORE
    TF --> SF
    TF --> CORE
    CT --> SF
    CT --> CORE
    DS --> SF
    DS --> CORE
    SF --> CORE

    TEST --> CORE
    TEST --> SF
    TEST --> NF
    TEST --> TF
    TEST --> CT
    TEST --> DS

    EXCELCI --> TEST
    ACC --> GRID
```

## Layer 1 — Core numerical infrastructure

`M_STATS_PROBDIST_CORE` owns:

- mathematical and floating-point constants;
- finiteness and supported-magnitude predicates;
- guarded addition, multiplication, division, standardization, and affine reconstruction;
- `PROB_Log1p` and `PROB_Expm1`;
- the raw inverse-normal seed;
- diagnostic status writing.

It contains no distribution-specific policy.

## Layer 2 — Special functions

`M_STATS_PROBDIST_SPECIALFUNCS` owns:

- log-gamma and stable log-gamma differences;
- log-beta;
- Stirling error and log-combination;
- regularized incomplete beta and inverse beta;
- regularized incomplete gamma `P` and `Q`;
- inverse regularized incomplete gamma;
- series and continued-fraction evaluators.

Every iterative kernel returns an explicit success/failure result. A partial sum is never returned as a converged answer.

## Layer 3 — Distribution families

The worksheet-facing modules own parameterization, support behavior, validation, public error mapping, and the `K_STATS_*` API:

- `M_STATS_PROBDIST_NORMALFAMILY`
- `M_STATS_PROBDIST_TFAMILY`
- `M_STATS_PROBDIST_CONTINUOUS`
- `M_STATS_PROBDIST_DISCRETE`

Public wrappers call validated private scalar kernels. Distribution formulas are not duplicated in array or test code.

## Layer 4 — Regression harness

`M_STATS_PROBDIST_TEST` owns:

- shared counters;
- assertion helpers;
- suite orchestration;
- known-value tests;
- complement and round-trip identities;
- edge and error-contract checks;
- the final green-or-red verdict.

## Layer 5 — Assurance automation

Two distinct workflows exist:

1. **Excel regression CI** executes the current VBA source on a self-hosted Windows/Excel runner.
2. **Hosted accuracy gate** evaluates the committed observation grid against machine-readable contracts using Python.

The workflows answer different questions. A green Excel regression result confirms current-source behavior. A green hosted accuracy gate confirms that the committed evidence still meets its contracts.

## Visibility model

`M_STATS_PROBDIST_CORE` and `M_STATS_PROBDIST_SPECIALFUNCS` use:

```vba
Option Private Module
```

Their `PROB_*` symbols are available to sibling VBA modules but hidden from worksheet users.

## Dependency rules

- Core must not depend on any distribution module.
- Special functions may depend on Core.
- Distribution modules may depend on Core and Special Functions.
- Distribution modules must not depend on each other unless a reviewed architectural need is established.
- Tests may depend on every production module.
- CI and benchmark tooling must not become production dependencies.

## Planned extension layers

Future random generation should use:

```text
M_STATS_RNG_CORE
M_STATS_PROBDIST_RANDOM
```

Future range and spill-array wrappers should use:

```text
M_STATS_PROBDIST_ARRAY
```

These layers should call the existing scalar kernels and must not duplicate formulas.

## Explicitly separate project

Matrix algebra, decompositions, solvers, eigenvalue methods, and multivariate distributions belong in a separate `K_MAT_*` project. This repository will remain a standalone univariate probability library.

---

[Home](Home) · [Previous: Getting Started](Getting-Started) · [Next: Module Reference](Module-Reference)
