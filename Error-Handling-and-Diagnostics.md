# Error Handling and Diagnostics

## Public return model

Worksheet-facing routines return `Variant`, allowing either a finite numerical result or a worksheet error.

| Condition | Result |
|---|---|
| Valid finite calculation | `Double` |
| Invalid mathematical domain | `#NUM!` |
| Unsupported documented magnitude/domain | `#NUM!` |
| Predictable arithmetic overflow | `#NUM!` |
| Unbounded density pole | `#NUM!` |
| Iterative non-convergence | `#NUM!` |
| Unexpected VBA runtime failure | `#VALUE!` |
| Mathematically valid exponential underflow | `0` |

## Optional `Status`

Most public functions accept an optional `ByRef String`:

```vba
Dim Value As Variant
Dim Status As String

Value = K_STATS_F_Cumulative(1.2, 200000#, 10#, Status)
```

This returns `#NUM!` because the F CDF envelope requires both degrees of freedom to be at most `100000`, and `Status` explains the validated-domain failure.

## No modal UI

Production numerical UDFs do not raise `MsgBox`. Status-bar writes are globally gated and disabled by default. The intended diagnostic channel is the optional `Status` argument.

## Predictable versus unexpected failure

A predictable numerical problem belongs in the explicit `#NUM!` path. `#VALUE!` is reserved for an unanticipated runtime path and should be treated as a defect requiring investigation.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
