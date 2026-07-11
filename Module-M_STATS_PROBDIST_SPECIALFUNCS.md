# 🧠 `M_STATS_PROBDIST_SPECIALFUNCS`

<p align="center">
  <b>Distribution-agnostic log-gamma, incomplete-beta and incomplete-gamma engine</b>
</p>

<p align="center">
  <img alt="Visibility" src="https://img.shields.io/badge/Visibility-Option_Private_Module-6f42c1">
  <img alt="Routines" src="https://img.shields.io/badge/Routines-13-217346">
  <img alt="Beta engine" src="https://img.shields.io/badge/Incomplete_Beta-Forward_%2B_Inverse-00A3E0">
  <img alt="Gamma engine" src="https://img.shields.io/badge/Incomplete_Gamma-P_%2B_Q_%2B_Inverse-orange">
  <img alt="Convergence" src="https://img.shields.io/badge/Partial_Results-Never_Published-brightgreen">
</p>

---

## ✨ Statistical role

Most non-normal distributions in the repository are wrappers around two regularized special functions:

```text
Incomplete beta:   Iₓ(a,b)
Incomplete gamma:  P(a,x), Q(a,x)
```

| Distribution | Reduction |
|---|---|
| Student t | Regularized incomplete beta |
| F | Regularized incomplete beta |
| Beta | Regularized incomplete beta |
| Chi-square | Regularized incomplete gamma |
| Gamma | Regularized incomplete gamma |
| Future Binomial / Negative Binomial | Incomplete beta |
| Future Poisson | Incomplete gamma |

Centralizing these kernels ensures that tail orientation, convergence and inversion are fixed once rather than independently in each distribution.

## 🧩 Routine-by-routine technical features

| Routine | Method | Why the method matters |
|---|---|---|
| `PROB_LogGamma` | Lanczos approximation with positive-domain contract | Stable logarithmic Gamma values without forming `Gamma(z)` itself |
| `PROB_LogGammaHalfDiff` | Direct difference for moderate `z`; asymptotic expansion for large `z` | Avoids catastrophic subtraction in Student t density and half-parameter Beta terms |
| `PROB_LogBeta` | Half-integer specialization, unbalanced-argument asymptotic and defining identity | Preserves small `LogBeta` values when two huge `LogGamma` values nearly cancel |
| `PROB_StirlingError` | Loader exact-table/identity/asymptotic arrangement | Computes the small Stirling correction at high absolute accuracy |
| `PROB_LogChoose` | Loader decomposition using `Log1p` and Stirling errors | Computes binomial coefficients in log form without overflowing or subtracting huge log-gammas |
| `PROB_TryBetaRegularized` | Favorable-tail orientation with explicit `X` and `Y=1-X` supplied by caller | Prevents central Student t probabilities and small Beta tails from collapsing |
| `PROB_TryBetaContinuedFraction` | Modified Lentz continued fraction | Stable evaluation of the incomplete-beta fraction with explicit convergence |
| `PROB_TryBetaInvRegularized` | AS 109/leading-series seed, Newton update, maintained bracket and bisection | Robust inverse over central and extreme tails; returns root and complement |
| `PROB_TryGammaRegularizedP` | Lower series in the favorable region; complement routing elsewhere | Computes the lower tail without forcing one algorithm everywhere |
| `PROB_TryGammaRegularizedQ` | Upper continued fraction in the favorable region; direct upper-tail contract | Preserves tiny Chi-square/Gamma right tails |
| `PROB_TryGammaSeriesP` | Lower incomplete-gamma series with large iteration budget | Avoids the former large-degree partial-sum defect |
| `PROB_TryGammaContinuedFractionQ` | Modified Lentz upper continued fraction | Stable direct upper-tail evaluation |
| `PROB_TryGammaInvP` | Wilson–Hilferty seed, safeguarded Newton and bisection | Stable Gamma/Chi-square quantiles with smaller-tail residuals |

## 📐 Logarithmic Gamma and Beta layer

### `PROB_LogGamma`

The implementation uses the Lanczos approximation over the strictly positive domain. It returns `Log(Gamma(z))`, which is the quantity required by densities and asymptotic formulas.

The module header documents a measured relative error below approximately:

```text
6.1E-14 over z ∈ [1E-8, 1E+50]
```

against high-precision arithmetic.

