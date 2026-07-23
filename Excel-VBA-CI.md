# Excel VBA CI

The repository contains two distinct automated assurance workflows.

## 1. Excel regression workflow

Files:

```text
.github/workflows/excel-vba-regression.yml
ci/Run-ExcelVbaTests.ps1
docs/EXCEL_VBA_CI.md
```

### Runner requirements

The workflow requires a self-hosted runner with:

```text
self-hosted
Windows
X64
excel
```

Desktop Excel must be:

- installed;
- activated;
- available to the runner account;
- permitted to automate macros;
- configured to trust programmatic access to the VBA project object model.

### Execution sequence

The PowerShell runner:

1. creates an isolated temporary `.xlsm`;
2. imports:
   - Core;
   - Special Functions;
   - Normal Family;
   - T Family;
   - Continuous;
   - Discrete;
   - consolidated tests;
3. injects a temporary machine-readable CI bridge;
4. executes every suite, including `RunDiscreteSuite`;
5. reads total, passed, and failed assertion counters;
6. emits a machine-readable log;
7. fails the job on any test or execution error;
8. closes Excel and releases COM objects.

The injected bridge is not committed to the production test module.

## 2. Hosted accuracy gate

File:

```text
.github/workflows/accuracy-gate.yml
```

This workflow:

- runs on `ubuntu-latest`;
- installs Python and `mpmath`;
- evaluates the committed benchmark grid;
- runs in strict mode;
- blocks failed or unevaluated active contracts;
- verifies that unavailable reference helpers cause a blocking result.

It does not execute Excel and does not regenerate VBA observations.

## Security model

A self-hosted Excel runner is privileged infrastructure.

Do not execute untrusted fork code directly on it.

Recommended controls:

- require maintainer review before runner execution;
- restrict runner labels;
- use a dedicated runner account and machine;
- do not store unrelated credentials on the runner;
- keep the temporary workbook isolated;
- clean artifacts after execution;
- review imported source diffs before running.

## Common CI failures

### Excel denied VBProject access

Enable:

```text
File → Options → Trust Center → Trust Center Settings
→ Macro Settings
→ Trust access to the VBA project object model
```

### Module missing

Confirm every path in `Run-ExcelVbaTests.ps1` exists and that `M_STATS_PROBDIST_DISCRETE.bas` is included.

### Zero assertions

The CI bridge did not reach the test harness or suite registration is broken.

### Tests pass locally but not in CI

Check:

- Excel version and architecture;
- decimal/list separator assumptions in test data;
- stale exported `.bas` files;
- duplicate module names;
- runner account Trust Center settings.

## Release interpretation

A release candidate should have:

- a green compile and VBA regression result from current source;
- a current benchmark export for changed numerical paths;
- a green strict accuracy gate;
- reviewed documentation and limitations.

---

[Home](Home) · [Previous: Testing](Testing-and-Regression-Harness) · [Next: Troubleshooting](Troubleshooting)
