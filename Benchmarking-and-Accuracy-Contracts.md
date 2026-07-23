# Benchmarking and Accuracy Contracts

The external benchmark provides independently generated reference values and machine-readable numerical contracts.

## Three-phase workflow

### Phase 1 — Reference generation

Python and high-precision arithmetic generate:

- input arguments;
- high-precision reference values;
- regime labels;
- contract metadata.

Primary file:

```text
benchmark/generate_reference_values.py
```

### Phase 2 — VBA observation export

Excel executes the library and writes observed Double values through:

```text
benchmark/M_STATS_PROBDIST_ACCURACYEXPORT.bas
```

Observations use a two-part `hi;lo` decimal representation so the complete binary64 value can be reconstructed without reducing it to a single 15-digit text literal.

### Phase 3 — Error analysis

```text
benchmark/compute_errors.py
```

- joins observations to contracts;
- calculates Decimal errors;
- evaluates regime-specific thresholds;
- writes `benchmark/accuracy_summary.md`;
- returns a non-zero process status for failed or unevaluated active contracts.

## Main files

| File | Role |
|---|---|
| `accuracy_contracts.csv` | Authoritative machine-readable contract registry |
| `probability_accuracy_grid.csv` | Inputs, references, regimes, and VBA observations |
| `M_STATS_PROBDIST_ACCURACYEXPORT.bas` | Excel observation exporter |
| `compute_errors.py` | Strict contract evaluator |
| `accuracy_summary.md` | Generated verdict table |
| `numerical_limitations.csv` | Registered numerical boundaries |
| `environment.txt` | Reference environment record |

## Current status

At the current documentation snapshot:

- active contracts: **116**;
- FAIL: **0**;
- KNOWN LIMITATION: **0**;
- CHARACTERIZATION ONLY: **0**;
- PENDING: **0**.

The grid currently covers the established continuous families and five discrete families:

- Binomial;
- Poisson;
- Geometric;
- Negative Binomial;
- Hypergeometric.

Discrete Uniform is regression-tested in VBA but is not yet represented in the main external grid.

## Strict completeness policy

An active contract must have all matched grid rows observed. A partially populated active contract is reported as pending and blocks the strict gate.

An unavailable reference helper also blocks active contracts that depend on it.

## Evidence boundary

The hosted accuracy workflow runs on a GitHub-hosted Linux runner and checks the committed grid. It does not run Excel.

Consequently:

- a source change may leave old committed observations untouched;
- a green hosted gate alone does not prove that current VBA source generated those observations;
- numerical source changes require a new Excel export;
- release evidence should record the source SHA and the observation-generation context.

A future hardening step is to bind observation manifests explicitly to source revision and module hashes.

## Dedicated studies

The benchmark tree also contains focused numerical studies for difficult regimes, including:

- unbalanced Beta and F behavior;
- F envelope characterization;
- log-beta switching and seams;
- independent holdout grids.

Dedicated studies support design decisions but do not automatically become active main-grid contracts. Their role and provenance must be stated explicitly.

## Regenerating the benchmark

```text
python benchmark/generate_reference_values.py
```

Open Excel, import the current production modules and exporter, then run:

```vba
Export_Accuracy_Observations
```

Finally:

```text
python benchmark/compute_errors.py
```

Review the generated summary, changed grid, environment record, and source revision together.

---

[Home](Home) · [Previous: Numerical Accuracy and Design](Numerical-Accuracy-and-Design) · [Next: Repository Structure](Repository-Structure)
