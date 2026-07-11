# 🧮 `M_STATS_PROBDIST_CORE`

<p align="center">
  <b>Shared finite-Double contracts, guarded arithmetic, compensated primitives and the raw inverse-normal seed</b>
</p>

<p align="center">
  <img alt="Visibility" src="https://img.shields.io/badge/Visibility-Option_Private_Module-6f42c1">
  <img alt="Routines" src="https://img.shields.io/badge/Routines-13-217346">
  <img alt="Constants" src="https://img.shields.io/badge/Public_Constants-13-00A3E0">
  <img alt="Distribution logic" src="https://img.shields.io/badge/Distribution_Logic-None-lightgrey">
  <img alt="Contract" src="https://img.shields.io/badge/Failure_Contract-Boolean_Try-orange">
</p>

---

## ✨ Statistical role

This module does not implement a probability distribution. It defines the numerical rules that every distribution relies on:

- what counts as a finite IEEE-754 `Double`;
- which positive parameters are inside the library’s supported algorithmic domain;
- how predictable overflow is separated from unexpected VBA failure;
- how tiny logarithmic and exponential differences retain precision;
- how inverse solvers obtain a fast standard-normal starting point;
- how diagnostics are written without coupling numerical kernels to worksheet UI.

The separation is statistically important. A Gamma shape parameter and a Uniform support bound are both `Double`, but they do **not** have the same admissibility contract. Shape parameters enter iterative asymptotic kernels and are subject to a conservative supported-magnitude policy; Uniform bounds may use the full finite `Double` range.

## 🧱 Public constants

| Constant | Role |
|---|---|
| `PROB_PI`, `PROB_TWO_PI` | Mathematical constants used by density and asymptotic formulas |
| `PROB_HALF_LOG_TWO_PI`, `PROB_HALF_LOG_PI` | Logarithmic constants for Gamma, Beta and normal-family formulas |
| `PROB_EPS` | Relative convergence target |
| `PROB_NUM_EPS` | Continued-fraction and series stopping tolerance |
| `PROB_MACH_EPS` | IEEE-754 double-precision machine epsilon |
| `PROB_MAX_EXP` | Advisory logarithm of the largest finite exponential result |
| `PROB_MIN_EXP` | Advisory round-to-zero exponential boundary |
| `PROB_LARGE_NUMBER` | Conservative `1E+100` algorithmic parameter bound |
| `PROB_DOUBLE_MAX` | Approximate largest finite `Double` |
| `PROB_FPMIN` | Modified-Lentz denominator floor |
| `PROB_WRITE_STATUS_BAR` | Master switch for optional Excel status-bar output |

The split constant expressions are intentional: the VBE canonicalizes long decimal literals, so selected constants are assembled from two terms to obtain the intended binary `Double`.

## 🔍 Two distinct domain concepts

```mermaid
flowchart LR
    X["Input Double"] --> FIN{"PROB_IsFinite?"}
    FIN -- No --> REJECT["Reject"]
    FIN -- Yes --> FULL["Full finite-Double domain"]
    FULL --> NEED{"Algorithm requires<br/>conservative magnitude?"}
    NEED -- No --> ACCEPT1["Accept finite value"]
    NEED -- Yes --> MAG{"Abs(X) < 1E+100?"}
    MAG -- Yes --> ACCEPT2["Accept supported parameter"]
    MAG -- No --> REJECT
```

### True finiteness

`PROB_IsFinite` tests the IEEE value itself. It does not reject a large but finite number merely because an iterative algorithm would not support it.

The implementation uses:

```text
X - X
```

A finite value produces zero; an externally supplied infinity produces a non-finite arithmetic state that the handler rejects.

### Supported algorithm magnitude

`PROB_IsWithinSupportedMagnitude` and its positive variant apply the separate `PROB_LARGE_NUMBER` policy. They are appropriate for degrees of freedom and special-function shape parameters, not for every evaluation point or bound.

## 🧩 Routine-by-routine technical features

