# 📚 VBA Probability Distributions Wiki

<p align="center">
  <b>Technical documentation for the Excel VBA probability-distribution library</b>
</p>

<p align="center">
  <img alt="Worksheet UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-58-00A3E0">
  <img alt="Internal kernels" src="https://img.shields.io/badge/Internal_Kernels-26-orange">
  <img alt="Tests" src="https://img.shields.io/badge/Test_Runners-5-brightgreen">
</p>

---

## 🧭 Documentation map

```mermaid
flowchart TD
    HOME[Wiki Home] --> START[Getting Started]
    HOME --> ARCH[Architecture]
    HOME --> API[API Reference]
    HOME --> FAM[Distribution Families]
    HOME --> NUM[Numerical Design]
    HOME --> TEST[Testing]
    HOME --> OPS[Troubleshooting / Contributing]

    FAM --> NORMAL[Normal & Lognormal]
    FAM --> TF[Student t / Chi-square / F]
    FAM --> CONT[Gamma / Beta / Exponential / Weibull / Uniform]

    NUM --> SPECIAL[Special Functions]
    NUM --> ERR[Error Handling]
```

## 🚀 Start here

1. [Getting Started](Getting-Started.md)
2. [Architecture](Architecture.md)
3. [API Reference](API-Reference.md)
4. [Testing and Regression Harness](Testing-and-Regression-Harness.md)

## 📊 Distribution-family guides

- [Normal and Lognormal Family](Normal-and-Lognormal-Family.md)
- [Student t, Chi-square and F Family](StudentT-ChiSquare-and-F-Family.md)
- [Continuous Distributions](Continuous-Distributions.md)

## 🧠 Numerical-engineering guides

- [Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels.md)
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design.md)
- [Error Handling and Diagnostics](Error-Handling-and-Diagnostics.md)

## 🧪 Development and support

- [Testing and Regression Harness](Testing-and-Regression-Harness.md)
- [Troubleshooting](Troubleshooting.md)
- [Coding Style and Contributing](Coding-Style-and-Contributing.md)

---

## 🧱 Module inventory

| Module | Role | Worksheet visible |
|---|---|---:|
| `M_STATS_PROBDIST_CORE` | Shared constants and elementary numerical primitives | No |
| `M_STATS_PROBDIST_SPECIALFUNCS` | Incomplete beta/gamma and logarithmic special functions | No |
| `M_STATS_PROBDIST_NORMALFAMILY` | Standard Normal, Normal and Lognormal UDFs | Yes |
| `M_STATS_PROBDIST_TFAMILY` | Student t, Chi-square and F UDFs | Yes |
| `M_STATS_PROBDIST_CONTINUOUS` | Gamma, Beta, Exponential, Weibull and Uniform UDFs | Yes |
| `M_STATS_PROBDIST_TEST` | Consolidated test harness | Macros only |

---

## 🔗 Naming conventions

```text
K_STATS_*   Worksheet-facing statistical functions
PROB_*      Project-scoped numerical helpers and kernels
Test_*      Public test runners
```

The distinction is intentional. End users normally call `K_STATS_*`; library maintainers and sibling modules use `PROB_*`.
