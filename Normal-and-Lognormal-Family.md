# 🔔 Normal and Lognormal Family

<p align="center">
  <b>Statistical guide to Gaussian densities, probabilities, quantiles, interval masses and Lognormal moments</b>
</p>

<p align="center">
  <img alt="Public functions" src="https://img.shields.io/badge/Public_Functions-17-00A3E0">
  <img alt="CDF" src="https://img.shields.io/badge/CDF-Hart_West-217346">
  <img alt="Inverse" src="https://img.shields.io/badge/Inverse-Acklam_%2B_Halley-orange">
  <img alt="Technical page" src="https://img.shields.io/badge/Module_Page-Available-brightgreen">
</p>

---
> [!IMPORTANT]
> For routine-by-routine implementation details, see [`M_STATS_PROBDIST_NORMALFAMILY`](Module-M_STATS_PROBDIST_NORMALFAMILY).

## Module

```text
M_STATS_PROBDIST_NORMALFAMILY
```

## Public surface

- 7 Standard Normal functions
- 7 general Normal functions
- 9 Lognormal functions

## Standard Normal

For a standard normal variable `Z`:

```text
density:  φ(z)
CDF:      Φ(z)
```

The module provides density, CDF, survival, inverse CDF, inverse survival and stable interval probability.

### Why interval probability has a dedicated function

The naïve formula:

```text
Φ(upper) - Φ(lower)
```

can lose all significant digits when both bounds lie deep in the same tail. The dedicated interval routine selects a tail-aware calculation rather than always subtracting two nearly equal CDF values.

### Inverse algorithms

The validated public inverse:

1. obtains an Acklam rational-approximation seed;
2. evaluates a normal-tail-aware correction;
3. applies one Halley refinement where that refinement is numerically meaningful.

The fast inverse exposes the raw seed directly for Monte Carlo use.

### Direct survival and inverse survival

The survival function returns the upper tail `Q(z) = 1 - Φ(z)` by evaluating the
tail directly, never by subtracting a CDF that has already rounded to one. For
large `z` the naïve `1 - Φ(z)` collapses to exactly zero while the direct
evaluation keeps full relative accuracy — for example `Q(9)` is about
`1.13E-19`, which the direct routine returns and `1 - Φ(9)` cannot.

The inverse survival maps an upper-tail probability `q` back to its quantile.
It uses the reflection identity `isf(q) = -Φ⁻¹(q)` rather than composing the
inverse CDF as `InverseCumulative(1 - q)`. The composition reintroduces the same
cancellation: once `q` falls below roughly `1E-16`, `1 - q` rounds to exactly
one and the call fails, even though the quantile is an ordinary number. The
direct form has no such limit — `q = 1E-18` gives `z = 8.757`. The general
Normal and Lognormal inverse-survival functions apply the same reflection, then
rescale (and, for the Lognormal, exponentiate) with guarded arithmetic so an
out-of-range reconstruction fails as a clean numeric error rather than an
overflow.

## General Normal

Parameterization:

```text
X ~ Normal(Mean, StdDev²)
```

with:

```text
StdDev > 0
```

Key transformations:

```text
Z = (X - Mean) / StdDev
X = Mean + StdDev × Z
```

The implementation guards the arithmetic rather than assuming all intermediate products remain finite.

## Lognormal

Parameterization:

```text
Log(X) ~ Normal(MeanLog, StdDevLog²)
```

The parameters are log-space parameters, not the arithmetic mean and standard deviation of `X`.

### Moment formulas

```text
Mean = exp(MeanLog + 0.5 × StdDevLog²)
Variance = exp(2 × MeanLog + StdDevLog²) × expm1(StdDevLog²)
```

Using `Expm1` is critical when `StdDevLog²` is tiny. Directly computing:

```text
exp(StdDevLog²) - 1
```

can round to zero.

### Parameter conversion

`K_STATS_Lognormal_ParametersFromMeanStdDev` converts an arithmetic mean and standard deviation into log-space parameters.

Conceptually:

```text
sigma²_log = log1p((StdDev / Mean)²)
mu_log     = log(Mean) - 0.5 × sigma²_log
```

The function returns a two-element Variant array.

## Worksheet equivalents

| Library function | Native Excel analogue |
|---|---|
| `K_STATS_NormalStandard_Density` | `NORM.S.DIST(z,FALSE)` |
| `K_STATS_NormalStandard_Cumulative` | `NORM.S.DIST(z,TRUE)` |
| `K_STATS_NormalStandard_InverseCumulative` | `NORM.S.INV(p)` |
| `K_STATS_Normal_Density` | `NORM.DIST(x,m,s,FALSE)` |
| `K_STATS_Normal_Cumulative` | `NORM.DIST(x,m,s,TRUE)` |
| `K_STATS_Normal_InverseCumulative` | `NORM.INV(p,m,s)` |
| `K_STATS_Normal_ZScore` | `STANDARDIZE(x,m,s)` |
| `K_STATS_Lognormal_Density` | `LOGNORM.DIST(x,m,s,FALSE)` |
| `K_STATS_Lognormal_Cumulative` | `LOGNORM.DIST(x,m,s,TRUE)` |
| `K_STATS_Lognormal_InverseCumulative` | `LOGNORM.INV(p,m,s)` |

The moment and conversion helpers do not have direct one-function worksheet equivalents.

## Examples

```excel
=K_STATS_NormalStandard_IntervalProbability(-1.96,1.96)
=K_STATS_Normal_ZScore(125,100,15)
=K_STATS_Lognormal_Mean(4.5,0.3)
```

## Boundary and error behavior

- probabilities for inverse functions must be strictly between zero and one;
- standard deviations must be strictly positive;
- Lognormal density and CDF respect support `X > 0`, with exact boundary behavior where applicable;
- exponential overflow returns `#NUM!`;
- valid underflow returns zero;
- unexpected VBA errors return `#VALUE!`.
