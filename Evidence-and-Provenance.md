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

[`benchmark/observation_manifest.json`](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/blob/main/benchmark/observation_manifest.json)
records a **SHA-256 of every `.bas` module** in the repository, plus content
hashes of the observation grid and the contract registry, plus the Excel version,
build and bitness that produced the measurements.

```jsonc
{
  "generated_utc":  "…",
  "commit_sha":     "…",                 // read from .git, no git executable needed
  "environment":    { "excel_version": "16.0", "excel_build": "…",
                      "office_bitness": "64" },
  "observation_grid_sha256":  "sha256:…",
  "contract_registry_sha256": "sha256:…",
  "source_binding": { "src/M_STATS_PROBDIST_CORE.bas": "sha256:…", … }
}
```

The gate recomputes every hash and **hard-fails** on drift:

```text
gate FAILED (exit 1): STALE EVIDENCE - the committed observations are not
bound to the checked-out source (1 mismatch(es)); re-export and re-run
write_manifest.py:
    - src/M_STATS_PROBDIST_TFAMILY.bas: source changed since observations
      were generated
```

Note what this catches: **a comment-only edit to a `.bas` file invalidates the
evidence.** That is deliberate. The manifest cannot know whether an edit changed
behaviour, so it refuses to guess.

> [!CAUTION]
> The manifest binds the **main** observation grid. It does **not** currently
> bind the independent holdout grid — a gap that allowed exactly one real defect,
> described below.

---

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
| ⚠️ **KNOWN LIMITATION** | — | documented defect, deliberately not a pass claim |
| 🧪 **CHARACTERIZATION ONLY** | — | measured, not held to a pass/fail claim |

**`PENDING` blocking is the important one.** An active contract whose observation
is missing, or whose reference helper cannot be imported, is never allowed to
pass quietly. `benchmark/test_gate_degradation.py` exists solely to prove this:
it removes the reference helper and asserts that the gate *fails* rather than
silently downgrading affected contracts to non-blocking.

---

## 🤖 Layer 4 — Self-testing CI

The hosted **Accuracy Gate** runs on every push and validates its own tooling
before it validates the library:

```text
1  test_contract_eval.py          evaluator semantics
2  test_manifest.py               manifest hashing
   ── the two above run FIRST: a broken evaluator makes every
      verdict below meaningless rather than merely wrong ──
3  compute_errors.py (strict)     main grid vs registry
4  regenerate + diff  accuracy_summary.md
5  test_gate_degradation.py       gate blocks when references are unavailable
6  regenerate + diff  benchmark/README.md
7  check_source_thresholds.py     source claims vs registries
8  test_analyze_holdout.py        holdout analyzer semantics
9  analyze_holdout.py + diff      independent holdout vs current registry
```

Steps 4, 6 and 9 regenerate a committed artifact and fail on any diff, so a
stale generated file cannot survive a push.

A separate **Excel VBA Regression** workflow runs the full deterministic harness
inside real Excel on a self-hosted Windows runner, importing the production
modules into an isolated workbook.

---

## 🧪 Why the layers are not redundant

Each layer catches something the others cannot, which is easiest to see in the
one case where they failed together.

**What happened.** Contract thresholds were tightened after an accuracy
improvement, using main-grid measurements. The holdout was not re-exported. The
committed holdout summary continued to report PASS — against *superseded*
thresholds it still carried in its own table.

**Why nothing caught it:**

- the manifest does not bind the holdout grid;
- CI did not run the holdout analyzer;
- the summary was internally consistent, so a diff check would have passed too.

Rerunning the analyzer against the current registry would have failed two
contracts by 12.9× and 550×. It was found by an external reviewer.

**What changed as a result:** CI now runs `analyze_holdout.py` against the
current registry on every push — step 9 above — and this was verified by
deliberately reintroducing the condition and confirming the gate blocks.

> [!TIP]
> The general lesson: a check that has never been observed to fail is not yet a
> check. New gate steps in this repository are negative-tested before merge.

---

## 📐 The mandatory evidence order

Because the summary embeds the manifest's commit SHA and timestamp, regeneration
order is not cosmetic:

```bash
# 1. re-export observations from Excel   (the measurement)
# 2. python write_manifest.py            (bind them to source)
# 3. python compute_errors.py --out accuracy_summary.md
# 4. commit source, grid, manifest and summary together
```

Generating the summary before the manifest leaves it stale. Rebinding the
manifest *without* re-exporting is worse: it certifies old measurements as
belonging to new code — precisely what the manifest exists to prevent.

---

## 🔗 Related pages

- [📈 Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts) — contract structure and metrics
- [🚧 Accuracy Envelopes and Validated Domains](Accuracy-Envelopes-and-Validated-Domains) — how measured caps are set
- [🩺 Numerical Defects and Remediations](Numerical-Defects-and-Remediations) — what the evidence has caught
- [🖥️ Excel VBA CI](Excel-VBA-CI) — the Excel-side workflow
