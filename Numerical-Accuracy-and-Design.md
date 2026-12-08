# 📏 Numerical Accuracy and Design

This page explains the guiding numerical principles behind the repository.

---

## 🎯 Core design philosophy

The project aims for:

- **transparent algorithms**;
- **stable tails**;
- **explicit domains**;
- **auditable behavior**;
- **measured rather than asserted accuracy**.

It does **not** rely on broad, unqualified claims such as “machine precision everywhere.”

---

## 1️⃣ Why direct tails matter

A mathematically true identity can still be numerically poor.

### Example

```text
Survival(x) = 1 - CDF(x)
```

If `CDF(x)` has rounded to exactly `1`, then the computed survival becomes `0` even if the true upper tail is still representable.

This is why the repository exposes direct survival functions for all the important families.

![Relative error of 1 − F(z) and of direct Survival for the Standard Normal upper tail, z from 0 to 40, against an 80-digit reference. 1 − F(z) loses accuracy as z grows and rounds to zero at z = 8.3; direct Survival stays below 2e-13 up to z = 37, loses digits in the subnormal range from about z = 37.5 and is zero from z = 38.5. A table gives four worked values and a panel shows a Poisson log-probability that stays representable when the probability underflows.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/tail-aware.png)

Subtracting a rounded cumulative probability from one loses the upper tail long before it leaves the Double range; computing the tail directly keeps it until it truly underflows. Illustration in binary64, not a certified result.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/tail-aware.svg) · [Accessible explanation, worked values and generator](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/tail-aware.md)

---

## 🖼️ Direct tails in the demo workbook

The Tails sheet of the demo workbook sets the direct survival path against `1 - CDF` for the Standard Normal from z = 1 to 40: the first keeps about 16 correct digits, the second falls to 0 near depth 16.

![Extreme Tails sheet: the Standard Normal upper tail from z = 1 to 40, correct digits of the direct survival path staying near 16 while 1 - CDF falls to 0 near depth 16, and the log10 of the values down to the Double range limit 2.2E-308.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-tails.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

## 2️⃣ Why direct inverse survival matters

Similarly:

```text
InverseSurvival(q) = InverseCDF(1 - q)
```

can fail when `q` is so small that `1 - q` rounds to `1`.

The Normal family therefore exposes direct inverse-survival functions.

---

## 3️⃣ Why `Log1p` and `Expm1` matter

Quantities such as:

- `log(1 + x)` for very small `x`, or
- `exp(x) - 1` for very small `x`

can lose significant digits when implemented naïvely.

The repository therefore uses dedicated stable helpers:

- `PROB_Log1p`
- `PROB_Expm1`

These are important in:

- lognormal parameter work;
- geometric probabilities;
- interval calculations;
- small-increment transformations.

---

## 4️⃣ Log-domain design

Many probability expressions are better handled in log space.

Examples:

- `LogPMF` for discrete probabilities;
- log-gamma and log-beta normalization;
- stable multiplication/division through logarithmic re-expression;
- avoiding intermediate overflow or underflow.

This does not eliminate every numerical challenge, but it moves many problems into a more controlled regime.

---

## 5️⃣ Loader-style mass calculations

For Binomial and Poisson masses, the repository uses deviance/Stirling-error arrangements inspired by Catherine Loader’s approach.

This improves stability compared with naïve factorial-based formulas, especially away from small toy examples.

---

## 6️⃣ Stable kernel reuse

The project avoids redundant ad-hoc formulas where a stable common kernel exists.

Examples:

- incomplete beta reused by Beta, Student t, F, Binomial, Negative Binomial;
- incomplete gamma reused by Gamma, Chi-square, Poisson.

This improves coherence and reduces the chance that one family silently drifts away from another mathematically related one.

---

## 7️⃣ Honest domain policy

The library distinguishes between:

- mathematical validity;
- representability in `Double`;
- the supported operating range of the current implementation.

If a request falls outside the supported implementation domain, the library returns `#NUM!` rather than pretending to support it.

This is a strength, not a weakness.

---

## 8️⃣ Regime-aware accuracy contracts

Different numerical regions require different error metrics.

Examples:

| Region | Appropriate metric |
|---|---|
| central probabilities | relative or absolute output error |
| small tails | relative tail error |
| inverse functions | quantile error and/or tail residual |
| log-kernels | absolute error in log space |
| discrete inverses | exact quantile or absolute-step correctness |

A single tolerance across every family and every region is not a serious way to assess probability software.

---

## 9️⃣ Public error policy as numerical design

The error-return contract is part of the numerical design.

The project distinguishes:

- invalid domain;
- unsupported magnitude;
- predictable numerical overflow;
- non-convergence;
- unexpected runtime failure.

These are not all the same thing, and the code is designed to communicate that clearly.

---

## 🔟 Practical design stance

The project is not trying to outdo highly optimized compiled libraries in breadth or raw performance.

Its distinctive value is different:

- Excel/VBA-native deployment;
- transparent algorithms;
- explicit contracts;
- reproducible evidence;
- maintainability inside governed spreadsheet environments.

---

## 🧪 Evidence, not adjectives

A trustworthy numerical library should be supported by:

- regression tests;
- independent reference values;
- measured benchmark contracts;
- documented boundaries;
- visible failure policy.

That is the standard this repository aims to meet.

---

## 🔎 Related pages

- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
- [Error Handling and Diagnostics](Error-Handling-and-Diagnostics)
- [Testing and Regression Harness](Testing-and-Regression-Harness)

---

## 🔗 Further reading

| Page | Covers |
|---|---|
| [🩺 Numerical Defects and Remediations](Numerical-Defects-and-Remediations) | the cancellation defects independent review found in this library, with measurements, root causes and remedies |
| [🚧 Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains) | the strict validated-domain policy and how each cap was measured |
| [🆚 Excel Comparison](Excel-Comparison) | what the design choices buy in practice, measured against Excel |
