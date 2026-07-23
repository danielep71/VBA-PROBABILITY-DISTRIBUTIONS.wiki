# API Reference

The current public worksheet surface contains **112 functions**.

## Common conventions

- Most worksheet-facing functions return `Variant`.
- Success returns a `Double`, except `K_STATS_Lognormal_ParametersFromMeanStdDev`, which returns a `1 x 2` array.
- Predictable numerical failure returns `CVErr(xlErrNum)`.
- Unexpected runtime failure returns `CVErr(xlErrValue)`.
- Most functions accept `Optional ByRef Status As String = ""`.
- `K_STATS_NormalStandard_InverseCumulativeFast` is a specialized Double-returning helper for validated numerical callers.
- Unless specifically documented otherwise, inverse probabilities must satisfy `0 < Probability < 1`.
- Survival means the strict upper tail appropriate to the family, such as `P(X > x)` for discrete CDF conventions.

The signatures below omit `ByVal`, `Optional`, and VBA return-type syntax for readability.

## Normal and Lognormal family

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_NormalStandard_Density` | `(Z [, Status])` | Standard-normal density. |
| `K_STATS_NormalStandard_Cumulative` | `(Z [, Status])` | Left-tail probability. |
| `K_STATS_NormalStandard_Survival` | `(Z [, Status])` | Direct right-tail probability. |
| `K_STATS_NormalStandard_InverseCumulative` | `(Probability [, Status])` | Lower-tail quantile. |
| `K_STATS_NormalStandard_InverseSurvival` | `(Probability [, Status])` | Direct upper-tail quantile. |
| `K_STATS_NormalStandard_IntervalProbability` | `(LowerZ, UpperZ [, Status])` | Stable probability between two limits. |
| `K_STATS_NormalStandard_InverseCumulativeFast` | `(Probability)` | Raw fast inverse-normal helper; Double-returning numerical API. |
| `K_STATS_Normal_Density` | `(X, Mean, StdDev [, Status])` | Normal density. |
| `K_STATS_Normal_Cumulative` | `(X, Mean, StdDev [, Status])` | Left-tail probability. |
| `K_STATS_Normal_Survival` | `(X, Mean, StdDev [, Status])` | Direct right-tail probability. |
| `K_STATS_Normal_InverseCumulative` | `(Probability, Mean, StdDev [, Status])` | Lower-tail quantile. |
| `K_STATS_Normal_InverseSurvival` | `(Probability, Mean, StdDev [, Status])` | Direct upper-tail quantile. |
| `K_STATS_Normal_ZScore` | `(X, Mean, StdDev [, Status])` | Standardization. |
| `K_STATS_Normal_IntervalProbability` | `(LowerX, UpperX, Mean, StdDev [, Status])` | Stable interval probability. |
| `K_STATS_Lognormal_Density` | `(X, MeanLog, StdDevLog [, Status])` | Lognormal density. |
| `K_STATS_Lognormal_Cumulative` | `(X, MeanLog, StdDevLog [, Status])` | Left-tail probability. |
| `K_STATS_Lognormal_Survival` | `(X, MeanLog, StdDevLog [, Status])` | Direct right-tail probability. |
| `K_STATS_Lognormal_InverseCumulative` | `(Probability, MeanLog, StdDevLog [, Status])` | Lower-tail quantile. |
| `K_STATS_Lognormal_InverseSurvival` | `(Probability, MeanLog, StdDevLog [, Status])` | Direct upper-tail quantile. |
| `K_STATS_Lognormal_Mean` | `(MeanLog, StdDevLog [, Status])` | Arithmetic mean. |
| `K_STATS_Lognormal_Variance` | `(MeanLog, StdDevLog [, Status])` | Arithmetic variance. |
| `K_STATS_Lognormal_StdDev` | `(MeanLog, StdDevLog [, Status])` | Arithmetic standard deviation. |
| `K_STATS_Lognormal_ParametersFromMeanStdDev` | `(Mean, StdDev [, Status])` | Returns a 1 x 2 array: MeanLog, StdDevLog. |

## Student t, Chi-square, and F

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_StudentT_Density` | `(X, DegreesFreedom [, Status])` | Student t density. |
| `K_STATS_StudentT_Cumulative` | `(X, DegreesFreedom [, Status])` | Left-tail probability. |
| `K_STATS_StudentT_Survival` | `(X, DegreesFreedom [, Status])` | Direct right-tail probability. |
| `K_STATS_StudentT_InverseCumulative` | `(Probability, DegreesFreedom [, Status])` | Lower-tail quantile. |
| `K_STATS_ChiSquare_Density` | `(X, DegreesFreedom [, Status])` | Chi-square density. |
| `K_STATS_ChiSquare_Cumulative` | `(X, DegreesFreedom [, Status])` | Left-tail probability. |
| `K_STATS_ChiSquare_Survival` | `(X, DegreesFreedom [, Status])` | Direct right-tail probability. |
| `K_STATS_ChiSquare_InverseCumulative` | `(Probability, DegreesFreedom [, Status])` | Lower-tail quantile. |
| `K_STATS_F_Density` | `(X, DegreesFreedom1, DegreesFreedom2 [, Status])` | F density. |
| `K_STATS_F_Cumulative` | `(X, DegreesFreedom1, DegreesFreedom2 [, Status])` | Left-tail probability. |
| `K_STATS_F_Survival` | `(X, DegreesFreedom1, DegreesFreedom2 [, Status])` | Direct right-tail probability. |
| `K_STATS_F_InverseCumulative` | `(Probability, DegreesFreedom1, DegreesFreedom2 [, Status])` | Lower-tail quantile. |

