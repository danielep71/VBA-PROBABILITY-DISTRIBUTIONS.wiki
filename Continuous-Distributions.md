# 📊 Continuous Distributions

<p align="center">
  <b>Statistical guide to Gamma, Beta, Exponential, Weibull and continuous Uniform distributions</b>
</p>

<p align="center">
  <img alt="Public functions" src="https://img.shields.io/badge/Public_Functions-29-00A3E0">
  <img alt="Families" src="https://img.shields.io/badge/Families-5-217346">
  <img alt="Direct tails" src="https://img.shields.io/badge/Direct_Tails-Yes-orange">
  <img alt="Full-range Uniform" src="https://img.shields.io/badge/Uniform-Full_Double-brightgreen">
</p>

---
> [!IMPORTANT]
> For routine-level numerical methods and support-edge policies, see [`M_STATS_PROBDIST_CONTINUOUS`](Module-M_STATS_PROBDIST_CONTINUOUS).

## Module

```text
M_STATS_PROBDIST_CONTINUOUS
```

This module exposes Gamma, Beta, Exponential, Weibull and continuous Uniform distributions.

---

## Gamma

Parameterization:

```text
Gamma(X, Shape, ScaleParam)
```

`ScaleParam` is a scale, not a rate.

Public functions:

- density;
- CDF;
- survival;
- inverse CDF;
- mean;
- variance;
- standard deviation.

Kernel mapping:

```text
CDF      = P(Shape, X / Scale)
Survival = Q(Shape, X / Scale)
```

The ratio and inverse rescaling are guarded against intermediate overflow.

Moments:

```text
Mean     = Shape × Scale
Variance = Shape × Scale²
StdDev   = sqrt(Shape) × Scale
```

---

## Beta

Parameterization:

```text
Beta(X, Alpha, Beta)
```

with:

```text
Alpha > 0
Beta  > 0
0 ≤ X ≤ 1
```

Public functions:

- density;
- CDF;
- survival;
- inverse CDF;
- mean;
- variance;
- standard deviation.

CDF and survival carry both `X` and `1 - X` in numerically stable forms so the smaller tail can be evaluated directly.

Moments:

```text
Mean = Alpha / (Alpha + Beta)
Variance = Alpha × Beta /
           ((Alpha + Beta)² × (Alpha + Beta + 1))
```

The implementation avoids unsafe assembly where possible.

---

## Exponential

Parameterization:

```text
Exponential(X, Lambda)
```

`Lambda` is the rate.

Public functions:

- density;
- CDF;
- survival;
- inverse CDF.

Formulas:

```text
Density  = Lambda × exp(-Lambda × X)
CDF      = -expm1(-Lambda × X)
Survival = exp(-Lambda × X)
Inverse  = -log1p(-P) / Lambda
```

`Expm1` and `Log1p` preserve tiny probabilities and near-zero quantiles.

---

## Weibull

Parameterization:

```text
Weibull(X, Shape, ScaleParam)
```

Public functions:

- density;
- CDF;
- survival;
- inverse CDF;
- mean;
- variance;
- standard deviation.

The key transformed exponent is:

```text
(X / Scale)^Shape
```

The implementation uses logarithmic-domain assembly and guarded exponentiation.

Moments rely on gamma-function ratios. A cancellation-free asymptotic treatment is used for very large shape values.

---

## Continuous Uniform

Parameterization:

```text
Uniform(X, LowerBound, UpperBound)
```

with finite bounds and:

```text
LowerBound < UpperBound
```

Public functions:

- density;
- CDF;
- survival;
- inverse CDF.

The implementation supports the full finite `Double` range, including opposite-sign bounds whose direct width:

```text
UpperBound - LowerBound
```

would overflow.

It uses scaled ratios and convex-combination quantile formulas instead of assuming the interval width is directly representable.

---

## Support behavior

| Distribution | Support |
|---|---|
| Gamma | `X ≥ 0` |
| Beta | `0 ≤ X ≤ 1` |
| Exponential | `X ≥ 0` |
| Weibull | `X ≥ 0` |
| Uniform | `LowerBound ≤ X ≤ UpperBound` |

Outside support, density and probability functions return mathematically appropriate exact values where defined. Invalid parameters remain errors and are not silently repaired.
