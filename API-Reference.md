# 🧩 API Reference

<p align="center">
  <b>Complete catalogue of worksheet-facing functions, internal kernels and test entry points</b>
</p>

<p align="center">
  <img alt="Worksheet UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-58-00A3E0">
  <img alt="Core routines" src="https://img.shields.io/badge/Core_Routines-13-217346">
  <img alt="Special functions" src="https://img.shields.io/badge/Special_Functions-13-6f42c1">
  <img alt="Test runners" src="https://img.shields.io/badge/Test_Runners-5-brightgreen">
</p>

---
> [!NOTE]
> The API table describes the callable surface. The [Module Reference](Module-Reference) explains the algorithm, transformation and numerical stability of every module.

## Naming legend

| Prefix | Intended caller |
|---|---|
| `K_STATS_*` | Worksheet users and VBA consumers |
| `PROB_*` | Internal sibling modules and advanced maintainers |
| `Test_STATS_*` | Manual or automated test entry points |

---

# Worksheet-facing functions

## Standard Normal

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_NormalStandard_Density` | `Z [, Status]` | Standard-normal density |
| `K_STATS_NormalStandard_Cumulative` | `Z [, Status]` | Left-tail CDF |
| `K_STATS_NormalStandard_Survival` | `Z [, Status]` | Right-tail probability |
| `K_STATS_NormalStandard_InverseCumulative` | `Probability [, Status]` | Quantile |
| `K_STATS_NormalStandard_InverseSurvival` | `Probability [, Status]` | Upper-tail quantile (inverse survival) |
| `K_STATS_NormalStandard_IntervalProbability` | `LowerZ, UpperZ [, Status]` | Probability between bounds |
| `K_STATS_NormalStandard_InverseCumulativeFast` | `Probability` | Raw fast inverse as `Double` |

## General Normal

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_Normal_Density` | `X [, Mean=0] [, StdDev=1] [, Status]` | Density |
| `K_STATS_Normal_Cumulative` | `X [, Mean=0] [, StdDev=1] [, Status]` | Left-tail CDF |
| `K_STATS_Normal_Survival` | `X [, Mean=0] [, StdDev=1] [, Status]` | Right-tail probability |
| `K_STATS_Normal_InverseCumulative` | `Probability [, Mean=0] [, StdDev=1] [, Status]` | Quantile |
| `K_STATS_Normal_InverseSurvival` | `Probability [, Mean=0] [, StdDev=1] [, Status]` | Upper-tail quantile (inverse survival) |
| `K_STATS_Normal_ZScore` | `X [, Mean=0] [, StdDev=1] [, Status]` | Standardized score |
| `K_STATS_Normal_IntervalProbability` | `LowerBound, UpperBound [, Mean=0] [, StdDev=1] [, Status]` | Probability between bounds |

## Lognormal

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_Lognormal_Density` | `X, MeanLog, StdDevLog [, Status]` | Density |
| `K_STATS_Lognormal_Cumulative` | `X, MeanLog, StdDevLog [, Status]` | Left-tail CDF |
| `K_STATS_Lognormal_Survival` | `X, MeanLog, StdDevLog [, Status]` | Right-tail probability |
| `K_STATS_Lognormal_InverseCumulative` | `Probability, MeanLog, StdDevLog [, Status]` | Quantile |
| `K_STATS_Lognormal_InverseSurvival` | `Probability, MeanLog, StdDevLog [, Status]` | Upper-tail quantile (inverse survival) |
| `K_STATS_Lognormal_Mean` | `MeanLog, StdDevLog [, Status]` | Arithmetic mean |
| `K_STATS_Lognormal_Variance` | `MeanLog, StdDevLog [, Status]` | Arithmetic variance |
| `K_STATS_Lognormal_StdDev` | `MeanLog, StdDevLog [, Status]` | Arithmetic standard deviation |
| `K_STATS_Lognormal_ParametersFromMeanStdDev` | `Mean, StdDev [, Status]` | Two-element array: log mean and log standard deviation |

## Student t

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_StudentT_Density` | `X, DegreesFreedom [, Status]` | Density |
| `K_STATS_StudentT_Cumulative` | `X, DegreesFreedom [, Status]` | Left-tail CDF |
| `K_STATS_StudentT_Survival` | `X, DegreesFreedom [, Status]` | Right-tail probability |
| `K_STATS_StudentT_InverseCumulative` | `Probability, DegreesFreedom [, Status]` | Quantile |

## Chi-square

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_ChiSquare_Density` | `X, DegreesFreedom [, Status]` | Density |
| `K_STATS_ChiSquare_Cumulative` | `X, DegreesFreedom [, Status]` | Left-tail CDF |
| `K_STATS_ChiSquare_Survival` | `X, DegreesFreedom [, Status]` | Right-tail probability |
| `K_STATS_ChiSquare_InverseCumulative` | `Probability, DegreesFreedom [, Status]` | Quantile |

## F

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_F_Density` | `X, DegreesFreedom1, DegreesFreedom2 [, Status]` | Density |
| `K_STATS_F_Cumulative` | `X, DegreesFreedom1, DegreesFreedom2 [, Status]` | Left-tail CDF |
| `K_STATS_F_Survival` | `X, DegreesFreedom1, DegreesFreedom2 [, Status]` | Right-tail probability |
| `K_STATS_F_InverseCumulative` | `Probability, DegreesFreedom1, DegreesFreedom2 [, Status]` | Quantile |

