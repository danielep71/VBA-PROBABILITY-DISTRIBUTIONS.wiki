# 🖥️ Excel VBA CI

This page documents the repository’s Excel-based regression workflow.

---


**Status — v1.0.1, published on 2026-12-25.** The release is certified on its exact source: tag [`v1.0.1`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/releases/tag/v1.0.1), with the source bundle, its checksum and attestation, the user manual as a PDF and the demo workbook. It keeps the public API of v1.0.0, released on 2026-11-15, and adds accuracy corrections, the add-in Ribbon, the demo workbook and the revised manual. The current figures (functions, regression assertions, accuracy contracts, holdout, grid coverage) and the Excel environment of the retained run are generated from committed records in the [README assurance block](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS#assurance-at-a-glance); this Wiki does not restate them. The retained runtime evidence covers 64-bit Office on Windows; pure VBA is not certification of an untested 32-bit environment.

See [the canonical certification contract](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/EXCEL_CERTIFICATION.md) for exact-candidate records, and [Excel/VBA CI](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/EXCEL_VBA_CI.md) in the repository for the full reference: the two suite levels, the unattended grid export, the runners and the hardened set-up. The `Protect main` ruleset requires pull requests and up-to-date `Repository integrity (static, no Excel)` and `Strict accuracy gate (pure Python, no Excel)` checks. The Excel job is not a required check on pull requests; Excel certification of the exact commit is enforced when a release is tagged.

## 🎯 Purpose

GitHub-hosted runners do not provide desktop Excel.

Because this repository’s authoritative tests live inside VBA and must be executed through Excel, the project uses a **self-hosted Windows runner** for regression execution.

---

## 🧱 Main components

### Workflow

Located in:

```text
.github/workflows/excel-vba-regression.yml
```

### PowerShell runner

Located in:

```text
ci/Run-ExcelVbaTests.ps1
```

### VBA test harness

Located in:

```text
tests/M_STATS_PROBDIST_TEST.bas
```

---

## 🔄 What the workflow does

At a high level, the regression workflow:

1. prepares a temporary workbook;
2. imports the current production modules;
3. imports the test module;
4. launches desktop Excel via COM;
5. runs the regression suites;
6. captures the final result and failure count;
7. exits with a failing process code if the test run fails.

A manual run of the same workflow can also export the accuracy grids from the workbook it has just tested, so that the evidence and the regression come from the same Excel session.

---

## 🖥️ Runner requirements

The self-hosted machine should provide:

- Windows;
- desktop Microsoft Excel;
- an activated Office installation;
- permission for COM automation;
- the expected runner labels (for example `self-hosted`, `Windows`, `X64`, `excel`).

---

## 🛡️ Security note

> [!IMPORTANT]
> A self-hosted runner that opens Excel and executes VBA is a privileged environment.
>
> Do not treat it like a disposable hosted sandbox.

Practical implications:

- review repository trust boundaries carefully;
- do not blindly execute unreviewed fork code on the runner;
- keep the runner dedicated and governed;
- protect secrets and access rights appropriately.

---

## 🧪 Why this matters

Without Excel CI, the repository would still be testable manually, but pull requests could not be verified automatically against the real VBA/Excel execution environment.

That would weaken confidence in source changes.

---

## 🔁 Relationship to the accuracy gate

The Excel regression workflow and the hosted accuracy gate serve different purposes.

### Excel CI

- runs current VBA code;
- proves the deterministic regression harness still passes.

### Accuracy gate

- validates committed benchmark evidence;
- proves the measured numerical contracts remain internally consistent.

Both are useful; neither replaces the other.

---

## 🧭 Recommended release sequence

1. source change;
2. local compile and test;
3. Excel CI green;
4. regenerate any affected benchmark exports;
5. hosted accuracy gate green;
6. update docs.

---

## 🔎 Related pages

- [Testing and Regression Harness](Testing-and-Regression-Harness)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
- [Repository Structure](Repository-Structure)
