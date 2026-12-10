# 🚧 Accuracy Envelopes and Validated Domains

> ### Measured regimes, runtime boundaries, and recorded limitations
>
> **Measured boundaries · Runtime guards · Explicit limitations · Traceable studies**

<div align="center">

[![Policy](https://img.shields.io/badge/Policy-Strict_Validated_Domain-b91c1c?style=for-the-badge)](Accuracy-Envelopes-and-Validated-Domains)
[![Beyond the cap](https://img.shields.io/badge/Beyond_the_cap-%23NUM!_not_a_guess-334155?style=for-the-badge)](Error-Handling-and-Diagnostics)
[![Evidence](https://img.shields.io/badge/Every_cap-Measured-0f766e?style=for-the-badge)](Evidence-and-Provenance)

</div>

---

An accepted runtime domain is not a proof of uniform accuracy. In v1.0.0 every main-grid row is claimed by a contract, and the accepted-domain defects that blocked the release are closed. What remains is recorded, not hidden: the [numerical limitations register](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/v1.0.0/benchmark/numerical_limitations.csv) and the two tiers of the [accuracy guarantees](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/v1.0.0/benchmark/accuracy_guarantees.csv). The policies below describe the validation discipline behind them.

## 🎯 The problem an envelope solves

A numerical routine has three possible behaviours outside the range where it has
been validated:

| Behaviour | Consequence |
|---|---|
| Return an accurate value | Ideal, but must be demonstrated, not assumed |
| Return an **inaccurate value with no signal** | The worst case: the caller cannot tell |
| Return a clean error | Honest. The caller knows to use another method |

The third is strictly better than the second. A wrong probability that looks
plausible propagates silently into a model; a `#NUM!` stops the calculation and
asks a question.

> [!IMPORTANT]
> **An envelope is not a statement about where the algorithm breaks.**
> It is a statement about where it has been **measured**. The two are different,
> and conflating them is how a cap ends up encoding a defect instead of a limit.

---

## 📏 The two kinds of boundary

The library distinguishes them deliberately, and they are enforced by different
code.

### 1. Representational guard

`PROB_IsWithinSupportedMagnitude` and its relatives reject arguments that cannot
be represented or that would overflow intermediate arithmetic. This is a
*mathematical* boundary and has nothing to do with accuracy.

### 2. Accuracy envelope

A **measured** boundary beyond which the implementation has not been validated.
Enforced by dedicated validators:

```vba
PROB_T_ValidateEnvelope       ' Student t   CDF / survival / inverse
PROB_CHI_ValidateEnvelope     ' Chi-square  CDF / survival / inverse
PROB_F_ValidateEnvelope       ' F           CDF / survival / inverse
```

and by the shared density cap `PROB_DENSITY_SHAPE_MAX`.

A value inside the representational guard but outside the accuracy envelope is
**rejected**, not attempted.

---

## 🗺️ Current envelopes

The authoritative values are the `PROB_*_MAX_DF` and `PROB_DENSITY_SHAPE_MAX`
constants in source, and the rows in
[`benchmark/numerical_limitations.csv`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/numerical_limitations.csv).
This page describes the *policy*; it deliberately does not restate the numbers,
because a restated number is how documentation drifts out of step with code.

| Surface | Envelope constant | Governed by |
|---|---|---|
| Student t CDF / survival / inverse | `PROB_T_MAX_DF` | incomplete beta convergence |
| Chi-square CDF / survival / inverse | `PROB_CHI_MAX_DF` | incomplete gamma series iteration budget |
| F CDF / survival / inverse | `PROB_F_MAX_DF` | incomplete beta convergence |
| Gamma, Chi-square, Beta, F **densities** | `PROB_DENSITY_SHAPE_MAX` | Loader deviance accuracy at large shape |
| Student t **density** | *(none — deliberately)* | studied at selected points through df `1E20`; no claim over every Double input |

> [!NOTE]
> `StudentT_Density` carries **no** envelope, and that is a measured decision
> rather than an oversight. `PROB_LogGammaHalfDiff` evaluates
> `LogGamma((df+1)/2) − LogGamma(df/2)` by an asymptotic series in `1/Z` instead
> of subtracting two large log-gammas, so the cancellation that limits the other
> densities never forms. Measured machine-precise to df `1E20`; adding a cap
> would reject correct results.

---

## 🔬 How a cap is set — and why one moved

Caps are derived from measurement, never from intuition. The procedure:

1. **Build a study** with high-precision references (mpmath at 30–50 digits),
   self-checked by an independent route.
2. **Probe the kernel directly.** The public function rejects beyond its cap, so
   it cannot measure whether the cap is still justified. The underlying
   `PROB_Try*` kernels are `Public` and carry no envelope, so a study calls them
   with exactly the arguments the public function would pass.
3. **Locate the boundary** where accuracy leaves contract grade *or* where the
   iteration budget is exhausted — these are different limits.
4. **Set the cap at the last measured-clean value**, never beyond.
5. **Freeze a contract** covering the newly-opened domain, so the accepted range
   is never wider than the demonstrated range.

### Case study: the F envelope moved from `1E5` to `1E10`

The original F cap was set from `benchmark/f_envelope`, which measured
degradation beginning near df `1.5E5`. That study was correct about what it
observed and wrong about why.

`benchmark/envelope_probe` re-measured after the incomplete-beta prefactor
repair and found the kernel accurate to `5.1E-10` relative at df `1E10` — five
orders of magnitude beyond the original cap. **The 1E5 boundary had been
measuring a cancellation defect, not an intrinsic limit of the algorithm.**

`benchmark/f_envelope` is retained and marked SUPERSEDED rather than deleted: it
remains the accurate record of pre-repair behaviour.

> [!TIP]
> The lesson generalises. When a boundary looks surprisingly low, the first
> question is whether it is measuring the algorithm or measuring a bug in the
> algorithm.

---

## ⛔ Reachability is not accuracy

A second, independent limit deserves its own name.

The ascending incomplete-gamma series needs **O(√A)** terms. Against
`PROB_GAMMA_MAX_ITER`:

| shape A | terms required | within budget |
|---:|---:|:---:|
| `1E6` | ~6 100 | ✅ |
| `1E8` | ~57 600 | ✅ |
| `1E9` | ~126 100 | ❌ |
| `1E10` | ~386 400 | ❌ |

So the chi-square cap sits where the kernel can still *reach* an answer, not
where it becomes inaccurate. Beyond it the `Try` contract refuses with a clean
`#NUM!` rather than returning an unconverged partial sum.

This distinction matters when reading a limitation entry: some boundaries are
accuracy limits, some are iteration-budget limits, and the remedy differs.

---

## 🧾 What a rejection looks like

```excel
=K_STATS_F_Cumulative(1, 2E10, 3)     ' #NUM!  — beyond PROB_F_MAX_DF
=K_STATS_Gamma_Density(1, 2E20, 1)    ' #NUM!  — beyond PROB_DENSITY_SHAPE_MAX
```

With `PROB_SetStatus` diagnostics enabled, the accompanying message names the
constraint rather than merely reporting failure:

```text
F degrees of freedom exceed the validated accuracy envelope
(both must be <= 10000000000); the incomplete-beta kernel is not
accuracy-validated beyond this range
```

---

## 🧭 Working with an envelope

| Situation | Recommended approach |
|---|---|
| Parameter inside the cap | Check the matching measured contract regime and open numerical issues |
| Parameter beyond the cap | Use an independently validated method; a limiting approximation needs an error bound for the requested parameters and tail |
| You need the wider domain validated | Open an issue; a study can extend the measured range, which is how every current cap was set |
| You want to know *why* a cap sits where it does | Read the matching row in `numerical_limitations.csv`, which cites the study |

---

## 🔗 Related pages

- [📏 Numerical Accuracy and Design](Numerical-Accuracy-and-Design) — the algorithms behind the limits
- [🔍 Evidence and Provenance](Evidence-and-Provenance) — how a measurement becomes a contract
- [🩺 Numerical Defects and Remediations](Numerical-Defects-and-Remediations) — what the studies found
- [🛡️ Error Handling and Diagnostics](Error-Handling-and-Diagnostics) — how rejection is reported
- [🧪 Probability Lab — Extreme Tails](https://danielep71.github.io/VBA-PROBABILITY-DISTRIBUTIONS/lab/#extreme-tails) — explore tails and binary64 limits in the browser (not certified)
