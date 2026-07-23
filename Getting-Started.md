# Getting Started

## Requirements

- Microsoft Excel with VBA support
- A macro-enabled workbook: `.xlsm` or `.xlsb`
- No non-standard VBA reference
- No add-in, installer, DLL, Python runtime, or COM library for production use

The benchmark tooling uses Python separately, but the probability library itself does not.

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

For regression testing, also import:

```text
tests/M_STATS_PROBDIST_TEST.bas
```

## Compile

Open the VBA editor and select:

```text
Debug → Compile VBAProject
```

Compilation should be performed after every module replacement. Delete old copies of modules before importing replacements; duplicate procedure names can otherwise produce ambiguous-name errors.

## First worksheet calls

### Standard Normal CDF

```excel
=K_STATS_NormalStandard_Cumulative(1.64485362695147)
```

### Normal density

```excel
=K_STATS_Normal_Density(110,100,15)
```

### Direct Normal survival

```excel
=K_STATS_Normal_Survival(145,100,15)
```

Use the direct survival function when the requested output is a small right-tail probability.

### Beta quantile

```excel
=K_STATS_Beta_InverseCumulative(0.975,2.5,7)
```

### Binomial PMF

```excel
=K_STATS_Binomial_PMF(7,10,0.6)
```

### Negative Binomial CDF

```excel
=K_STATS_NegativeBinomial_Cumulative(5,3,0.4)
```

This counts failures before the third success.

### Hypergeometric PMF

```excel
=K_STATS_Hypergeometric_PMF(4,10,20,100)
```

### Discrete Uniform PMF

```excel
=K_STATS_DiscreteUniform_PMF(2,-3,5)
```

### Discrete Uniform CDF at a real threshold

```excel
=K_STATS_DiscreteUniform_Cumulative(2.8,-3,5)
```

The support bounds are truncated toward zero. The threshold is not truncated: the CDF applies the mathematically correct floor-based step rule.

## VBA calls and diagnostics

```vba
Dim Result As Variant
Dim Status As String

Result = K_STATS_F_Survival(3.5, 8#, 15#, Status)

If IsError(Result) Then
    Debug.Print "Calculation failed: " & Status
Else
    Debug.Print CDbl(Result)
End If
```

Most public functions return `Variant` so they can return `Double` on success and `CVErr` on failure.

## Run the tests

```vba
Test_STATS_PROBDIST_RunAll
```

A successful run ends with:

```text
RESULT: ALL TESTS PASSED
```

Individual suite entry points:

```vba
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
Test_STATS_PROBDIST_RunDiscrete
```

## Updating modules safely

1. Back up the workbook.
2. Export or remove the old module.
3. Import the replacement `.bas` file.
4. Compile the entire VBA project.
5. Run the consolidated test harness.
6. Review any API or parameterization changes.
7. Save a new workbook version.
8. Record the repository commit or release tag used.

## Next steps

- Read [API Reference](API-Reference) for the complete surface.
- Read [Numerical Accuracy and Design](Numerical-Accuracy-and-Design) before relying on extreme tails or large parameters.
- Read [Error Handling and Diagnostics](Error-Handling-and-Diagnostics) for `#NUM!`, `#VALUE!`, and `Status`.

---

[Home](Home) · [Previous: Home](Home) · [Next: Architecture](Architecture)
