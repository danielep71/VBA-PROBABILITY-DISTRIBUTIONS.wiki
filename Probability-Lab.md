# 🧪 Probability Lab

The **[Probability Lab](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/)** is an interactive browser companion to the library. It runs entirely in your browser, with local JavaScript and no external requests, and lets you explore all 17 distribution surfaces without opening Excel.

> [!IMPORTANT]
> The Lab is an **exploratory development preview**, scheduled for v1.0.2 under [issue #520](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/520). Its calculations come from browser kernels, not from the VBA modules. They do not execute or certify VBA or Excel, and they are not a substitute for the certified results of the release.

---

## 🧭 Modules

| Module | What it does |
|---|---|
| [Explorer](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#explorer) | Density or PMF, CDF, direct survival, lower and upper thresholds, linear and logarithmic plots, with the matching `K_STATS_` worksheet formula |
| [Parameter Effects](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#parameter-effects) | Three editable scenarios on common grids, and one-factor sweeps for the 16 parameterized families |
| [Normal tails](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#tails) | Direct survival against `1 − CDF` for the Normal distribution |
| [Extreme Tails](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#extreme-tails) | Upper- and lower-tail scans for all 17 families, log-probabilities and binary64 diagnostics |
| [Excel / VBA / Python comparison](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#comparison) | 91 retained cases from the published comparison studies, with their recorded Excel and VBA values |
| [Discrete Distributions](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#discrete) | Real event thresholds, quantile jumps, interval sums and log-PMF for the six discrete families |
| [Financial Risk](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#financial-risk) | Educational VaR and Expected Shortfall for market, credit, operational and model-risk cases |
| [Errors & Diagnostics](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#diagnostics) | The retained error-behaviour study, with a playground for mapped public functions |
| [Validation Dashboard](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#validation-dashboard) | A read-only view of the committed Excel regression, holdout and accuracy-contract records |

---

## 🎯 What it is and is not

- **It is** a way to see how a distribution behaves: shapes, tails, parameter effects, discrete jumps.
- **It is** a view of evidence that already exists in the repository. The comparison, diagnostics and validation modules replay committed records and say so.
- **It is not** VBA. The browser kernels are independent of the library, and their preview domains are deliberately narrower.
- **It is not** a certification. Only the Excel regression and accuracy contracts certify the library; see [Evidence and Provenance](Evidence-and-Provenance).

---

## 🔬 How the Lab is checked

Each change to the Lab runs a dedicated workflow: deterministic Node test suites for every module, freshness checks on the generated data, and a real-browser smoke test in Chromium at desktop, phone and tablet sizes. The details and the commands to reproduce them are in the [Lab README](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/lab/README.md).

---

## 🔗 Related pages

- [📊 Probability functions](Probability-functions) — the four functions the Explorer plots
- [🎲 Discrete Distributions](Discrete-Distributions) — the library side of the Discrete module
- [🆚 Excel Comparison](Excel-Comparison) — the study behind the comparison module
- [🔍 Evidence and Provenance](Evidence-and-Provenance) — what actually certifies the library
