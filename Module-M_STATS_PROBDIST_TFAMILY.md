# 📐 `M_STATS_PROBDIST_TFAMILY`

<p align="center">
  <b>Student t, Chi-square and F distributions built on direct tails and safeguarded special-function inversion</b>
</p>

<p align="center">
  <img alt="Worksheet UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-12-00A3E0">
  <img alt="Private helpers" src="https://img.shields.io/badge/Private_Helpers-13-6f42c1">
  <img alt="Student t" src="https://img.shields.io/badge/Student_t-4_functions-217346">
  <img alt="Chi-square" src="https://img.shields.io/badge/Chi_square-4_functions-orange">
  <img alt="F" src="https://img.shields.io/badge/F_distribution-4_functions-brightgreen">
</p>

---

## ✨ Statistical scope

These distributions form the classical test-statistic family:

- **Student t**: standardized estimate with estimated variance;
- **Chi-square**: sums of squared standardized normals;
- **F**: ratio of scaled Chi-square variables.

Degrees of freedom are accepted as positive real values within the special-function domain.

## 🔔 Student t implementation

### Density

The log-density is:

```text
log f(x) =
  log Γ((ν+1)/2) - log Γ(ν/2)
  - 0.5 log(νπ)
  - 0.5(ν+1) log(1+x²/ν)
```

Technical protections:

- `PROB_LogGammaHalfDiff` computes the Gamma difference directly;
- `x²` is never formed directly for extreme `x`;
- `log(1+x²/ν)` uses a log-ratio softplus helper;
- final exponentiation uses the core Try contract.

### CDF and survival

`PROB_TryStudentTTail` calculates the non-negative right tail with region-specific formulas:

| Region | Method |
|---|---|
| `x=0` | Exact `0.5` |
| Tiny `|x|` | Local odd-power central-mass expansion |
| `ν=1` | Stable Cauchy/arctangent closed form |
| `ν=2` | Exact algebraic closed form without unsafe squaring |
| General `ν` | One half of a regularized incomplete beta |

The public CDF uses symmetry and side-aware assembly. The public survival is direct and remains meaningful when `1-CDF` has rounded to zero.

### Inverse CDF

The solver reduces the problem to a non-negative right-tail quantile.

| Degrees-of-freedom region | Seed / solver |
|---|---|
| `ν=1` | Exact Cauchy inverse with guarded reciprocal |
| `ν=2` | Exact logarithmic closed form |
| `ν<0.5` | Direct incomplete-beta inversion |
| General | Cornish–Fisher seed + safeguarded Newton + bisection |

No arbitrary quantile ceiling is imposed. The actual `Double` boundary is detected through guarded arithmetic.

## 🟧 Chi-square implementation

### Density

The density is evaluated in the logarithmic domain.

Support behavior at `x=0`:

| Degrees of freedom | Density |
|---:|---|
| `<2` | Unbounded → `#NUM!` |
| `=2` | `0.5` |
| `>2` | `0` |

### CDF and survival

```text
CDF      = P(ν/2, x/2)
Survival = Q(ν/2, x/2)
```

`P` and `Q` are evaluated through separate favorable-region kernels. A non-converged series or continued fraction never publishes its partial value.

### Inverse

The inverse solves:

```text
P(ν/2, g) = p
```

and returns:

```text
x = 2g
```

The Gamma inverse solver drives whichever of `P` and `Q` is smaller onto its target, improving the upper tail.

## 🟩 F implementation

### Stable ratio pair

The transformation depends on:

```text
r = x × ν₁ / ν₂
u = r/(1+r)
v = 1/(1+r)
```

The module forms `u` and `v` from `log r` using a logistic pair and never requires `r` itself to be representable.

### Density

The density uses a log-domain Beta normalization and separate positive/negative log-ratio branches. It therefore supports extreme degree ratios without forming an overflowing scaled ratio.

Support at `x=0`:

| Numerator degrees of freedom | Density |
|---:|---|
| `<2` | Unbounded → `#NUM!` |
| `=2` | `1` |
| `>2` | `0` |

### CDF and survival

```text
CDF      = Iᵤ(ν₁/2, ν₂/2)
Survival = Iᵥ(ν₂/2, ν₁/2)
```

The survival is reflected and direct, not `1-CDF`.

### Inverse

The beta inverse returns a root `Y` and complement `Z`. The F quantile is reconstructed as:

```text
x = (ν₂/ν₁) × (Y/Z)
```

using logarithmic-domain assembly. Because `Z` is returned explicitly, a tiny complement is not lost to subtraction.

## ⚙️ Private helper map

| Helper | Technical role |
|---|---|
| `PROB_TryStudentTPDF` | Log-density kernel |
| `PROB_TryStudentTTail` | Direct non-negative Student t right tail |
| `PROB_TryStudentTInvTail` | Main safeguarded inverse-tail solver |
| `PROB_TF_LogOnePlusExp` | Stable softplus `log(1+exp(r))` |
| `PROB_TF_LogisticPair` | Complementary ratio pair without forming an extreme ratio |
| `PROB_TF_TryLogOnePlusSquareRatio` | `log(1+x²/ν)` without squaring `x` |
| `PROB_TF_TrySquareRatioPair` | `ν/(ν+x²)` and `x²/(ν+x²)` as an explicit pair |
| `PROB_TF_TryStudentTCentralMass` | Tiny-argument local expansion around zero |
| `PROB_TF_TryStudentTInvTailSmallDF` | Beta-inverse route for very small `ν` |
| Validation helpers | Distinguish finite evaluation points from supported degree parameters |

## 🎯 Documented regression accuracy

| Quantity | Approximate relative-error target |
|---|---:|
| Student t density | `≤ 8.4E-15` |
| Student t CDF / survival | `≤ 1.3E-12` |
| Student t quantile | `≤ 3.0E-12` |
| Chi-square CDF / survival | `≤ 2.6E-10` |
| Chi-square quantile | `≤ 4.7E-12` |
| F CDF / survival | `≤ 1.1E-10` |
| F quantile | `≤ 5.9E-13` |

## 🧯 Public contract

- Invalid degrees of freedom return `#NUM!`.
- Density poles return `#NUM!`.
- Predictable quantile overflow returns `#NUM!`.
- Kernel non-convergence returns `#NUM!`.
- Unexpected VBA failures return `#VALUE!`.
- Mathematically valid far-tail underflow returns zero.
