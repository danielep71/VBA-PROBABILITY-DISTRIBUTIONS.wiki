# ✅ `M_STATS_PROBDIST_TEST`

<p align="center">
  <b>Single consolidated numerical test harness and regression registry for the complete library</b>
</p>

<p align="center">
  <img alt="Procedures" src="https://img.shields.io/badge/Procedures-89-217346">
  <img alt="Public runners" src="https://img.shields.io/badge/Public_Runners-5-00A3E0">
  <img alt="Suites" src="https://img.shields.io/badge/Suites-4-6f42c1">
  <img alt="Regression IDs" src="https://img.shields.io/badge/Regression_IDs-23-orange">
  <img alt="Output" src="https://img.shields.io/badge/Output-Immediate_Window-brightgreen">
</p>

---

## ✨ Testing role

The module provides one authoritative green-or-red result for:

- core constants and elementary numerics;
- special-function kernels;
- Normal and Lognormal;
- Student t, Chi-square and F;
- Gamma, Beta, Exponential, Weibull and Uniform.

It owns the counters, assertion layer, suite order, reference values, error-code checks and named regression registry.

## ▶️ Public runners

```vba
Test_STATS_PROBDIST_RunAll
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
```

Passing assertions are silent. Failures print a detailed line and the run ends with a consolidated summary.

## 🏗️ Suite architecture

```mermaid
flowchart TD
    RUN["Test_STATS_PROBDIST_RunAll"] --> BEGIN["BeginRun"]
    BEGIN --> CORE["Core + Special Functions"]
    CORE --> NF["Normal Family"]
    NF --> TF["T Family"]
    TF --> CN["Continuous Family"]
    CN --> END["EndRun: PASS / FAIL summary"]
```

The dependency order is deliberate: a special-function defect should be visible before the distribution wrappers that consume it.

## 🎯 Test dimensions

| Dimension | Examples |
|---|---|
| Known reference values | Densities, CDFs, tails, quantiles and moments |
| Support behavior | Negative-domain zeros, endpoints and density poles |
| Identities | CDF + survival, symmetry, family relationships |
| Round-trips | `CDF(Inverse(p))`, inverse after forward evaluation |
| Extreme tails | Values hidden by `1-CDF`, tiny probabilities |
| Large parameters | Large degrees of freedom and shape parameters |
| Floating-point policy | Valid underflow versus overflow |
| Diagnostics | Optional `Status` content |
| Worksheet errors | Exact `#NUM!` versus `#VALUE!` classification |

## 📏 Tolerance policy

| Constant | Purpose |
|---|---|
| `TOL_ABS_TIGHT = 1E-10` | Order-one values and ordinary CDF checks |
| `TOL_ABS_LOOSE = 1E-6` | Raw approximations and looser round-trips |
| `TOL_ABS_LARGE_DF = 1E-9` | Large-parameter special-function floor |
| `TOL_ABS_ULP = 1E-16` | Constant-level checks |
| `TOL_ABS_FEW_ULP = 5E-16` | Few-ULP constant checks |
| `TOL_REL_TIGHT = 1E-10` | Relative comparisons |
| `TOL_REL_LOOSE = 1E-6` | Wider relative comparisons |
| `TOL_REL_TAIL = 1E-9` | Deep-tail values spanning many magnitudes |

The harness does not claim that one tolerance is appropriate for every quantity.

## 🧩 Assertion layer

| Helper | Contract |
|---|---|
| `AssertExactlyEqual` | Binary equality for intended exact constants/edges |
| `AssertClose` | Absolute tolerance |
| `AssertRelClose` | Relative tolerance for scale-varying quantities |
| `AssertInUnitInterval` | Probability contract |
| `AssertTrue` | Logical invariant |
| `AssertIsError` | Any worksheet error |
| `AssertErrorCode` | Exact error identity, especially `xlErrNum` vs `xlErrValue` |
| `RecordResult` | Central counters and failure output |

## 🧪 Regression registry

### Core / Special Functions

| ID | Defect protected |
|---|---|
| `C1` | `Log1p` accuracy at the former branch seam |
| `C2` | Incomplete-beta/gamma known values, complements, paired arguments and inverses |
| `C3` | `LogBeta` stability for extremely unbalanced shapes |

### Normal family

| ID | Defect protected |
|---|---|
| `N1` | Raw Acklam kernel must return its computed value |
| `N2` | Deep-tail Halley refinement must not degrade saturated tails |
| `N3` | Lognormal exponential underflow is valid zero |
| `N4` | Correctly rounded normal-density constant |
| `N5` | Same-tail interval probabilities must not collapse |
| `N6` | Tiny lognormal variance and parameter conversion use `Expm1`/`Log1p` |

### Student t / Chi-square / F

| ID | Defect protected |
|---|---|
| `T1` | Large-degree Gamma series must not return partial sums |
| `T2` | Student t central probabilities retain displacement from `0.5` |
| `T3` | Direct survival preserves tails hidden by subtraction |
| `T4` | Legal large t quantiles are not rejected by arbitrary caps |
| `T5` | Near-median quantiles resolve the local CDF slope |
| `T6` | Genuine numerical overflow maps to `#NUM!` |
| `T7` | Extreme F ratios avoid intermediate overflow |

### Other continuous distributions

| ID | Defect protected |
|---|---|
| `D1` | Gamma scale-ratio overflow returns mathematical limit |
| `D2` | Exponential products and inverse use guarded arithmetic |
| `D3` | Weibull large-shape moments remain positive |
| `D4` | Weibull tiny-shape failures map to `#NUM!` |
| `D5` | Both Beta shape parameters are validated |
| `D6` | Uniform accepts full-range opposite-sign finite bounds |

## 🔍 Family-level test groups

### Core

- constants;
- `Log1p`;
- guarded exponential;
- `LogGamma`;
- special-function kernels;
- raw inverse-normal seed.

### Normal family

- PDF, CDF and inverse;
- inverse tails and round-trips;
- symmetry;
- configurable Normal;
- z-score and interval probability;
- fast inverse;
- Lognormal core, moments, underflow and parameter round-trip;
- error and overflow contracts.

### T family

- Student t density, central region, CDF, survival, inverse and symmetry;
- Chi-square density, large degrees, CDF, survival and inverse;
- F density, CDF, survival and inverse;
- support edges and error contracts.

### Continuous family

- each distribution’s density, CDF, survival and inverse;
- Gamma/Beta/Weibull moments;
- cross-family identities;
- round-trips;
- support and error contracts.

## 🛡️ Contribution rule

A numerical fix is incomplete until it adds or updates a test that would have failed before the fix.

Regression tolerances must not be weakened merely to make a changed implementation appear green.
