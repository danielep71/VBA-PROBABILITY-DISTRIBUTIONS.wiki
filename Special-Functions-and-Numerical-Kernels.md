# Special Functions and Numerical Kernels

Sources:

- [`M_STATS_PROBDIST_CORE.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_CORE.bas)
- [`M_STATS_PROBDIST_SPECIALFUNCS.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_SPECIALFUNCS.bas)

## Core primitives

| Area | Project-scoped surface |
|---|---|
| Finiteness and domain | `PROB_IsFinite`, supported-magnitude and positivity predicates, open-probability validation |
| Guarded arithmetic | `PROB_TryAdd`, `PROB_TryMultiply`, `PROB_TryDivide`, `PROB_TryAffineTransform`, `PROB_TryStandardize`, `PROB_TryExp` |
| Stable elementary functions | `PROB_Log1p`, `PROB_Expm1` |
| Normal seed | `PROB_NormalInvCDFRaw` |
| Diagnostics | `PROB_SetStatus` |

`PROB_Log1p` and `PROB_Expm1` use compensated Kahan-style forms to recover low-order information lost by direct `Log(1+x)` and `Exp(x)-1` calculations near zero.

## Special-function surface

| Area | Functions |
|---|---|
| Logarithmic gamma | `PROB_LogGamma`, `PROB_LogGammaDelta`, `PROB_LogGammaHalfDiff`, `PROB_LogBeta` |
| Combinatorics | `PROB_StirlingError`, `PROB_LogChoose` |
| Incomplete beta | regularized beta, continued fraction, safeguarded inverse |
| Incomplete gamma | regularized `P`/`Q`, series, continued fraction, safeguarded inverse |

## Iterative contract

Every iterative routine returns a Boolean success flag and a failure message. Hitting an iteration budget means the result is unknown; a partial series or continued fraction is not returned as a valid answer.

## Paired complements

The incomplete-beta interface receives both `X` and `Y = 1-X`, each formed by the caller in a non-cancelling way. The kernel does not reconstruct one by subtracting the other. This is essential for near-boundary tails and large-ratio F transformations.

## Domain hierarchy

- `PROB_PARAMETER_MAGNITUDE_GUARD = 1E100` is a coarse representational guard, not an accuracy promise.
- Approximate practical convergence ranges are narrower and argument-dependent.
- Distribution-specific measured envelopes may be stricter; the current F CDF/survival/inverse envelope is `df1, df2 <= 100000`.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
