# 🧪 Testing and Regression Harness

Module: `tests/M_STATS_PROBDIST_TEST.bas`

This page documents the in-VBA test framework.

---

## 🎯 Purpose

The regression harness is the primary answer to the question:

> “Can I change the code and know whether I broke something important?”

It is deterministic, explicit, and intentionally broad.

---

## ▶️ Main entry points

Run the full suite:

```vba
Test_STATS_PROBDIST_RunAll
```

Run a specific layer:

```vba
Test_STATS_PROBDIST_RunCore
Test_STATS_PROBDIST_RunNormalFamily
Test_STATS_PROBDIST_RunTFamily
Test_STATS_PROBDIST_RunContinuous
Test_STATS_PROBDIST_RunDiscrete
```

The slow study batteries are kept apart from the pull-request regression and run with a separate entry point:

```vba
Test_STATS_PROBDIST_RunStudies
```

---

## 🧱 Suite order

The full run executes in dependency order:

1. Core + special functions
2. Normal / Lognormal family
3. Student t / Chi-square / F family
4. Continuous family
5. Discrete family

This order is useful because it helps localize failures.

---

## ✅ What is tested

The harness includes checks for:

- exact constants;
- known values;
- support edges;
- symmetry identities;
- complement identities;
- round-trips of inverse functions;
- direct inverse-survival behavior where available;
- moments;
- underflow and overflow contracts;
- invalid-domain handling;
- `#NUM!` versus `#VALUE!` classification;
- previously fixed regressions.

The discrete suite additionally covers:

- PMF and LogPMF consistency;
- integer truncation policy;
- inverse minimality;
- finite-population feasibility in Hypergeometric;
- signed-support and step-threshold behavior in Discrete Uniform.

---

## 🧭 Why the harness matters

The test harness protects more than numerical outputs. It also protects:

- API conventions;
- edge behavior;
- public failure semantics;
- historical bug fixes.

That is exactly what a serious regression layer should do.

---

## 📋 Interpreting outcomes

A successful full run ends with:

```text
RESULT: ALL TESTS PASSED
```

A failing run provides suite and test-case context so the broken behavior can be localized quickly.

---

## 🛠️ Best practice when editing source

Whenever source changes affect numerics or public wrappers:

1. compile the VBA project;
2. run the full regression suite;
3. fix any behavioral regressions;
4. only then consider the benchmark layer.

The regression suite should remain the first gate, not the last.

---

## 🤝 Relationship to CI

The Excel CI workflow automates this same harness through desktop Excel and COM.

That means the manual and automated regression layers are aligned rather than independent reimplementations.

---

## 🔎 Related pages

- [Excel VBA CI](Excel-VBA-CI)
- [Benchmarking and Accuracy Contracts](Benchmarking-and-Accuracy-Contracts)
- [Troubleshooting](Troubleshooting)
