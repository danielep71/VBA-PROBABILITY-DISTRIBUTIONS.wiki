# 🔍 Evidence and Provenance

> ### How a measurement becomes a contract, and how the contract stays honest
>
> **SHA-256 source binding · Independent holdout · Strict gate · Self-testing CI · Regenerated artifacts**

<div align="center">

[![Manifest](https://img.shields.io/badge/Observations-Bound_to_Source-0f766e?style=for-the-badge)](Evidence-and-Provenance)
[![Holdout](https://img.shields.io/badge/Thresholds-Holdout_Validated-4c1d95?style=for-the-badge)](Evidence-and-Provenance)
[![Gate](https://img.shields.io/badge/Gate-Strict-b91c1c?style=for-the-badge)](Benchmarking-and-Accuracy-Contracts)

</div>

---

## 🎯 The problem

Any project can publish an accuracy table. The question a careful reader asks is
different:

> *Was that table produced by the code I am about to download?*

Numerical evidence decays silently. Source changes, the table does not, and the
table keeps saying what it said last month. Nothing in a normal repository
detects this — the file is still valid Markdown, the numbers are still numbers,
CI is still green.

This project treats that decay as the primary threat to its own claims, and
defends against it mechanically.

---

## 🔐 Layer 1 — Observations bound to source

The [main manifest](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/observation_manifest.json) and [holdout manifest](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/holdout/holdout_manifest.json) independently bind their observation grids to source, registry and environment. The main manifest covers the tracked VBA inventory; the holdout covers production modules and its exporter. The gate recomputes these bindings and blocks stale or missing evidence. Even a comment-only `.bas` edit can invalidate source provenance.

A separate [canonical Excel record](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/EXCEL_CERTIFICATION.md) binds the actual runtime candidate, exact imported-source hashes, assertion totals, host and cleanup. A regression-only record cannot establish that a numerical grid was exported.

**Evidence snapshot — 2026-09-30, source baseline `d2e1592`.** The latest retained Excel runtime result is 909/909 PASS on candidate `74041b3` (Excel 16.0 build 20228, 64-bit); the certified VBA bytes remain unchanged. This is not a new Excel run on the documentation commit. Main and holdout manifests are source-bound, but release export certification is incomplete: [#47](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/47) tracks the retained main-grid digest mismatch and [#29](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/29) tracks holdout export certification. The numerical gate is green with 36 unclaimed main-grid rows tracked by [#22](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/22). No stable release has been published; [#31](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/31) tracks readiness.

**Maintenance update — 2026-10-29, main `7c4afe8`.** The dated snapshot above is historical. [PR #67](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/pull/67) repaired #47 by preserving the raw export digest and separately binding committed LF bytes; the retained main-grid certificate now validates. Holdout export certification (#29), exact-release binding (#76), the 36-row coverage debt (#22) and the numerical/release work in #31 remain open. The 909/909 runtime result still belongs to candidate `74041b3`; no new Excel execution or final-release certification is claimed. Use the [generated current assurance block](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS#assurance-at-a-glance) for live evidence status.

## 🎲 Layer 2 — The independent holdout

A threshold derived from a set of measurements and then tested against those same
measurements proves nothing: it will always pass. The registry therefore
separates two roles.

| Sample | Role |
|---|---|
| **Main grid** | thresholds are derived from these points |
| **Holdout grid** | thresholds are *validated* against points held back from derivation |

`benchmark/holdout/analyze_holdout.py` evaluates the **current** registry against
the holdout and exits non-zero on any failure.

This is not ceremony. **The holdout has been the binding constraint on three
separate occasions**, each time revealing that a main-derived threshold was too
tight to survive fresh data:

| Contract | main-derived worst | holdout worst |
|---|---:|---:|
| `Beta_Cumulative.large_shape` | 1.69E-13 | **2.53E-13** |
| `Beta_Survival.extreme_shape` | 2.67E-11 | **5.13E-11** |
| `F_Density.extreme_ratio` | 3.2E-15 | **6.9E-13** |

In each case the published threshold was set from the holdout figure, and the
contract note records that it was.

---

## 🚦 Layer 3 — The strict gate

`benchmark/compute_errors.py` evaluates every active contract and blocks on more
than just a failed threshold:

| Disposition | Blocks | Meaning |
|---|:---:|---|
| ✅ **PASS** | — | meets the contract |
| ❌ **FAIL** | ✅ | measured error exceeds the threshold |
| ⏳ **PENDING** | ✅ | active contract that could not be evaluated |
| ⚠️ **KNOWN LIMITATION** | ✅ | blocks strict mode; only the explicit development flag permits it |
| 🧪 **CHARACTERIZATION ONLY** | — | measured, not held to a pass/fail claim |

**`PENDING` blocking is the important one.** An active contract whose observation
is missing, or whose reference helper cannot be imported, is never allowed to
pass quietly. `benchmark/test_gate_degradation.py` exists solely to prove this:
it removes the reference helper and asserts that the gate *fails* rather than
silently downgrading affected contracts to non-blocking.

---

## 🤖 Layer 4 — Self-testing CI

The hosted [Accuracy Gate workflow](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/.github/workflows/accuracy-gate.yml) runs on every pull request and push to `main`, without path filters. It runs evaluator, manifest and evidence-tool proofs before the numerical verdict, then checks source claims, generated artifacts and the independent holdout. The [verification-depth contract](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/VERIFICATION_DEPTH.md) covered 14 mandatory controls at the 2026-09-30 baseline; the 2026-10-29 check at `7c4afe8` passes with 18 controls.

A separate self-hosted Windows/Excel workflow imports exact source into an isolated workbook and runs the deterministic regression harness. It does not export the accuracy grids. Green portable fixtures and green numerical summaries do not themselves validate a retained live export certificate. Since #67, the Accuracy Gate also validates the retained record explicitly with `check_excel_certification.py --record excel_regression_record.json --require-pass`; final release-candidate binding remains a separate requirement (#76).

## 🧪 Why the layers are not redundant

Each layer catches something the others cannot, which is easiest to see in the
one case where they failed together.

**What happened.** Contract thresholds were tightened after an accuracy
improvement, using main-grid measurements. The holdout was not re-exported. The
committed holdout summary continued to report PASS — against *superseded*
thresholds it still carried in its own table.

**Why nothing caught it:**

- the manifest did not then bind the holdout grid;
- CI did not run the holdout analyzer;
- the summary was internally consistent, so a diff check would have passed too.

Rerunning the analyzer against the current registry would have failed two
contracts by 12.9× and 550×. It was found by an external reviewer.

**What changed as a result:** CI evaluates the holdout against the current registry and checks the regenerated summary. A separate holdout source/grid manifest now blocks stale evidence. The remaining export-certification work is tracked by #29; historical threshold fitting on holdout observations is recorded above and must not be presented as untouched validation of those fitted thresholds.

> [!TIP]
> The general lesson: a check that has never been observed to fail is not yet a
> check. New gate steps in this repository are negative-tested before merge.

---

## 📐 The mandatory evidence order

Follow the repository's [fresh-export procedure](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/PROVENANCE.md) and [exact-SHA validation commands](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/docs/EXCEL_CERTIFICATION.md):

1. Certify the exact source candidate in Excel and retain the runtime record and log.
2. Really export the selected grids and refresh the Excel environment record.
3. Finalize only the grids exported, then bind their corresponding manifests.
4. Regenerate summaries after the manifests.
5. Commit the evidence together and validate both export claims against committed grid bytes.

A bare `write_manifest.py` invocation now refuses. A byte-identical export requires independent canonical certification; neither a flag nor an unchanged CSV proves that Excel ran. **Correction — 2026-10-29:** the earlier #47 digest mismatch was repaired in #67 with an evidence-backed correction trail, without changing observations, run counts or timestamps. Do not hand-edit a record to manufacture PASS; holdout export certification (#29) and exact release-candidate binding (#76) remain outstanding.

## 🔗 Related pages

- [📈 Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts) — contract structure and metrics
- [🚧 Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains) — how measured caps are set
- [🩺 Numerical Defects and Remediations](Numerical-Defects-and-Remediations) — what the evidence has caught
- [🖥️ Excel VBA CI](Excel-VBA-CI) — the Excel-side workflow
