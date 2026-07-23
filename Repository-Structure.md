# Repository Structure

```text
VBA-PROBABILITY-DISTRIBUTIONS/
├─ .github/
│  ├─ ISSUE_TEMPLATE/
│  ├─ workflows/
│  │  ├─ accuracy-gate.yml
│  │  └─ excel-vba-regression.yml
│  └─ PULL_REQUEST_TEMPLATE.md
├─ assets/
├─ benchmark/
│  ├─ accuracy_contracts.csv
│  ├─ accuracy_summary.md
│  ├─ compute_errors.py
│  ├─ environment.txt
│  ├─ generate_reference_values.py
│  ├─ M_STATS_PROBDIST_ACCURACYEXPORT.bas
│  ├─ numerical_limitations.csv
│  ├─ probability_accuracy_grid.csv
│  └─ dedicated study directories/
├─ ci/
│  └─ Run-ExcelVbaTests.ps1
├─ docs/
│  ├─ EXCEL_VBA_CI.md
│  └─ review and engineering notes/
├─ examples/
│  └─ STATS-Distributions demo.xlsm
├─ src/
│  ├─ M_STATS_PROBDIST_CORE.bas
│  ├─ M_STATS_PROBDIST_SPECIALFUNCS.bas
│  ├─ M_STATS_PROBDIST_NORMALFAMILY.bas
│  ├─ M_STATS_PROBDIST_TFAMILY.bas
│  ├─ M_STATS_PROBDIST_CONTINUOUS.bas
│  └─ M_STATS_PROBDIST_DISCRETE.bas
├─ tests/
│  └─ M_STATS_PROBDIST_TEST.bas
├─ CODE_OF_CONDUCT.md
├─ CONTRIBUTING.md
├─ LICENSE
├─ README.md
└─ SECURITY.md
```

## `src/`

Contains only production VBA modules.

No test module, benchmark exporter, or CI bridge should be imported as a production dependency.

## `tests/`

Contains the single consolidated deterministic regression harness.

## `benchmark/`

Contains high-precision reference generation, the committed observation grid, contract metadata, generated summaries, numerical limitations, and focused studies.

Generated caches such as `__pycache__` are not authoritative project assets and should not be committed.

## `ci/`

Contains the PowerShell/COM runner that creates an isolated workbook, imports the current modules, executes the regression harness, and maps VBA assertion counters to process status.

## `.github/workflows/`

### `excel-vba-regression.yml`

Runs on a configured self-hosted Windows/Excel runner.

### `accuracy-gate.yml`

Runs the strict Python contract evaluator on a GitHub-hosted runner.

## `docs/`

Contains CI operating instructions, independent reviews, design notes, and other repository-managed documentation.

## Wiki

GitHub Wiki pages are stored in GitHub's separate Wiki Git repository, not in the main source tree.

The documentation package accompanying this update provides replacement Markdown files using the established page slugs.

---

[Home](Home) · [Previous: Benchmarking](Benchmarking-and-Accuracy-Contracts) · [Next: Error Handling](Error-Handling-and-Diagnostics)
