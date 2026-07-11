# 🎯 Numerical Accuracy and Design

<p align="center">
  <b>Floating-point stability, direct tails, compensated primitives and safeguarded inversion</b>
</p>

<p align="center">
  <img alt="Precision" src="https://img.shields.io/badge/Precision-IEEE_754_Double-217346">
  <img alt="Tiny differences" src="https://img.shields.io/badge/Tiny_Differences-Log1p_%2F_Expm1-00A3E0">
  <img alt="Tails" src="https://img.shields.io/badge/Tails-Direct-orange">
  <img alt="Inverses" src="https://img.shields.io/badge/Inverses-Bracketed-brightgreen">
</p>

---
## 🧱 Implementation references

- [CORE](Module-M_STATS_PROBDIST_CORE)
- [SPECIALFUNCS](Module-M_STATS_PROBDIST_SPECIALFUNCS)
- [NORMALFAMILY](Module-M_STATS_PROBDIST_NORMALFAMILY)
- [TFAMILY](Module-M_STATS_PROBDIST_TFAMILY)
- [CONTINUOUS](Module-M_STATS_PROBDIST_CONTINUOUS)

## Core principle

Mathematical equivalence does not imply floating-point equivalence.

The library chooses formulas according to the numerical region rather than applying one textbook identity everywhere.

## IEEE-754 Double environment

VBA `Double` provides finite precision and range. Important consequences include:

- `1 + tiny` may round to exactly `1`;
- `exp(large)` may overflow;
- `exp(very negative)` may underflow to zero;
- subtracting nearly equal values destroys relative precision;
- intermediate arithmetic may overflow even when the final mathematical answer is finite.

## `Log1p` and `Expm1`

For tiny `x`:

```text
Log(1 + x)
Exp(x) - 1
```

are cancellation-sensitive.

The core module uses compensated Kahan-style forms so:

```text
PROB_Log1p(x)
PROB_Expm1(x)
```

retain low-order information.

These functions are central to:

- Exponential CDF and inverse;
- Weibull CDF and inverse;
- Lognormal variance;
- Lognormal parameter conversion;
- other near-zero transforms.

## Guarded arithmetic

The Try helpers separate numerical failure from ordinary return values:

```text
PROB_TryAdd
PROB_TryMultiply
PROB_TryDivide
PROB_TryExp
```

They prevent a public UDF from converting a predictable overflow into an unexpected runtime error.

## Direct tails

For a small upper tail, the library evaluates survival directly.

Bad numerical pattern:

```text
q = 1 - CDF(x)
```

Preferred pattern:

```text
q = Survival(x)
```

Direct tails are implemented through:

- normal upper-tail kernels;
- incomplete-gamma `Q`;
- incomplete-beta orientation;
- direct exponential survival.

## Paired complements

The library often carries:

```text
x
1 - x
```

as an explicit pair, formed by the caller using the least destructive expression available.

This supports:

- Student t near the center;
- extreme F ratios;
- Beta tails;
- inverse beta root reconstruction.

## Log-domain calculations

Products such as:

```text
coefficient × power × exponential
```

may overflow or underflow in intermediate steps. Densities and quantiles therefore assemble logarithms first and exponentiate only at the end when possible.

## Safeguarded root finding

Inverse functions combine speed and reliability:

1. analytical or asymptotic seed;
2. Newton step where derivative information is usable;
3. maintained lower and upper bracket;
4. rejection of unsafe Newton proposals;
5. bisection fallback;
6. explicit iteration limit;
7. failure rather than silent partial output.

## Algorithm provenance

The implementation uses established public methods, including:

- Hart/West normal CDF approximation;
- Acklam inverse-normal rational approximation;
- Kahan compensated elementary functions;
- Lanczos log-gamma;
- Loader-style stable combinatorial logarithms;
- modified Lentz continued fractions;
- Numerical Recipes-style incomplete beta/gamma arrangements;
- AS 109/Carter-style beta-inverse initialization;
- Wilson–Hilferty gamma-inverse initialization;
- Cornish–Fisher Student t initialization.

The repository-specific engineering contribution is the coherent VBA architecture, validation, failure mapping, tail orientation, guarded arithmetic and regression coverage.

## Accuracy is a tested contract

Tolerance levels vary by operation and numerical region. They should not be weakened merely to make a defect disappear.

Any algorithm change should be tested against:

- central values;
- support boundaries;
- symmetry identities;
- complementary tails;
- very small and very large probabilities;
- large shape/degree parameters;
- inverse round-trips;
- known former regression points.
