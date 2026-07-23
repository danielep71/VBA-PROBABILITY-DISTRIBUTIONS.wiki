# Continuous Distributions

Implemented in:

```text
src/M_STATS_PROBDIST_CONTINUOUS.bas
```

## Gamma

Parameterization:

```text
Gamma(X, Shape, ScaleParam)
Shape > 0
ScaleParam > 0
```

The API uses **scale**, not rate.

Functions:

```text
K_STATS_Gamma_Density
K_STATS_Gamma_Cumulative
K_STATS_Gamma_Survival
K_STATS_Gamma_InverseCumulative
K_STATS_Gamma_Mean
K_STATS_Gamma_Variance
K_STATS_Gamma_StdDev
```

CDF and survival use incomplete-gamma `P` and `Q` directly.

## Beta

Parameterization:

```text
0 <= X <= 1
Alpha > 0
Beta > 0
```

Functions:

```text
K_STATS_Beta_Density
K_STATS_Beta_Cumulative
K_STATS_Beta_Survival
K_STATS_Beta_InverseCumulative
K_STATS_Beta_Mean
K_STATS_Beta_Variance
K_STATS_Beta_StdDev
```

Balanced and strongly unbalanced shapes have separate measured accuracy regimes. Paired incomplete-beta arguments preserve the numerically relevant tail.

## Exponential

Parameterization:

```text
Exponential(X, Lambda)
Lambda > 0
```

`Lambda` is the **rate**, not the scale.

Functions:

```text
K_STATS_Exponential_Density
K_STATS_Exponential_Cumulative
K_STATS_Exponential_Survival
K_STATS_Exponential_InverseCumulative
```

The CDF uses `Expm1` in the small left tail. Survival is the direct exponential tail.

## Weibull

Parameterization:

```text
Weibull(X, Shape, ScaleParam)
Shape > 0
ScaleParam > 0
```

Functions:

```text
K_STATS_Weibull_Density
K_STATS_Weibull_Cumulative
K_STATS_Weibull_Survival
K_STATS_Weibull_InverseCumulative
K_STATS_Weibull_Mean
K_STATS_Weibull_Variance
K_STATS_Weibull_StdDev
```

Large-shape moments use cancellation-aware formulas. Tiny-shape overflow is classified as `#NUM!`.

## Continuous Uniform

Parameterization:

```text
Uniform(X, LowerBound, UpperBound)
LowerBound < UpperBound
```

Functions:

```text
K_STATS_Uniform_Density
K_STATS_Uniform_Cumulative
K_STATS_Uniform_Survival
K_STATS_Uniform_InverseCumulative
```

Scaled-coordinate and convex-combination forms permit finite bounds whose direct width would overflow.

## Examples

```excel
=K_STATS_Gamma_Survival(25,4,2.5)
=K_STATS_Beta_Cumulative(0.25,2,8)
=K_STATS_Exponential_InverseCumulative(0.99,0.2)
=K_STATS_Weibull_StdDev(1.7,10)
=K_STATS_Uniform_InverseCumulative(0.75,-5,15)
```

## Support behavior

Support edges are handled explicitly:

- densities below support return zero;
- CDFs below support return zero;
- survival functions below support return one;
- density poles return `#NUM!`;
- valid underflow returns zero.

No input is silently clipped into the support.

---

[Home](Home) · [Previous: Student t, Chi-square, and F](StudentT-ChiSquare-and-F-Family) · [Next: Discrete Distributions](Discrete-Distributions)
