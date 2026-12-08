# 📈 Benchmarking and Accuracy Contracts

This page describes the repository’s external numerical-evidence layer.

---

## 🎯 Purpose

The VBA regression harness protects behavior.

The benchmark system answers a different question:

> “How accurate is the current implementation against independently generated references, in explicitly defined regimes?”

Both layers are necessary.

---

## 🧱 Main benchmark artifacts

Located under `benchmark/`:

- `accuracy_contracts.csv`
- `accuracy_guarantees.csv`
- `probability_accuracy_grid.csv`
- `compute_errors.py`
- `accuracy_summary.md`
- `numerical_limitations.csv`
- specialized study folders such as:
  - `logbeta_study/`
  - `delta_seam_study/`
  - `beta_f_unbalanced/`
  - `f_envelope/` (superseded; kept as the record of the pre-repair behaviour)
  - `holdout/`

---

## 🧠 Core ideas

### 1. Regime-aware contracts

Each contract defines:

- the function or kernel;
- the numerical regime;
- the measured quantity;
- the error metric;
- the threshold, which is the measured target;
- the expected evaluator.

### Two tiers

Each contract has a measured target and a guarantee. The guarantee gates the release; the target is reported. [`accuracy_guarantees.csv`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/v1.0.0/benchmark/accuracy_guarantees.csv) lists both for every contract, with the basis of the guarantee, and is generated from the contracts by `benchmark/accuracy_tiers.py`. This page does not restate the figures.

![Scatter of the accuracy contracts on log axes, measured target against guarantee. Forward contracts sit on a floor of 1e-13, inverse contracts on a floor of 1e-12, absolute contracts on the diagonal. No guarantee is stricter than its target.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/accuracy-tiers.png)

Each dot is a contract in `accuracy_guarantees.csv`: the guarantee is derived from the measured target by a fixed rule, and none is stricter than its target. The figure shows the policy, not the accuracy of any function.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/accuracy-tiers.svg) · [Accessible description and generator](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/wiki-diagrams.md)

### 2. Independent references

References are generated independently from the VBA implementation.

### 3. Measured verdicts

The benchmark does not merely print raw differences. It computes a verdict against the stated contract.

### 4. Specialized studies

When a numerical issue deserves deeper investigation, it is studied separately rather than being buried in a broad catch-all table.

---

## ✅ Typical verdict categories

| Verdict | Meaning |
|---|---|
| `PASS` | measured error is within the stated threshold |
| `FAIL` | measured error exceeds the threshold |
| `KNOWN LIMITATION` | a documented limitation is being carried explicitly |
| `CHARACTERIZATION ONLY` | behavior is measured but not currently used as a pass/fail release claim |
| `PENDING` | a contract exists but the required observation/evaluator set is incomplete |

---

## 🛡️ Strict gate philosophy

The benchmark gate is intentionally strict.

It does **not** treat a partially populated contract as a valid pass.

If required observations are missing, or a required evaluator is unavailable, the contract should not quietly pass on a subset. That prevents false confidence.

---

## 🧪 Why family-specific regimes matter

A few examples:

- balanced and unbalanced Beta behavior are different enough to justify separate contracts;
- direct tail accuracy is not meaningfully summarized by the same metric as a central probability;
- inverse functions should often be measured by both quantile error and reconstructed tail residual;
- discrete inverses may be best described in exact-step terms rather than floating relative error.

---

## 📂 Specialized numerical studies

### `logbeta_study/`
Used to investigate stable `LogBeta` behavior and seam decisions.

### `delta_seam_study/`
Used to study log-gamma-difference seam behavior and support a measured design decision.

### `beta_f_unbalanced/`
Used to characterize the effect of unbalanced Beta normalization and its downstream impact.

### `f_envelope/`
Used to understand F-family envelope behavior in sensitive regimes. Superseded by `envelope_probe/` after the incomplete-beta prefactor repair; see [Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains).

### `holdout/`
Used to check whether the claimed behavior generalizes beyond the main contract points.

---

## 🔄 Relationship to Excel CI

The hosted accuracy gate and the Excel regression workflow are related but distinct.

### Excel CI

- executes VBA code through desktop Excel;
- validates the regression harness on current imported modules.

### Accuracy gate

- evaluates committed benchmark observations and contract definitions;
- does not itself run desktop Excel;
- requires fresh exports when numerical source changes affect measured functions.

This distinction is important.

---

## 📉 What this system prevents

The benchmark layer is designed to prevent several common documentation failures:

- claiming one tolerance for every regime;
- hiding known limitations inside a single blended “worst error” number;
- silently accepting partial evidence;
- confusing behavior tests with accuracy evidence;
- treating source-code changes as benchmark evidence without regenerating observations.

---

## 🧭 How to work with the benchmark system

1. modify source only with a clear numerical reason;
2. run the VBA regression suite;
3. regenerate any affected benchmark exports;
4. recompute benchmark errors;
5. inspect `accuracy_summary.md`;
6. update documentation if the validated contract has changed.

---

## 🔎 Related pages

- [Testing and Regression Harness](Testing-and-Regression-Harness)
- [Excel VBA CI](Excel-VBA-CI)
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)

---

## 🔗 Where the rest of the story lives

This page describes **contract structure**. Three companion pages cover the
surrounding machinery:

| Page | Covers |
|---|---|
| [🔍 Evidence and Provenance](Evidence-and-Provenance) | SHA-256 source binding, the independent holdout, the strict gate, self-testing CI, and the mandatory regeneration order |
| [🚧 Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains) | how a measured cap is set, why one moved five orders of magnitude, and the difference between an accuracy limit and an iteration-budget limit |
| [🆚 Excel Comparison](Excel-Comparison) | measured head-to-head against Excel's native functions, with the grading criteria |