### `PROB_LogGammaHalfDiff`

The Student t density contains:

```text
LogGamma((ν + 1)/2) - LogGamma(ν/2)
```

At large `ν`, the two terms are individually huge and the difference is small. Direct subtraction can discard nearly all useful digits. The dedicated half-difference routine switches to a direct asymptotic expansion.

Documented measured relative error:

```text
≤ 2.1E-15 for z > 0
```

### `PROB_LogBeta`

The obvious identity is:

```text
LogBeta(a,b) = LogGamma(a) + LogGamma(b) - LogGamma(a+b)
```

The module augments it with:

- half-integer branches using `PROB_LogGammaHalfDiff`;
- an unbalanced-argument gamma-ratio asymptotic when `min(a,b)/max(a,b)` is near machine epsilon;
- the defining identity in ordinary regions.

This is essential for highly asymmetric Beta and F parameters.

## 🧮 Stable combinatorial layer

### Loader Stirling error

`PROB_StirlingError` computes the small correction:

```text
δ(n) = Log(n!) - [(n+1/2)Log(n) - n + 1/2 Log(2π)]
```

It uses:

- stored exact values on the small half-integer grid;
- the defining identity for other small arguments;
- a truncated asymptotic series above the small range.

Documented absolute error:

```text
≤ 3E-17 for n ≥ 0.5
```

### Stable `LogChoose`

Rather than computing `C(n,k)` or subtracting three large log-gammas, the routine assembles:

- small Stirling errors;
- `Log1p` terms;
- a leading logarithmic factor.

The header documents relative error at or below approximately `3.2E-16` across the tested range through `2^53`.

## 🔁 Incomplete-beta architecture

```mermaid
flowchart TD
    PAIR["Caller supplies x and y<br/>without cancellation"] --> ORIENT{"Which tail is favorable?"}
    ORIENT --> FRONT["Log-domain front factor"]
    FRONT --> CF["Modified Lentz continued fraction"]
    CF --> CHECK{"Converged?"}
    CHECK -- Yes --> RESULT["Regularized probability"]
    CHECK -- No --> FAIL["False + FailMsg<br/>Result unchanged"]
```

### Why both `X` and `Y` are arguments

The routine never forms `1 - X` internally.

For Student t near zero, one beta argument can round to exactly one even though the other tiny complementary argument remains representable. Passing both retains the displacement of the CDF from `0.5`.

### Inverse beta

The inverse solver:

1. chooses the smaller probability tail;
2. initializes from AS 109 for `a>1, b>1`, otherwise from a leading-series approximation;
3. maintains a legal bracket;
4. accepts Newton only when safe;
5. falls back to bisection;
6. returns both `X` and `Y`.

Returning the complement explicitly allows an F quantile to form `X/Y` without reconstructing a tiny denominator by subtraction.

## 🔁 Incomplete-gamma architecture

```mermaid
flowchart TD
    INPUT["a > 0, x ≥ 0"] --> REGION{"x < a + 1?"}
    REGION -- Yes --> SERIES["Series for P(a,x)"]
    REGION -- No --> CFQ["Continued fraction for Q(a,x)"]
    SERIES --> P["Lower tail P"]
    CFQ --> Q["Upper tail Q"]
    P --> COMP["Complement only when numerically safe"]
    Q --> COMP
```

The direct `Q` path exists because an upper tail such as `1.6E-37` is unrecoverable from a CDF rounded to one.

## 🎯 Inverse gamma

`PROB_TryGammaInvP` uses:

- Wilson–Hilferty cube-root normal seed;
- explicit probability and complementary probability;
- smaller-tail residual selection;
- safeguarded Newton iteration;
- bisection fallback.

It is used by Gamma and Chi-square quantiles.

## 🛡️ Convergence contract

All iterative procedures return `Boolean`.

| Return | Meaning |
|---|---|
| `True` | Output is converged and valid |
| `False` | Output must not be used; `FailMsg` identifies the failed kernel |

A partial series or continued fraction is never returned as a probability.

The current iteration budgets are deliberately generous because worst-case term counts grow materially with shape/degree parameters.

## 🔗 Distribution consumers

- Student t CDF, survival and quantile
- Chi-square CDF, survival and quantile
- F CDF, survival and quantile
- Gamma CDF, survival and quantile
- Beta CDF, survival and quantile
