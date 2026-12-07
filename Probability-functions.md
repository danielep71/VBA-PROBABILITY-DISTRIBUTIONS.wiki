# 📊 Density, cumulative, survival and quantile

[Home](Home) · [Getting Started](Getting-Started) · [API Reference](API-Reference)

![Four calculated Standard Normal panels at z=1: density height, cumulative left area, survival right area and inverse cumulative probability.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/a4b078fdec039ed28726119d5a2453049d3a7857/assets/probability-functions.png)

The same Standard Normal threshold is read as density height, left-tail probability, right-tail probability and inverse cumulative probability. Shading represents areas under the PDF. Probability labels include the full infinite tails, although the plots show finite windows.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/a4b078fdec039ed28726119d5a2453049d3a7857/assets/probability-functions.svg) · [Accessible guide, generator and validation](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/a4b078fdec039ed28726119d5a2453049d3a7857/docs/visuals/probability-functions.md)

## 📐 One example throughout

Z is Standard Normal: mean 0, standard deviation 1, threshold z = 1. Labels are rounded for display; inversion uses the full stored probability.

| Quantity | Interpretation | Mathematical reference (rounded) |
| --- | --- | --- |
| Density f(1) | Curve height, not point probability | 0.241970724519143 |
| Cumulative F(1) = P(Z ≤ 1) | Blue area to the left of 1 | 0.841344746068543 |
| Survival S(1) = P(Z > 1) | Teal area to the right of 1 | 0.158655253931457 |
| Quantile F⁻¹(F(1)) | Recover the threshold from its cumulative probability | approximately 1 in binary64 |

For continuous Z, P(Z = 1) = 0. Interval probability is an area under the density, not under the CDF or survival curve. A density can exceed one for other scales or distributions.

For discrete X, PMF(k) = P(X = k) is a point probability. Survival uses the strict upper tail P(X > x); for integer-valued X, P(X ≥ k) = S(k − 1). A discrete quantile is the smallest supported k with F(k) ≥ p for interior probabilities; its round trip need not be equality.

## ⚡ Worksheet example

Import the production modules according to Getting Started, then enter:

| Cell | Formula | Meaning |
| --- | --- | --- |
| B2 | `=1` | Shared threshold |
| B3 | `=K_STATS_NormalStandard_Density(B2)` | Density height |
| B4 | `=K_STATS_NormalStandard_Cumulative(B2)` | Full-precision cumulative probability p |
| B5 | `=K_STATS_NormalStandard_Survival(B2)` | Direct survival probability q |
| B6 | `=K_STATS_NormalStandard_InverseCumulative(B4)` | Recovered threshold |

Format cells to six decimals if desired; do not replace B4 with the rounded label 0.841345. Survival is mathematically 1 − F, but direct Survival avoids loss from subtracting a rounded CDF near one. Direct inverse survival is available for Standard Normal, Normal and Lognormal; availability differs across families.

## 🖼️ In the demo workbook

The Probabilities sheet of the demo workbook reads the same four quantities for two points: lower, upper and interval probabilities, and the quantile that inverts them, with its round-trip check.

![Probabilities and Quantiles sheet: a Normal(0, 1) with points a = -1.2 and b = 1.2, the lower, upper and interval probabilities, the quantile at p = 0.95 with its round-trip check, and the density with P(X <= a) and P(a < X <= b) shaded.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-probabilities.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

## 🧪 Scope and provenance

The curves and annotations are reproducible mathematical illustrations, not new Excel execution or release certification. The committed generator checks API names and independently verifies the reference values with mpmath at 80 decimal digits. The companion documents regeneration and numerical tolerances.

The quantile display is limited to outputs −3 to 3; mathematical Normal endpoints are unbounded. Consult the documented endpoint/error behavior, current accuracy contracts and known limitations before use.

Published from reviewed [PR #277](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/pull/277), merged into the release branch on 2026-11-08. Immutable asset links identify that delivery. See the [current README](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS) for current assurance and release status.
