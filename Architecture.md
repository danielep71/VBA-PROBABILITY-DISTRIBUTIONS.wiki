# 🏗️ Architecture

The repository is structured as a **layered numerical system**, not as an arbitrary collection of worksheet wrappers.

---

## 🎯 Design goals

The architecture is designed to achieve the following simultaneously:

- numerical transparency;
- explicit and reusable kernels;
- stable tail behavior;
- clean public/private separation;
- consistent error policy;
- deterministic validation;
- maintainable expansion of the public API.

---

## 🧱 Layer model

```mermaid
flowchart TB
    A[Layer 1<br/>Core numerical infrastructure] --> B[Layer 2<br/>Special functions]
    B --> C1[Layer 3A<br/> Normal family]
    B --> C2[Layer 3B<br/> t / Chi-square / F family]
    B --> C3[Layer 3C<br/> Continuous family]
    B --> C4[Layer 3D<br/> Discrete family]
    C1 --> D[Layer 4<br/> Regression harness]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E[Layer 5A<br/> Excel CI]
    C1 --> F[Layer 5B<br/> External benchmark]
    C2 --> F
    C3 --> F
    C4 --> F
```

---

## 1️⃣ Layer 1 — Core numerical infrastructure

Module: `M_STATS_PROBDIST_CORE`

This is the foundation.

It provides:

- mathematical constants;
- finite-value predicates;
- supported-magnitude predicates;
- guarded arithmetic (`TryAdd`, `TryMultiply`, `TryDivide`, etc.);
- stable elementary helpers such as `PROB_Log1p` and `PROB_Expm1`;
- the shared inverse-normal raw seed;
- diagnostic-status helpers.

### Why this layer matters

It gives every higher module a common contract for:

- overflow detection;
- underflow policy;
- finiteness rules;
- status reporting;
- consistent edge handling.

Without this layer, each family module would need to re-solve the same engineering problems independently.

---

## 2️⃣ Layer 2 — Special functions

Module: `M_STATS_PROBDIST_SPECIALFUNCS`

This layer contains the reusable mathematical kernels.

Examples:

- log-gamma;
- stable half-step log-gamma differences;
- log-beta;
- regularized incomplete beta;
- inverse regularized incomplete beta;
- regularized incomplete gamma `P` and `Q`;
- inverse regularized incomplete gamma;
- supporting approximations such as Stirling error.

### Why this layer matters

Many apparently different probability distributions are built from the same deeper primitives.

Examples:

- Student t, F, Beta, and Binomial all depend on incomplete-beta structures.
- Gamma, Chi-square, Poisson, and Exponential depend on incomplete-gamma structures.

This layer therefore prevents duplication and keeps numerical improvements reusable.

---

## 3️⃣ Layer 3 — Distribution families

These are the public worksheet-facing modules:

- `M_STATS_PROBDIST_NORMALFAMILY`
- `M_STATS_PROBDIST_TFAMILY`
- `M_STATS_PROBDIST_CONTINUOUS`
- `M_STATS_PROBDIST_DISCRETE`

They are responsible for:

- public parameter validation;
- support-edge logic;
- direct-tail construction;
- inverse wrappers;
- public naming and API consistency;
- mapping numerical outcomes to worksheet-safe `CVErr` results.

### Separation by family

#### Normal family
Handles:

- Standard Normal;
- Normal;
- Lognormal.

#### t-family
Handles:

- Student t;
- Chi-square;
- F.

#### Continuous family
Handles:

- Gamma;
- Beta;
- Exponential;
- Weibull;
- Uniform.

#### Discrete family
Handles:

- Binomial;
- Poisson;
- Geometric;
- Negative Binomial;
- Hypergeometric;
- Discrete Uniform.

---

## 4️⃣ Layer 4 — Regression harness

Module: `M_STATS_PROBDIST_TEST`

This is the authoritative VBA validation layer.

It covers:

- known-value checks;
- exact constants;
- identity checks;
- symmetry and complement tests;
- inverse round-trips;
- support boundaries;
- error-code contracts;
- named regressions for fixed defects.

It is designed to answer a practical question:

> “If I change the code, what behavior can I prove still works?”

---

## 5️⃣ Layer 5 — Assurance infrastructure

There are two separate assurance channels beyond the VBA tests.

### A. Excel CI

A self-hosted Windows runner imports the modules into desktop Excel and runs the regression harness automatically.

### B. External benchmark and accuracy contracts

A separate benchmark system compares exported VBA results with independently generated high-precision references and evaluates them against regime-aware thresholds.

---

## 🧠 Public/private philosophy

### Public surface

The public surface is the `K_STATS_*` API.

This surface is intended to be:

- stable;
- explicit;
- documented;
- worksheet-safe.

### Internal helpers

The `PROB_*` helpers are project-internal numerical infrastructure.

They are intended to be:

- reusable;
- auditable;
- isolated from worksheet exposure;
- improvable without breaking the public API unnecessarily.

---

## 🛠️ Why the architecture is strong

| Architectural trait | Benefit |
|---|---|
| Shared core layer | consistent arithmetic and diagnostic behavior |
| Reusable special functions | less duplication, easier maintenance |
| Family modules | clear ownership of parameterization and wrappers |
| Separate tests | easier regression protection |
| Separate benchmark pipeline | independent numerical evidence |
| CI isolation | repeatability in a real Excel environment |

---

## 🚫 Explicit non-goals

This repository does **not** try to become:

- a full scientific-computing ecosystem;
- a matrix-algebra package;
- a multivariate statistics framework;
- an arbitrary-precision engine.

Those directions would change the architecture significantly and are intentionally kept outside the current scope.

---

## 🔎 See also

- [Module Reference](Module-Reference)
- [Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
