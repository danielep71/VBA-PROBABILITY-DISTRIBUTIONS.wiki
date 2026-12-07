# 🛠️ Troubleshooting

This page collects common issues encountered when importing, compiling, testing, or using the library.

---

## 1. “The project does not compile”

### Checks

- Confirm all production modules were imported.
- Confirm import order respected dependencies.
- Run `Debug → Compile VBAProject`.
- Make sure there are no duplicate modules with the same names from earlier experiments.

### Typical fix

Re-import the production modules cleanly into a new workbook and compile again.

---

## 2. “A public function returns `#NUM!`”

Possible causes include:

- invalid parameter domain;
- unsupported magnitude for the current implementation contract;
- non-convergence in an iterative kernel;
- overflow or a non-representable support-edge density.

### Best step

Call the function from VBA with a `Status` argument and inspect the message.

---

## 3. “A public function returns `#VALUE!`”

This usually indicates an unexpected runtime failure rather than a documented numerical failure.

### Best step

- capture the exact input set;
- reproduce from VBA with `Status`;
- run the regression harness;
- open an issue with a minimal reproducible case.

---

## 4. “Why is my upper-tail probability zero?”

If you computed the tail as:

```text
1 - CDF(x)
```

you may have lost the tail numerically.

### Fix

Use the direct survival function instead.

---

## 5. “Why does `InverseCDF(1 - q)` fail for tiny `q`?”

Because `1 - q` may round to exactly `1` in `Double` arithmetic.

### Fix

Use the direct inverse-survival function where provided.

---

## 6. “Why are discrete counts accepted as `Double`?”

Because worksheet inputs arrive numerically as `Double`, and some exact-integer domains exceed the range of VBA `Long`.

The module therefore uses a documented count policy rather than forcing everything through `Long`.

---

## 7. “Why does Discrete Uniform CDF accept a non-integer `X`?”

Because a discrete CDF is naturally defined as a step function over the real line.

The implementation uses the correct floor-threshold behavior rather than requiring `X` itself to be an integer.

---

## 8. “The benchmark says PASS, but I changed source code”

The hosted accuracy gate evaluates **committed benchmark observations**, not the current source directly.

### Fix

Regenerate any affected Excel/VBA benchmark exports and rerun the benchmark pipeline.

---

## 9. “GitHub Actions did not run the Excel regression”

The workflow requires an online self-hosted Windows runner with desktop Excel installed and configured.

### Checks

- is the runner online?
- are the required labels present?
- is Excel available?
- can the machine run COM automation?

---

## 10. “Where should I add a new feature?”

- new univariate discrete distribution → `M_STATS_PROBDIST_DISCRETE`
- new reusable special-function kernel → `M_STATS_PROBDIST_SPECIALFUNCS`
- new matrix/multivariate support → out of scope here; it belongs in a separate project

---

## 🔎 Related pages

- [Error Handling and Diagnostics](Error-Handling-and-Diagnostics)
- [Getting Started](Getting-Started)
- [Module Reference](Module-Reference)
