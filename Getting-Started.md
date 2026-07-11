# 🚀 Getting Started

<p align="center">
  <b>Import, compile, validate and call the distribution library from worksheets or VBA</b>
</p>

<p align="center">
  <img alt="Install" src="https://img.shields.io/badge/Install-Import_6_modules-217346">
  <img alt="Dependencies" src="https://img.shields.io/badge/External_Dependencies-None-lightgrey">
  <img alt="Compile" src="https://img.shields.io/badge/Compile-Required-orange">
  <img alt="First test" src="https://img.shields.io/badge/First_Test-RunAll-brightgreen">
</p>

---
> [!TIP]
> After the first successful test run, continue with the [🧱 Module Reference](Module-Reference) to understand the implementation behind each function.

## 1. Import the modules

Import the following files into the same VBA project:

```text
M_STATS_PROBDIST_CORE.bas
M_STATS_PROBDIST_SPECIALFUNCS.bas
M_STATS_PROBDIST_NORMALFAMILY.bas
M_STATS_PROBDIST_TFAMILY.bas
M_STATS_PROBDIST_CONTINUOUS.bas
M_STATS_PROBDIST_TEST.bas
```

Compile with:

```text
VBA Editor → Debug → Compile VBAProject
```

The library has no external DLL, COM or add-in dependency.

## 2. Run the release check

Open the Immediate Window with `Ctrl + G` and run:

```vba
Test_STATS_PROBDIST_RunAll
```

Do not begin integration work until the consolidated suite passes.

## 3. Enter a first worksheet formula

```excel
=K_STATS_NormalStandard_Cumulative(1.96)
```

Expected result:

```text
approximately 0.97500210485178
```

Additional examples:

```excel
=K_STATS_Normal_InverseCumulative(0.99,100,15)
=K_STATS_StudentT_Cumulative(2,10)
=K_STATS_ChiSquare_Survival(18.307,10)
=K_STATS_F_InverseCumulative(0.95,5,20)
=K_STATS_Gamma_Mean(3,2)
=K_STATS_Beta_Variance(2,5)
=K_STATS_Exponential_InverseCumulative(0.95,0.1)
=K_STATS_Weibull_Cumulative(100,1.5,80)
=K_STATS_Uniform_Density(4,0,10)
```

## 4. Call a function from VBA

```vba
Option Explicit

Public Sub Demo_GammaQuantile()

    Dim Result As Variant
    Dim Status As String

    Result = K_STATS_Gamma_InverseCumulative(0.99, 3#, 2#, Status)

    If IsError(Result) Then
        Debug.Print "Error code: "; CLng(Result)
        Debug.Print "Diagnostic: "; Status
        Exit Sub
    End If

    Debug.Print "Gamma quantile: "; CDbl(Result)

End Sub
```

## 5. Understand the two API layers

### Worksheet-facing layer

Use functions beginning with:

```text
K_STATS_
```

These return `Variant` so invalid domains and predictable numerical failures can return `CVErr`.

### Internal numerical layer

Names beginning with:

```text
PROB_
```

belong to the reusable numerical infrastructure. The `CORE` and `SPECIALFUNCS` modules use `Option Private Module`, which keeps those names out of Excel’s worksheet-function list while preserving project-wide visibility.

## 6. Use the optional Status argument

Every public distribution UDF ends with:

```vba
Optional ByRef Status As String = ""
```

The parameter is optional in worksheet formulas and useful in VBA:

```vba
Dim Status As String
Dim Answer As Variant

Answer = K_STATS_Beta_InverseCumulative(1.5, 2#, 3#, Status)

Debug.Print Status
```

The invalid probability returns `#NUM!`; `Status` explains why.

## 7. Choose CDF or survival deliberately

For a right-tail probability, prefer:

```excel
=K_STATS_StudentT_Survival(x,df)
```

rather than:

```excel
=1-K_STATS_StudentT_Cumulative(x,df)
```

The survival function evaluates the small tail directly and retains probabilities that subtraction may erase.

## 8. Production deployment

A production workbook may omit `M_STATS_PROBDIST_TEST`, but a development or release workbook should retain it.

Recommended release gate:

1. import or update all modules;
2. compile;
3. run `Test_STATS_PROBDIST_RunAll`;
4. save a clean source export;
5. tag the release only after the test summary is green.
