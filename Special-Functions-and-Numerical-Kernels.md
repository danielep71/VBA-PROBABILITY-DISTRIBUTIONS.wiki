# 🧠 Special Functions and Numerical Kernels

Module: `M_STATS_PROBDIST_SPECIALFUNCS`

This module is the reusable mathematical engine of the repository.

---

## 🎯 Purpose

Many distributions are different views of the same deeper kernels.

This module centralizes those kernels so that:

- numerical improvements can be shared across families;
- duplicated logic is avoided;
- the code is easier to audit;
- the project retains a coherent numerical architecture.

---

## 📚 Principal kernels

### Log-gamma

Used for:

- Gamma family normalization;
- Beta normalization;
- combinatorial log-mass constructions;
- asymptotic or transformed forms in several distributions.

### Log-gamma difference kernels

Used to improve stability in sensitive ratio-like situations where a direct subtraction of two large `LogGamma` values would be wasteful or risky.

### Log-beta

Used for:

- Beta density normalization;
- incomplete-beta constructions;
- F / Student t / Binomial / Negative Binomial relationships.

### Regularized incomplete beta

Used by:

- Beta CDF / survival / inverse;
- Student t CDF / survival / inverse;
- F CDF / survival / inverse;
- Binomial CDF / survival / inverse;
- Negative Binomial CDF / survival / inverse.

### Regularized incomplete gamma `P` and `Q`

Used by:

- Gamma CDF / survival / inverse;
- Chi-square CDF / survival / inverse;
- Poisson CDF / survival.

### Inverse regularized kernels

Used to support inverse cumulative functions across several families.

### Standard-normal upper tail

`PROB_NormalUpperTail` returns `Q(Z) = P(N(0,1) > Z)` without subtracting from one, to full relative precision wherever the result is a normal `Double`. The Normal and Lognormal families call it (#72), and so does the Student t large-degrees-of-freedom route (#34).

### Kernels added since the first design

- `PROB_TryLogGamma1p` returns `Log(Gamma(1 + X))` without forming `1 + X`, which rounds to one for very small `X`.
- The routed incomplete-gamma tails (#314) use the binary64 route where its directly computed tail can be trusted and the double-double entry point elsewhere.
- `PROB_TryBetaLowerNearOne` gives the lower incomplete-beta tail at an argument near one from its complement (#213).
- The beta inverse is reconstructed from a pair of tail members rather than from one rounded value.

---

## 🔧 Supporting numerical pieces

The special-function layer also relies on shared supporting pieces, including:

- Stirling-error approximations;
- convergence-controlled series;
- modified-Lentz-style continued fractions;
- safeguarded iterative solvers;
- log-domain algebra.

---

## 🧩 Why this layer is critical

Without a reusable kernel layer, every family module would reimplement its own partial numerical machinery.

That would make the project:

- harder to maintain;
- less consistent;
- more error-prone;
- harder to validate.

Instead, the project follows a cleaner model:

> build the math once, validate it well, then reuse it deliberately.

---

## 📐 Examples of reuse

| Public family/function | Underlying kernel idea |
|---|---|
| `K_STATS_Gamma_Cumulative` | regularized incomplete gamma `P` |
| `K_STATS_ChiSquare_Survival` | regularized incomplete gamma `Q` |
| `K_STATS_Beta_Cumulative` | regularized incomplete beta |
| `K_STATS_F_Cumulative` | transformed regularized incomplete beta |
| `K_STATS_Binomial_Cumulative` | incomplete-beta identity |
| `K_STATS_Poisson_Cumulative` | incomplete-gamma identity |
| `K_STATS_NegativeBinomial_Cumulative` | incomplete-beta identity |

---

## 🧪 Validation approach

The kernel layer is not trusted implicitly.

It is validated through:

- direct VBA regression tests;
- benchmark contracts;
- dedicated numerical studies (for example seam studies and holdout studies);
- downstream family-level tests that would expose systematic kernel failures.

---

## ⚠️ Design philosophy

The project does **not** claim magical or universal optimality. Instead it aims for:

- explicit tested domains;
- stable practical formulas;
- visible convergence policy;
- documented limitations where necessary.

That is a more trustworthy engineering standard for spreadsheet-hosted numerics.

---

## 🔎 Related pages

- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
- [Architecture](Architecture)

---

## 🔗 Why these kernels are shared

The Loader deviance and Stirling-error helpers are not merely convenient: they
are the single source of truth that four densities and both incomplete functions
reuse. That arrangement is what allowed two P1 cancellation defects to be closed
by changing a primitive rather than patching six public functions independently.

See [🩺 Numerical Defects and Remediations](Numerical-Defects-and-Remediations)
for the measurements and the reasoning.
