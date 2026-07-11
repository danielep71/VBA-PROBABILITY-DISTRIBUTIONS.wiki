# 📚 VBA Probability Distributions Wiki

<p align="center">
  <b>Technical and statistical documentation for the native Excel VBA distribution library</b>
</p>

<p align="center">
  <img alt="Modules" src="https://img.shields.io/badge/Modules-6-217346">
  <img alt="Distributions" src="https://img.shields.io/badge/Distributions-10-6f42c1">
  <img alt="Worksheet UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-58-00A3E0">
  <img alt="Internal routines" src="https://img.shields.io/badge/Numerical_Kernels-26-orange">
  <img alt="Test procedures" src="https://img.shields.io/badge/Test_Procedures-89-brightgreen">
</p>

---

## 🧭 Start here

| Destination | What it contains |
|---|---|
| [🚀 Getting Started](Getting-Started) | Import, compile, first formulas and first VBA calls |
| [🏗️ Architecture](Architecture) | Layering, visibility and dependency contracts |
| [🧱 Module Reference](Module-Reference) | Technical implementation guide for all six modules |
| [🧩 API Reference](API-Reference) | Complete worksheet and project-scoped API |
| [✅ Testing and Regression Harness](Testing-and-Regression-Harness) | How to validate a release |

## 🧱 Technical module pages

| Module | Technical focus |
|---|---|
| [🧮 `M_STATS_PROBDIST_CORE`](Module-M_STATS_PROBDIST_CORE) | IEEE finiteness, magnitude policy, guarded arithmetic, `Log1p`, `Expm1`, Acklam seed |
| [🧠 `M_STATS_PROBDIST_SPECIALFUNCS`](Module-M_STATS_PROBDIST_SPECIALFUNCS) | Lanczos, stable `LogBeta`, Loader combinatorics, incomplete beta/gamma and inverses |
| [🔔 `M_STATS_PROBDIST_NORMALFAMILY`](Module-M_STATS_PROBDIST_NORMALFAMILY) | Hart/West tails, Acklam + Halley, interval probabilities and Lognormal moments |
| [📐 `M_STATS_PROBDIST_TFAMILY`](Module-M_STATS_PROBDIST_TFAMILY) | Student t region logic, Gamma/Beta transformations and F log-ratio reconstruction |
| [📊 `M_STATS_PROBDIST_CONTINUOUS`](Module-M_STATS_PROBDIST_CONTINUOUS) | Gamma, Beta, Exponential, Weibull and full-range Uniform |
| [✅ `M_STATS_PROBDIST_TEST`](Module-M_STATS_PROBDIST_TEST) | Assertions, tolerances, suite order and regression registry |

## 📊 Distribution guides

- [🔔 Normal and Lognormal Family](Normal-and-Lognormal-Family)
- [📐 Student t, Chi-square and F Family](StudentT-ChiSquare-and-F-Family)
- [📊 Continuous Distributions](Continuous-Distributions)

## 🧠 Numerical-engineering guides

- [🧠 Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)
- [🎯 Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [🧯 Error Handling and Diagnostics](Error-Handling-and-Diagnostics)

## 🧪 Development and support

- [✅ Testing and Regression Harness](Testing-and-Regression-Harness)
- [🛠️ Troubleshooting](Troubleshooting)
- [🔧 Coding Style and Contributing](Coding-Style-and-Contributing)

## 🏗️ Repository calculation flow

```mermaid
flowchart TD
    USER["Worksheet / VBA caller"] --> FAMILY["Distribution-family UDF"]
    FAMILY --> CORE["Core numerical primitives"]
    FAMILY --> SPECIAL["Special-function kernels"]
    SPECIAL --> CORE
    TEST["Consolidated tests"] --> FAMILY
    TEST --> SPECIAL
    TEST --> CORE
```

> [!TIP]
> Use the family guides to understand the statistics. Use the module pages to understand exactly how the VBA implementation evaluates each distribution.
