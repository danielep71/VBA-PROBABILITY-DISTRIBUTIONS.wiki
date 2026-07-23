# 📘 API Reference

This page is the high-level catalogue of the public worksheet-facing API.

> [!NOTE]
> The repository is documented by **capability** rather than by marketing a frozen distribution or UDF count. The surface may evolve.

---

## 🧭 Naming convention

Public functions follow the pattern:

```text
K_STATS_<Family>_<Operation>
```

Examples:

- `K_STATS_NormalStandard_Cumulative`
- `K_STATS_Gamma_InverseCumulative`
- `K_STATS_Binomial_PMF`
- `K_STATS_DiscreteUniform_StdDev`

Common operation names include:

- `Density`
- `PMF`
- `LogPMF`
- `Cumulative`
- `Survival`
- `InverseCumulative`
- `InverseSurvival`
- `Mean`
- `Variance`
- `StdDev`

---

## 📊 Normal and lognormal family

### Standard Normal

- `K_STATS_NormalStandard_Density`
- `K_STATS_NormalStandard_Cumulative`
- `K_STATS_NormalStandard_Survival`
- `K_STATS_NormalStandard_InverseCumulative`
- `K_STATS_NormalStandard_InverseSurvival`
- `K_STATS_NormalStandard_IntervalProbability`
- `K_STATS_NormalStandard_InverseCumulativeFast`

### Normal

- `K_STATS_Normal_Density`
- `K_STATS_Normal_Cumulative`
- `K_STATS_Normal_Survival`
- `K_STATS_Normal_InverseCumulative`
- `K_STATS_Normal_InverseSurvival`
- `K_STATS_Normal_IntervalProbability`
- `K_STATS_Normal_ZScore`

### Lognormal

- `K_STATS_Lognormal_Density`
- `K_STATS_Lognormal_Cumulative`
- `K_STATS_Lognormal_Survival`
- `K_STATS_Lognormal_InverseCumulative`
- `K_STATS_Lognormal_InverseSurvival`
- `K_STATS_Lognormal_Mean`
- `K_STATS_Lognormal_Variance`
- `K_STATS_Lognormal_StdDev`
- `K_STATS_Lognormal_ParametersFromMeanStdDev`

---

## 🧪 Student t, Chi-square, and F family

### Student t

- `K_STATS_StudentT_Density`
- `K_STATS_StudentT_Cumulative`
- `K_STATS_StudentT_Survival`
- `K_STATS_StudentT_InverseCumulative`

### Chi-square

- `K_STATS_ChiSquare_Density`
- `K_STATS_ChiSquare_Cumulative`
- `K_STATS_ChiSquare_Survival`
- `K_STATS_ChiSquare_InverseCumulative`

### F

- `K_STATS_F_Density`
- `K_STATS_F_Cumulative`
- `K_STATS_F_Survival`
- `K_STATS_F_InverseCumulative`

---

## 🌊 Other continuous distributions

### Gamma

- `K_STATS_Gamma_Density`
- `K_STATS_Gamma_Cumulative`
- `K_STATS_Gamma_Survival`
- `K_STATS_Gamma_InverseCumulative`
- `K_STATS_Gamma_Mean`
- `K_STATS_Gamma_Variance`
- `K_STATS_Gamma_StdDev`

### Beta

- `K_STATS_Beta_Density`
- `K_STATS_Beta_Cumulative`
- `K_STATS_Beta_Survival`
- `K_STATS_Beta_InverseCumulative`
- `K_STATS_Beta_Mean`
- `K_STATS_Beta_Variance`
- `K_STATS_Beta_StdDev`

### Exponential

- `K_STATS_Exponential_Density`
- `K_STATS_Exponential_Cumulative`
- `K_STATS_Exponential_Survival`
- `K_STATS_Exponential_InverseCumulative`

### Weibull

