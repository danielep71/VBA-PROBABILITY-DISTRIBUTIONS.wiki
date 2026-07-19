# Benchmarking and Accuracy Contracts

Main guide: [`benchmark/README.md`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/README.md)

## Three-phase pipeline

1. **Reference generation** — Python/mpmath creates fixed grids and 50-digit references.
2. **Observed VBA export** — an Excel macro calls the actual library and fills `observed_vba`.
3. **Error analysis** — Python reconstructs the full Double from the exported `hi;lo` representation, computes errors, applies regime-aware contracts, and renders the summary.

```text
python benchmark/generate_reference_values.py
# Import and run benchmark/M_STATS_PROBDIST_ACCURACYEXPORT.bas in Excel
python benchmark/compute_errors.py
```

## Main artifacts

| File | Purpose |
|---|---|
| `probability_accuracy_grid.csv` | Inputs, references, observed VBA values, and regimes |
| `accuracy_contracts.csv` | Machine-readable active contracts and provenance |
| `accuracy_summary.md` | Generated pass/fail/characterization table |
| `numerical_limitations.csv` | Known or mitigated domain limitations |
| `environment.txt` | Reference environment and precision |
| `render_contract_table.py` | Synchronises contract documentation |

## Dedicated studies

| Directory | Question addressed |
|---|---|
| [`beta_f_unbalanced/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/benchmark/beta_f_unbalanced) | Unbalanced Beta/F normalization and inverse behavior |
| [`delta_seam_study/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/benchmark/delta_seam_study) | Stable switch point for log-gamma-difference logic |
| [`f_envelope/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/benchmark/f_envelope) | Measured F accuracy envelope, including both-large and gap sweeps |
| [`holdout/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/benchmark/holdout) | Independent confirmation outside calibration grids |
| [`logbeta_study/`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/tree/main/benchmark/logbeta_study) | LogBeta switch design and accuracy |

## Verdict states

- **PASS** — measured error satisfies the active contract;
- **FAIL** — measured error exceeds it;
- **KNOWN LIMITATION** — an unmitigated documented defect or boundary;
- **CHARACTERIZATION ONLY** — behavior is measured but is not a pass/fail claim;
- **PENDING** — not yet measured in the main grid.

## Coverage boundary

The main generated grid currently covers Special Functions, the Normal/Lognormal family, the Student t/Chi-square/F family, and the other continuous distributions. The discrete family has deterministic VBA regression coverage, but full integration into the external generated accuracy grid remains roadmap work.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
