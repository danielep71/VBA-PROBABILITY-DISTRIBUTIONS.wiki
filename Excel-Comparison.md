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

This page compares the listed formulas and committed observations. It does not benchmark all equivalent Excel formulations, establish uniform accuracy, or certify the current source.

The `1 - CDF` expressions below can lose the requested tail. They are not always necessary: normal symmetry gives `NORM.S.DIST(-z,TRUE)`, while Exponential and Weibull tails have direct elementary formulas. The library provides a consistent direct-tail API.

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

Log-mass remains useful when a probability would underflow. The committed binomial example `k=900, n=1000, p=0.5` has log-mass about `-371.23`; its probability is representable, so it is not an underflow example.

---

## ⚖️ How results are graded

The study separates closeness to the reference from two chosen digit thresholds. Neither column alone establishes suitability for downstream calculations; conditioning, tail requirements and accumulated error matter.

The analyzer therefore reports two independent columns:

| Column | Question |
|---|---|
| **Closer** | which implementation is nearer the reference — often true and meaningless |
| **Fit for use** | whether each side clears the study's stated digit threshold |

with a two-level bar, stated so a reader can disagree with the numbers rather than
having to infer them:

| Grade | Correct digits | Meaning |
|---|:---:|---|
| **reference** | ≥ 12 | study threshold; downstream accuracy depends on conditioning and use |
| **report** | ≥ 6 | study threshold; suitability depends on the application |
| **inadequate** | < 6 | could change what a user reports |
| **wrong** | 0 | not an approximation of the answer at all |

---

## 📊 Overall result

Across 29 cases spanning all 15 families:

| Outcome | Count |
|---|---:|
| Both **reference grade** | 15 |
| Listed Excel formula unavailable/unusable; library usable | 12 |
| Both usable; Beta survival favours the library grade | 1 |
| Both usable; large-df Student t favours Excel grade (committed observation, before #34) | 1 |

The twelve break down as **8 cases returning zero correct digits** (all `1 - CDF`
deep tails) and **4 where Excel has no function at all**.

### The one case where the library is behind

`T.DIST.RT(2, 1E7)` — Excel full precision, library 10 correct digits in the committed observation.

That observation predates the large-df route of #34. The point is now served by that route, whose contract is `StudentT_Survival.envelope_domain.output_rel`, so the recorded library result and this grade will change at the next export of the grid. The comparison record still holds the earlier value.

It is reported rather than omitted. The cause of the recorded result was diagnosed: the incomplete-beta
continued fraction is ill-conditioned when `A ≫ B` and `X → 1`. Ten digits remains
above the study's reporting threshold but below its reference threshold; suitability still depends on the application; see [Numerical Defects and Remediations](Numerical-Defects-and-Remediations).

The 2026-09-30 audit reproduced these counts by rerunning the analyzer on the committed observations, not by running a fresh Excel export. In the closeness column, Excel leads in eight cases: seven have both sides at reference grade, and the eighth is the large-df Student t case above.

## 🐍 And against SciPy, on the same cases

The demo workbook's Comparison sheet adds a third implementation to the same 29 cases: SciPy 1.17.1, graded against the same 50-digit mpmath reference. SciPy is compared, not used as the reference. Counting a difference of one correct digit or more:

| Outcome | Cases |
|---|---:|
| Library and SciPy within one digit | 22 |
| Library ahead | 5 |
| SciPy ahead | 2 |

| Case | Library digits | SciPy digits |
|---|---:|---:|
| Standard normal survival, `z = 8` | 15.8 | 14.2 |
| Standard normal survival, `z = 15` | 16.0 | 13.8 |
| Chi-square survival, deep tail | 16.0 | 14.2 |
| Gamma survival, deep | 16.0 | 14.9 |
| Poisson survival, deep | 15.4 | 13.5 |
| Weibull survival, deep | 13.4 | 16.0 |
| Binomial survival, deep | 14.6 | 15.9 |

These are 29 selected cases, chosen to show difficult tails, with one value each: not a systematic study of SciPy. Near 16 digits a difference of one or two digits rarely matters in use; the gap that matters is the one with the `1 - CDF` formulas above. The digits come from one recorded Distribution Explorer run (47860207443, Excel 16.0 build 20729), kept in [`benchmark/excel_comparison/scipy_comparison_47860207443.json`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/caef732253535d69f7ee48924ba086a9477206b1/benchmark/excel_comparison/scipy_comparison_47860207443.json).

## 🖼️ The Comparison sheet

The demo workbook's Comparison sheet reads one case four ways, Excel's own function, the library and SciPy against the 50-digit reference, and charts the correct digits of every case.

![Comparison sheet: the case normal survival at z = 8 read four ways, Excel's 1-NORM.S.DIST(8,TRUE) giving 0 correct digits, the library 15.8 and SciPy 14.2 against a 50-digit mpmath reference, and a bar chart of correct digits for every case.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-comparison.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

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
python generate_excel_comparison.py     # rewrites grid: use a disposable checkout
# import M_STATS_PROBDIST_XLCMP.bas, run Export_ExcelComparison
python analyze_excel_comparison.py      # emits the table above
```

---

## 🧭 When Excel is the better choice

Stated plainly, because a comparison that never concedes anything is not credible:

| Situation | Use |
|---|---|
| A t-test at df 20, a chi-square at df 5, ordinary central probabilities | **Excel** — simpler, no import, equally accurate |
| A deep tail | Use a direct-tail method; compare the library with stable Excel alternatives where available |
| A quantile from a small exceedance probability | **This library** — Excel has no inverse survival |
| Log-mass, uniform, or discrete-uniform surfaces | **This library** — Excel has no function |
| Extreme shape or degree-of-freedom parameters | Compare validated methods for the exact regime and check the [recorded numerical limitations](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/v1.0.0/benchmark/numerical_limitations.csv) |
| You need a stated, testable error bound | Review the [accuracy guarantees](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/v1.0.0/benchmark/accuracy_guarantees.csv), their measured regimes and the recorded limitations |

---

## 🔗 Related pages

- [📏 Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [🚧 Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains)
- [🔍 Evidence and Provenance](Evidence-and-Provenance)
- [🩺 Numerical Defects and Remediations](Numerical-Defects-and-Remediations)
- [🧪 Probability Lab — Comparison](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#comparison) — browse the retained cases in the browser
