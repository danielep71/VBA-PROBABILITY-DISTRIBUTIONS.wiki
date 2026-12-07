# 📁 Repository Structure

This page explains the role of the major repository directories and files.

---

## 🗂️ Top-level structure

```text
VBA-PROBABILITY-DISTRIBUTIONS/
├─ .github/
├─ assets/
├─ benchmark/
├─ ci/
├─ docs/
├─ src/
├─ tests/
├─ tools/
├─ README.md
├─ INSTALLATION.md
├─ CONTRIBUTING.md
├─ RELEASING.md
├─ CHANGELOG.md
├─ SECURITY.md
├─ CODE_OF_CONDUCT.md
├─ LICENSE
├─ VERSION
└─ index.html
```

---

## `src/`

This is the production source area.

Contains:

- `M_STATS_PROBDIST_CORE.bas`
- `M_STATS_PROBDIST_SPECIALFUNCS.bas`
- `M_STATS_PROBDIST_NORMALFAMILY.bas`
- `M_STATS_PROBDIST_TFAMILY.bas`
- `M_STATS_PROBDIST_CONTINUOUS.bas`
- `M_STATS_PROBDIST_DISCRETE.bas`

---

## `tests/`

Contains the deterministic regression harness:

- `M_STATS_PROBDIST_TEST.bas`

This is the authoritative in-VBA validation surface.

---

## `tools/`

Contains the repository's static checks and release tooling. See `tools/README.md`.

---

## `benchmark/`

Contains the external evidence system.

Typical contents include:

- contract definitions;
- benchmark grids;
- reference-generation scripts;
- analyzers;
- numerical studies;
- generated summaries;
- export support modules.

---

## `.github/workflows/`

Contains automation definitions.

Typical workflow roles:

- Excel regression through a self-hosted runner;
- hosted accuracy-gate checks for committed benchmark artifacts.

---

## `ci/`

Contains the PowerShell support used to drive Excel through COM during the regression workflow.

---

## `assets/`

Contains repository graphics (banners and social images), the calculated visual guides as editable SVG with matching PNG, and the files of the project page.

---

## `docs/`

Contains supporting technical documentation: the CI guide, the Excel certification contract, the public API listing, the user manual and the visual guides.

---

## 🎯 Why the structure is useful

The layout separates:

- production code;
- VBA regression tests;
- benchmark evidence;
- CI support;
- user-facing documentation.

That makes the repository easier to understand and easier to evolve without mixing unrelated concerns.

---

## 🔎 Related pages

- [Architecture](Architecture)
- [Module Reference](Module-Reference)
- [Testing and Regression Harness](Testing-and-Regression-Harness)
