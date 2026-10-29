# 📊 VBA Probability Distributions

> ### A premium, transparent, tail-aware numerical probability library for pure Excel VBA
>
> **Native special-function kernels · Stable probability algorithms · Direct survival functions · Safeguarded inverses · Continuous and discrete distributions · Regression and accuracy contracts**

<div align="center">

[![Excel VBA](https://img.shields.io/badge/Excel_VBA-Pure_VBA-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS)
[![Pure VBA](https://img.shields.io/badge/Implementation-Pure_VBA-00599C?style=for-the-badge)](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS)
[![Tail API](https://img.shields.io/badge/Tail_API-Direct_Survival-c2185b?style=for-the-badge)](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/wiki/Numerical-Accuracy-and-Design)
[![Excel CI](https://img.shields.io/badge/Excel_Regression-CI_Workflow_Included-d97706?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/wiki/Excel-VBA-CI)
[![Accuracy Gate](https://img.shields.io/badge/Accuracy-Regime_Aware-6f42c1?style=for-the-badge)](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/wiki/Benchmarking-and-Accuracy-Contracts)
[![Contracts](https://img.shields.io/badge/Accuracy_Contracts-165_Active-0f766e?style=for-the-badge)](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/wiki/Evidence-and-Provenance)
[![Holdout](https://img.shields.io/badge/Holdout-80_Validated-4c1d95?style=for-the-badge)](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/wiki/Evidence-and-Provenance)

</div>

---

<div align="center">

### 📐 Assurance at a glance

| | |
|---:|:---|
| **112** | worksheet-facing `K_STATS_` functions across **17** distribution surfaces |
| **909** | deterministic VBA assertions passed in the retained exact-source Excel runtime result |
| **165** | active accuracy contracts against 50-digit references (166 registry rows) |
| **80** | of those additionally validated on an **independent holdout** |
| **2,088** | rows in the accuracy grid; the separate holdout contains 559 rows |
| **[#31](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/31)** | tracker for open numerical and assurance release blockers |

</div>

---

**Evidence snapshot — 2026-09-30, source baseline `d2e1592`.** The latest retained Excel runtime result is 909/909 PASS on candidate `74041b3` (Excel 16.0 build 20228, 64-bit); the certified VBA bytes remain unchanged. This is not a new Excel run on the documentation commit. Main and holdout manifests are source-bound, but release export certification is incomplete: [#47](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/47) tracks the retained main-grid digest mismatch and [#29](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/29) tracks holdout export certification. The numerical gate is green with 36 unclaimed main-grid rows tracked by [#22](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/22). No stable release has been published; [#31](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/31) tracks readiness.

**Maintenance update — 2026-10-29, main `7c4afe8`.** The dated snapshot above is historical. [PR #67](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/pull/67) repaired #47 by preserving the raw export digest and separately binding committed LF bytes; the retained main-grid certificate now validates. Holdout export certification (#29), exact-release binding (#76), the 36-row coverage debt (#22) and the numerical/release work in #31 remain open. The 909/909 runtime result still belongs to candidate `74041b3`; no new Excel execution or final-release certification is claimed. Use the [generated current assurance block](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS#assurance-at-a-glance) for live evidence status.

The retained runtime evidence covers 64-bit Office; pure VBA is not certification of an untested 32-bit environment.

## ✨ What this Wiki covers

This Wiki is the **technical reference companion** to the repository.

It documents:

- the **public `K_STATS_*` worksheet and VBA API**;
- the **internal module architecture**;
- the **numerical methods** used in each family;
- the **supported domains and failure contracts**;
- the **regression harness and Excel CI workflow**;
- the **external benchmark and accuracy-contract system**;
- the **project boundaries**, roadmap, and contribution expectations.

> [!IMPORTANT]
> This is not a thin wrapper over Excel's statistical worksheet functions.
>
> The project implements its own reusable numerical stack: elementary safeguards, special functions, direct tails, inverse solvers, error classification, test coverage, and independent accuracy evidence.

---

## 🧭 Start here

### 👋 New to the repository?

1. Read **[Getting Started](Getting-Started)**
2. Review **[Architecture](Architecture)**
3. Browse **[API Reference](API-Reference)**
4. Run **[Testing and Regression Harness](Testing-and-Regression-Harness)**

### 🧠 Interested in the numerical internals?

- **[Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)** — the shared kernels every family reuses
- **[Numerical Accuracy and Design](Numerical-Accuracy-and-Design)** — why the algorithms are arranged the way they are
- **[Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains)** — measured regimes, runtime limits, and outstanding coverage work
- **[Numerical Defects and Remediations](Numerical-Defects-and-Remediations)** — what independent review found, and how it was fixed

### 🔍 Assessing whether to trust the library?

- **[Evidence and Provenance](Evidence-and-Provenance)** — how a measurement becomes a contract, and how it stays honest
- **[Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)** — contract structure, metrics and regimes
- **[Excel Comparison](Excel-Comparison)** — measured head-to-head against Excel's native functions

### 📦 Need family-specific documentation?

- **[Normal and Lognormal Family](Normal-and-Lognormal-Family)**
- **[Student t, Chi-square, and F Family](StudentT-ChiSquare-and-F-Family)**
- **[Continuous Distributions](Continuous-Distributions)**
- **[Discrete Distributions](Discrete-Distributions)**

---

## 🏗️ Library map

```mermaid
flowchart TD
    classDef entry fill:#217346,color:#ffffff,stroke:#185c37,stroke-width:2px
    classDef family fill:#eaf6ef,color:#172b1f,stroke:#217346,stroke-width:1.5px
    classDef kernel fill:#f5efff,color:#2d1b4e,stroke:#6f42c1,stroke-width:1.5px
    classDef core fill:#eef5ff,color:#102a43,stroke:#0969da,stroke-width:1.5px
    classDef test fill:#fff4e5,color:#4b2e00,stroke:#d97706,stroke-width:1.5px
    classDef assurance fill:#fff0f3,color:#4a1020,stroke:#c2185b,stroke-width:1.5px

    WS[Excel worksheet formulas]:::entry
    VBA[VBA analytical models]:::entry

    NF[M_STATS_PROBDIST_NORMALFAMILY]:::family
    TF[M_STATS_PROBDIST_TFAMILY]:::family
    CT[M_STATS_PROBDIST_CONTINUOUS]:::family
    DS[M_STATS_PROBDIST_DISCRETE]:::family

    SF[M_STATS_PROBDIST_SPECIALFUNCS]:::kernel
    CORE[M_STATS_PROBDIST_CORE]:::core
    TEST[M_STATS_PROBDIST_TEST]:::test

    CI[Windows + Excel regression workflow]:::assurance
    BENCH[External benchmark and accuracy contracts]:::assurance

    WS --> NF
    WS --> TF
    WS --> CT
    WS --> DS

    VBA --> NF
    VBA --> TF
    VBA --> CT
    VBA --> DS

    NF --> CORE
    TF --> SF
    TF --> CORE
    CT --> SF
    CT --> CORE
    DS --> SF
    DS --> CORE
    SF --> CORE

    TEST --> CORE
    TEST --> SF
    TEST --> NF
    TEST --> TF
    TEST --> CT
    TEST --> DS

    CI --> TEST
    BENCH --> NF
    BENCH --> TF
    BENCH --> CT
    BENCH --> DS
    BENCH --> SF
```

---

## 🌟 What makes the project distinctive

| Capability | Typical VBA helper set | This project |
|---|:---:|:---:|
| Native probability kernels | Rare | ✅ |
| Reusable incomplete-beta / incomplete-gamma | Rare | ✅ |
| Direct survival functions | Rare | ✅ |
| Direct inverse-survival functions | Rare | ✅ |
| Safeguarded inverse solvers | Rare | ✅ |
| Explicit supported-domain policy | Rare | ✅ |
| Worksheet-safe error mapping | Varies | ✅ |
| Diagnostic status text | Rare | ✅ |
| Consolidated deterministic test harness | Rare | ✅ |
| Excel-driven CI workflow | Rare | ✅ |
| Independent benchmark and accuracy contracts | Rare | ✅ |
| No dependency on WorksheetFunction runtime | Rare | ✅ |

---

## 📚 Wiki index

| Page | Purpose |
|---|---|
| [Getting Started](Getting-Started) | Installation, import order, first calls |
| [Architecture](Architecture) | Layering, module boundaries, design intent |
| [Module Reference](Module-Reference) | Responsibilities of each source module |
| [API Reference](API-Reference) | Public `K_STATS_*` catalogue |
| [Normal and Lognormal Family](Normal-and-Lognormal-Family) | Gaussian-family API and methods |
| [Student t, Chi-square, and F Family](StudentT-ChiSquare-and-F-Family) | Test-statistic distributions |
| [Continuous Distributions](Continuous-Distributions) | Gamma, Beta, Exponential, Weibull, Uniform |
| [Discrete Distributions](Discrete-Distributions) | Binomial, Poisson, Geometric, Negative Binomial, Hypergeometric, Discrete Uniform |
| [Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels) | Internal mathematical engine |
| [Numerical Accuracy and Design](Numerical-Accuracy-and-Design) | Stability strategies and design choices |
| [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts) | External evidence and measured thresholds |
| [Repository Structure](Repository-Structure) | Repository layout and artifact roles |
| [Error Handling and Diagnostics](Error-Handling-and-Diagnostics) | `CVErr` policy and `Status` conventions |
| [Testing and Regression Harness](Testing-and-Regression-Harness) | Manual and automated regression layers |
| [Excel VBA CI](Excel-VBA-CI) | Self-hosted runner workflow |
| [Troubleshooting](Troubleshooting) | Common issues and practical remedies |

---

## 🎯 Scope

The project intentionally focuses on **univariate probability distributions and the scalar numerical kernels needed to support them**.

Included:

- continuous distributions;
- discrete distributions;
- direct tails and inverse functions;
- reusable special functions;
- deterministic testing and benchmark evidence.

Explicitly out of scope for this repository:

- multivariate distributions;
- matrix and vector algebra;
- decompositions and linear solvers;
- covariance-matrix infrastructure;
- general linear-algebra utilities.

Those are a better fit for a separate future `K_MAT_*` project.

---

## 🚀 Next recommended pages

- **First-time setup** → [Getting Started](Getting-Started)
- **Public functions** → [API Reference](API-Reference)
- **Numerical engine** → [Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)
- **Validation evidence** → [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
