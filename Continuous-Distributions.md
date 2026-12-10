# 🌊 Continuous Distributions

Module: `M_STATS_PROBDIST_CONTINUOUS`

This module contains the public worksheet-facing APIs for the continuous families that are not grouped into the Normal or t-family modules.

---

## 📘 Families covered

- Gamma
- Beta
- Exponential
- Weibull
- Uniform

---

## 📚 Public surface summary

| Distribution | Density | CDF | Survival | Inverse CDF | Moments |
|---|:---:|:---:|:---:|:---:|---|
| Gamma | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Beta | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Exponential | ✅ | ✅ | ✅ | ✅ | — |
| Weibull | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Uniform | ✅ | ✅ | ✅ | ✅ | — |

---

## 🎛️ How the parameters change the shape

![Six small multiples, one parameter varied at a time with three values each. Normal Mean shifts the curve. Normal StdDev widens it and lowers the peak. Student t DegreesFreedom thins the tails as it grows and approaches the Normal. Gamma Shape moves the curve from an exponential shape to a nearly symmetric hump. Gamma ScaleParam stretches the horizontal axis without changing the shape. Poisson Mean shifts and spreads the probability mass. A table summarises each effect.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/parameter-effects.png)

One parameter varied at a time, the others fixed. The curves use standard textbook formulas and every plotted point is checked against an 80-digit mpmath reference; the function and parameter names are checked against the public API. The figure is an illustration, not an Excel run.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/parameter-effects.svg) · [Accessible explanation, worksheet mapping and generator](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/parameter-effects.md)

---

## 1️⃣ Gamma

### Parameterization

- `Shape`
- `Scale`

The API uses **scale**, not rate.

### Numerical basis

Gamma probabilities reuse the incomplete-gamma kernels from `SPECIALFUNCS`.

### Why it matters

Gamma is a building block for:

- waiting-time models;
- severity models;
- Bayesian priors;
- Chi-square relationships.

---

## 2️⃣ Beta

### Parameterization

- `Alpha`
- `Beta`

Support is `[0, 1]`.

### Numerical basis

Beta functions rely on stable log-beta normalization and incomplete-beta kernels.

### Why it matters

Beta is central in:

- bounded-probability models;
- Bayesian priors;
- proportion modeling;
- F and Student t relationships.

### Special note

The repository treats balanced and unbalanced Beta regimes explicitly in the external benchmark contracts.

---

## 3️⃣ Exponential

### Parameterization

- `Lambda` = **rate** parameter

### Numerical basis

The Exponential family is mathematically simple but numerically still benefits from explicit boundary and underflow/overflow policy.

---

## 4️⃣ Weibull

### Parameterization

- `Shape`
- `Scale`

### Numerical basis

The Weibull moments use stable log-domain reconstruction for large shape parameters.

### Why it matters

Weibull is widely used in reliability, duration, and lifetime modeling.

---

## 5️⃣ Uniform

### Parameterization

- `LowerBound`
- `UpperBound`

with `LowerBound < UpperBound`.

### Numerical basis

The implementation uses stable scaled coordinates and a numerically sound inverse construction across the full supported range.

---

## 🎯 Why direct survival functions are exposed

All these families include direct survival functions because even mathematically simple complements can be numerically poor when the cumulative probability is extremely close to one.

---

## 🧪 Typical use cases

- continuous severity and duration modeling;
- bounded probability models;
- simulation and inverse-transform workflows;
- actuarial and reliability exercises;
- numerical demonstrations in teaching;
- independent model-validation calculations.

---

## 🔎 Related pages

- [Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)
- [Probability Lab — Parameter Effects](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#parameter-effects) — exploratory browser view of how parameters move a curve (not certified)
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
