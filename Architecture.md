# 🏗️ Architecture

<p align="center">
  <b>Layered numerical architecture with project-private kernels and worksheet-facing statistical wrappers</b>
</p>

<p align="center">
  <img alt="Layers" src="https://img.shields.io/badge/Layers-4-217346">
  <img alt="Internal visibility" src="https://img.shields.io/badge/Internal_Modules-Option_Private-6f42c1">
  <img alt="Public UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-58-00A3E0">
  <img alt="Failure model" src="https://img.shields.io/badge/Failure_Model-Try_%2B_CVErr-orange">
</p>

---
## 🧱 Module-level deep dives

See the [Module Reference](Module-Reference) for routine-level statistical and numerical implementation details.

## Design objective

The library separates:

1. elementary numerical infrastructure;
2. reusable special functions;
3. worksheet-facing distribution wrappers;
4. regression verification.

This avoids duplicated predicates, constants, convergence logic and error policies.

## Dependency graph

```mermaid
flowchart BT
    CORE[M_STATS_PROBDIST_CORE]
    SF[M_STATS_PROBDIST_SPECIALFUNCS]
    NF[M_STATS_PROBDIST_NORMALFAMILY]
    TF[M_STATS_PROBDIST_TFAMILY]
    CT[M_STATS_PROBDIST_CONTINUOUS]
    TEST[M_STATS_PROBDIST_TEST]

    SF --> CORE
    NF --> CORE
    TF --> CORE
    TF --> SF
    CT --> CORE
    CT --> SF

    TEST --> CORE
    TEST --> SF
    TEST --> NF
    TEST --> TF
    TEST --> CT
```

## Layer responsibilities

### `M_STATS_PROBDIST_CORE`

Owns:

- mathematical and numerical constants;
- true finiteness predicates;
- supported-magnitude predicates;
- probability-domain predicate;
- guarded arithmetic;
- compensated `Log1p` and `Expm1`;
- raw Acklam inverse-normal kernel;
- diagnostic status writer.

It knows nothing about a specific distribution.

### `M_STATS_PROBDIST_SPECIALFUNCS`

Owns:

- `LogGamma`;
- log-gamma half-difference;
- `LogBeta`;
- Stirling error;
- stable `LogChoose`;
- regularized incomplete beta;
- inverse regularized incomplete beta;
- regularized incomplete gamma `P` and `Q`;
- inverse regularized incomplete gamma.

It receives validated domains from callers and reports iterative failure through a Boolean Try contract and `FailMsg`.

### `M_STATS_PROBDIST_NORMALFAMILY`

Owns the worksheet API for:

- Standard Normal;
- Normal;
- Lognormal.

It also owns normal-family-specific tail kernels and the Halley refinement used by the validated inverse-normal function.

### `M_STATS_PROBDIST_TFAMILY`

Owns the worksheet API for:

- Student t;
- Chi-square;
- F.

It translates each distribution into incomplete-beta or incomplete-gamma calculations and reconstructs extreme quantiles using guarded or logarithmic arithmetic.

### `M_STATS_PROBDIST_CONTINUOUS`

Owns the worksheet API for:

- Gamma;
- Beta;
- Exponential;
- Weibull;
- continuous Uniform.

### `M_STATS_PROBDIST_TEST`

Owns:

- counters;
- assertion helpers;
- suite order;
- reference values;
- regression registry;
- final pass/fail summary.

## Public versus worksheet-visible

`Public` in VBA means project-visible, not necessarily worksheet-visible.

The core and special-function modules declare:

```vba
Option Private Module
```

Therefore their `Public PROB_*` members can be called by sibling VBA modules but are hidden from the worksheet Function Wizard.

Distribution-family modules omit `Option Private Module`; their `K_STATS_*` functions are worksheet-visible.

## Wrapper/kernel pattern

A typical function follows this sequence:

```mermaid
flowchart LR
    INPUT[Public arguments] --> VALIDATE[Validate domain]
    VALIDATE --> KERNEL[Call private/shared kernel]
    KERNEL --> MAP[Map numerical outcome]
    MAP --> VALUE[Return Double in Variant]
    MAP --> NUM[Return CVErr xlErrNum]
    MAP --> VAL[Return CVErr xlErrValue]
    MAP --> STATUS[Populate Status]
```

This keeps numerical kernels focused and public behavior consistent.

## Try contract

Guarded numerical routines follow:

```vba
If PROB_TryMultiply(A, B, Result) Then
    'Result is valid
Else
    'Predictable overflow or invalid arithmetic
End If
```

Iterative special functions additionally provide a failure message:

```vba
If Not PROB_TryGammaRegularizedP(A, X, Result, FailMsg) Then
    'No converged result is published
End If
```

The result is not treated as approximately valid after iteration-budget exhaustion.

## Tail orientation

The architecture carries complementary quantities explicitly:

- incomplete beta receives both `X` and `Y = 1 - X`;
- inverse beta returns both the root and its complement;
- inverse gamma accepts probability and complement probability;
- survival wrappers call upper-tail kernels directly.

This is a core design property, not a cosmetic optimization.
