# 🩺 Numerical Defects and Remediations

> ### What independent review found, why it happened, and how it was fixed
>
> **Catastrophic cancellation · Loader deviance · Complement preservation · Case studies with measurements**

<div align="center">

[![Findings](https://img.shields.io/badge/Selected_Historical_Fixes-Documented-16a34a?style=for-the-badge)](Numerical-Defects-and-Remediations)
[![Method](https://img.shields.io/badge/Every_fix-Measured-0f766e?style=for-the-badge)](Evidence-and-Provenance)
[![Protection](https://img.shields.io/badge/Each_defect-Contract_Frozen-4c1d95?style=for-the-badge)](Benchmarking-and-Accuracy-Contracts)

</div>

---

## 🧭 Why this page exists

Most libraries document what they do well. This page documents what was **wrong**,
because the failures are more instructive than the successes — and because a
reader assessing whether to trust the library learns more from how defects were
found and closed than from a list of features.

These are selected historical case studies. The accepted-domain defects that blocked the first release (#11, #13, #14, #23, #24, #26, #34, #35 and #213) were closed before v1.0.0, each with its evidence. This is not a claim that no defect remains: what is known and not removed is in the [numerical limitations register](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/v1.0.0/benchmark/numerical_limitations.csv), and open work is in the [issue tracker](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues).

The defects discussed below include **silent wrong answers inside the accepted domain**: no
error, no warning, a plausible-looking number that was incorrect.

---

## 🔥 CR-P1-01 — Large-shape density cancellation

### The defect

All four continuous densities normalised in log space by literal subtraction:

```text
Gamma       (a-1)·log(x) − x − log(scale) − LogGamma(a)
Chi-square  (df/2-1)·log(x) − x/2 − (df/2)·log(2) − LogGamma(df/2)
Beta        (a-1)·log(x) + (b-1)·log(1-x) − LogBeta(a,b)
```

`LogGamma` carries a **relative** error contract. At large shape its value is of
size `a·log(a)`, so a relative error of `1E-16` is an *absolute* error that grows
without bound — and the expression above subtracts two such quantities to leave a
modest logarithm.

### Measured impact

| Family | shape `1E16`, at the mode | density wrong by |
|---|---:|---|
| Gamma | log-density error ≈ **96** | factor `1E42` |
| Chi-square | ≈ **25** | factor `1E11` |
| Beta | ≈ **203** | factor `1E88` |
| F | ≈ **83** | factor `1E36` |

### The remedy

Route every density through shared kernels based on **Loader's deviance** and the
**Stirling error**, which never form the cancelling difference:

```text
bd0(x, m) = x·log(x/m) + m − x        evaluated by a convergent series near
                                       equality, direct form away from it

log f(Gamma) = −bd0(a, x) + ½log(a) − log(x) − ½log(2π)
               − stirlerr(a) − log(scale)
```

Chi-square reuses the Gamma kernel with `shape = df/2, scale = 2`; F reuses the
Beta kernel through the variate `u = r/(1+r)` plus a stable Jacobian.

### Result

Worst absolute log-density error across all four families fell from **83 to
1.6E-5**, and the residual is a graceful `n·x` floor rather than cancellation.
Machine-precise below shape `1E12`.

> [!NOTE]
> Two latent bugs surfaced only because this work exercised new regions:
> `PROB_StirlingError` returned `0` for `0 < n < 0.5` (a shortcut that was
> invisible while only integer counts called it), and the F density underflowed
> at extreme ratios. Both fixed, both now regression-covered.

---

## 🔥 CR-P1-02 — Incomplete-function prefactor cancellation

### The defect

The same failure class, one layer down, in the **incomplete** functions that
carry every CDF, survival and inverse outside the Normal family:

```text
incomplete gamma:  −x + a·log(x) − LogGamma(a)
incomplete beta:   a·log(x) + b·log(y) − LogBeta(a,b)
```

### Measured impact

Absolute error in the log-prefactor:

| shape | incomplete gamma | incomplete beta |
|---:|---:|---:|
| `1E6` | 6.8E-10 | 1.7E-11 |
| `1E12` | 2.0E-03 | 5.0E-05 |
| `1E16` | **4.7E+01** | 8.5E-01 |
| `1E20` | **5.2E+05** | 2.2E+01 |

At `1E16` the prefactor was wrong by a factor of `e⁴⁶`. Gamma and Beta CDF
families had **no envelope**, so these inputs were accepted and answered.

### The remedy

Both prefactors are exactly the stable log-density plus logs:

```text
log(x^a·e^-x / Γ(a))    = GammaLogPdf(x; a, scale 1) + log(x)
log(x^a·y^b / B(a,b))   = BetaLogPdf(x, y, a, b)     + log(x) + log(y)
```

The beta path uses a **measured regime dispatch**: below the crossover the
literal form is at least as accurate and is the form the frozen tiny-shape
contracts were validated against, so it is retained there.

### Result

Series path improved by ~1000–5000× at large shape. The binding limit became the
series stopping criterion rather than cancellation — which was then also
addressed, yielding a further **145×**.

---

## 🧩 CR-P1-01B — Complement destruction at extreme ratios

### The defect

A follow-up review found the density repair incomplete. The shared Beta kernel
received a stable complement from its caller and then **recomputed it**:

```vba
OneMinusX = 1# - X      ' destroys the caller's precision
```

When `X` rounds to `1`, its true complement can be far below half an ulp — yet
the caller (the F wrapper's logistic pair) holds it exactly.

### Measured impact

| Call | returned | true value |
|---|---:|---:|
| `K_STATS_F_Density(1, 1E16, 1)` | **0** | 0.2419707245 |
| `K_STATS_F_Density(1, 1E20, 100)` | **0** | 2.8162503163 |

Both inside the accepted domain. Note the asymmetry: the mirrored orientation
`F_Density(1, 1, 1E16)` was correct to `1E-15`, so a one-sided test grid would
have missed it entirely.

### The remedy

The kernel now takes `(X, Y)` and **never** reconstructs `1 − X`; the F wrapper
computes both members of the logistic pair stably; and an over-eager boundary
guard that returned `0` whenever `U` rounded to 1 was removed, with underflow
decided only after the full log-density is assembled.

### Result

`F_Density(1, 1E16, 1)` returns `0.241970724519143` — relative error `1.26E-15`.
Contract `F_Density.extreme_ratio` frozen at `5E-12`, covering **both**
orientations of every degree ratio.

> [!TIP]
> The asymmetry is the lesson. When a defect depends on argument order, a grid
> that varies magnitude but not orientation will report all-clear.

---

## 🧵 Cross-cutting themes

| Theme | What it means in practice |
|---|---|
| **Relative contracts do not compose** | A `1E-16` relative error on a quantity of size `a·log(a)` is a large absolute error. Subtracting two such quantities is the recurring failure |
| **Fix the primitive, not the callers** | Each remedy landed in a shared kernel. Four public functions were repaired by one change, and the architecture stayed one-way |
| **The accepted domain must not exceed the demonstrated one** | Every repair was followed by a measured envelope and a frozen contract |
| **Test both orientations** | Two separate defects were asymmetric in their arguments |
| **A study can be wrong** | Several early studies produced misleading results — a locale-dependent `CDbl`, a `df/2` mapping error, an unconverged reference. When a measurement looks alarming, suspect the measurement first |

---

## 📌 Current known limitations

Documented rather than hidden; see
[`benchmark/numerical_limitations.csv`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/numerical_limitations.csv)
for the authoritative register.

The register records, among others:

- the Student t tail just below the large-degrees-of-freedom route and at the seams between routes, where the incomplete-beta continued fraction is less accurate and the result is not monotone across a seam (characterized; measured in Excel; measurement and decision planned for v1.0.2);
- the interior quantile of the Beta and F inverses when the shapes are tiny, a representability limit and not a solver failure;
- the far-side tiny-probability pair member of the beta inverse (characterized; not measured in Excel).

The earlier failure of the Student t survival at `t = 2`, `df = 1E7` belongs to the route that the large-degrees-of-freedom work of #34 and #213 replaced for that region. The committed observation of that point in the [Excel comparison](Excel-Comparison) predates #34.

---

## 🔗 Related pages

- [🚧 Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains)
- [🔍 Evidence and Provenance](Evidence-and-Provenance)
- [🧠 Special Functions and Numerical Kernels](Special-Functions-and-Numerical-Kernels)
- [🆚 Excel Comparison](Excel-Comparison)
