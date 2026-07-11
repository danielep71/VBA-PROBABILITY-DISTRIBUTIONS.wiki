# 🔔 `M_STATS_PROBDIST_NORMALFAMILY`

<p align="center">
  <b>Standard Normal, configurable Normal and Lognormal distributions with explicit tail and overflow control</b>
</p>

<p align="center">
  <img alt="Worksheet UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-17-00A3E0">
  <img alt="Private kernels" src="https://img.shields.io/badge/Private_Kernels-9-6f42c1">
  <img alt="CDF" src="https://img.shields.io/badge/Normal_CDF-Hart_West-217346">
  <img alt="Inverse" src="https://img.shields.io/badge/Normal_Inverse-Acklam_%2B_Halley-orange">
  <img alt="Tail range" src="https://img.shields.io/badge/Representable_Tail-to_%7Cz%7C≈38.5-brightgreen">
</p>

---

## ✨ Statistical scope

| Family | Parameterization | Public functions |
|---|---|---:|
| Standard Normal | `Z ~ N(0,1)` | 5 |
| General Normal | `X ~ N(Mean, StdDev²)` | 5 |
| Lognormal | `Log(X) ~ N(MeanLog, StdDevLog²)` | 7 |

The module is both worksheet-facing and suitable for VBA numerical code. Public UDFs return `Variant` for `CVErr`; private kernels return `Double` to avoid worksheet-interface overhead.

## 🧠 Main numerical architecture

```mermaid
flowchart TD
    PDF["Normal PDF"] --> DENS["Densities / Newton derivatives"]
    TAIL["Direct positive upper-tail kernel"] --> CDF["CDF by symmetry"]
    TAIL --> SURV["Survival"]
    TAIL --> INT["Stable interval mass"]
    RAW["Acklam raw inverse seed"] --> HALLEY["One Halley refinement"]
    CDF --> HALLEY
    PDF --> HALLEY
    HALLEY --> INV["Validated inverse"]
```

## 🔬 Standard Normal routines

| Function | Statistical operation | Technical implementation |
|---|---|---|
| `K_STATS_NormalStandard_Density` | `φ(z)` | Private fast PDF; avoids squaring beyond the meaningful density range and returns valid zero after true underflow |
| `K_STATS_NormalStandard_Cumulative` | `Φ(z)` | Hart/West main approximation plus direct negative-tail symmetry |
| `K_STATS_NormalStandard_InverseCumulative` | `Φ⁻¹(p)` | Acklam rational approximation followed by one Halley update where CDF/PDF remain informative |
| `K_STATS_NormalStandard_IntervalProbability` | `P(a≤Z≤b)` | Positive-tail survival difference, negative-tail symmetry difference or excluded-tail subtraction across zero |
| `K_STATS_NormalStandard_InverseCumulativeFast` | High-volume `Φ⁻¹(p)` seed | Raw Acklam `Double→Double`; endpoint clipping; no `Variant`, status or Halley refinement |

### Direct upper-tail kernel

`PROB_NormalUpperTailPositive` evaluates:

```text
Q(z) = P(Z > z), z ≥ 0
```

without `1 - Φ(z)`.

- Main region: Hart rational approximation.
- Far tail: 16-level Laplace continued fraction for the Mills ratio.
- Tail underflow cutoff: only when the true one-sided probability rounds to zero in `Double`.

### CDF and survival orientation

```text
z < 0:  Φ(z) = Q(-z)
z ≥ 0:  Φ(z) = 1 - Q(z)

z ≥ 0:  Survival(z) = Q(z)
z < 0:  Survival(z) = 1 - Q(-z)
```

The small probability is always evaluated directly on the informative side.

### Stable interval probabilities

A dedicated interval kernel avoids the fragile universal formula:

```text
Φ(upper) - Φ(lower)
```

