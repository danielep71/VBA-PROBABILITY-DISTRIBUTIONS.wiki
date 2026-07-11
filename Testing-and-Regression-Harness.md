# ✅ Testing and Regression Harness

<p align="center">
  <b>Release-gate tests for known values, tails, round-trips, moments and exact error contracts</b>
</p>

<p align="center">
  <img alt="Procedures" src="https://img.shields.io/badge/Test_Procedures-89-217346">
  <img alt="Suites" src="https://img.shields.io/badge/Suites-4-6f42c1">
  <img alt="Regression IDs" src="https://img.shields.io/badge/Regression_IDs-23-orange">
  <img alt="Verdict" src="https://img.shields.io/badge/Verdict-Consolidated-brightgreen">
</p>

---
> [!IMPORTANT]
> The complete technical design of the harness is documented in [`M_STATS_PROBDIST_TEST`](Module-M_STATS_PROBDIST_TEST).

## Module

```text
M_STATS_PROBDIST_TEST
```

## Public runners

```vba
Test_STATS_PROBDIST_RunAll
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
```

## Recommended release command

```vba
Test_STATS_PROBDIST_RunAll
```

The suites run in dependency order:

1. Core and special-function kernels
2. Normal and Lognormal family
3. Student t, Chi-square and F family
4. Gamma, Beta, Exponential, Weibull and Uniform family

## Output behavior

- passing assertions are silent;
- each failure prints one detailed line;
- the run ends with a consolidated summary;
- no `MsgBox` is raised.

## What is tested

- known high-precision reference values;
- exact constants;
- support boundaries;
- CDF/survival complements;
- symmetry identities;
- inverse round-trips;
- deep tails;
- extreme quantiles;
- moments;
- guarded overflow;
- mathematically valid underflow;
- Status messages;
- `#NUM!` versus `#VALUE!`.

## Tolerance policy

The module defines separate absolute and relative tolerances.

Representative categories:

```text
tight absolute
loose absolute
large-parameter absolute
ULP-level constant checks
tight relative
loose relative
tail relative
```

The tolerance is chosen according to the quantity under test, not applied globally.

## Regression registry

### Core and special functions

- `C1` — `Log1p` accuracy at the former seam
- `C2` — incomplete-beta/gamma known values, complements and inverses
- `C3` — `LogBeta` stability for highly unbalanced arguments

### Normal family

- `N1` — raw Acklam kernel returns the computed value
- `N2` — deep-tail refinement does not degrade saturated tails
- `N3` — Lognormal moment underflow is valid zero
- `N4` — normal density constant has the intended `Double`
- `N5` — same-tail interval probabilities do not collapse to zero
- `N6` — tiny variance conversion uses `Expm1`/`Log1p`

### Student t / Chi-square / F

- `T1` — no partial incomplete-gamma sums at large degrees
- `T2` — Student t central probabilities retain displacement from `0.5`
- `T3` — Student t survival preserves tails hidden by subtraction
- `T4` — legal large quantiles are not rejected by arbitrary ceilings
- `T5` — near-median quantiles resolve local slope
- `T6` — genuine overflow maps to `#NUM!`
- `T7` — extreme F ratios avoid intermediate overflow

### Continuous family

- `D1` — Gamma scale-ratio overflow saturates to the mathematical limit
- `D2` — Exponential products and inverses use guarded arithmetic
- `D3` — Weibull large-shape moments remain positive
- `D4` — Weibull tiny-shape failures map to `#NUM!`
- `D5` — both Beta shape parameters are validated
- `D6` — Uniform supports opposite-sign full-range finite bounds

## Contribution rule

Do not weaken a regression tolerance or delete a regression case solely to make a changed implementation pass.

A legitimate tolerance change should include:

1. a numerical explanation;
2. independent reference evidence;
3. tests over the affected region;
4. confirmation that no other region regresses.
