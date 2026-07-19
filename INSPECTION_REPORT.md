# Documentation inspection report

## Scope

This package was prepared against `danielep71/VBA-PROBABILITY-DISTRIBUTIONS` branch `main` at commit `e77d0a75f676439514c8ca5089b46160d144d6b3` on 2026-07-19.

## Inspection method

A direct network `git clone` was attempted but the execution environment could not resolve `github.com`. The repository was therefore reconstructed through the authenticated GitHub connector by:

1. resolving the current repository and default branch;
2. comparing the initial commit with current `main` to enumerate every current path;
3. reading the live README and production-module headers;
4. reading the current regression harness, benchmark guide, accuracy artifacts, CI workflow, and CI operating guide;
5. inspecting the latest commit that introduced the enforced F accuracy envelope.

The resulting structure is based on repository data, not conversational memory or the previous README structure block.

## Material corrections to the previous README

- replaced the incomplete repository structure with the complete current tree;
- corrected the demo workbook from `Probability_Distributions_Demo.xlsm` to `STATS-Distributions demo.xlsm`;
- documented all benchmark studies and support artifacts;
- documented both current code-review reports;
- added the Discrete Distributions Wiki page;
- added Benchmarking and Accuracy Contracts, Repository Structure, and Excel VBA CI Wiki pages;
- aligned F CDF/survival/inverse documentation to the enforced `df1, df2 <= 100000` measured envelope;
- distinguished deterministic VBA regression coverage from the external generated accuracy grid;
- added Wiki sidebar and footer files.

## Wiki access limitation

The GitHub Wiki's separate Git repository was not exposed by the connected GitHub API and public raw/wiki fetches were unavailable in this environment. The `wiki/` directory is therefore a **complete replacement documentation set**, grounded in the inspected production repository and its current evidence files, rather than a line-by-line patch against unverified existing Wiki text.

## Current repository hygiene observation

Two compiled Python bytecode files are currently committed under `benchmark/beta_f_unbalanced/__pycache__/`. They are represented in the exact structure documentation. Removing them and adding `__pycache__/` / `*.pyc` exclusions would be a separate repository cleanup change.
