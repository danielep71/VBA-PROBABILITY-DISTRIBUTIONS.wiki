# API Reference

The tables below document the worksheet-facing `K_STATS_*` surface in the inspected source modules. `[Status]` denotes the optional `ByRef String` diagnostic argument.

## Standard Normal

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_NormalStandard_Density` | `(Z, [Status])` | Standard Normal density. |
| `K_STATS_NormalStandard_Cumulative` | `(Z, [Status])` | Left-tail probability. |
| `K_STATS_NormalStandard_Survival` | `(Z, [Status])` | Direct right-tail probability. |
| `K_STATS_NormalStandard_InverseCumulative` | `(Probability, [Status])` | Lower-tail quantile. |
| `K_STATS_NormalStandard_InverseSurvival` | `(Probability, [Status])` | Direct upper-tail quantile. |
| `K_STATS_NormalStandard_IntervalProbability` | `(LowerZ, UpperZ, [Status])` | Stable probability between two Z values. |
| `K_STATS_NormalStandard_InverseCumulativeFast` | `(Probability)` | Unrefined Acklam helper for validated high-volume callers. |

## General Normal

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Normal_Density` | `(X, Mean, StdDev, [Status])` | Normal density. |
| `K_STATS_Normal_Cumulative` | `(X, Mean, StdDev, [Status])` | Normal CDF. |
| `K_STATS_Normal_Survival` | `(X, Mean, StdDev, [Status])` | Direct Normal survival probability. |
| `K_STATS_Normal_InverseCumulative` | `(Probability, Mean, StdDev, [Status])` | Normal quantile. |
| `K_STATS_Normal_InverseSurvival` | `(Probability, Mean, StdDev, [Status])` | Direct upper-tail Normal quantile. |
| `K_STATS_Normal_ZScore` | `(X, Mean, StdDev, [Status])` | Standardized Z-score. |
| `K_STATS_Normal_IntervalProbability` | `(LowerX, UpperX, Mean, StdDev, [Status])` | Stable interval probability. |

## Lognormal

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Lognormal_Density` | `(X, MeanLog, StdDevLog, [Status])` | Lognormal density. |
| `K_STATS_Lognormal_Cumulative` | `(X, MeanLog, StdDevLog, [Status])` | Lognormal CDF. |
| `K_STATS_Lognormal_Survival` | `(X, MeanLog, StdDevLog, [Status])` | Direct Lognormal survival probability. |
| `K_STATS_Lognormal_InverseCumulative` | `(Probability, MeanLog, StdDevLog, [Status])` | Lognormal quantile. |
| `K_STATS_Lognormal_InverseSurvival` | `(Probability, MeanLog, StdDevLog, [Status])` | Direct upper-tail Lognormal quantile. |
| `K_STATS_Lognormal_Mean` | `(MeanLog, StdDevLog, [Status])` | Arithmetic mean. |
| `K_STATS_Lognormal_Variance` | `(MeanLog, StdDevLog, [Status])` | Arithmetic variance. |
| `K_STATS_Lognormal_StdDev` | `(MeanLog, StdDevLog, [Status])` | Arithmetic standard deviation. |
| `K_STATS_Lognormal_ParametersFromMeanStdDev` | `(Mean, StdDev, [Status])` | Returns a 1×2 array: MeanLog and StdDevLog. |

## Student t

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_StudentT_Density` | `(X, DegreesFreedom, [Status])` | Student t density. |
| `K_STATS_StudentT_Cumulative` | `(X, DegreesFreedom, [Status])` | Student t CDF. |
| `K_STATS_StudentT_Survival` | `(X, DegreesFreedom, [Status])` | Direct Student t survival probability; negative X is supported. |
| `K_STATS_StudentT_InverseCumulative` | `(Probability, DegreesFreedom, [Status])` | Student t quantile. |

