# Excel VBA CI

Repository guide: [`docs/EXCEL_VBA_CI.md`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/EXCEL_VBA_CI.md)

## Workflow

The workflow [`.github/workflows/excel-vba-regression.yml`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/.github/workflows/excel-vba-regression.yml):

- runs on manual dispatch;
- runs on relevant pushes to `main`;
- runs on relevant internal pull requests;
- excludes pull requests whose head repository is a fork;
- uses a self-hosted runner labeled `self-hosted`, `Windows`, `X64`, and `excel`;
- uploads `artifacts/excel-vba-ci/test-result.txt` for 30 days.

## Execution model

[`ci/Run-ExcelVbaTests.ps1`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/ci/Run-ExcelVbaTests.ps1) creates an isolated temporary `.xlsm`, imports the current source and test modules, injects a CI-only bridge, executes all suites, reads the counters, maps failures to the process exit code, and closes Excel/COM resources.

## Runner requirements

- dedicated Windows machine or VM;
- desktop Excel installed and activated;
- interactive logged-in session;
- **Trust access to the VBA project object model** enabled for the runner account;
- self-hosted GitHub runner with the `excel` label.

GitHub-hosted Windows runners do not include desktop Excel.

## Security model

Self-hosted runners execute repository code with the runner account's permissions. Do not execute untrusted fork code on the runner and do not convert the workflow to `pull_request_target`. Review external contributions and move accepted changes to a maintainer-controlled branch before Excel execution.

## Result contract

The bridge returns:

```text
TOTAL=<count>;PASS=<count>;FAIL=<count>
```

Exit code `0` is used only when all assertions pass. Configuration, import, compilation, COM, counter, and assertion failures produce exit code `1`.


---

[Home](Home) · [Getting Started](Getting-Started) · [Architecture](Architecture) · [API Reference](API-Reference) · [Accuracy](Numerical-Accuracy-and-Design) · [Testing](Testing-and-Regression-Harness)

*Documentation aligned to repository `main` at `e77d0a75f676439514c8ca5089b46160d144d6b3`.*
