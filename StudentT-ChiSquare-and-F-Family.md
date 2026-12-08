# 🧪 Student t, Chi-square, and F Family

Module: `M_STATS_PROBDIST_TFAMILY`

This family groups the classical test-statistic distributions.

How the parameters change the shape of the Normal, Student t, Gamma and Poisson curves: [Parameter effects](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/parameter-effects.md).

---

## 📘 Public functions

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

## 🧠 Numerical foundations

### Student t

The Student t family is closely tied to the regularized incomplete beta function. The implementation uses the appropriate transformed representation rather than expanding directly in a numerically fragile way.

### Chi-square

Chi-square probabilities are closely related to regularized incomplete gamma functions.

### F

The F family is also built from incomplete-beta structures. Stable evaluation is especially important when degrees of freedom are very different in scale.

---

## 🎯 Direct upper tails

All three families expose **direct survival functions**.

This is important because statistical use cases often care more about right-tail significance levels than about central cumulative probabilities.

Examples:

- `P(T > t)`
- `P(Χ² > x)`
- `P(F > f)`

Using direct survival functions preserves numerically small tail probabilities that may be lost if they are reconstructed as `1 - CDF`.

---

## 📐 Parameterization notes

| Distribution | Parameters |
|---|---|
| Student t | `X`, `DegreesFreedom` |
| Chi-square | `X`, `DegreesFreedom` |
| F | `X`, `DegreesFreedom1`, `DegreesFreedom2` |

The degrees of freedom are not restricted to integers. They are treated as positive real values within the documented numerical domain.

---

## 🛠️ Typical applications

- hypothesis testing;
- significance thresholds;
- confidence-interval work;
- model-validation comparisons;
- educational use in statistics and econometrics;
- quality-control and goodness-of-fit workflows.

---

## 🖼️ Student t in the demo workbook

The Risk sheet of the demo workbook compares value at risk and expected shortfall under a Normal and a Student t with 4 degrees of freedom at the same variance: the heavier t tail moves both measures.

![Risk sheet: value at risk and expected shortfall of a 1,000,000 position over 10 days at 99%, Normal against Student t with 4 degrees of freedom at the same variance, the loss densities with both VaR lines, and P(L > x) on a log scale.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-risk.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

## ⚠️ Numerical notes

### Student t

The far tails and very small degrees of freedom deserve special care. The module includes explicit handling for these regimes.

The cumulative, survival and inverse functions have a validated envelope for the degrees of freedom and return `#NUM!` beyond it. At large degrees of freedom a dedicated route serves part of the domain; where the incomplete-beta route serves the rest, the limitations register records what is characterized rather than guaranteed, including the seams between the routes. See [Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains) and the [numerical limitations register](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/v1.0.0/benchmark/numerical_limitations.csv).

### Chi-square

Large degrees of freedom are supported through stable gamma-based constructions rather than through unstable direct formulas, up to the validated envelope; beyond it the function returns `#NUM!`.

### F

Extreme degree-of-freedom imbalance is a known sensitive regime. The benchmark system treats F with regime-aware contracts and documents the validated range explicitly.

---

## 🔎 Related pages

- [Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
