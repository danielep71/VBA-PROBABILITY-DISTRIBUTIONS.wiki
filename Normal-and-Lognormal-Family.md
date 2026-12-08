# 🔔 Normal and Lognormal Family

This module provides the public API for the Standard Normal, Normal, and Lognormal families.

Module: `M_STATS_PROBDIST_NORMALFAMILY`

---

## 🌟 Why this family matters

The Gaussian family is central to:

- finance and risk analytics;
- z-score standardization;
- simulation and inverse-transform methods;
- hypothesis testing;
- teaching numerical stability;
- modeling lognormal quantities such as positive prices or severities.

It is also where the numerical importance of **direct tails** is easiest to demonstrate.

How the parameters change the shape of the Normal, Student t, Gamma and Poisson curves: [Parameter effects](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/parameter-effects.md).

---

## 📘 Public functions

### Standard Normal

| Function | Purpose |
|---|---|
| `K_STATS_NormalStandard_Density(z)` | standard normal PDF |
| `K_STATS_NormalStandard_Cumulative(z)` | standard normal CDF |
| `K_STATS_NormalStandard_Survival(z)` | direct upper-tail probability |
| `K_STATS_NormalStandard_InverseCumulative(p)` | standard normal quantile |
| `K_STATS_NormalStandard_InverseSurvival(q)` | direct upper-tail quantile |
| `K_STATS_NormalStandard_IntervalProbability(a,b)` | stable `P(a ≤ Z ≤ b)` |
| `K_STATS_NormalStandard_InverseCumulativeFast(p)` | fast lower-accuracy inverse helper |

### General Normal

| Function | Purpose |
|---|---|
| `K_STATS_Normal_Density(x, Mean, StdDev)` | Normal PDF |
| `K_STATS_Normal_Cumulative(x, Mean, StdDev)` | Normal CDF |
| `K_STATS_Normal_Survival(x, Mean, StdDev)` | direct upper-tail probability |
| `K_STATS_Normal_InverseCumulative(p, Mean, StdDev)` | Normal quantile |
| `K_STATS_Normal_InverseSurvival(q, Mean, StdDev)` | direct upper-tail quantile |
| `K_STATS_Normal_IntervalProbability(a,b,Mean,StdDev)` | stable interval probability |
| `K_STATS_Normal_ZScore(x, Mean, StdDev)` | standardized z-score |

### Lognormal

| Function | Purpose |
|---|---|
| `K_STATS_Lognormal_Density(x, MeanLog, StdDevLog)` | Lognormal PDF |
| `K_STATS_Lognormal_Cumulative(x, MeanLog, StdDevLog)` | Lognormal CDF |
| `K_STATS_Lognormal_Survival(x, MeanLog, StdDevLog)` | direct upper-tail probability |
| `K_STATS_Lognormal_InverseCumulative(p, MeanLog, StdDevLog)` | Lognormal quantile |
| `K_STATS_Lognormal_InverseSurvival(q, MeanLog, StdDevLog)` | direct upper-tail quantile |
| `K_STATS_Lognormal_Mean(MeanLog, StdDevLog)` | arithmetic mean |
| `K_STATS_Lognormal_Variance(MeanLog, StdDevLog)` | variance |
| `K_STATS_Lognormal_StdDev(MeanLog, StdDevLog)` | standard deviation |
| `K_STATS_Lognormal_ParametersFromMeanStdDev(Mean, StdDev, ...)` | recover log-space parameters |

---

## 🧠 Numerical methods

### Standard Normal CDF

Implemented through a stable approximation strategy with explicit tail orientation. The CDF and survival use the shared upper-tail kernel `PROB_NormalUpperTail`, which returns the tail to full relative precision wherever it is a normal `Double` (#72). The implementation avoids naïve use of a central formula everywhere.

### Standard Normal survival

Implemented directly, not as:

```text
1 - Φ(z)
```

This prevents catastrophic cancellation in far-right tails.

### Standard Normal inverse

Uses an Acklam-style seed with controlled refinement.

`K_STATS_NormalStandard_InverseCumulativeFast` uses the raw, unrefined Acklam kernel for speed. It returns a `Double`, has no `Status` argument and never returns an error value: a probability at or below 0 or at or above 1 is moved slightly inside the interval. It is less accurate than the refined inverse; use it only when the probability has already been validated.

### Interval probabilities

The public interval helpers avoid unstable direct subtraction when there is a better branch.

### Lognormal stability

Lognormal formulas use stable `Log1p` / `Expm1`-aware paths where relevant so that arithmetic transformations do not lose precision unnecessarily.

---

## 🎯 Why direct survival and inverse survival matter

### Forward direction

The identity:

```text
Survival(z) = 1 - CDF(z)
```

is mathematically true but can be numerically disastrous when the CDF rounds to one.

### Reverse direction

The identity:

```text
InverseSurvival(q) = InverseCDF(1 - q)
```

can fail when `q` is so small that `1 - q` rounds to exactly `1`.

This family therefore exposes **both** direct survival and direct inverse-survival functions.

---

## 📐 Parameterization

### Normal

- `Mean` is the location parameter.
- `StdDev` is the standard deviation and must be strictly positive.

### Lognormal

- `MeanLog` and `StdDevLog` refer to the Normal distribution of `Log(X)`.
- They are **not** the arithmetic mean and standard deviation of `X`.

This distinction is crucial in practical work.

---

## 🧪 Typical use cases

- value-at-risk approximations;
- z-score transformations;
- simulation via inverse CDF;
- Black-style pedagogical examples;
- tail-threshold calculations;
- teaching the numerical difference between CDF subtraction and direct survival.

---

## 🔎 Related pages

- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
- [API Reference](API-Reference)
