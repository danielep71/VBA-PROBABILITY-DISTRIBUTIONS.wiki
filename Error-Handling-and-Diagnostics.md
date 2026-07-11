# 🧯 Error Handling and Diagnostics

<p align="center">
  <b>Worksheet-compatible error classification, optional diagnostics and valid-underflow policy</b>
</p>

<p align="center">
  <img alt="Invalid domain" src="https://img.shields.io/badge/Invalid_Domain-NUM-orange">
  <img alt="Predictable overflow" src="https://img.shields.io/badge/Overflow-NUM-orange">
  <img alt="Unexpected runtime" src="https://img.shields.io/badge/Runtime_Error-VALUE-red">
  <img alt="Underflow" src="https://img.shields.io/badge/Valid_Underflow-Zero-brightgreen">
</p>

---
> [!NOTE]
> The Boolean Try contract originates in [CORE](Module-M_STATS_PROBDIST_CORE), while the public `CVErr` mapping is owned by each distribution-family module.

## Public return type

Most worksheet-facing functions return:

```vba
As Variant
```

This allows either:

- a valid `Double`; or
- a worksheet-compatible `CVErr`.

## Error classification

| Failure class | Returned worksheet error |
|---|---|
| Invalid probability or parameter domain | `CVErr(xlErrNum)` |
| Predictable arithmetic overflow | `CVErr(xlErrNum)` |
| Density pole that cannot be represented finitely | `CVErr(xlErrNum)` |
| Iterative non-convergence | `CVErr(xlErrNum)` |
| Unexpected runtime/VBA failure | `CVErr(xlErrValue)` |

This distinction is deliberate:

- `#NUM!` means the request or numerical outcome is outside the public numerical contract;
- `#VALUE!` indicates an unexpected implementation/runtime failure path.

## Underflow policy

Underflow is not automatically an error.

If a mathematically positive result is smaller than the representable `Double` range and rounds to zero, zero is returned where that is the correct floating-point limit.

Examples include sufficiently remote densities and survival probabilities.

## Optional `Status` argument

Public distribution functions include:

```vba
Optional ByRef Status As String = ""
```

Example:

```vba
Dim Status As String
Dim Result As Variant

Result = K_STATS_Gamma_Density(-1#, 2#, 3#, Status)

If IsError(Result) Then
    Debug.Print Status
End If
```

Status is the intended detailed diagnostic channel.

## Status-bar policy

`M_STATS_PROBDIST_CORE` defines:

```vba
Public Const PROB_WRITE_STATUS_BAR As Boolean = False
```

The default avoids unreliable or high-churn `Application.StatusBar` writes from worksheet UDF recalculation.

## No message boxes

Numerical UDFs do not raise `MsgBox`.

A worksheet recalculation may call a UDF thousands of times; modal dialogs would make the workbook unusable and violate functional calculation behavior.

## VBA caller pattern

```vba
Option Explicit

Public Sub SafeCall()

    Dim Result As Variant
    Dim Status As String

    Result = K_STATS_F_InverseCumulative(0.999, 5#, 20#, Status)

    If IsError(Result) Then
        Select Case CLng(Result)
            Case xlErrNum
                Debug.Print "Predictable numerical failure: "; Status

            Case xlErrValue
                Debug.Print "Unexpected runtime failure: "; Status

            Case Else
                Debug.Print "Other worksheet error: "; Status
        End Select

        Exit Sub
    End If

    Debug.Print CDbl(Result)

End Sub
```

## Validation principles

- invalid inputs are not clipped;
- negative scales are not converted to positive scales;
- endpoint probabilities are not nudged into the open interval;
- unsupported shape magnitudes are not silently capped;
- a failed iteration is not labeled an approximate success.

The one explicit exception is the fast inverse-normal helper, whose documented contract is designed for validated numerical callers and returns `Double`.
