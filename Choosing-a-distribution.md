# 🧭 Choosing a distribution

[Home](Home) · [Probability functions](Probability-functions) · [API Reference](API-Reference)

![Choose a candidate distribution by variable type, support and assumptions, then assess fit and implementation limits.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/a557b2fcc3ff5e87b9469f10781aa6ad5ed9f94f/assets/choosing-distribution.png)

Candidate models for successes, counts, waiting times and continuous measurements. Successes in fixed independent trials with a common success probability suggest Binomial; a waiting time with constant hazard suggests Exponential. These routes overlap and are starting points, not automatic model selection.

[Editable SVG](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/a557b2fcc3ff5e87b9469f10781aa6ad5ed9f94f/assets/choosing-distribution.svg) · [Full accessible guide, conventions and generator](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/a557b2fcc3ff5e87b9469f10781aa6ad5ed9f94f/docs/visuals/choosing-distribution.md)

## 1. Define the observation

What does one observation measure, and what values can it take? Distinguish fixed trials, fixed exposure and stopping at a success. Record rounding, missing values, censoring and truncation. A percentage calculated from a finite count is discrete; a duration rounded to days need not be a count process.

## 2. Identify candidates

| Observation | Candidate | Support / assumptions |
| --- | --- | --- |
| Successes in n trials | Binomial | k=0,…,n; independent Bernoulli trials with fixed n and p. |
| Successes sampled without replacement | Hypergeometric | max(0,n−N+K) ≤ k ≤ min(n,K); uniform sample n from population N with K successes. |
| Events over fixed exposure | Poisson | Nonnegative integers; homogeneous Poisson process, constant rate and independent increments. Check clustering and dispersion. |
| Failures before first success | Geometric | Nonnegative integers starting at zero; independent Bernoulli trials with constant p. |
| Failures before success r | Negative Binomial | Nonnegative integers; fixed positive integer r and independent Bernoulli trials with constant p. |
| Equally likely consecutive integers | Discrete Uniform | Integers a,…,b inclusive; equal mass for every outcome. |
| Symmetric real-valued measurements | Normal / Student t | Real line; compare shape and tails. The Student t API requires explicit transformation for location/scale. |
| A standard Normal variable | Standard Normal | N(0,1); standardization alone does not make observations Normal. |
| Positive quantity with a Normal logarithm | Lognormal | Strictly positive; assess log-scale fit and multiplicative variation. |
| Waiting time with constant hazard | Exponential | Nonnegative; check memorylessness and rate stability. |
| Positive waiting times / skewed quantities | Gamma | Nonnegative; positive shape/scale. Integer shape can represent time to that many Poisson-process events. |
| Lifetime with monotone hazard | Weibull | Nonnegative; shape controls decreasing, constant or increasing hazard. Account for censoring. |
| Continuous bounded proportions | Beta | [0,1]; positive shape parameters; no point mass at zero or one. |
| Constant density over finite interval | Uniform | [a,b]; boundedness alone is insufficient. |
| Sum of independent squared standard Normals | Chi-square | Nonnegative; degrees of freedom from the construction. |
| Ratio of independent scaled chi-squares | F | Nonnegative; divide each chi-square by its own degrees of freedom. |

All 17 API surfaces are released, unchanged from v1.0.0 to v1.0.1, consistent with the Distribution Map. Standard Normal and Normal belong to one mathematical family. Planned noncentral distributions and dependence extensions are outside this guide.

## 3. Check assumptions and fit

Assess support, zeros, rounding, censoring, truncation, dependence and time stability. Estimate parameters appropriately; inspect probability plots, tails and held-out performance where feasible. Tests may need adjustment when parameters are estimated on the tested sample. A histogram or matching mean is insufficient. If no candidate is adequate, revise the model.

Geometric and Negative Binomial count **failures**, not trials. The Negative Binomial API has an integer success-count constraint: do not silently round a fitted noninteger shape. Beta has no endpoint atoms; observed zeros/ones require attention to the observation process. Transformations need the appropriate density Jacobian. Real-line approximations may assign probability to physically impossible values.

## 4. Check the implementation

Consult the public API, accuracy contracts and numerical limitations linked in the companion. Mathematical support does not guarantee numerical accuracy over the full parameter domain. This guide adds no fitting algorithm, executable VBA change or Excel certification.

## 🖼️ See how a parameter changes the shape

The Parameters sheet of the demo workbook varies one parameter over four values with the others fixed, and tabulates mean, standard deviation, skewness and a tail probability for each curve.

![Parameter Effects sheet: the Normal standard deviation varied over 0.5, 1, 1.5 and 2 with the mean fixed at 0, a table of mean, standard deviation, skewness and P(X > mean + 3 sd) for each curve, and the four density and cumulative curves.](https://raw.githubusercontent.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/main/assets/demo-parameters.png)

Desktop Excel 16.0 build 20729, default inputs. [All demo screenshots, provenance and regeneration](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/visuals/demo-screenshots.md) · [Demo workbook](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/examples/demo/README.md)

## 📚 Background and provenance

[NIST/SEMATECH: Probability distributions](https://www.itl.nist.gov/div898/handbook/eda/section3/eda36.htm) provides methodological background. The repository manifest and validators remain authoritative for implemented conventions.

Original project-authored text/layout, with editable SVG and PNG rendered from the same source. Delivered through [PR #280](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/pull/280); immutable asset links preserve the reviewed version. The companion documents regeneration and manual/demo handoffs. See the [current README](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS) for current assurance and release status.
