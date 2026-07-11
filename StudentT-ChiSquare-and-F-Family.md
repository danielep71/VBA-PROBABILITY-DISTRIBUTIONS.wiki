# 📐 Student t, Chi-square and F Family

<p align="center">
  <b>Statistical guide to the classical test-statistic distributions and their direct upper tails</b>
</p>

<p align="center">
  <img alt="Public functions" src="https://img.shields.io/badge/Public_Functions-12-00A3E0">
  <img alt="Student t" src="https://img.shields.io/badge/Student_t-Beta_based-217346">
  <img alt="Chi-square" src="https://img.shields.io/badge/Chi_square-Gamma_based-orange">
  <img alt="F" src="https://img.shields.io/badge/F-Beta_based-brightgreen">
</p>

---
> [!IMPORTANT]
> For exact branch logic, private helpers and inverse solvers, see [`M_STATS_PROBDIST_TFAMILY`](Module-M_STATS_PROBDIST_TFAMILY).

## Module

```text
M_STATS_PROBDIST_TFAMILY
```

## Shared purpose

These distributions form the classical test-statistic family:

- Student t: standardized estimate with estimated variance;
- Chi-square: sum of squared standardized normal variables;
- F: ratio of scaled chi-square variables.

Degrees of freedom are accepted as positive real numbers, not only integers.

---

## Student t

### Public API

- `K_STATS_StudentT_Density`
- `K_STATS_StudentT_Cumulative`
- `K_STATS_StudentT_Survival`
- `K_STATS_StudentT_InverseCumulative`

### Numerical design

Density uses a logarithmic representation and a stable log-gamma half-difference.

CDF and survival use:

- exact closed forms at one and two degrees of freedom;
- incomplete-beta transformations elsewhere;
- paired complementary beta arguments;
- a local central-mass expansion for tiny arguments.

The inverse uses:

- exact branches at one and two degrees of freedom;
- beta inversion for very small degrees of freedom;
- a Cornish–Fisher seed;
- safeguarded Newton iteration;
- bisection fallback.

The survival function accepts negative `X`. It returns the mathematically defined right-tail probability rather than adopting Excel `T.DIST.RT`’s more restrictive argument convention.

---

## Chi-square

### Public API

- `K_STATS_ChiSquare_Density`
- `K_STATS_ChiSquare_Cumulative`
- `K_STATS_ChiSquare_Survival`
- `K_STATS_ChiSquare_InverseCumulative`

### Kernel mapping

```text
CDF      = P(df / 2, x / 2)
Survival = Q(df / 2, x / 2)
```

where `P` and `Q` are the regularized incomplete-gamma functions.

The inverse solves the incomplete-gamma root and rescales it with guarded arithmetic.

### Boundary note

At `X = 0`, the Chi-square density is unbounded when `df < 2`. That non-finite density pole returns `#NUM!`.

---

## F

### Public API

- `K_STATS_F_Density`
- `K_STATS_F_Cumulative`
- `K_STATS_F_Survival`
- `K_STATS_F_InverseCumulative`

### Numerical design

The beta transformation requires a ratio related to:

```text
r = X × df1 / df2
```

The implementation does not form unsafe extreme ratios directly. It uses a log-ratio logistic pair to obtain:

```text
r / (1 + r)
1 / (1 + r)
```

without unnecessary intermediate overflow.

The inverse reconstructs the quantile in the logarithmic domain from the beta root and its explicit complement.

### Boundary note

At `X = 0`, the F density is unbounded when `df1 < 2`. The public function returns `#NUM!`.

---

## Why survival functions matter

For extreme right tails:

```text
1 - CDF
```

can become zero even when the true tail is representable. Use:

```excel
=K_STATS_ChiSquare_Survival(x,df)
=K_STATS_F_Survival(x,df1,df2)
=K_STATS_StudentT_Survival(x,df)
```

---

## Accuracy targets documented by the module

Approximate current regression targets:

| Quantity | Target |
|---|---:|
| Student t density | ≤ `8.4E-15` relative |
| Student t CDF/survival | ≤ `1.3E-12` relative |
| Student t quantile | ≤ `3.0E-12` relative |
| Chi-square CDF/survival | ≤ `2.6E-10` relative |
| Chi-square quantile | ≤ `4.7E-12` relative |
| F CDF/survival | ≤ `1.1E-10` relative |
| F quantile | ≤ `5.9E-13` relative |
