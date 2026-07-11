# 🔧 Coding Style and Contributing

<p align="center">
  <b>Structured VBA conventions and numerical evidence required for safe contributions</b>
</p>

<p align="center">
  <img alt="Style" src="https://img.shields.io/badge/Style-Structured_VBA-217346">
  <img alt="Headers" src="https://img.shields.io/badge/Headers-Technical-6f42c1">
  <img alt="Numerical changes" src="https://img.shields.io/badge/Numerical_Changes-Evidence_Required-orange">
  <img alt="Regression test" src="https://img.shields.io/badge/Regression_Test-Required-brightgreen">
</p>

---
> [!IMPORTANT]
> A change to a numerical algorithm must update both its routine header and the relevant module Wiki page.

## Source style

The repository follows a structured VBA style designed for numerical auditability.

### Module requirements

- `Option Explicit`
- `Option Private Module` for internal-only project layers
- one clear responsibility per module
- stable public naming
- no hidden duplicate numerical helpers

### Section banners

```vba
'==============================================================================
' PUBLIC - GAMMA DISTRIBUTION
'==============================================================================
```

### Procedure headers

Use relevant fields such as:

```text
PURPOSE
WHY
INPUTS
RETURNS
BEHAVIOR
ERROR POLICY
DEPENDENCIES
NOTES
CALLED FROM
UPDATED
```

Do not use a `WHAT IT DOES` heading.

### Comment placement

Place explanatory comments above the code they describe.

Use inline comments primarily for declarations and compact constant documentation.

Avoid comments inside `With ... End With` blocks where they interrupt scanning.

## Public API policy

Worksheet functions:

```text
K_STATS_<Distribution>_<Operation>
```

Internal numerical routines:

```text
PROB_<Purpose>
```

Test runners:

```text
Test_STATS_PROBDIST_<Scope>
```

Do not rename public functions casually. A rename breaks worksheet formulas and downstream VBA callers.

## Error policy for new UDFs

A new public numerical UDF should:

- return `Variant`;
- validate its domain explicitly;
- return `CVErr(xlErrNum)` for predictable numerical failure;
- return `CVErr(xlErrValue)` for unexpected runtime failure;
- populate optional `Status`;
- avoid `MsgBox`;
- treat mathematically valid underflow as zero;
- use direct tails where relevant.

## Numerical contribution checklist

Before submitting a change:

1. identify the mathematical formula;
2. identify cancellation, overflow and underflow risks;
3. define the parameter domain;
4. define support-edge behavior;
5. define tail orientation;
6. use shared core/special kernels rather than duplicating them;
7. add known-value tests;
8. add boundary tests;
9. add inverse round-trips where relevant;
10. add a named regression test for any fixed defect;
11. compile;
12. run the full harness.

## Pull-request evidence

A numerical pull request should state:

- affected functions;
- numerical region affected;
- old failure mode;
- new method;
- reference source or independent calculation;
- maximum observed error on the test grid;
- whether the public error contract changes;
- full test-run result.

## Backward compatibility

Preserve:

- function names;
- parameter order;
- parameterization;
- worksheet error classification;
- support-edge behavior;
- optional Status argument;
- project-scoped versus worksheet-visible boundaries.

Any deliberate breaking change should be documented prominently and released under a new major version.
