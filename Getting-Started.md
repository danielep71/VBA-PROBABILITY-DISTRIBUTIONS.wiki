# Getting Started

## Requirements

- Microsoft Excel with VBA support;
- no external DLL, COM library, add-in, or numerical runtime;
- a macro-enabled workbook (`.xlsm` or `.xlsb`) or another VBA host project.

## Import order

Import the production modules in dependency order:

```text
src/M_STATS_PROBDIST_CORE.bas
src/M_STATS_PROBDIST_SPECIALFUNCS.bas
src/M_STATS_PROBDIST_NORMALFAMILY.bas
src/M_STATS_PROBDIST_TFAMILY.bas
src/M_STATS_PROBDIST_CONTINUOUS.bas
src/M_STATS_PROBDIST_DISCRETE.bas
```

Then choose:

```text
VBA Editor → Debug → Compile VBAProject
```

For regression testing, also import:

```text
tests/M_STATS_PROBDIST_TEST.bas
```

## Demo workbook

The current repository workbook is:

[`examples/STATS-Distributions demo.xlsm`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/STATS-Distributions%20demo.xlsm)

Review the source before enabling macros and follow your organisation's macro-security policy.

## First worksheet formulas

```excel
=K_STATS_NormalStandard_Cumulative(1.64485362695147)
=K_STATS_Normal_InverseCumulative(0.99,100,15)
=K_STATS_StudentT_Survival(3,12)
=K_STATS_Gamma_InverseCumulative(0.99,3,2)
=K_STATS_Binomial_PMF(7,20,0.35)
=K_STATS_Poisson_Cumulative(12,8.5)
=K_STATS_Geometric_Cumulative(4,0.2)
```

## Calling from VBA

```vba
Option Explicit

Public Sub Example_PoissonQuantile()
    Dim Result As Variant
    Dim Status As String

    Result = K_STATS_Poisson_InverseCumulative(0.99, 25#, Status)

    If IsError(Result) Then
        Debug.Print "Calculation failed: " & Status
    Else
        Debug.Print "Poisson quantile: "; CDbl(Result)
    End If
End Sub
```

## Optional diagnostics

Most public UDFs accept:

```vba
Optional ByRef Status As String = ""
```

- success clears `Status`;
- predictable numerical failure returns `#NUM!` and explains the reason in `Status`;
- unexpected VBA runtime failure returns `#VALUE!`.

## Run the complete regression suite

```vba
Test_STATS_PROBDIST_RunAll
```

A successful run ends with:

```text
RESULT: ALL TESTS PASSED
```


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
