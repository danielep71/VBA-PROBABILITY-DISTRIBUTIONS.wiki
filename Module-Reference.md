# 🧩 Module Reference

This page describes the role of each source module in the repository.

---

## 📦 Source modules

### How the modules fit together

![The six production modules in three layers. CORE is the foundation, SPECIALFUNCS sits above it, and the four family modules (Normal family, t family, continuous, discrete) sit on top and use both. 112 public K_STATS functions in total. Import order is CORE, SPECIALFUNCS, then the families.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/module-map.png)

The six production modules in three layers. Every family module uses CORE and SPECIALFUNCS; none uses another family module. The counts are read from the source; the figure is an illustration, not a runtime trace.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/module-map.svg) · [Accessible description and generator](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/wiki-diagrams.md)

### `M_STATS_PROBDIST_CORE.bas`

**Role:** shared numerical foundation.

**Responsibilities:**

- constants;
- finite and magnitude checks;
- safeguarded arithmetic;
- `PROB_Log1p`, `PROB_Expm1`;
- inverse-normal seed support;
- diagnostic helpers.

**Design note:**
This module is not a distribution family. It is infrastructure.

---

### `M_STATS_PROBDIST_SPECIALFUNCS.bas`

**Role:** reusable special-function engine.

**Responsibilities:**

- log-gamma;
- log-gamma differences;
- log-beta;
- incomplete beta;
- inverse incomplete beta;
- incomplete gamma `P` and `Q`;
- inverse incomplete gamma;
- the shared standard-normal upper-tail kernel `PROB_NormalUpperTail`;
- `Log(Gamma(1 + X))` for small `X` without forming `1 + X` (`PROB_TryLogGamma1p`);
- the routed incomplete-gamma tails and the double-double entry points behind them;
- the near-one incomplete-beta tail and the pair reconstruction of the beta inverse;
- approximations and convergence helpers.

**Design note:**
This is the mathematical bridge between raw numerics and the probability families.

---

### `M_STATS_PROBDIST_NORMALFAMILY.bas`

**Role:** public Normal / Lognormal family API.

**Responsibilities:**

- Standard Normal density, CDF, survival, inverse CDF, inverse survival;
- Normal wrappers with location and scale;
- interval probabilities;
- Z-score utilities;
- Lognormal density, CDF, survival, inverse CDF, inverse survival;
- Lognormal moments and parameter conversion.

**Design note:**
This module contains the most visible examples of direct tail handling. Its CDF, survival and Lognormal paths call the shared tail kernel `PROB_NormalUpperTail` in `SPECIALFUNCS`.

---

### `M_STATS_PROBDIST_TFAMILY.bas`

**Role:** public classical test-statistic family API.

**Responsibilities:**

- Student t density / CDF / survival / inverse;
- Chi-square density / CDF / survival / inverse;
- F density / CDF / survival / inverse.

**Design note:**
This module is where incomplete-beta and incomplete-gamma reuse becomes especially visible.

---

### `M_STATS_PROBDIST_CONTINUOUS.bas`

**Role:** public continuous distribution family API outside the Normal / t groups.

**Responsibilities:**

- Gamma;
- Beta;
- Exponential;
- Weibull;
- Uniform.

For each family, the module owns public validation, wrappers, support-edge behavior, and worksheet-safe returns.

---

### `M_STATS_PROBDIST_DISCRETE.bas`

**Role:** public discrete distribution family API.

**Responsibilities:**

- Binomial;
- Poisson;
- Geometric;
- Negative Binomial;
- Hypergeometric;
- Discrete Uniform.

The discrete layer also owns:

- count truncation policy;
- exact-integer domain policy;
- kernel-backed cumulative limits;
- finite-population feasibility checks;
- summation-budget rules for Hypergeometric;
- signed-support handling for Discrete Uniform.

---

### `M_STATS_PROBDIST_TEST.bas`

**Role:** deterministic regression harness.

**Responsibilities:**

- suite orchestration;
- assertion helpers;
- reference-value checks;
- inverse round-trips;
- cross-family identities;
- error-policy verification;
- regression-case preservation.

---

## 🧪 Benchmark support modules

### `benchmark/M_STATS_PROBDIST_ACCURACYEXPORT.bas`

**Role:** export VBA observations for the external benchmark pipeline.

This module is not part of the public probability API. It exists to support reproducible evidence generation.

---

## 📁 Non-source support areas

### `ci/`
Contains the PowerShell runner used by Excel CI.

### `.github/workflows/`
Contains:

- Excel regression workflow;
- benchmark accuracy-gate workflow;
- the static checks, CodeQL, link check, release and study workflows.

### `benchmark/`
Contains:

- accuracy contracts;
- reference-generation scripts;
- analyzer scripts;
- specialized numerical studies;
- generated summaries.

### `docs/`
Contains supporting technical documentation: CI notes, the Excel certification contract, the public API listing, the user manual and the visual guides.

### `tools/`
Contains the repository's static checks and release tooling; see `tools/README.md`.

---

## 🧭 How to choose where new code belongs

| If you are adding... | Best home |
|---|---|
| constants, predicates, arithmetic guards | `CORE` |
| log-gamma / incomplete-beta / incomplete-gamma style kernel | `SPECIALFUNCS` |
| a new univariate continuous family | `CONTINUOUS` or a new family module if substantial |
| a new discrete family | `DISCRETE` |
| a test suite or regression case | `TEST` |
| benchmark export or analysis support | `benchmark/` |
| matrix / vector / multivariate support | a separate project; out of scope here |

---

## 💡 Module-boundary principle

A useful rule of thumb is:

> Put the code where its **numerical responsibility** belongs, not where it is merely first used.

Examples:

- If a new function requires a reusable continued fraction, it belongs in `SPECIALFUNCS`, not hidden inside one family module.
- If a new function only wraps an existing stable kernel with family-specific parameter validation, it belongs in the family module.

---

## 🔎 See also

- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Repository Structure](Repository-Structure)
