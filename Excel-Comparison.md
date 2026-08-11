# 🆚 Excel Comparison

> ### Measured head-to-head against Excel's native statistical functions
>
> **29 cases · 15 families · 50-digit references · Both directions reported**

<div align="center">

[![Cases](https://img.shields.io/badge/Cases-29_across_15_families-0969da?style=for-the-badge)](Excel-Comparison)
[![Method](https://img.shields.io/badge/Both_sides-Via_Application.Evaluate-334155?style=for-the-badge)](Excel-Comparison)
[![Honesty](https://img.shields.io/badge/Losses-Reported_too-b91c1c?style=for-the-badge)](Excel-Comparison)

</div>

---

## 🎯 What is and is not being claimed

**Excel's statistical functions are good.** Across the range most users work in
they are accurate to full Double precision, and this page is not a list of Excel
bugs. Several cases in the grid are chosen specifically because Excel should — and
does — match this library exactly.

The real difference is **not accuracy. It is API surface.**

> [!IMPORTANT]
> Of the fifteen distribution families implemented here, only **three** have a
> direct upper-tail function in Excel: `T.DIST.RT`, `CHISQ.DIST.RT`, `F.DIST.RT`.
>
> For the other twelve, the tail must be written `1 - CDF` — and that subtraction
> is what fails.

---

## 💥 The structural failure: `1 - CDF`

Once `CDF(x)` rounds to exactly `1` in Double, the subtraction returns `0` and the
tail is gone. This is not a rounding difference; it is total loss of the result.

| Upper tail | Excel formula | Excel correct digits | This library | True value |
|---|---|---:|---:|---|
| Standard normal, `z = 8` | `1-NORM.S.DIST(8,TRUE)` | **0** | full | `6.22e-16` |
| Standard normal, `z = 15` | `1-NORM.S.DIST(15,TRUE)` | **0** | full | `3.67e-51` |
| Exponential, `x = 50` | `1-EXPON.DIST(50,1,TRUE)` | **0** | full | `1.93e-22` |
| Weibull, `x = 10` | `1-WEIBULL.DIST(10,2,1,TRUE)` | **0** | 13 | `3.72e-44` |
| Gamma, `x = 60` | `1-GAMMA.DIST(60,2,1,TRUE)` | **0** | 14 | `5.34e-25` |
| Poisson, `k = 60` | `1-POISSON.DIST(60,2,TRUE)` | **0** | 14 | `6.35e-67` |
| Binomial, `k = 90` | `1-BINOM.DIST(90,100,0.5,TRUE)` | **0** | 13 | `1.66e-18` |
| Lognormal, deep tail | `1-LOGNORM.DIST(2981,0,1,TRUE)` | **0** | 15 | `6.22e-16` |

```excel
=1-NORM.S.DIST(15,TRUE)                  ' 0
=K_STATS_NormalStandard_Survival(15)     ' 3.67096619931E-51
```

### Functions Excel does not have at all

| Need | Excel | This library |
|---|---|---|
| Inverse survival | *(none)* | `K_STATS_NormalStandard_InverseSurvival(q)` |
| Uniform distribution function | *(none)* | `K_STATS_Uniform_Cumulative(x, a, b)` |
| Discrete uniform | *(none)* | `K_STATS_DiscreteUniform_Cumulative(x, a, b)` |
| Log-mass for discrete families | *(none)* | `K_STATS_Binomial_LogPMF(k, n, p)` |

Log-mass matters more than it looks: `BINOM.DIST(900,1000,0.5,FALSE)` underflows
to `0`, while the log-mass is a perfectly ordinary `-371.23`.

---

## ⚖️ How results are graded

An earlier version of this study printed a single verdict column and a win/loss
tally. It was discarded, because it gave the same weight to

```text
1.8E-14  vs  1.8E-16      both correct to 14+ digits; nobody can use the difference
1.0E+00  vs  1.6E-16      one side has NO correct digits at all
```

and reported a roughly even contest when the real picture is *never meaningfully
behind, occasionally far ahead*. **A comparison that cannot distinguish a rounding
difference from a wrong answer is worse than no comparison.**

The analyzer therefore reports two independent columns:

| Column | Question |
|---|---|
| **Closer** | which implementation is nearer the reference — often true and meaningless |
| **Fit for use** | whether each side clears an absolute bar — the column that should drive decisions |

with a two-level bar, stated so a reader can disagree with the numbers rather than
having to infer them:

| Grade | Correct digits | Meaning |
|---|:---:|---|
| **reference** | ≥ 12 | safe as a **building block** — can be fed into iteration, root-finding or accumulation without its error becoming visible. The standard this library's own contracts are written to |
| **report** | ≥ 6 | safe as a **directly reported** statistic — no published p-value or critical value carries more than about six significant figures |
| **inadequate** | < 6 | could change what a user reports |
| **wrong** | 0 | not an approximation of the answer at all |

---

## 📊 Overall result

Across 29 cases spanning all 15 families:

| Outcome | Count |
|---|---:|
| Both **reference grade** — difference immaterial | 16 |
| **Excel cannot serve, library can** | 12 |
| Library measurably behind but still usable | 1 |

The twelve break down as **8 cases returning zero correct digits** (all `1 - CDF`
deep tails) and **4 where Excel has no function at all**.

### The one case where the library is behind

`T.DIST.RT(2, 1E7)` — Excel full precision, library 10 correct digits.

It is reported rather than omitted. The cause is diagnosed: the incomplete-beta
continued fraction is ill-conditioned when `A ≫ B` and `X → 1`. Ten digits remains
adequate for any reported statistic and is below the reference bar this library
sets for itself; see [Numerical Defects and Remediations](Numerical-Defects-and-Remediations).

> [!NOTE]
> Where Excel wins on the **Closer** column — seven cases — both sides are
> reference grade and the difference is unusable. That is reported plainly rather
> than filtered out.

---

## 🔬 Method

Both columns are evaluated through `Application.Evaluate`, so each is exercised
through the worksheet layer exactly as a user would write it. The library is **not**
given an in-VBA advantage over the native functions.

- **References**: mpmath at 50 digits, computed by a converging route and
  cross-checked. Where `mpmath.gammainc` itself fails to converge at large shape,
  explicit series and continued fractions are used and revalidated at higher
  precision.
- **Transport**: values are written as a `hi;lo` pair so no precision is lost
  through the CSV.
- **Delimiter**: the grid is **pipe-delimited**, because almost every field
  contains commas (`CHISQ.DIST(1E6,1E6,TRUE)`) and the VBA exporter splits without
  quote handling.
- **Absent functions**: a case where Excel offers nothing records `NONE` rather
  than being dropped — *"no function exists"* is the most consequential difference
  in the table.

Reproduce it:

```bash
cd benchmark/excel_comparison
python generate_excel_comparison.py     # references
# import M_STATS_PROBDIST_XLCMP.bas, run Export_ExcelComparison
python analyze_excel_comparison.py      # emits the table above
```

---

## 🧭 When Excel is the better choice

Stated plainly, because a comparison that never concedes anything is not credible:

| Situation | Use |
|---|---|
| A t-test at df 20, a chi-square at df 5, ordinary central probabilities | **Excel** — simpler, no import, equally accurate |
| A deep tail, or any `1 - CDF` construction | **This library** |
| A quantile from a small exceedance probability | **This library** — Excel has no inverse survival |
| Log-mass, uniform, or discrete-uniform surfaces | **This library** — Excel has no function |
| Extreme shape or degree-of-freedom parameters | **This library**, within its measured envelopes |
| You need a stated, testable error bound | **This library** — 161 measured contracts |

---

## 🔗 Related pages

- [📏 Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [🚧 Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains)
- [🔍 Evidence and Provenance](Evidence-and-Provenance)
- [🩺 Numerical Defects and Remediations](Numerical-Defects-and-Remediations)
