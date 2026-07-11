# 🧠 Special Functions and Numerical Kernels

<p align="center">
  <b>Conceptual guide to the reusable beta, gamma, logarithmic and inverse kernels</b>
</p>

<p align="center">
  <img alt="Log Gamma" src="https://img.shields.io/badge/Log_Gamma-Lanczos-217346">
  <img alt="Incomplete Beta" src="https://img.shields.io/badge/Incomplete_Beta-Lentz-00A3E0">
  <img alt="Incomplete Gamma" src="https://img.shields.io/badge/Incomplete_Gamma-Series_%2B_CF-orange">
  <img alt="Inverse solvers" src="https://img.shields.io/badge/Inverse_Solvers-Safeguarded-brightgreen">
</p>

---
> [!IMPORTANT]
> The complete routine map and measured accuracy notes are in [`M_STATS_PROBDIST_SPECIALFUNCS`](Module-M_STATS_PROBDIST_SPECIALFUNCS).

## Module

```text
M_STATS_PROBDIST_SPECIALFUNCS
```

The module is project-scoped through:

```vba
Option Private Module
```

Its routines are reusable numerical infrastructure, not worksheet UDFs.

## Why special functions are central

Many probability distributions reduce to two regularized objects:

```text
Incomplete beta:  Iₓ(a,b)
Incomplete gamma: P(a,x), Q(a,x)
```

Examples:

| Distribution | Core special function |
|---|---|
| Student t | Incomplete beta |
| F | Incomplete beta |
| Beta | Incomplete beta |
| Chi-square | Incomplete gamma |
| Gamma | Incomplete gamma |
| Poisson, future | Incomplete gamma |
| Binomial, future | Incomplete beta |

Implementing and testing these kernels once prevents separate distribution modules from drifting numerically.

## Logarithmic functions

### `PROB_LogGamma`

Uses a Lanczos approximation with reflection for arguments below `0.5`.

### `PROB_LogGammaHalfDiff`

Computes:

```text
Log(Gamma(z + 1/2)) - Log(Gamma(z))
```

A direct subtraction loses accuracy for large `z` because two very large, nearly equal values are subtracted. The function switches to an asymptotic expansion for sufficiently large arguments.

### `PROB_LogBeta`

Computes:

```text
LogBeta(a,b) = LogGamma(a) + LogGamma(b) - LogGamma(a+b)
```

with stability treatment for unbalanced arguments.

### `PROB_StirlingError` and `PROB_LogChoose`

Provide stable combinatorial logarithms using Loader-style Stirling-error assembly instead of subtracting huge log-gamma values naïvely.

## Incomplete beta

### Forward evaluation

`PROB_TryBetaRegularized` receives both:

```text
X
Y = 1 - X
```

The caller must form each quantity without cancellation. The kernel chooses the favorable orientation and uses a modified Lentz continued fraction.

### Inverse evaluation

`PROB_TryBetaInvRegularized` uses:

- Carter / AS 109 style initial approximation for larger shape parameters;
- leading-series seeds in other regions;
- Newton refinement;
- a maintained bracket;
- bisection fallback.

It returns both the root and its complement.

## Incomplete gamma

### Forward evaluation

For the lower region, the module uses a series for `P(a,x)`.

For the upper region, it uses a continued fraction for `Q(a,x)`.

This avoids deriving a tiny tail by subtracting from one.

### Inverse evaluation

`PROB_TryGammaInvP` uses:

- a Wilson–Hilferty style seed;
- Newton refinement;
- bracketing;
- bisection fallback.

It accepts both the target probability and its complement to preserve tail orientation.

## Iteration policy

Key budgets:

```text
Incomplete beta/gamma iterations: 100000
Safeguarded inverse iterations:      200
```

These are intentionally generous. Typical moderate-parameter cases converge much sooner.

## Failure contract

Every iterative routine returns `Boolean`.

```text
True  → Result is converged and valid
False → Result is unknown; inspect FailMsg
```

A partial continued fraction or series is never returned as though it were a converged probability.

## Preconditions

These kernels generally trust their callers. Public distribution wrappers are responsible for domain validation and worksheet error mapping.
