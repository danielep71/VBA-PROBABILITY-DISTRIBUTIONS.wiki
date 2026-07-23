# Normal and Lognormal Family

Implemented in:

```text
src/M_STATS_PROBDIST_NORMALFAMILY.bas
```

## Standard Normal

The Standard Normal surface provides:

- density;
- CDF;
- direct survival;
- inverse CDF;
- direct inverse survival;
- stable interval probability;
- a fast raw inverse helper.

### Direct tails

For large positive `Z`, do not calculate:

```text
1 - K_STATS_NormalStandard_Cumulative(Z)
```

Use:

```excel
=K_STATS_NormalStandard_Survival(Z)
```

For a small exceedance probability `q`, do not form `1 - q` before inversion. Use:

```excel
=K_STATS_NormalStandard_InverseSurvival(q)
```

### Interval probability

```excel
=K_STATS_NormalStandard_IntervalProbability(LowerZ,UpperZ)
```

The implementation chooses a stable arrangement based on the positions of the two bounds, avoiding cancellation when both lie in the same tail.

## General Normal

Parameterization:

```text
X ~ Normal(Mean, StdDev)
StdDev > 0
```

Available operations:

- density;
- CDF;
- direct survival;
- inverse CDF;
- direct inverse survival;
- Z-score;
- stable interval probability.

All standardization and reconstruction arithmetic uses guarded helpers so predictable overflow is returned as `#NUM!`.

## Lognormal

Parameterization:

```text
Log(X) ~ Normal(MeanLog, StdDevLog)
StdDevLog > 0
```

`MeanLog` and `StdDevLog` are not the arithmetic mean and standard deviation of `X`.

Available operations:

- density;
- CDF;
- direct survival;
- inverse CDF;
- direct inverse survival;
- arithmetic mean;
- arithmetic variance;
- arithmetic standard deviation;
- conversion from arithmetic mean and standard deviation.

### Parameter conversion

```excel
=K_STATS_Lognormal_ParametersFromMeanStdDev(ArithmeticMean,ArithmeticStdDev)
```

This returns a `1 x 2` spill array:

```text
[ MeanLog | StdDevLog ]
```

A zero arithmetic standard deviation is accepted by the conversion routine and returns a degenerate log-space pair. Distribution evaluation routines still require `StdDevLog > 0`.

## Numerical design

- Standard Normal CDF and survival use tail-aware rational/continued-fraction arrangements.
- The inverse uses an Acklam seed with guarded refinement.
- Tail underflow returns zero only where the true probability is below Double representation.
- Lognormal moments are reconstructed in log space.
- Tiny variance expressions use `Expm1` and `Log1p`.
- Predictable exponential overflow returns `#NUM!`.
- Valid exponential underflow returns zero.

## Examples

```excel
=K_STATS_NormalStandard_Density(0)
=K_STATS_Normal_InverseCumulative(0.99,100,15)
=K_STATS_Normal_IntervalProbability(90,110,100,15)
=K_STATS_Lognormal_Survival(10,1.2,0.5)
=K_STATS_Lognormal_Mean(1.2,0.5)
```

## Validation notes

- General Normal arguments are subject to the documented supported-magnitude policy.
- Lognormal evaluation requires `X > 0` for density interior calculations; support edges are handled explicitly.
- Every accuracy statement applies only to its tested regime and benchmark contract.

---

[Home](Home) · [Previous: API Reference](API-Reference) · [Next: Student t, Chi-square, and F](StudentT-ChiSquare-and-F-Family)