| Routine | Technical implementation | Statistical significance |
|---|---|---|
| `PROB_IsFinite` | Uses NaN self-inequality and the `X - X` test; catches arithmetic faults | Preserves the largest finite `Double` while excluding externally supplied NaN/infinity |
| `PROB_IsWithinSupportedMagnitude` | Combines true finiteness with `Abs(X) < PROB_LARGE_NUMBER` | Prevents unsupported asymptotic/iterative parameter regions without redefining finiteness |
| `PROB_IsPositiveFinite` | True finite-domain test plus strict positivity | Used for scales, rates and parameters allowed across the full positive finite range |
| `PROB_IsPositiveWithinSupportedMagnitude` | Strict positivity plus conservative magnitude bound | Used for Gamma/Beta shapes and degrees of freedom |
| `PROB_IsValidProbabilityOpen` | Requires finite `0 < p < 1` | Establishes the inverse-CDF domain without clipping |
| `PROB_TryExp` | Evaluates against the actual VBA floating-point boundary; overflow returns `False`, underflow returns valid zero | Distinguishes an unrepresentable quantile/moment from a legitimate zero tail |
| `PROB_TryAdd` | Detects predictable addition overflow | Protects location-scale reconstruction and denominator assembly |
| `PROB_TryMultiply` | Detects predictable product overflow; accepts underflow to zero | Protects moments, rescaling and density coefficients |
| `PROB_TryDivide` | Rejects division by zero and quotient overflow; accepts underflow | Protects scale transformations and exact closed-form branches |
| `PROB_Log1p` | Kahan compensated form for `Log(1+x)` | Preserves Exponential/Weibull quantiles and tiny lognormal parameter changes |
| `PROB_Expm1` | Kahan compensated form for `Exp(x)-1` | Preserves small CDF values and tiny variance factors |
| `PROB_NormalInvCDFRaw` | Acklam rational approximation, raw accuracy about `1.15E-9` | Supplies a cheap seed to normal, Student t, beta-inverse and gamma-inverse routines |
| `PROB_SetStatus` | Writes optional diagnostic text; status-bar use is centrally gated | Keeps UDFs non-modal and separates numerical failure from UI behavior |

## 🧠 Compensated elementary functions

### `PROB_Log1p`

For small `x`, direct evaluation of:

```text
Log(1 + x)
```

loses the low-order part of `x` when `1 + x` rounds. The Kahan arrangement uses the rounded sum and a correction ratio so that information is recovered.

Used by:

- Exponential inverse CDF;
- Weibull inverse CDF;
- Exponential and Weibull CDFs indirectly through companion forms;
- Lognormal parameter conversion;
- stable softplus and log-ratio helpers.

### `PROB_Expm1`

For small `x`, direct evaluation of:

```text
Exp(x) - 1
```

subtracts two nearly equal numbers. The compensated form preserves the small difference.

Used by:

- Exponential CDF;
- Weibull CDF;
- Lognormal variance and standard deviation;
- Weibull variance-factor reconstruction.

## ⚡ Raw inverse-normal seed

`PROB_NormalInvCDFRaw` intentionally stops after the Acklam rational approximation.

It is not the final high-accuracy worksheet inverse. Its purpose is to provide a low-cost seed to algorithms that will refine the value anyway:

```mermaid
flowchart LR
    P["Probability"] --> ACK["Acklam raw seed"]
    ACK --> NORMAL["Normal Halley refinement"]
    ACK --> T["Student t Newton solver"]
    ACK --> BETA["Beta inverse solver"]
    ACK --> GAMMA["Gamma inverse solver"]
```

## 🛡️ Failure semantics

The core Try contract is:

```vba
If PROB_TryMultiply(A, B, Product) Then
    'Product is a valid Double, including a valid zero underflow
Else
    'Predictable numerical overflow or invalid operation
End If
```

The module does not return worksheet errors. Distribution wrappers translate `False` into the appropriate public `CVErr`.

## 🔗 Consumers

- [`M_STATS_PROBDIST_SPECIALFUNCS`](Module-M_STATS_PROBDIST_SPECIALFUNCS)
- [`M_STATS_PROBDIST_NORMALFAMILY`](Module-M_STATS_PROBDIST_NORMALFAMILY)
- [`M_STATS_PROBDIST_TFAMILY`](Module-M_STATS_PROBDIST_TFAMILY)
- [`M_STATS_PROBDIST_CONTINUOUS`](Module-M_STATS_PROBDIST_CONTINUOUS)
- [`M_STATS_PROBDIST_TEST`](Module-M_STATS_PROBDIST_TEST)
