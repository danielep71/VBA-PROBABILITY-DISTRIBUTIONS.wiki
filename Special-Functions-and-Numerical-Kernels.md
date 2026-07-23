# Special Functions and Numerical Kernels

The internal numerical engine is split between:

```text
M_STATS_PROBDIST_CORE
M_STATS_PROBDIST_SPECIALFUNCS
```

Both use `Option Private Module`, so their `PROB_*` functions remain available to the VBA project but do not pollute the worksheet Function Wizard.

## Core primitives

`M_STATS_PROBDIST_CORE` provides:

### Constants

- Pi and related logarithmic constants;
- machine epsilon;
- exponent limits;
- Double maximum;
- Lentz denominator floor;
- parameter-magnitude policy.

### Predicates

- true finiteness;
- supported magnitude;
- positive finite;
- positive supported magnitude;
- open-interval probability.

### Guarded arithmetic

- addition;
- multiplication;
- division;
- affine reconstruction;
- standardization;
- exponentiation.

A guarded helper returns success only when the intended finite result is representable.

### Stable elementary functions

`PROB_Log1p(X)` evaluates `Log(1 + X)` without losing the small increment near zero.

`PROB_Expm1(X)` evaluates `Exp(X) - 1` without losing the small exponential difference near zero.

### Inverse-normal seed

`PROB_NormalInvCDFRaw` provides the shared Acklam seed used by refined distribution-specific inverse routines.

## Special-function kernels

`M_STATS_PROBDIST_SPECIALFUNCS` provides:

### Logarithmic gamma functions

- `PROB_LogGamma`
- `PROB_LogGammaDelta`
- `PROB_LogGammaHalfDiff`
- `PROB_LogBeta`

Stable difference forms prevent cancellation when two large log-gamma values would otherwise be subtracted.

### Combinatorics

- `PROB_StirlingError`
- `PROB_LogChoose`

These support Loader-style discrete mass calculations without forming huge factorials or subtracting large nearly equal log-gamma values.

### Incomplete beta

- regularized incomplete beta;
- continued fraction;
- inverse regularized incomplete beta.

Callers provide both complementary arguments to avoid reconstructing one as `1 - x`.

### Incomplete gamma

- regularized lower `P`;
- regularized upper `Q`;
- lower series;
- upper continued fraction;
- inverse lower regularized gamma.

## Iterative contract

Every iterative kernel has an explicit Boolean success/failure contract.

- Success means convergence was established.
- Failure means the result is unknown.
- A partial series or continued fraction is not returned as a valid result.
- The caller maps predictable failure to `#NUM!`.

## Algorithm provenance

The implementation uses established public numerical methods, including:

- Lanczos log-gamma;
- Kahan-style compensated `Log1p` and `Expm1`;
- modified-Lentz continued fractions;
- lower incomplete-gamma series;
- safeguarded Newton iteration;
- Loader-style Stirling-error/deviance mass arrangements;
- Acklam inverse-normal approximation.

The local contribution is the coherent VBA integration, validation policy, tail orientation, explicit failure contract, diagnostics, and regression evidence.

## Numerical-domain distinction

A representable parameter is not automatically inside a validated accuracy regime.

The library distinguishes:

1. mathematical domain;
2. finite Double representation;
3. project magnitude policy;
4. kernel convergence domain;
5. measured accuracy contract.

Callers must not interpret a broad finiteness check as an accuracy guarantee.

---

[Home](Home) · [Previous: Discrete Distributions](Discrete-Distributions) · [Next: Numerical Accuracy and Design](Numerical-Accuracy-and-Design)