## Chi-square

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_ChiSquare_Density` | `(X, DegreesFreedom, [Status])` | Chi-square density. |
| `K_STATS_ChiSquare_Cumulative` | `(X, DegreesFreedom, [Status])` | Chi-square CDF. |
| `K_STATS_ChiSquare_Survival` | `(X, DegreesFreedom, [Status])` | Direct Chi-square survival probability. |
| `K_STATS_ChiSquare_InverseCumulative` | `(Probability, DegreesFreedom, [Status])` | Chi-square quantile. |

## F

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_F_Density` | `(X, DegreesFreedom1, DegreesFreedom2, [Status])` | F density; closed-form path is not subject to the CDF envelope. |
| `K_STATS_F_Cumulative` | `(X, DegreesFreedom1, DegreesFreedom2, [Status])` | F CDF; both degrees of freedom must be ≤ 100,000. |
| `K_STATS_F_Survival` | `(X, DegreesFreedom1, DegreesFreedom2, [Status])` | Direct F survival; both degrees of freedom must be ≤ 100,000. |
| `K_STATS_F_InverseCumulative` | `(Probability, DegreesFreedom1, DegreesFreedom2, [Status])` | F quantile; both degrees of freedom must be ≤ 100,000. |

## Gamma

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Gamma_Density` | `(X, Shape, ScaleParam, [Status])` | Gamma density; scale parameterization. |
| `K_STATS_Gamma_Cumulative` | `(X, Shape, ScaleParam, [Status])` | Gamma CDF. |
| `K_STATS_Gamma_Survival` | `(X, Shape, ScaleParam, [Status])` | Direct Gamma survival probability. |
| `K_STATS_Gamma_InverseCumulative` | `(Probability, Shape, ScaleParam, [Status])` | Gamma quantile. |
| `K_STATS_Gamma_Mean` | `(Shape, ScaleParam, [Status])` | Gamma mean. |
| `K_STATS_Gamma_Variance` | `(Shape, ScaleParam, [Status])` | Gamma variance. |
| `K_STATS_Gamma_StdDev` | `(Shape, ScaleParam, [Status])` | Gamma standard deviation. |

## Beta

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Beta_Density` | `(X, Alpha, Beta, [Status])` | Beta density on [0,1]. |
| `K_STATS_Beta_Cumulative` | `(X, Alpha, Beta, [Status])` | Beta CDF. |
| `K_STATS_Beta_Survival` | `(X, Alpha, Beta, [Status])` | Direct Beta survival probability. |
| `K_STATS_Beta_InverseCumulative` | `(Probability, Alpha, Beta, [Status])` | Beta quantile. |
| `K_STATS_Beta_Mean` | `(Alpha, Beta, [Status])` | Beta mean. |
| `K_STATS_Beta_Variance` | `(Alpha, Beta, [Status])` | Beta variance. |
| `K_STATS_Beta_StdDev` | `(Alpha, Beta, [Status])` | Beta standard deviation. |

## Exponential

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Exponential_Density` | `(X, Lambda, [Status])` | Exponential density; Lambda is the rate. |
| `K_STATS_Exponential_Cumulative` | `(X, Lambda, [Status])` | Exponential CDF. |
| `K_STATS_Exponential_Survival` | `(X, Lambda, [Status])` | Direct Exponential survival probability. |
| `K_STATS_Exponential_InverseCumulative` | `(Probability, Lambda, [Status])` | Exponential quantile. |

## Weibull

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Weibull_Density` | `(X, Shape, ScaleParam, [Status])` | Weibull density. |
| `K_STATS_Weibull_Cumulative` | `(X, Shape, ScaleParam, [Status])` | Weibull CDF. |
| `K_STATS_Weibull_Survival` | `(X, Shape, ScaleParam, [Status])` | Direct Weibull survival probability. |
| `K_STATS_Weibull_InverseCumulative` | `(Probability, Shape, ScaleParam, [Status])` | Weibull quantile. |
| `K_STATS_Weibull_Mean` | `(Shape, ScaleParam, [Status])` | Weibull mean. |
| `K_STATS_Weibull_Variance` | `(Shape, ScaleParam, [Status])` | Weibull variance. |
| `K_STATS_Weibull_StdDev` | `(Shape, ScaleParam, [Status])` | Weibull standard deviation. |

