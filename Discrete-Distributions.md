# 🎲 Discrete Distributions

Module: `M_STATS_PROBDIST_DISCRETE`

This page documents the discrete probability layer.

How the parameters change the shape of the Normal, Student t, Gamma and Poisson curves: [Parameter effects](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/parameter-effects.md).

---

## 🌟 Families covered

- Binomial
- Poisson
- Geometric
- Negative Binomial
- Hypergeometric
- Discrete Uniform

---

## 📚 Public surface summary

| Distribution | PMF | LogPMF | CDF | Survival | Inverse CDF | Moments |
|---|:---:|:---:|:---:|:---:|:---:|---|
| Binomial | ✅ | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Poisson | ✅ | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Geometric | ✅ | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Negative Binomial | ✅ | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Hypergeometric | ✅ | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |
| Discrete Uniform | ✅ | ✅ | ✅ | ✅ | ✅ | Mean, variance, standard deviation |

---

## 🧠 Discrete design principles

The discrete layer follows several explicit design rules:

1. **Counts are numeric worksheet inputs**, so they arrive as `Double`.
2. **Count-style arguments are truncated toward zero before validation**.
3. **Exact-integer and kernel-backed supported domains are enforced explicitly**.
4. **Right tails are computed directly**, not as complements.
5. **Inverse functions return the least integer whose CDF is at least the requested probability**.
6. **LogPMF functions are provided** where ordinary PMFs may underflow.

---

## 1️⃣ Binomial

### Parameterization

- `NumberSuccesses`
- `Trials`
- `ProbSuccess`

### Notes

- PMF and moments allow `ProbSuccess` in `[0,1]`.
- inverse CDF follows the usual open-probability convention `0 < p < 1`, and, as `BINOM.INV`, requires `ProbSuccess` in `(0, 1)`.
- cumulative and survival functions rely on incomplete-beta identities.
- PMF and LogPMF use a Loader-style deviance/Stirling arrangement for stability.

---

## 2️⃣ Poisson

### Parameterization

- `NumberEvents`
- `Mean`

where `Mean` is the Poisson intensity `λ`.

### Notes

- CDF and survival reuse incomplete-gamma identities.
- PMF and LogPMF use Loader-style deviance/Stirling arrangements.
- inverse search is controlled and tail-aware.

---

## 3️⃣ Geometric

### Parameterization

- `NumberFailures`
- `ProbSuccess`

This library uses the convention:

> the random variable counts **failures before the first success**.

So support starts at `0`.

### Notes

- PMF = `p * (1-p)^k`, with `ProbSuccess` in `(0, 1]`
- CDF and survival use stable `Log1p` / `Expm1` formulations.

---

## 4️⃣ Negative Binomial

### Parameterization

- `NumberFailures`
- `NumberSuccesses`
- `ProbSuccess`

This library uses the convention:

> the random variable counts **failures before the `NumberSuccesses`-th success**.

### Notes

- `NumberSuccesses >= 1`, and `ProbSuccess` in `(0, 1]`
- PMF / LogPMF reuse stable combinatorial structures
- CDF / survival reuse incomplete-beta kernels

---

## 5️⃣ Hypergeometric

### Parameterization

- `SampleSuccesses`
- `SampleSize`
- `PopulationSuccesses`
- `PopulationSize`

Sampling is **without replacement**.

### Notes

- argument feasibility is essential;
- PMF uses stable log-mass construction;
- CDF and survival sum the near tail through a successive-ratio recurrence;
- summation is explicitly budgeted.

---

## 6️⃣ Discrete Uniform

### Parameterization

- `X`
- `LowerBound`
- `UpperBound`

Support is all integers from `LowerBound` through `UpperBound`, inclusive.

### Special design notes

This family differs from the others in a few deliberate ways:

- bounds may be **negative**;
- bounds are **truncated toward zero** before support validation;
- PMF / LogPMF require an exact integer `X` to lie on the support;
- CDF and survival accept any finite real threshold `X` and use the mathematically correct step-function behavior;
- the inverse quantile respects the discrete jump structure directly.

---

## 📏 Supported-domain philosophy

The discrete family distinguishes between:

- the full exact-integer domain of IEEE-754 `Double` (`2^53 - 1`), and
- smaller domains imposed by the current cumulative kernels, inverse search budgets, or finite-population summation paths.

This is intentional. The project prefers **explicit, honest, tested domains** to implicit, fuzzy behavior.

---

## 🎯 Why `LogPMF` matters

Discrete PMFs can underflow to zero even when the mathematical probability is non-zero.

`LogPMF` provides a stable and useful alternative in such cases, especially for:

- likelihood work;
- log-likelihood accumulation;
- model fitting;
- rare-event probabilities;
- control comparisons.

---

## 🧪 Practical use cases

- default-count models;
- event-frequency models;
- waiting-count models;
- over-dispersed count modeling;
- finite-population sampling;
- simple discrete scenario generation.

---

## 🖼️ In the demo workbook

The Discrete sheet of the demo workbook reads one threshold of a Binomial count five ways, exactly, at most, fewer than, at least and more than k, each with its formula, and shows that discrete quantiles are steps.

![Discrete sheet: a Binomial with n = 100 and p = 0.02, the probability of exactly, at most, fewer than, at least and more than k = 5 defaults with each formula, the quantile at q = 0.99, and bar charts of the mass and the cumulative steps.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-discrete.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

## 🔎 Related pages

- [Testing and Regression Harness](Testing-and-Regression-Harness)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
- [Error Handling and Diagnostics](Error-Handling-and-Diagnostics)
- [Probability Lab — Discrete module](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#discrete) — exploratory browser view of thresholds and quantile jumps (not certified)
