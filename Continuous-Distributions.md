# Continuous Distributions

Source: [`src/M_STATS_PROBDIST_CONTINUOUS.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_CONTINUOUS.bas)

## Gamma

Parameterization is **shape and scale**. CDF and survival use regularized incomplete gamma; the inverse uses the safeguarded inverse-gamma kernel and guarded rescaling. Density and moments are assembled to avoid unstable direct powers and predictable arithmetic overflow.

## Beta

Support is `[0,1]`, with positive `Alpha` and `Beta`. The CDF and survival supply both complementary beta arguments directly, allowing the smaller tail to be evaluated without subtraction from one. Balanced and unbalanced shape regimes have separate accuracy contracts.

## Exponential

`Lambda` is the **rate**, not the scale. The CDF uses `Expm1` in the small left tail; the survival and inverse use direct exponential/logarithmic forms with guarded products and divisions.

## Weibull

Parameterization is shape and scale. The CDF uses `Expm1`, the inverse is formed in the logarithmic domain, and large-shape moments use cancellation-resistant formulas.

## Continuous Uniform

The implementation accepts the full finite Double range where the result is meaningful. Scaled coordinates and convex combinations avoid directly forming a width that may overflow when bounds have opposite signs and extreme magnitude.

## Support and error behavior

Support-edge values are returned exactly where finite. Unbounded density poles return `#NUM!`; valid far-tail underflow returns zero.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
