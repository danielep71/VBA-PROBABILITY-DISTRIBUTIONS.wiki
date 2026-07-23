# Numerical Accuracy and Design

## Accuracy is regime-specific

Probability software does not have one meaningful universal error number.

Different outputs require different metrics:

| Region or output | Useful metric |
|---|---|
| Central probability | Absolute or relative output error |
| Small positive tail | Relative tail error |
| Near-one CDF | Direct survival error |
| Quantile | Absolute or relative quantile error |
| Inverse verification | Forward CDF/tail residual |
| Log-special function | Absolute error in log space |
| Support boundary | Exact value and error classification |

The repository therefore uses machine-readable, function- and regime-specific contracts.

## Direct tails

A small upper tail can disappear in:

```text
1 - CDF(x)
```

The library exposes direct survival functions for every distribution family and direct inverse survival for the Normal and Lognormal families.

Use:

```text
Survival(x)
InverseSurvival(q)
```

when the small upper tail itself carries the information.

## Cancellation control

The implementation uses:

- `Log1p` for small logarithmic increments;
- `Expm1` for small exponential differences;
- paired incomplete-beta arguments;
- direct incomplete-gamma `P` and `Q`;
- stable log-gamma differences;
- log-domain densities and moments;
- Loader-style mass calculations;
- convex-combination and scaled-coordinate formulas.

## Overflow and underflow

### Predictable overflow

When the true requested result cannot be represented as a finite `Double`, the public function returns `#NUM!`.

### Valid underflow

When a positive probability or density is below Double representation, zero is the valid floating-point result and is returned without classifying it as a numerical error.

### Unexpected runtime failure

An unanticipated VBA runtime path returns `#VALUE!`.

## Support edges

Support boundaries are handled explicitly rather than passed blindly into generic formulas.

Examples:

- density below support returns zero;
- CDF below support returns zero;
- survival below support returns one;
- an unbounded density pole returns `#NUM!`;
- a one-point Discrete Uniform support has PMF one and variance zero.

## Inverse contracts

A discrete inverse returns the least integer satisfying the CDF target.

A continuous inverse uses a safeguarded root method and must establish a valid result within its iteration and domain policy.

Public inverse CDFs normally require:

```text
0 < Probability < 1
```

Endpoints are not silently clipped.

## Parameter magnitude versus accuracy

The core magnitude guard is a defensive representation policy, not an accuracy certificate.

Some kernels have narrower convergence ranges. Some public functions, such as F CDF/SF/inverse, enforce an explicit measured envelope. Consult each module header and the benchmark contracts.

## Current evidence

The generated benchmark summary currently contains 116 active contracts and reports no failed, known-limitation, characterization-only, or pending verdicts.

This means the committed observations meet the committed contracts. It does not mean:

- every representable input is covered;
- the result is a universal mathematical guarantee;
- current source changes are automatically reflected in the observation grid;
- the library has independent regulatory certification.

## Numerical limitations

Known domain restrictions and measured boundaries are recorded in:

```text
benchmark/numerical_limitations.csv
```

The absence of a current failing contract does not remove the obligation to review that file and the exact source revision used.

---

[Home](Home) · [Previous: Special Functions](Special-Functions-and-Numerical-Kernels) · [Next: Benchmarking](Benchmarking-and-Accuracy-Contracts)
