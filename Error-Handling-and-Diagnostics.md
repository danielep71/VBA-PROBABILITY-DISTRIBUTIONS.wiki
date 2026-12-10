# 🛡️ Error Handling and Diagnostics

This page documents the public numerical-failure contract.

---

## 🎯 Principle

Probability software should not hide every bad outcome behind the same generic error.

This repository therefore uses a deliberate worksheet-facing error policy.

---

## 📦 Public return model

Most worksheet-facing functions return `Variant` so they can return either:

- a valid `Double`, or
- a worksheet error such as `CVErr(xlErrNum)` or `CVErr(xlErrValue)`.

### Anatomy of a public call

![Flowchart of K_STATS_Gamma_Density: initialize, validate inputs, check the validated envelope, handle the support boundary, compute with guarded kernels and return a Double. Invalid inputs, an unsupported magnitude, a density pole and a failed kernel return #NUM!; any unexpected runtime error returns #VALUE!; valid underflow returns 0.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/call-flow.png)

The path of one public call, `K_STATS_Gamma_Density`, from validation to the returned `Double` or worksheet error. The figure is an illustration, not an Excel run.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/assets/call-flow.svg) · [Accessible description and generator](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/011b5e2cc40fad01d34a5825e6945e89e17af8a2/docs/visuals/wiki-diagrams.md)

---

## ✅ Normal successful outcomes

A successful calculation returns a finite `Double`.

Valid underflow to zero is also treated as a legitimate numerical result when appropriate.

---

## ❌ Public failure classes

| Situation | Public result | Meaning |
|---|---|---|
| invalid mathematical domain | `#NUM!` | request violates the function’s documented domain |
| unsupported magnitude / supported-domain breach | `#NUM!` | mathematically valid request outside the tested implementation range |
| predictable numerical overflow | `#NUM!` | result or required intermediate cannot be represented safely |
| non-representable density pole | `#NUM!` | density diverges at a support boundary |
| iteration / convergence failure | `#NUM!` | solver or kernel did not establish a reliable result |
| result beyond the `Double` range | `#NUM!` | a quantile or moment larger than the largest `Double` |
| undefined logarithm | `#NUM!` | `LogPMF` of an outcome with probability zero |
| unexpected runtime failure | `#VALUE!` | unanticipated execution-path failure |

---

## 💬 Diagnostic `Status`

Many public functions support:

```vba
Optional ByRef Status As String = ""
```

This allows the function to preserve a standard worksheet result while also reporting a readable internal explanation to VBA callers.

Example:

```vba
Dim Result As Variant
Dim Status As String

Result = K_STATS_Poisson_Cumulative(12#, 8.5, Status)

If IsError(Result) Then
    Debug.Print Status
End If
```

---

Step 6 of the [From inputs to results](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/fb92c3f720d4f935e45e06bddf1e5a915ab605ca/docs/visuals/inputs-to-results.md) diagram shows the two `#NUM!` cases of `K_STATS_Gamma_InverseCumulative` with their exact `Status` messages, and the `IsError` test in VBA.

## 🖼️ In the demo workbook

The Diagnostics sheet of the demo workbook shows what one function returns on valid input, at the edge of its support and on input it refuses, with the `Status` it reports and a sweep that returns `#NUM!` where the domain ends.

![Errors and Diagnostics sheet: K_STATS_Gamma_InverseCumulative(0.95, 2, 1.5) returning 7.1158 with an empty Status, what the result means, the domain of the function, a sweep of the probability from 0 to 1 with 99 numbers and 2 #NUM!, and the chart of the returned values.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-diagnostics.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

## 🎯 Why this matters

This design gives users three important benefits:

1. worksheet formulas behave like normal spreadsheet functions;
2. VBA callers can diagnose problems precisely;
3. numerical limitations are made visible rather than silently producing misleading numbers.

---

## 🧠 Underflow policy

Not every tiny result is an error.

If a mathematically valid quantity underflows to zero as a legitimate floating-point limit, the public result is zero.

That differs from cases where an algorithm fails to compute a valid result.

---

## 🧪 Error policy as a test target

The regression harness explicitly tests public error behavior.

This is important because error classification is part of the project’s public contract, not merely an implementation side effect.

---

## 🚫 What the library avoids

The numerical UDFs are designed to avoid:

- modal UI prompts;
- hidden `MsgBox` interactions;
- silent clipping of invalid parameters (the one exception is `K_STATS_NormalStandard_InverseCumulativeFast`, which moves a probability at or below 0 or at or above 1 slightly inside the interval, has no `Status` argument and never returns an error value);
- arbitrary output on non-convergent paths.

---

## 🔎 Related pages

- [Testing and Regression Harness](Testing-and-Regression-Harness)
- [Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
- [Troubleshooting](Troubleshooting)
- [Probability Lab — Errors & Diagnostics](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#diagnostics) — browse the retained error-behaviour study
