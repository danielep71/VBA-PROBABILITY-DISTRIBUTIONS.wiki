# Normal and Lognormal Family

Source: [`src/M_STATS_PROBDIST_NORMALFAMILY.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_NORMALFAMILY.bas)

## Standard Normal

The standard Normal layer provides density, CDF, direct survival, inverse CDF, direct inverse survival, stable interval probability, and a fast unrefined inverse helper.

- Main CDF/tail implementation: Hart/West rational arrangement with a far-tail continued fraction.
- Inverse: Acklam rational seed followed by guarded refinement.
- Fast inverse: raw Acklam seed for validated high-volume callers.
- Tail cutoffs occur only where the corresponding Double result rounds to zero.

## General Normal

General Normal functions standardize through guarded arithmetic and reconstruct quantiles through an overflow-aware affine transform. This turns predictable scale/location overflow into `#NUM!` rather than an unexpected `#VALUE!`.

## Lognormal

`MeanLog` and `StdDevLog` are the mean and standard deviation of `Log(X)`, not the arithmetic moments of `X`.

The family includes:

- density, CDF, direct survival;
- lower- and upper-tail quantiles;
- arithmetic mean, variance, and standard deviation;
- `K_STATS_Lognormal_ParametersFromMeanStdDev`, which returns a 1×2 array containing `MeanLog` and `StdDevLog`.

The moment conversion uses `Log1p`, log-domain softplus logic, and explicit zero-variance handling to preserve small coefficients of variation and avoid large-ratio overflow.

## Tail guidance

Use direct survival and inverse-survival functions whenever the business input is an exceedance probability. Do not reconstruct them as `1 - CDF` or `InverseCDF(1 - q)` when the tail may be close to machine resolution.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
