# Module Reference

## Production modules

| Module | Responsibility | Worksheet UDFs |
|---|---|---:|
| `M_STATS_PROBDIST_CORE` | Shared constants, predicates, guarded arithmetic, stable elementary functions, inverse-normal seed, diagnostics | Internal |
| `M_STATS_PROBDIST_SPECIALFUNCS` | Gamma/beta/combinatorial special functions and inverses | Internal |
| `M_STATS_PROBDIST_NORMALFAMILY` | Standard Normal, Normal, Lognormal | 23 |
| `M_STATS_PROBDIST_TFAMILY` | Student t, Chi-square, F | 12 |
| `M_STATS_PROBDIST_CONTINUOUS` | Gamma, Beta, Exponential, Weibull, continuous Uniform | 29 |
| `M_STATS_PROBDIST_DISCRETE` | Binomial, Poisson, Geometric, Negative Binomial, Hypergeometric, Discrete Uniform | 48 |

Total current worksheet-callable surface: **112 functions**.

## `M_STATS_PROBDIST_CORE`

Project-scoped responsibilities:

- `PROB_PI`, `PROB_TWO_PI`, logarithmic constants, machine epsilon, exponent bounds;
- true IEEE-754 finiteness checks;
- project-supported magnitude predicates;
- guarded arithmetic;
- `PROB_Log1p`;
- `PROB_Expm1`;
- `PROB_NormalInvCDFRaw`;
- `PROB_SetStatus`.

This module must remain distribution-independent.

## `M_STATS_PROBDIST_SPECIALFUNCS`

Project-scoped responsibilities:

- `PROB_LogGamma`;
- `PROB_LogGammaDelta`;
- `PROB_LogGammaHalfDiff`;
- `PROB_LogBeta`;
- `PROB_StirlingError`;
- `PROB_LogChoose`;
- regularized incomplete beta and inverse;
- regularized incomplete gamma `P` and `Q`;
- inverse incomplete gamma;
- converged series and continued fractions.

Callers validate domains before entering these kernels.

## `M_STATS_PROBDIST_NORMALFAMILY`

Public surfaces:

- Standard Normal;
- location-scale Normal;
- Lognormal;
- direct inverse survival;
- interval probability;
- lognormal moment conversion.

The fast inverse-normal helper intentionally exposes the unrefined seed for validated performance-sensitive callers.

## `M_STATS_PROBDIST_TFAMILY`

Public surfaces:

- Student t;
- Chi-square;
- F.

Degrees of freedom are positive real numbers. F CDF/SF/inverse functions enforce a measured numerical envelope; F density is a closed-form calculation and is not subject to that envelope.

## `M_STATS_PROBDIST_CONTINUOUS`

Public surfaces:

- Gamma, parameterized by shape and scale;
- Beta, parameterized by positive `Alpha` and `Beta`;
- Exponential, parameterized by rate `Lambda`;
- Weibull, parameterized by shape and scale;
- continuous Uniform.

## `M_STATS_PROBDIST_DISCRETE`

Public surfaces:

- Binomial;
- Poisson;
- Geometric;
- Negative Binomial;
- Hypergeometric;
- Discrete Uniform.

Each family provides PMF, LogPMF, CDF, direct survival, inverse CDF, mean, variance, and standard deviation.

## Test module

`M_STATS_PROBDIST_TEST` is the single consolidated test harness. Its public entry points are:

```vba
Test_STATS_PROBDIST_RunAll
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
Test_STATS_PROBDIST_RunDiscrete
```

## Import order

```text
CORE
SPECIALFUNCS
NORMALFAMILY
TFAMILY
CONTINUOUS
DISCRETE
TEST
```

## Naming rules

- Worksheet API: `K_STATS_*`
- Probability-internal API: `PROB_*`
- Future matrix project: `K_MAT_*`
- Test entry points: `Test_STATS_PROBDIST_*`

The `K_MAT_*` namespace is intentionally not used in this repository.

---

[Home](Home) · [Previous: Architecture](Architecture) · [Next: API Reference](API-Reference)
