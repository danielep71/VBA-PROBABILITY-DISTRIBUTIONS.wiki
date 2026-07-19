# Discrete Distributions

Source: [`src/M_STATS_PROBDIST_DISCRETE.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_DISCRETE.bas)

## Common count policy

- worksheet count arguments are truncated toward zero;
- stored counts never exceed `2^53 - 1`, the largest range in which every consecutive integer is exactly representable as a Double;
- CDF, survival, and inverse functions use tighter limits aligned to the current beta/gamma kernels and integer-search contracts.

## Binomial

Parameterization: `(NumberSuccesses, Trials, ProbSuccess)`.

- PMF/CDF/survival/moments accept `ProbSuccess` in `[0,1]`;
- inverse follows `BINOM.INV` and requires `ProbSuccess` in `(0,1)`;
- PMF uses Catherine Loader's Stirling-error/deviance arrangement;
- CDF and survival use direct incomplete-beta identities;
- inverse searches the smaller tail for the least qualifying integer.

Supported domains:

| Operation | Limit |
|---|---|
| PMF and moments | `Trials <= 2^53 - 1` |
| CDF, survival, inverse | `Trials <= 10,000,000` |

## Poisson

Parameterization: `(NumberEvents, Mean)`, with non-negative intensity `Mean = λ`.

- PMF uses the Loader deviance/Stirling arrangement;
- CDF and survival use direct incomplete-gamma `Q` and `P` identities;
- inverse uses a Normal/Cornish–Fisher-style seed, bounded bracketing, smaller-tail comparisons, and integer bisection.

Supported domains:

| Operation | Limit |
|---|---|
| PMF | `NumberEvents` and `Mean <= 2^53 - 1` |
| CDF and survival | `NumberEvents <= 20,000,000`; `Mean <= 10,000,000` |
| Inverse | `Mean <= 10,000,000`; searched quantile capped at `20,000,000` |

## Geometric

The random variable counts **failures before the first success**:

- support `0,1,2,...`;
- PMF `p(1-p)^k`;
- `ProbSuccess` in `(0,1]`;
- CDF/survival use stable `Log1p`/`Expm1` closed forms;
- inverse uses the closed-form seed with bounded monotone correction;
- counts and returned quantiles are limited to `2^53 - 1`.

## Future discrete work

Negative Binomial, Hypergeometric, and Discrete Uniform are not currently part of the production surface.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
