# 🧱 Module Reference

<p align="center">
  <b>Technical implementation guide to every VBA module in the numerical stack</b>
</p>

<p align="center">
  <img alt="Modules" src="https://img.shields.io/badge/Modules-6-217346">
  <img alt="Worksheet UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-58-00A3E0">
  <img alt="Internal kernels" src="https://img.shields.io/badge/Internal_Kernels-26-orange">
  <img alt="Tests" src="https://img.shields.io/badge/Test_Procedures-89-brightgreen">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-Layered-6f42c1">
</p>

---

## 🧭 Module map

| Glyph | Module | Procedures | Role | Worksheet-visible |
|---|---|---:|---|---:|
| 🧮 | [`M_STATS_PROBDIST_CORE`](Module-M_STATS_PROBDIST_CORE) | 13 | Constants, predicates, guarded arithmetic, compensated elementary functions and raw normal-inverse seed | No |
| 🧠 | [`M_STATS_PROBDIST_SPECIALFUNCS`](Module-M_STATS_PROBDIST_SPECIALFUNCS) | 13 | Log-gamma, log-beta, incomplete beta/gamma and inverse kernels | No |
| 🔔 | [`M_STATS_PROBDIST_NORMALFAMILY`](Module-M_STATS_PROBDIST_NORMALFAMILY) | 26 | Standard Normal, Normal and Lognormal worksheet API plus private tail kernels | Yes |
| 📐 | [`M_STATS_PROBDIST_TFAMILY`](Module-M_STATS_PROBDIST_TFAMILY) | 25 | Student t, Chi-square and F worksheet API plus safeguarded inverse solvers | Yes |
| 📊 | [`M_STATS_PROBDIST_CONTINUOUS`](Module-M_STATS_PROBDIST_CONTINUOUS) | 36 | Gamma, Beta, Exponential, Weibull and continuous Uniform worksheet API | Yes |
| ✅ | [`M_STATS_PROBDIST_TEST`](Module-M_STATS_PROBDIST_TEST) | 89 | Consolidated assertions, reference values and regression registry | Macros |

## 🏗️ Dependency direction

```mermaid
flowchart BT
    CORE["🧮 CORE<br/>elementary numerics"]
    SF["🧠 SPECIALFUNCS<br/>beta / gamma kernels"]
    NF["🔔 NORMALFAMILY"]
    TF["📐 TFAMILY"]
    CN["📊 CONTINUOUS"]
    TEST["✅ TEST"]

    SF --> CORE
    NF --> CORE
    TF --> CORE
    TF --> SF
    CN --> CORE
    CN --> SF

    TEST --> CORE
    TEST --> SF
    TEST --> NF
    TEST --> TF
    TEST --> CN
```

> [!IMPORTANT]
> Dependency arrows point downward toward reusable infrastructure. The core and special-function modules must never depend on a distribution-family module.

## 🎯 Statistical responsibility by layer

| Layer | Owns | Does not own |
|---|---|---|
| Elementary numerics | IEEE finiteness, supported-magnitude policy, overflow-safe arithmetic, `Log1p`, `Expm1`, inverse-normal seed | Distribution support, moments, worksheet errors |
| Special functions | Beta/gamma/logarithmic kernels, convergence, tail orientation, safeguarded inversion | Public parameterization and Excel-facing validation |
| Distribution families | Statistical parameterization, support edges, transformations, moments, public error mapping | Duplicated special-function algorithms |
| Test harness | Numerical contracts, reference grids, identities, round-trips and regression defects | Production calculations |

## 🔗 Detailed pages

- [🧮 Core numerical infrastructure](Module-M_STATS_PROBDIST_CORE)
- [🧠 Special-function engine](Module-M_STATS_PROBDIST_SPECIALFUNCS)
- [🔔 Normal and Lognormal implementation](Module-M_STATS_PROBDIST_NORMALFAMILY)
- [📐 Student t, Chi-square and F implementation](Module-M_STATS_PROBDIST_TFAMILY)
- [📊 Other continuous distributions](Module-M_STATS_PROBDIST_CONTINUOUS)
- [✅ Consolidated test harness](Module-M_STATS_PROBDIST_TEST)
