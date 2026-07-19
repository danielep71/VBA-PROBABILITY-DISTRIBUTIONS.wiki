# Troubleshooting

## Function is not available in the worksheet

- confirm every production `.bas` module was imported;
- compile the project with **Debug → Compile VBAProject**;
- check that worksheet-facing modules retain the expected `K_STATS_*` public functions;
- note that Core and Special Functions are intentionally hidden by `Option Private Module`.

## `#NUM!`

Inspect the optional `Status` argument. Common causes include:

- invalid probability or shape;
- non-positive scale or standard deviation;
- a density pole at a support boundary;
- predictable overflow;
- incomplete-beta/gamma non-convergence;
- an explicit supported-domain limit;
- F CDF/survival/inverse degrees of freedom above `100000`;
- Binomial or Poisson CDF/inverse requests above their discrete kernel limits.

## `#VALUE!`

This indicates an unexpected runtime path, not a normal domain rejection. Capture the inputs and `Status`, then report a reproducible issue.

## Upper tail unexpectedly returns zero

Use the direct survival function instead of `1 - CDF`. A zero from the direct survival function may still be the correct IEEE-754 underflow limit for an extremely remote tail.

## Inverse fails near probability one

Use a direct inverse-survival function where the family exposes one. `InverseCDF(1-q)` loses `q` when subtraction rounds to one.

## Excel CI remains queued

Confirm that a self-hosted runner is online with all labels:

```text
self-hosted
Windows
X64
excel
```

## Programmatic VBA access denied

Enable **Trust access to the VBA project object model** under the exact Windows account running the Excel runner.

## Demo link or filename

The current workbook path is:

```text
examples/STATS-Distributions demo.xlsm
```


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