## Gamma

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_Gamma_Density` | `X, Shape, ScaleParam [, Status]` | Density |
| `K_STATS_Gamma_Cumulative` | `X, Shape, ScaleParam [, Status]` | Left-tail CDF |
| `K_STATS_Gamma_Survival` | `X, Shape, ScaleParam [, Status]` | Right-tail probability |
| `K_STATS_Gamma_InverseCumulative` | `Probability, Shape, ScaleParam [, Status]` | Quantile |
| `K_STATS_Gamma_Mean` | `Shape, ScaleParam [, Status]` | Mean |
| `K_STATS_Gamma_Variance` | `Shape, ScaleParam [, Status]` | Variance |
| `K_STATS_Gamma_StdDev` | `Shape, ScaleParam [, Status]` | Standard deviation |

## Beta

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_Beta_Density` | `X, Alpha, Beta [, Status]` | Density |
| `K_STATS_Beta_Cumulative` | `X, Alpha, Beta [, Status]` | Left-tail CDF |
| `K_STATS_Beta_Survival` | `X, Alpha, Beta [, Status]` | Right-tail probability |
| `K_STATS_Beta_InverseCumulative` | `Probability, Alpha, Beta [, Status]` | Quantile |
| `K_STATS_Beta_Mean` | `Alpha, Beta [, Status]` | Mean |
| `K_STATS_Beta_Variance` | `Alpha, Beta [, Status]` | Variance |
| `K_STATS_Beta_StdDev` | `Alpha, Beta [, Status]` | Standard deviation |

## Exponential

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_Exponential_Density` | `X, Lambda [, Status]` | Density |
| `K_STATS_Exponential_Cumulative` | `X, Lambda [, Status]` | Left-tail CDF |
| `K_STATS_Exponential_Survival` | `X, Lambda [, Status]` | Right-tail probability |
| `K_STATS_Exponential_InverseCumulative` | `Probability, Lambda [, Status]` | Quantile |

## Weibull

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_Weibull_Density` | `X, Shape, ScaleParam [, Status]` | Density |
| `K_STATS_Weibull_Cumulative` | `X, Shape, ScaleParam [, Status]` | Left-tail CDF |
| `K_STATS_Weibull_Survival` | `X, Shape, ScaleParam [, Status]` | Right-tail probability |
| `K_STATS_Weibull_InverseCumulative` | `Probability, Shape, ScaleParam [, Status]` | Quantile |
| `K_STATS_Weibull_Mean` | `Shape, ScaleParam [, Status]` | Mean |
| `K_STATS_Weibull_Variance` | `Shape, ScaleParam [, Status]` | Variance |
| `K_STATS_Weibull_StdDev` | `Shape, ScaleParam [, Status]` | Standard deviation |

## Continuous Uniform

| Function | Signature summary | Returns |
|---|---|---|
| `K_STATS_Uniform_Density` | `X, LowerBound, UpperBound [, Status]` | Density |
| `K_STATS_Uniform_Cumulative` | `X, LowerBound, UpperBound [, Status]` | Left-tail CDF |
| `K_STATS_Uniform_Survival` | `X, LowerBound, UpperBound [, Status]` | Right-tail probability |
| `K_STATS_Uniform_InverseCumulative` | `Probability, LowerBound, UpperBound [, Status]` | Quantile |

---

# Project-scoped core API

## Predicates

- `PROB_IsFinite`
- `PROB_IsWithinSupportedMagnitude`
- `PROB_IsPositiveFinite`
- `PROB_IsPositiveWithinSupportedMagnitude`
- `PROB_IsValidProbabilityOpen`

## Guarded arithmetic and elementary functions

- `PROB_TryExp`
- `PROB_TryAdd`
- `PROB_TryMultiply`
- `PROB_TryDivide`
- `PROB_TryAffineTransform`
- `PROB_TryStandardize`
- `PROB_Log1p`
- `PROB_Expm1`
- `PROB_NormalInvCDFRaw`
- `PROB_SetStatus`

## Special functions

- `PROB_LogGamma`
- `PROB_LogGammaHalfDiff`
- `PROB_LogBeta`
- `PROB_StirlingError`
- `PROB_LogChoose`
- `PROB_TryBetaRegularized`
- `PROB_TryBetaContinuedFraction`
- `PROB_TryBetaInvRegularized`
- `PROB_TryGammaRegularizedP`
- `PROB_TryGammaRegularizedQ`
- `PROB_TryGammaSeriesP`
- `PROB_TryGammaContinuedFractionQ`
- `PROB_TryGammaInvP`

---

# Test entry points

```vba
Test_STATS_PROBDIST_RunAll
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
```
