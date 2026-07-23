# Error Handling and Diagnostics

## Public return contract

Most worksheet-facing functions return `Variant`.

| Outcome | Return |
|---|---|
| Valid calculation | `Double` |
| Invalid domain | `CVErr(xlErrNum)` |
| Unsupported magnitude | `CVErr(xlErrNum)` |
| Predictable overflow | `CVErr(xlErrNum)` |
| Density pole | `CVErr(xlErrNum)` |
| Non-convergence | `CVErr(xlErrNum)` |
| Unexpected runtime failure | `CVErr(xlErrValue)` |
| Valid floating-point underflow | `0` |

## Why `#NUM!` and `#VALUE!` are different

`#NUM!` means the request or numerical result is outside the documented mathematical or implementation contract.

`#VALUE!` means an unexpected runtime path occurred. It should be treated as a defect or integration problem rather than an ordinary invalid parameter.

## Optional `Status`

Most public functions accept:

```vba
Optional ByRef Status As String = ""
```

Example:

```vba
Dim Result As Variant
Dim Status As String

Result = K_STATS_DiscreteUniform_PMF(2#, 5#, -5#, Status)

If IsError(Result) Then
    Debug.Print Status
End If
```

The function returns `#NUM!`, while `Status` explains that the lower bound exceeds the upper bound after truncation.

`Status` is cleared on success.

## Worksheet use

A worksheet formula normally uses only the returned value:

```excel
=K_STATS_Beta_Cumulative(A2,B2,C2)
```

The optional diagnostic is primarily for VBA callers and test code.

## No modal UI

Production numerical functions do not call `MsgBox`.

Modal UI is inappropriate for:

- worksheet recalculation;
- large filled ranges;
- automated tests;
- CI execution;
- numerical loops.

## Underflow is not automatically an error

A far-tail mass may be positive mathematically but below the smallest representable Double. Returning zero is then the correct floating-point result.

Use LogPMF for discrete cases where the ordinary PMF underflows but the logarithm remains informative.

## Common `#NUM!` causes

- probability not strictly inside `(0,1)` for an inverse;
- non-positive scale or shape;
- reversed support bounds;
- count outside a family-specific domain;
- F degrees of freedom beyond the measured envelope;
- density requested at an unbounded support pole;
- result would overflow Double;
- iterative kernel did not converge.

## Common `#VALUE!` causes

- unexpected runtime error;
- duplicate or inconsistent modules causing an unanticipated call path;
- corrupted imported code;
- a defect not covered by the predictable numerical contract.

A reproducible `#VALUE!` from valid documented input should be reported as a bug.

---

[Home](Home) · [Previous: Repository Structure](Repository-Structure) · [Next: Testing](Testing-and-Regression-Harness)