## Other continuous distributions

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Gamma_Density` | `(X, Shape, ScaleParam [, Status])` | Gamma density; scale parameterization. |
| `K_STATS_Gamma_Cumulative` | `(X, Shape, ScaleParam [, Status])` | Left-tail probability. |
| `K_STATS_Gamma_Survival` | `(X, Shape, ScaleParam [, Status])` | Direct right-tail probability. |
| `K_STATS_Gamma_InverseCumulative` | `(Probability, Shape, ScaleParam [, Status])` | Lower-tail quantile. |
| `K_STATS_Gamma_Mean` | `(Shape, ScaleParam [, Status])` | Mean. |
| `K_STATS_Gamma_Variance` | `(Shape, ScaleParam [, Status])` | Variance. |
| `K_STATS_Gamma_StdDev` | `(Shape, ScaleParam [, Status])` | Standard deviation. |
| `K_STATS_Beta_Density` | `(X, Alpha, Beta [, Status])` | Beta density. |
| `K_STATS_Beta_Cumulative` | `(X, Alpha, Beta [, Status])` | Left-tail probability. |
| `K_STATS_Beta_Survival` | `(X, Alpha, Beta [, Status])` | Direct right-tail probability. |
| `K_STATS_Beta_InverseCumulative` | `(Probability, Alpha, Beta [, Status])` | Lower-tail quantile. |
| `K_STATS_Beta_Mean` | `(Alpha, Beta [, Status])` | Mean. |
| `K_STATS_Beta_Variance` | `(Alpha, Beta [, Status])` | Variance. |
| `K_STATS_Beta_StdDev` | `(Alpha, Beta [, Status])` | Standard deviation. |
| `K_STATS_Exponential_Density` | `(X, Lambda [, Status])` | Exponential density; Lambda is the rate. |
| `K_STATS_Exponential_Cumulative` | `(X, Lambda [, Status])` | Left-tail probability. |
| `K_STATS_Exponential_Survival` | `(X, Lambda [, Status])` | Direct right-tail probability. |
| `K_STATS_Exponential_InverseCumulative` | `(Probability, Lambda [, Status])` | Lower-tail quantile. |
| `K_STATS_Weibull_Density` | `(X, Shape, ScaleParam [, Status])` | Weibull density. |
| `K_STATS_Weibull_Cumulative` | `(X, Shape, ScaleParam [, Status])` | Left-tail probability. |
| `K_STATS_Weibull_Survival` | `(X, Shape, ScaleParam [, Status])` | Direct right-tail probability. |
| `K_STATS_Weibull_InverseCumulative` | `(Probability, Shape, ScaleParam [, Status])` | Lower-tail quantile. |
| `K_STATS_Weibull_Mean` | `(Shape, ScaleParam [, Status])` | Mean. |
| `K_STATS_Weibull_Variance` | `(Shape, ScaleParam [, Status])` | Variance. |
| `K_STATS_Weibull_StdDev` | `(Shape, ScaleParam [, Status])` | Standard deviation. |
| `K_STATS_Uniform_Density` | `(X, LowerBound, UpperBound [, Status])` | Continuous-uniform density. |
| `K_STATS_Uniform_Cumulative` | `(X, LowerBound, UpperBound [, Status])` | Left-tail probability. |
| `K_STATS_Uniform_Survival` | `(X, LowerBound, UpperBound [, Status])` | Direct right-tail probability. |
| `K_STATS_Uniform_InverseCumulative` | `(Probability, LowerBound, UpperBound [, Status])` | Lower-tail quantile. |

## Discrete distributions

| Function | Signature | Purpose |
|---|---|---|
| `K_STATS_Binomial_PMF` | `(NumberSuccesses, Trials, ProbSuccess [, Status])` | Probability mass. |
| `K_STATS_Binomial_LogPMF` | `(NumberSuccesses, Trials, ProbSuccess [, Status])` | Natural log of the mass. |
| `K_STATS_Binomial_Cumulative` | `(NumberSuccesses, Trials, ProbSuccess [, Status])` | Left-tail probability. |
| `K_STATS_Binomial_Survival` | `(NumberSuccesses, Trials, ProbSuccess [, Status])` | Direct right-tail probability. |
| `K_STATS_Binomial_InverseCumulative` | `(Probability, Trials, ProbSuccess [, Status])` | Least integer meeting the CDF target. |
| `K_STATS_Binomial_Mean` | `(Trials, ProbSuccess [, Status])` | Mean. |
| `K_STATS_Binomial_Variance` | `(Trials, ProbSuccess [, Status])` | Variance. |
| `K_STATS_Binomial_StdDev` | `(Trials, ProbSuccess [, Status])` | Standard deviation. |
| `K_STATS_Poisson_PMF` | `(NumberEvents, Mean [, Status])` | Probability mass. |
| `K_STATS_Poisson_LogPMF` | `(NumberEvents, Mean [, Status])` | Natural log of the mass. |
| `K_STATS_Poisson_Cumulative` | `(NumberEvents, Mean [, Status])` | Left-tail probability. |
| `K_STATS_Poisson_Survival` | `(NumberEvents, Mean [, Status])` | Direct right-tail probability. |
| `K_STATS_Poisson_InverseCumulative` | `(Probability, Mean [, Status])` | Least integer meeting the CDF target. |
| `K_STATS_Poisson_Mean` | `(Mean [, Status])` | Mean. |
| `K_STATS_Poisson_Variance` | `(Mean [, Status])` | Variance. |
| `K_STATS_Poisson_StdDev` | `(Mean [, Status])` | Standard deviation. |
| `K_STATS_Geometric_PMF` | `(NumberFailures, ProbSuccess [, Status])` | Probability mass; failures before first success. |
| `K_STATS_Geometric_LogPMF` | `(NumberFailures, ProbSuccess [, Status])` | Natural log of the mass. |
| `K_STATS_Geometric_Cumulative` | `(NumberFailures, ProbSuccess [, Status])` | Left-tail probability. |
| `K_STATS_Geometric_Survival` | `(NumberFailures, ProbSuccess [, Status])` | Direct right-tail probability. |
| `K_STATS_Geometric_InverseCumulative` | `(Probability, ProbSuccess [, Status])` | Least integer meeting the CDF target. |
| `K_STATS_Geometric_Mean` | `(ProbSuccess [, Status])` | Mean failures. |
| `K_STATS_Geometric_Variance` | `(ProbSuccess [, Status])` | Variance. |
| `K_STATS_Geometric_StdDev` | `(ProbSuccess [, Status])` | Standard deviation. |
| `K_STATS_NegativeBinomial_PMF` | `(NumberFailures, NumberSuccesses, ProbSuccess [, Status])` | Probability mass. |
| `K_STATS_NegativeBinomial_LogPMF` | `(NumberFailures, NumberSuccesses, ProbSuccess [, Status])` | Natural log of the mass. |
| `K_STATS_NegativeBinomial_Cumulative` | `(NumberFailures, NumberSuccesses, ProbSuccess [, Status])` | Left-tail probability. |
| `K_STATS_NegativeBinomial_Survival` | `(NumberFailures, NumberSuccesses, ProbSuccess [, Status])` | Direct right-tail probability. |
| `K_STATS_NegativeBinomial_InverseCumulative` | `(Probability, NumberSuccesses, ProbSuccess [, Status])` | Least failure count meeting the CDF target. |
| `K_STATS_NegativeBinomial_Mean` | `(NumberSuccesses, ProbSuccess [, Status])` | Mean failures. |
| `K_STATS_NegativeBinomial_Variance` | `(NumberSuccesses, ProbSuccess [, Status])` | Variance. |
| `K_STATS_NegativeBinomial_StdDev` | `(NumberSuccesses, ProbSuccess [, Status])` | Standard deviation. |
| `K_STATS_Hypergeometric_PMF` | `(SampleSuccesses, SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Probability mass. |
| `K_STATS_Hypergeometric_LogPMF` | `(SampleSuccesses, SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Natural log of the mass. |
| `K_STATS_Hypergeometric_Cumulative` | `(SampleSuccesses, SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Left-tail probability. |
| `K_STATS_Hypergeometric_Survival` | `(SampleSuccesses, SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Direct right-tail probability. |
| `K_STATS_Hypergeometric_InverseCumulative` | `(Probability, SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Least sample-success count meeting the CDF target. |
| `K_STATS_Hypergeometric_Mean` | `(SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Mean. |
| `K_STATS_Hypergeometric_Variance` | `(SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Variance. |
| `K_STATS_Hypergeometric_StdDev` | `(SampleSize, PopulationSuccesses, PopulationSize [, Status])` | Standard deviation. |
| `K_STATS_DiscreteUniform_PMF` | `(X, LowerBound, UpperBound [, Status])` | Probability mass on an inclusive integer support. |
| `K_STATS_DiscreteUniform_LogPMF` | `(X, LowerBound, UpperBound [, Status])` | Natural log of the mass. |
| `K_STATS_DiscreteUniform_Cumulative` | `(X, LowerBound, UpperBound [, Status])` | Right-continuous step CDF for any finite real X. |
| `K_STATS_DiscreteUniform_Survival` | `(X, LowerBound, UpperBound [, Status])` | Direct strict exceedance probability P(Y > X). |
| `K_STATS_DiscreteUniform_InverseCumulative` | `(Probability, LowerBound, UpperBound [, Status])` | Least integer meeting the CDF target. |
| `K_STATS_DiscreteUniform_Mean` | `(LowerBound, UpperBound [, Status])` | Mean. |
| `K_STATS_DiscreteUniform_Variance` | `(LowerBound, UpperBound [, Status])` | Variance. |
| `K_STATS_DiscreteUniform_StdDev` | `(LowerBound, UpperBound [, Status])` | Standard deviation. |## Parameterization summary

| Distribution | Public convention |
|---|---|
| Normal | Mean and standard deviation |
| Lognormal | Mean and standard deviation of `Log(X)` |
| Student t | Positive real degrees of freedom |
| Chi-square | Positive real degrees of freedom |
| F | Positive real numerator and denominator degrees of freedom |
| Gamma | Shape and scale |
| Beta | Positive `Alpha` and `Beta` shapes |
| Exponential | Rate `Lambda` |
| Weibull | Shape and scale |
| Continuous Uniform | Finite lower and upper bounds |
| Binomial | Trials and success probability |
| Poisson | Mean/intensity |
| Geometric | Failures before first success |
| Negative Binomial | Failures before the required number of successes |
| Hypergeometric | Sampling without replacement |
| Discrete Uniform | Inclusive signed integer bounds |

## Function Wizard visibility

Only the worksheet-facing `K_STATS_*` functions should appear in the worksheet API. `PROB_*` functions live in modules marked `Option Private Module`.

## Source of truth

The exported `.bas` files remain authoritative for exact argument declarations, comments, numerical methods, and error policies. This page is the human-readable index and should be updated whenever the public surface changes.

---

[Home](Home) · [Previous: Module Reference](Module-Reference) · [Next: Normal and Lognormal Family](Normal-and-Lognormal-Family)
