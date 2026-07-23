# Student t, Chi-square, and F Family

Implemented in:

```text
src/M_STATS_PROBDIST_TFAMILY.bas
```

All degree-of-freedom parameters are positive real numbers, not integer-only counts.

## Student t

Functions:

```text
K_STATS_StudentT_Density
K_STATS_StudentT_Cumulative
K_STATS_StudentT_Survival
K_STATS_StudentT_InverseCumulative
```

The implementation uses:

- logarithmic density evaluation;
- stable half-step log-gamma differences;
- exact low-degree closed forms where useful;
- paired incomplete-beta arguments;
- central expansions near zero;
- safeguarded inverse iteration.

The survival function accepts negative `X` and returns the mathematical right tail.

## Chi-square

Functions:

```text
K_STATS_ChiSquare_Density
K_STATS_ChiSquare_Cumulative
K_STATS_ChiSquare_Survival
K_STATS_ChiSquare_InverseCumulative
```

The CDF and survival use regularized incomplete-gamma `P` and `Q` directly.

At `X = 0`:

- density is unbounded for `DegreesFreedom < 2` and returns `#NUM!`;
- the exact finite boundary behavior is returned for other degree values.

## F

Functions:

```text
K_STATS_F_Density
K_STATS_F_Cumulative
K_STATS_F_Survival
K_STATS_F_InverseCumulative
```

The CDF/SF path forms the beta-transformation pair without directly forming a potentially overflowing ratio.

### Measured envelope

For F CDF, survival, and inverse:

```text
DegreesFreedom1 <= 100,000
DegreesFreedom2 <= 100,000
```

Inputs beyond the measured envelope return `#NUM!` rather than a numerically plausible but uncontracted result.

F density is closed form and is intentionally not restricted by the same envelope.

## Density poles

- Chi-square density is unbounded at zero for `df < 2`.
- F density is unbounded at zero for numerator `df < 2`.

Those cases return `#NUM!`.

## Examples

```excel
=K_STATS_StudentT_Survival(2.1,12)
=K_STATS_StudentT_InverseCumulative(0.975,30)
=K_STATS_ChiSquare_Cumulative(18.3,10)
=K_STATS_ChiSquare_InverseCumulative(0.99,20)
=K_STATS_F_Survival(3.2,8,15)
=K_STATS_F_InverseCumulative(0.95,5,20)
```

## Accuracy interpretation

The source and benchmark publish function- and regime-specific thresholds. These are measured contracts, not universal guarantees for every representable input. Consult the generated accuracy summary and the numerical-limitations registry before relying on extreme parameters.

---

[Home](Home) · [Previous: Normal and Lognormal Family](Normal-and-Lognormal-Family) · [Next: Continuous Distributions](Continuous-Distributions)
