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
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
