# ⚡ Getting Started

This page is the practical entry point for installing, compiling, testing, and using the library.

> [!NOTE]
> The current release is **[v1.0.1](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/releases/tag/v1.0.1)**, published on 2026-12-25. Download `VBA-Probability-Distributions-1.0.1.zip` from that page, verify it with `SHA256SUMS`, and import the modules it contains. The same page carries the user manual (`VBA-Probability-Distributions-User-Manual-v1.0.1.pdf`) and the demo workbook (`Probability-Distributions-Demo.xlsm`); their SHA-256 values are in the release notes. The `main` branch is development source.

---

## 🧭 From inputs to results

![Six steps from a question to a checked result: choose the distribution, supply its parameters, select the function and the tail, calculate in a worksheet or in VBA, interpret the result and handle #NUM! and #VALUE! with the Status message. Worked example: the 95th percentile of a Gamma waiting time with shape 2 and scale 1.5 is 7.1158.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/fb92c3f720d4f935e45e06bddf1e5a915ab605ca/assets/inputs-to-results.png)

One worked example through the six steps of every call, from the choice of a distribution to the handling of errors. The sections below follow the same order: import, first worksheet examples, the first VBA example and how results are returned.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/fb92c3f720d4f935e45e06bddf1e5a915ab605ca/assets/inputs-to-results.svg) · [Accessible step table, checks and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/fb92c3f720d4f935e45e06bddf1e5a915ab605ca/docs/visuals/inputs-to-results.md)

---

## 📦 Import order

Import the standard modules in this order:

```text
src/M_STATS_PROBDIST_CORE.bas
src/M_STATS_PROBDIST_SPECIALFUNCS.bas
src/M_STATS_PROBDIST_NORMALFAMILY.bas
src/M_STATS_PROBDIST_TFAMILY.bas
src/M_STATS_PROBDIST_CONTINUOUS.bas
src/M_STATS_PROBDIST_DISCRETE.bas
```

Then compile the project:

```text
VBA Editor → Debug → Compile VBAProject
```

Save as a macro-enabled workbook:

- `.xlsm`, or
- `.xlsb`

> [!TIP]
> Importing in dependency order keeps the project clean and avoids transient compile confusion while modules are being added.

---

## 🧪 Import the regression harness

To run the full test suite, also import:

```text
tests/M_STATS_PROBDIST_TEST.bas
```

Run everything:

```vba
Test_STATS_PROBDIST_RunAll
```

Run an individual layer:

```vba
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
Test_STATS_PROBDIST_RunDiscrete
```

A successful full run ends with:

```text
RESULT: ALL TESTS PASSED
```

---

## 🧭 First worksheet examples

### Standard Normal CDF

```excel
=K_STATS_NormalStandard_Cumulative(1.64485362695147)
```

### Normal quantile

```excel
=K_STATS_Normal_InverseCumulative(0.99,100,15)
```

### Direct Normal upper-tail quantile

```excel
=K_STATS_NormalStandard_InverseSurvival(1E-18)
```

### Student t survival

```excel
=K_STATS_StudentT_Survival(3,12)
```

### Gamma quantile

```excel
=K_STATS_Gamma_InverseCumulative(0.99,3,2)
```

### Binomial mass

```excel
=K_STATS_Binomial_PMF(7,20,0.35)
```

### Poisson quantile

```excel
=K_STATS_Poisson_InverseCumulative(0.99,25)
```

### Geometric cumulative

```excel
=K_STATS_Geometric_Cumulative(4,0.2)
```

### Negative Binomial cumulative

```excel
=K_STATS_NegativeBinomial_Cumulative(5,3,0.4)
```

### Hypergeometric mass

```excel
=K_STATS_Hypergeometric_PMF(4,10,20,100)
```

### Discrete Uniform CDF

```excel
=K_STATS_DiscreteUniform_Cumulative(2.8,-3,5)
```

---

## 💻 First VBA example

```vba
Option Explicit

Public Sub Example_BinomialTail()
    Dim Result              As Variant
    Dim Status              As String

    Result = K_STATS_Binomial_Survival(14#, 20#, 0.35, Status)

    If IsError(Result) Then
        Debug.Print "Calculation failed: " & Status
        Exit Sub
    End If

    Debug.Print "Binomial survival = "; CDbl(Result)
End Sub
```

---

## 🛡️ How results are returned

Public worksheet-facing functions return `Variant` so they can return either:

- a valid `Double`, or
- a worksheet error such as `#NUM!` or `#VALUE!`.

Many functions also support:

```vba
Optional ByRef Status As String = ""
```

This allows VBA callers to get a human-readable diagnostic while keeping the worksheet return value standard.

Example:

```vba
Dim X As Variant
Dim S As String

X = K_STATS_Gamma_InverseCumulative(0.99, 3#, 2#, S)

If IsError(X) Then
    Debug.Print S
End If
```

---

## 📐 Parameterization reminders

| Distribution | Key convention |
|---|---|
| Lognormal | parameters are the mean and standard deviation of `Log(X)` |
| Gamma | uses **shape** and **scale** |
| Exponential | uses **rate** `Lambda` |
| Geometric | counts **failures before the first success** |
| Negative Binomial | counts **failures before the r-th success** |
| Discrete Uniform | support is all integers from `LowerBound` to `UpperBound`, inclusive |

---

## 🎯 Best practice for tail work

Prefer direct tail functions when possible.

Instead of:

```text
1 - CDF(x)
```

use:

```text
Survival(x)
```

Instead of:

```text
InverseCDF(1 - q)
```

use:

```text
InverseSurvival(q)
```

where provided.

This avoids loss of precision when the central probability is extremely close to one.

---

## 🖼️ Try it in the demo workbook

The Explorer sheet of the demo workbook calls the same functions from editable inputs: choose a distribution and its parameters, and the single-point results, a spilled grid and the charts update.

![Distribution Explorer sheet: editable inputs for a Normal distribution with mean 0 and standard deviation 1, the input status with macros enabled, single-point results, the start of a spilled grid of density, survival and cumulative values, and density and cumulative charts from -4 to 4.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-explorer.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

## 🔎 What to read next

- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Testing and Regression Harness](Testing-and-Regression-Harness)
- [Troubleshooting](Troubleshooting)
