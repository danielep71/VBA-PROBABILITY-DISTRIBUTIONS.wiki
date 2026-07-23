# 🖥️ Excel VBA CI

This page documents the repository’s Excel-based regression workflow.

---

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
