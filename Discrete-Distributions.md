# Discrete Distributions

Implemented in:

```text
src/M_STATS_PROBDIST_DISCRETE.bas
```

The module contains six production-hardened families:

1. Binomial
2. Poisson
3. Geometric
4. Negative Binomial
5. Hypergeometric
6. Discrete Uniform

Each family exposes:

- PMF;
- LogPMF;
- CDF;
- direct survival;
- inverse CDF;
- mean;
- variance;
- standard deviation.

## Common count policy

Except for the real-valued Discrete Uniform CDF/SF threshold:

- finite worksheet count inputs are truncated toward zero;
- sign, ordering, and support rules are applied after truncation;
- exact-integer storage is limited to `2^53 - 1`;
- tighter kernel-specific limits apply to cumulative and inverse routines.

```text
2^53 - 1 = 9,007,199,254,740,991
```

## Binomial

Parameterization:

```text
NumberSuccesses, Trials, ProbSuccess
```

PMF/CDF/SF and moments accept `ProbSuccess` in `[0,1]`. Inverse CDF requires `ProbSuccess` strictly inside `(0,1)`.

Numerical method:

- Loader-style log-mass arrangement;
- direct incomplete-beta tails;
- smaller-tail integer inverse search.

## Poisson

Parameterization:

```text
NumberEvents, Mean
```

`Mean` is the Poisson intensity and must be non-negative.

Numerical method:

- Loader-style log-mass arrangement;
- direct incomplete-gamma `P` and `Q`;
- bounded integer inverse search.

## Geometric

Parameterization:

```text
NumberFailures, ProbSuccess
```

The variable counts failures before the first success:

```text
P(X = k) = p(1-p)^k
k = 0,1,2,...
```

CDF and survival use `Log1p`/`Expm1` closed forms.

## Negative Binomial

Parameterization:

```text
NumberFailures, NumberSuccesses, ProbSuccess
```

The variable counts failures before the `NumberSuccesses`-th success.

`NumberSuccesses` is an integer count of required successes and must be at least one.

Numerical method:

- Loader-based log mass;
- direct incomplete-beta tails;
- bounded integer inverse search.

## Hypergeometric

Parameterization:

```text
SampleSuccesses, SampleSize, PopulationSuccesses, PopulationSize
```

Sampling is without replacement.

Numerical method:

- shared combinatorial log-mass components;
- near-tail successive-ratio summation;
- finite support and feasibility validation;
- lower-bound inverse contract.

## Discrete Uniform

Parameterization:

```text
X, LowerBound, UpperBound
```

The support contains every integer from `LowerBound` through `UpperBound`, inclusive.

### Bound handling

- bounds are finite signed values;
- each bound is truncated toward zero;
- the truncated lower bound must not exceed the truncated upper bound;
- inclusive support cardinality must not exceed `2^53 - 1`.

### PMF and LogPMF

- PMF returns zero for a finite non-integer `X`;
- PMF returns zero outside support;
- PMF returns `1 / SupportCount` on support;
- LogPMF returns `#NUM!` where the mass is exactly zero.

### CDF and survival

CDF and survival accept any finite real threshold.

For negative thresholds, `Int(X)` is used deliberately because it is the mathematical floor, unlike `Fix(X)`, which truncates toward zero.

Survival is evaluated from the upper-tail support count directly, not as `1 - CDF`.

### Inverse

The inverse returns the least integer `K` such that:

```text
P(X <= K) >= Probability
```

A product-based seed is corrected against adjacent exact CDF steps to remove jump-boundary ambiguity from floating-point rounding.

### Moments

For support size `N`:

```text
Mean     = LowerBound + (UpperBound - LowerBound) / 2
Variance = (N - 1)(N + 1) / 12
StdDev   = Sqr(Variance)
```

The factored variance avoids subtractive loss and gives zero exactly for a one-point support.

## Supported numerical domains

| Surface | Domain |
|---|---|
| Binomial PMF and moments | `Trials <= 2^53 - 1` |
| Binomial CDF/SF/inverse | `Trials <= 10,000,000` |
| Poisson PMF | count and mean `<= 2^53 - 1` |
| Poisson CDF/SF | count `<= 20,000,000`; mean `<= 10,000,000` |
| Poisson inverse | mean `<= 10,000,000`; searched quantile `<= 20,000,000` |
| Geometric | count and returned quantile `<= 2^53 - 1` |
| Negative Binomial PMF/LogPMF | failures + required successes `<= 2^53 - 1` |
| Negative Binomial CDF/SF/inverse | failures/quantile `<= 20,000,000`; required successes `<= 10,000,000` |
| Hypergeometric | population `<= 100,000,000`; summation cap `200,000` terms |
| Discrete Uniform | signed bounds within `±(2^53 - 1)`; support size `<= 2^53 - 1` |

## Examples

```excel
=K_STATS_Binomial_Survival(12,20,0.35)
=K_STATS_Poisson_LogPMF(1000,950)
=K_STATS_Geometric_InverseCumulative(0.99,0.2)
=K_STATS_NegativeBinomial_PMF(5,3,0.4)
=K_STATS_Hypergeometric_Cumulative(4,10,20,100)
=K_STATS_DiscreteUniform_Survival(2.8,-3,5)
```

## Assurance status

Binomial, Poisson, Geometric, Negative Binomial, and Hypergeometric are represented in the current external accuracy-contract grid.

Discrete Uniform is covered by the consolidated VBA regression suite. External high-precision contract coverage for Discrete Uniform is a current roadmap item.

---

[Home](Home) · [Previous: Continuous Distributions](Continuous-Distributions) · [Next: Special Functions](Special-Functions-and-Numerical-Kernels)