| Region | Formula orientation |
|---|---|
| Both bounds positive | `Q(lower) - Q(upper)` |
| Both bounds negative | positive-tail symmetry difference |
| Interval crosses zero | `1 - left excluded tail - right excluded tail` |

This prevents same-tail intervals from collapsing to zero.

## 📏 General Normal routines

| Function | Transformation | Additional safeguards |
|---|---|---|
| `K_STATS_Normal_Density` | `z=(x-μ)/σ`, then `φ(z)/σ` | Validates finite location and positive scale |
| `K_STATS_Normal_Cumulative` | `Φ((x-μ)/σ)` | Uses shared normal CDF kernel |
| `K_STATS_Normal_InverseCumulative` | `μ + σΦ⁻¹(p)` | Public domain validation and overflow-aware reconstruction |
| `K_STATS_Normal_ZScore` | `(x-μ)/σ` | Explicit teaching/audit helper |
| `K_STATS_Normal_IntervalProbability` | Standardizes both bounds | Delegates to tail-oriented interval kernel |

## 📈 Lognormal routines

Parameterization:

```text
Log(X) ~ Normal(MeanLog, StdDevLog²)
```

### Density, CDF and inverse

| Function | Formula / transform | Implementation feature |
|---|---|---|
| `K_STATS_Lognormal_Density` | `φ(z)/(xσ)`, `z=(log x-μ)/σ` | Positive-support validation and normal kernel reuse |
| `K_STATS_Lognormal_Cumulative` | `Φ((log x-μ)/σ)` | Returns exact mathematical `0` for `x≤0` |
| `K_STATS_Lognormal_InverseCumulative` | `exp(μ+σΦ⁻¹(p))` | Guarded exponential; overflow maps to `#NUM!` |

### Moments

```text
Mean     = exp(μ + 0.5σ²)
Variance = exp(2μ + σ²) × [exp(σ²) - 1]
StdDev   = exp(μ + 0.5σ²) × sqrt(exp(σ²) - 1)
```

The bracketed difference uses `PROB_Expm1(σ²)`. This is essential for very small `σ`, where `Exp(σ²)-1` may round to zero.

### Arithmetic-to-log parameter conversion

Given arithmetic mean `m` and standard deviation `s`:

```text
σ²_log = log1p((s/m)²)
μ_log  = log(m) - 0.5σ²_log
```

The implementation includes a log-domain softplus branch so very large coefficients of variation do not require an overflowing direct square.

## ⚙️ Private kernel map

| Kernel | Responsibility |
|---|---|
| `PROB_NormalPDF` | Fast PDF with explicit representable underflow boundary |
| `PROB_NormalUpperTailPositive` | Direct one-sided upper tail |
| `PROB_NormalCDF` | Left-tail assembly by symmetry |
| `PROB_NormalSurvival` | Direct right-tail assembly |
| `PROB_NormalIntervalProbability` | Tail-oriented interval mass |
| `PROB_NormalInvCDF` | Acklam seed plus Halley refinement |
| `PROB_ValidateNormalInputs` | General-normal location/scale validation |
| `PROB_ValidateLognormalInputs` | Positive-support density validation |
| `PROB_ValidateLogParameters` | Log-space parameter validation |

## 🎯 Accuracy profile

- Central inverse-normal region: approximately machine precision after Halley refinement.
- Far inverse tails: limited by relative tail-CDF accuracy, approximately `1E-10` rather than `1E-15`.
- Direct normal tails remain representable to approximately `|z| ≈ 38.49`.
- The raw fast inverse is approximately `1.15E-9` accurate and intentionally unrefined.

## 🧯 Boundary and error behavior

- `StdDev` and `StdDevLog` must be positive.
- Inverse probabilities must satisfy `0<p<1`.
- Lognormal CDF returns `0` for `x≤0`.
- Predictable exponential overflow returns `#NUM!`.
- Valid density/moment underflow returns `0`.
- The fast inverse is a separate relaxed contract and should be used only with validated numerical callers.