- `K_STATS_Weibull_Density`
- `K_STATS_Weibull_Cumulative`
- `K_STATS_Weibull_Survival`
- `K_STATS_Weibull_InverseCumulative`
- `K_STATS_Weibull_Mean`
- `K_STATS_Weibull_Variance`
- `K_STATS_Weibull_StdDev`

### Uniform

- `K_STATS_Uniform_Density`
- `K_STATS_Uniform_Cumulative`
- `K_STATS_Uniform_Survival`
- `K_STATS_Uniform_InverseCumulative`

---

## 🎲 Discrete distributions

### Binomial

- `K_STATS_Binomial_PMF`
- `K_STATS_Binomial_LogPMF`
- `K_STATS_Binomial_Cumulative`
- `K_STATS_Binomial_Survival`
- `K_STATS_Binomial_InverseCumulative`
- `K_STATS_Binomial_Mean`
- `K_STATS_Binomial_Variance`
- `K_STATS_Binomial_StdDev`

### Poisson

- `K_STATS_Poisson_PMF`
- `K_STATS_Poisson_LogPMF`
- `K_STATS_Poisson_Cumulative`
- `K_STATS_Poisson_Survival`
- `K_STATS_Poisson_InverseCumulative`
- `K_STATS_Poisson_Mean`
- `K_STATS_Poisson_Variance`
- `K_STATS_Poisson_StdDev`

### Geometric

- `K_STATS_Geometric_PMF`
- `K_STATS_Geometric_LogPMF`
- `K_STATS_Geometric_Cumulative`
- `K_STATS_Geometric_Survival`
- `K_STATS_Geometric_InverseCumulative`
- `K_STATS_Geometric_Mean`
- `K_STATS_Geometric_Variance`
- `K_STATS_Geometric_StdDev`

### Negative Binomial

- `K_STATS_NegativeBinomial_PMF`
- `K_STATS_NegativeBinomial_LogPMF`
- `K_STATS_NegativeBinomial_Cumulative`
- `K_STATS_NegativeBinomial_Survival`
- `K_STATS_NegativeBinomial_InverseCumulative`
- `K_STATS_NegativeBinomial_Mean`
- `K_STATS_NegativeBinomial_Variance`
- `K_STATS_NegativeBinomial_StdDev`

### Hypergeometric

- `K_STATS_Hypergeometric_PMF`
- `K_STATS_Hypergeometric_LogPMF`
- `K_STATS_Hypergeometric_Cumulative`
- `K_STATS_Hypergeometric_Survival`
- `K_STATS_Hypergeometric_InverseCumulative`
- `K_STATS_Hypergeometric_Mean`
- `K_STATS_Hypergeometric_Variance`
- `K_STATS_Hypergeometric_StdDev`

### Discrete Uniform

- `K_STATS_DiscreteUniform_PMF`
- `K_STATS_DiscreteUniform_LogPMF`
- `K_STATS_DiscreteUniform_Cumulative`
- `K_STATS_DiscreteUniform_Survival`
- `K_STATS_DiscreteUniform_InverseCumulative`
- `K_STATS_DiscreteUniform_Mean`
- `K_STATS_DiscreteUniform_Variance`
- `K_STATS_DiscreteUniform_StdDev`

---

## 📐 Common conventions

| Topic | Convention |
|---|---|
| Return type | `Variant` so worksheet errors can be returned |
| Diagnostics | most public functions allow `Optional ByRef Status As String = ""` |
| Inverse probabilities | usually require `0 < p < 1` |
| Survival | computed directly where supported |
| Discrete counts | truncated toward zero before validation |
| Error mapping | predictable numerical issues return `CVErr(xlErrNum)` |

---

## 🔎 Family pages

For full family documentation see:

- [Normal and Lognormal Family](Normal-and-Lognormal-Family)
- [Student t, Chi-square, and F Family](StudentT-ChiSquare-and-F-Family)
- [Continuous Distributions](Continuous-Distributions)
- [Discrete Distributions](Discrete-Distributions)
