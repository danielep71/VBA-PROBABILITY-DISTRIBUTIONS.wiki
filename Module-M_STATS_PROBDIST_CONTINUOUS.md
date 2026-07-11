# 📊 `M_STATS_PROBDIST_CONTINUOUS`

<p align="center">
  <b>Gamma, Beta, Exponential, Weibull and continuous Uniform distributions with full-range and tail-aware numerics</b>
</p>

<p align="center">
  <img alt="Worksheet UDFs" src="https://img.shields.io/badge/Worksheet_UDFs-29-00A3E0">
  <img alt="Private helpers" src="https://img.shields.io/badge/Private_Helpers-7-6f42c1">
  <img alt="Families" src="https://img.shields.io/badge/Distributions-5-217346">
  <img alt="Direct tails" src="https://img.shields.io/badge/Direct_Survival-Yes-orange">
  <img alt="Full finite bounds" src="https://img.shields.io/badge/Uniform_Bounds-Full_Double-brightgreen">
</p>

---

## ✨ Statistical scope

| Distribution | Parameters | Main applications |
|---|---|---|
| Gamma | shape, scale | waiting times, severity, positive skew |
| Beta | two shapes | proportions and bounded uncertainty |
| Exponential | rate | memoryless waiting time |
| Weibull | shape, scale | reliability and time-to-failure |
| Uniform | lower and upper support | bounded scenarios and simulation |

## 🟧 Gamma implementation

| Function | Technical feature |
|---|---|
| Density | Log-domain density; explicit support and `x=0` pole behavior |
| CDF | `P(shape, x/scale)`; ratio overflow maps to the limiting value `1` |
| Survival | Direct `Q(shape, x/scale)`; ratio overflow maps to `0` |
| Inverse | Unit-scale incomplete-gamma inverse followed by guarded scale multiplication |
| Mean | Guarded `shape × scale` |
| Variance | Each multiplication in `shape × scale²` is guarded |
| StdDev | Direct `scale × sqrt(shape)` avoids a potentially overflowing variance intermediate |

At `x=0`:

| Shape | Gamma density |
|---:|---|
| `<1` | Unbounded → `#NUM!` |
| `=1` | `1/scale` |
| `>1` | `0` |

## 🟦 Beta implementation

| Function | Technical feature |
|---|---|
| Density | Log-domain normalization through `PROB_LogBeta`; `Log1p(-x)` near the right endpoint |
| CDF | Paired `x` and `1-x` arguments to the incomplete-beta kernel |
| Survival | Reflected incomplete beta `I_(1-x)(β,α)` evaluated directly |
| Inverse | Paired beta-inverse output returns quantile and complement |
| Mean | Ratio-scaled formula avoids forming `α+β` prematurely |
| Variance | Uses `mean × (1-mean)/(α+β+1)`; never forms `αβ` directly |
| StdDev | Square root of the stable bounded variance |

Endpoint density poles are handled explicitly according to `Alpha` and `Beta`.

## 🟨 Exponential implementation

Rate parameterization:

```text
f(x) = λ exp(-λx)
```

| Function | Stable form |
|---|---|
| Density | Guarded `λx`; overflow implies limiting density `0` |
| CDF | `-Expm1(-λx)` |
| Survival | `Exp(-λx)` directly |
| Inverse | `-Log1p(-p)/λ`, assembled in the log domain before final exponentiation |

The CDF does not use `1-Exp(-λx)` directly in the small left tail.

## 🟩 Weibull implementation

The transformed power is:

```text
w = (x/scale)^shape
```

`PROB_CN_TryWeibullPower` evaluates:

```text
exp(shape × log(x/scale))
```

and classifies:

- positive log-power overflow as a known `+∞` limit;
- negative log-power overflow as valid underflow to zero;
- finite log-power through `PROB_TryExp`.

| Function | Technical feature |
|---|---|
| Density | Guarded log-domain power and density; explicit `x=0` pole |
| CDF | `-Expm1(-w)` |
| Survival | `Exp(-w)` directly |
| Inverse | `log q = log(scale) + log(-log(1-p))/shape` |
| Mean | `scale × Γ(1+1/shape)` assembled in the log domain |
| Variance | Stable logarithmic variance factor with large-shape asymptotic |
| StdDev | Direct half-log variance construction avoids overflowing an intermediate variance |

### Large-shape variance

Directly subtracting:

```text
Γ(1+2/shape) - Γ(1+1/shape)^2
```

loses all precision when both terms are near one. The private helper uses:

- `Expm1`-based log-Gamma differences in the moderate region;
- a sixth-order asymptotic polynomial in `1/shape` in the large-shape region.

## 🟪 Continuous Uniform implementation

The obvious interval width:

```text
UpperBound - LowerBound
```

can overflow when both bounds are finite and have opposite signs.

The implementation therefore uses:

- direct width arithmetic only when representable;
- scaled reciprocal coordinates when the mathematical width exceeds `Double` maximum;
- direct right-tail coordinates for survival;
- a convex-combination quantile:

```text
q = (1-p)LowerBound + p UpperBound
```

This allows the full finite `Double` range of ordered bounds.

## ⚙️ Private helper map

| Helper | Responsibility |
|---|---|
| `PROB_CN_TryWeibullPower` | Classifies finite, infinite-limit and underflow Weibull powers |
| `PROB_CN_TryWeibullLogVarianceFactor` | Cancellation-free Weibull variance-factor logarithm |
| `PROB_CN_ValidateXShapeScale` | Finite `x`, supported shape and full-range positive scale |
| `PROB_CN_ValidateXTwoShapes` | Finite `x` and two supported Beta shapes |
| `PROB_CN_ValidateXLambda` | Finite `x` and full-range positive rate |
| `PROB_CN_ValidateBounds` | Ordered finite Uniform bounds without forming width |
| `PROB_CN_ValidateXBounds` | Evaluation point plus Uniform support validation |

## 🧯 Public contract

- Shape parameters entering special functions use the supported-magnitude policy.
- Scales, rates, evaluation points and Uniform bounds may use the full finite domain where the formula remains meaningful.
- Direct survival functions preserve small upper tails.
- Predictable overflow, density poles and non-convergence return `#NUM!`.
- Unexpected runtime errors return `#VALUE!`.
- Valid underflow returns zero.
