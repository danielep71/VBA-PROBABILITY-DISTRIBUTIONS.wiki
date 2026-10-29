# 🖥️ Excel VBA CI

This page documents the repository’s Excel-based regression workflow.

---


**Evidence snapshot — 2026-09-30, source baseline `d2e1592`.** The latest retained Excel runtime result is 909/909 PASS on candidate `74041b3` (Excel 16.0 build 20228, 64-bit); the certified VBA bytes remain unchanged. This is not a new Excel run on the documentation commit. Main and holdout manifests are source-bound, but release export certification is incomplete: [#47](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/47) tracks the retained main-grid digest mismatch and [#29](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/29) tracks holdout export certification. The numerical gate is green with 36 unclaimed main-grid rows tracked by [#22](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/22). No stable release has been published; [#31](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/31) tracks readiness.

**Maintenance update — 2026-10-29, main `7c4afe8`.** The dated snapshot above is historical. [PR #67](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/pull/67) repaired #47 by preserving the raw export digest and separately binding committed LF bytes; the retained main-grid certificate now validates. Holdout export certification (#29), exact-release binding (#76), the 36-row coverage debt (#22) and the numerical/release work in #31 remain open. The 909/909 runtime result still belongs to candidate `74041b3`; no new Excel execution or final-release certification is claimed. Use the [generated current assurance block](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS#assurance-at-a-glance) for live evidence status.

See [the canonical certification contract](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/EXCEL_CERTIFICATION.md) for exact-candidate records. The regression workflow does not export grids. **Enforcement checked on 2026-10-29:** the active `Protect main` ruleset requires pull requests and up-to-date `Repository integrity (static, no Excel)` and `Strict accuracy gate (pure Python, no Excel)` checks, blocks deletion and force pushes, and has no bypass actors. Required approvals remain zero; conversation resolution is not mandatory. This supersedes the earlier statement that PR/check enforcement was absent. See [the merge convention](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/RELEASING.md#merge-convention).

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
