# Applying the documentation update

## Main repository README

Replace the root `README.md` with the `README.md` in this package.

## GitHub Wiki

The `wiki/` directory contains a complete Wiki replacement set. In a local clone of the Wiki repository, copy all files from `wiki/` into the Wiki root, review the diff, commit, and push.

Typical commands:

```bash
git clone https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS.wiki.git
cd VBA-PROBABILITY-DISTRIBUTIONS.wiki
# Copy the package's wiki/*.md files into this directory.
git add .
git commit -m "Update Wiki for discrete distributions, benchmarks, and Excel CI"
git push
```

## Files added to the documented Wiki map

- `Discrete-Distributions.md`
- `Benchmarking-and-Accuracy-Contracts.md`
- `Excel-VBA-CI.md`
- `Repository-Structure.md`
- `_Sidebar.md`
- `_Footer.md`

Existing pages are also supplied as complete replacements to maintain consistent terminology, links, supported-domain statements, and navigation.

## Validation before publication

- confirm all relative Wiki links render;
- verify the demo-workbook link with its space-encoded path;
- confirm the repository remains at or beyond `e77d0a75f676439514c8ca5089b46160d144d6b3`;
- rerun `Test_STATS_PROBDIST_RunAll` after any source changes made after this documentation baseline;
- regenerate benchmark summaries when numerical contracts or observed values change.
