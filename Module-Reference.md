# Module Reference

## Production modules

| Module | Scope | Key design points |
|---|---|---|
| [`M_STATS_PROBDIST_CORE`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_CORE.bas) | Shared constants, predicates, guarded arithmetic, `Log1p`, `Expm1`, raw Normal inverse, diagnostics | Project-scoped through `Option Private Module`; distribution-independent |
| [`M_STATS_PROBDIST_SPECIALFUNCS`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_SPECIALFUNCS.bas) | Log-gamma/beta, Stirling error, log-choose, incomplete beta/gamma and inverses | Boolean Try-contract; paired tails; explicit iteration budgets |
| [`M_STATS_PROBDIST_NORMALFAMILY`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_NORMALFAMILY.bas) | Standard Normal, Normal, Lognormal | Hart/West tails; Acklam seed with refinement; direct inverse survival |
| [`M_STATS_PROBDIST_TFAMILY`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_TFAMILY.bas) | Student t, Chi-square, F | Direct tails; stable transformations; measured F CDF/SF/inverse envelope |
| [`M_STATS_PROBDIST_CONTINUOUS`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_CONTINUOUS.bas) | Gamma, Beta, Exponential, Weibull, continuous Uniform | Paired beta tails, stable left tails, guarded transforms, full-range Uniform forms |
| [`M_STATS_PROBDIST_DISCRETE`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_DISCRETE.bas) | Binomial, Poisson, Geometric | Loader PMFs, exact-integer limits, direct tails, bounded integer inverses |

## Test module

[`M_STATS_PROBDIST_TEST.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/tests/M_STATS_PROBDIST_TEST.bas) provides one consolidated harness and six public runners: all suites, Core, Normal family, t family, continuous family, and discrete family.

## Assurance and automation

| Area | Location |
|---|---|
| Main external accuracy pipeline | [`benchmark/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/benchmark) |
| Excel regression runner | [`ci/Run-ExcelVbaTests.ps1`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/ci/Run-ExcelVbaTests.ps1) |
| GitHub Actions workflow | [`.github/workflows/excel-vba-regression.yml`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/.github/workflows/excel-vba-regression.yml) |
| CI operating guide | [`docs/EXCEL_VBA_CI.md`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/EXCEL_VBA_CI.md) |
| Independent code reviews | [`docs/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/docs) |

## Source visibility

`CORE` and `SPECIALFUNCS` use `Option Private Module`, so their `Public PROB_*` routines are callable across the VBA project but are not exposed as worksheet UDFs. Distribution modules expose the public `K_STATS_*` surface.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