## Continuous Uniform

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Uniform_Density` | `(X, LowerBound, UpperBound, [Status])` | Continuous Uniform density. |
| `K_STATS_Uniform_Cumulative` | `(X, LowerBound, UpperBound, [Status])` | Continuous Uniform CDF. |
| `K_STATS_Uniform_Survival` | `(X, LowerBound, UpperBound, [Status])` | Direct Uniform survival probability. |
| `K_STATS_Uniform_InverseCumulative` | `(Probability, LowerBound, UpperBound, [Status])` | Continuous Uniform quantile. |

## Binomial

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Binomial_PMF` | `(NumberSuccesses, Trials, ProbSuccess, [Status])` | Binomial probability mass. |
| `K_STATS_Binomial_Cumulative` | `(NumberSuccesses, Trials, ProbSuccess, [Status])` | Binomial CDF. |
| `K_STATS_Binomial_Survival` | `(NumberSuccesses, Trials, ProbSuccess, [Status])` | Direct P(X > k). |
| `K_STATS_Binomial_InverseCumulative` | `(Probability, Trials, ProbSuccess, [Status])` | Least k with F(k) ≥ Probability. |
| `K_STATS_Binomial_Mean` | `(Trials, ProbSuccess, [Status])` | Binomial mean. |
| `K_STATS_Binomial_Variance` | `(Trials, ProbSuccess, [Status])` | Binomial variance. |
| `K_STATS_Binomial_StdDev` | `(Trials, ProbSuccess, [Status])` | Binomial standard deviation. |

## Poisson

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Poisson_PMF` | `(NumberEvents, Mean, [Status])` | Poisson probability mass. |
| `K_STATS_Poisson_Cumulative` | `(NumberEvents, Mean, [Status])` | Poisson CDF. |
| `K_STATS_Poisson_Survival` | `(NumberEvents, Mean, [Status])` | Direct P(X > k). |
| `K_STATS_Poisson_InverseCumulative` | `(Probability, Mean, [Status])` | Least k with F(k) ≥ Probability. |
| `K_STATS_Poisson_Mean` | `(Mean, [Status])` | Poisson mean. |
| `K_STATS_Poisson_Variance` | `(Mean, [Status])` | Poisson variance. |
| `K_STATS_Poisson_StdDev` | `(Mean, [Status])` | Poisson standard deviation. |

## Geometric — failures before first success

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Geometric_PMF` | `(NumberFailures, ProbSuccess, [Status])` | Geometric probability mass. |
| `K_STATS_Geometric_Cumulative` | `(NumberFailures, ProbSuccess, [Status])` | Geometric CDF. |
| `K_STATS_Geometric_Survival` | `(NumberFailures, ProbSuccess, [Status])` | Direct P(X > k). |
| `K_STATS_Geometric_InverseCumulative` | `(Probability, ProbSuccess, [Status])` | Least failure count with F(k) ≥ Probability. |
| `K_STATS_Geometric_Mean` | `(ProbSuccess, [Status])` | Geometric mean. |
| `K_STATS_Geometric_Variance` | `(ProbSuccess, [Status])` | Geometric variance. |
| `K_STATS_Geometric_StdDev` | `(ProbSuccess, [Status])` | Geometric standard deviation. |


## General return contract

Unless explicitly documented otherwise:

- success returns a `Double` or, for the lognormal parameter converter, a 1×2 array;
- invalid domains, unsupported magnitudes, predictable overflow, density poles, and non-convergence return `CVErr(xlErrNum)`;
- unexpected runtime failures return `CVErr(xlErrValue)`;
- mathematically valid exponential underflow returns zero.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
