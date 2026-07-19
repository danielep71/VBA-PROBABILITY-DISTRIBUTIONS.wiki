# Student t, Chi-square, and F Family

Source: [`src/M_STATS_PROBDIST_TFAMILY.bas`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/src/M_STATS_PROBDIST_TFAMILY.bas)

## Student t

- positive real degrees of freedom;
- exact closed forms for selected small degrees of freedom;
- incomplete-beta transformation elsewhere;
- direct survival for both positive and negative `X`;
- Cornish–Fisher or beta-based seeds with safeguarded Newton/bisection inversion;
- stable log-gamma half-difference in the density.

## Chi-square

- positive real degrees of freedom;
- CDF and survival through regularized incomplete gamma `P` and `Q`;
- quantiles through the safeguarded inverse-gamma kernel;
- density pole at `X = 0` with degrees of freedom below two returns `#NUM!`.

## F distribution

The F CDF, survival, and inverse use a log-ratio logistic pair, so neither a dangerous degree ratio nor `r = X·df1/df2` must be formed directly.

### Enforced accuracy envelope

The current public contract is deliberately stricter than the generic incomplete-beta representational domain:

- `K_STATS_F_Cumulative`: `df1 <= 100000` and `df2 <= 100000`;
- `K_STATS_F_Survival`: same limit;
- `K_STATS_F_InverseCumulative`: same limit;
- `K_STATS_F_Density`: closed-form path and therefore not subject to this envelope.

The limit is based on the committed [`benchmark/f_envelope/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/benchmark/f_envelope) studies. Beyond it, the continued fraction can satisfy its local convergence condition while drifting outside the accuracy contract. The public functions therefore reject the request with `#NUM!` instead of returning a silently inaccurate value.

## Accuracy contracts

Consult [`benchmark/accuracy_contracts.csv`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/accuracy_contracts.csv) and the generated [`accuracy_summary.md`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/accuracy_summary.md). The committed contract—not a single generic tolerance—defines the accepted metric and regime.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
