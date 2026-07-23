# Troubleshooting

## Ambiguous name detected

Cause: an old module and its replacement are both present, or duplicate procedures exist.

Resolution:

1. export a backup;
2. remove the obsolete module;
3. import the current `.bas` file;
4. compile the entire project.

## Sub or Function not defined

The modules were imported without their dependencies.

Use this order:

```text
CORE
SPECIALFUNCS
NORMALFAMILY
TFAMILY
CONTINUOUS
DISCRETE
TEST
```

## A function returns `#NUM!`

Check:

- probability is strictly inside `(0,1)` for inverse functions;
- shape, scale, rate, and degrees of freedom satisfy the documented domain;
- support bounds are ordered;
- counts are inside the distribution-specific numerical limits;
- F degrees of freedom are inside the measured CDF/SF/inverse envelope;
- the requested density is not at an unbounded pole;
- the result does not mathematically overflow Double.

Call from VBA with the optional `Status` argument for the exact reason.

## A function returns `#VALUE!`

This is not an ordinary domain result. It indicates an unexpected runtime path.

- compile the project;
- remove duplicate modules;
- verify the imported files are not corrupted;
- reproduce the call with `Status`;
- report a minimal reproducible case.

## A right-tail result is zero unexpectedly

Do not calculate `1 - CDF`.

Use the direct survival function. For Normal and Lognormal quantiles driven by a small exceedance probability, use inverse survival.

A direct function may still return zero when the true tail is below Double representation.

## PMF is zero but LogPMF is finite

This is expected in a deep tail. The ordinary mass underflowed, while the logarithm remains representable.

## Discrete count was changed

Most count inputs are truncated toward zero by design. For example:

```text
3.9  -> 3
-3.9 -> -3
```

Negative counts are then rejected where the distribution requires non-negative support.

Discrete Uniform CDF and survival are different: the real threshold is evaluated with floor-based step behavior.

## Discrete Uniform CDF for a negative non-integer looks different from Fix

That is intentional.

For `X = -1.2`:

```text
Floor(X) = -2
Fix(X)   = -1
```

A discrete CDF uses the floor.

## Macro does not appear in the Macros dialog

Worksheet functions are not listed as argument-less macros. Run a public test `Sub`, such as:

```vba
Test_STATS_PROBDIST_RunAll
```

from the Macros dialog or Immediate window.

## Excel CI cannot access the VBA project

Enable Trust Center access to the VBA project object model for the runner account. See [Excel VBA CI](Excel-VBA-CI).

## Benchmark gate is green after source changes

The hosted gate checks committed observations. Regenerate the VBA observation grid in Excel for every numerical source change, then rerun the strict gate.

## Wiki links are broken after deployment

Preserve the exact page filenames and slugs from the documentation package. GitHub Wiki converts spaces and punctuation into page URLs, so renaming a Markdown file changes inbound links.

---

[Home](Home) · [Previous: Excel VBA CI](Excel-VBA-CI)
