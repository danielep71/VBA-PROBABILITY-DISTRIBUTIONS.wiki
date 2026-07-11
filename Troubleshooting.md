# 🛠️ Troubleshooting

<p align="center">
  <b>Diagnosis of compile, visibility, domain, tail and numerical-contract issues</b>
</p>

<p align="center">
  <img alt="Compile" src="https://img.shields.io/badge/Compile-Checklist-217346">
  <img alt="NUM" src="https://img.shields.io/badge/NUM-Predictable-orange">
  <img alt="VALUE" src="https://img.shields.io/badge/VALUE-Unexpected-red">
  <img alt="Tests" src="https://img.shields.io/badge/Tests-RunAll-brightgreen">
</p>

---
> [!TIP]
> When a formula returns an error, reproduce the call in VBA with the optional `Status` argument and then run the corresponding family suite.

| Symptom | Likely cause | Resolution |
|---|---|---|
| `Sub or Function not defined` | Missing dependency module | Import all production modules and compile |
| `Ambiguous name detected` | Old duplicate helper modules remain | Remove obsolete duplicate `PROB_*` implementations |
| `#NAME?` in a worksheet | Module not imported, macros disabled, or workbook not macro-enabled | Enable macros, verify module names, save as `.xlsm`/`.xlsb` |
| `#NUM!` | Invalid domain, predictable overflow, density pole or non-convergence | Inspect arguments and retrieve `Status` from VBA |
| `#VALUE!` | Unexpected runtime failure | Reproduce in VBA with `Status`, compile and run the tests |
| Tail probability returns zero using `1-CDF` | Catastrophic cancellation | Call the dedicated `Survival` function |
| Fast inverse returns an unexpected endpoint result | Input was not validated | Use the validated inverse or enforce `0 < p < 1` |
| Internal `PROB_*` function does not appear in Function Wizard | Expected `Option Private Module` behavior | Call `K_STATS_*` from worksheets |
| Test macro does not appear in Macro dialog | Module visibility or project state issue | Run directly from Immediate Window and compile |
| Results differ slightly from Excel | Different algorithms and rounding paths | Compare within documented tolerance and test the relevant region |

## Compile checklist

1. Verify exact module names.
2. Remove older copies of the same modules.
3. Confirm `Option Explicit`.
4. Compile.
5. Run `Test_STATS_PROBDIST_RunAll`.

## Duplicate-name cleanup

The baseline centralizes shared helpers in:

```text
M_STATS_PROBDIST_CORE
M_STATS_PROBDIST_SPECIALFUNCS
```

Older family modules may contain private copies of names such as:

```text
PROB_IsFinite
PROB_TryExp
PROB_SetStatus
```

Do not keep obsolete duplicate baselines in the same VBA project.

## Retrieving diagnostics

Worksheet formulas cannot conveniently expose a `ByRef Status` string. Reproduce the call in VBA:

```vba
Dim Status As String
Dim Result As Variant

Result = K_STATS_Weibull_InverseCumulative(0.99, 0.0000001, 100#, Status)

Debug.Print Result
Debug.Print Status
```

## Extreme-tail comparison

When checking a right-tail value against another system, compare:

```text
library survival ↔ reference survival
```

Do not compare the library survival to a reference value formed as `1 - rounded CDF`.

## Full-range Uniform inputs

The Uniform implementation intentionally accepts finite bounds whose mathematical width exceeds `Double` maximum. A third-party formula based on direct `Upper - Lower` may overflow even though the library result is valid.
