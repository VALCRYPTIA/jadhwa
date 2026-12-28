# RC57 — Matched exact-field validation follow-up

Three alternating pairs on the same pinned CPU8 and layered seed, with exact response and raw file-bank hashes. Earlier exploratory timings (stage498) had another functional test on that core, so stage502 repeated after it completed. These are specific matched comparisons, not a comparison to external frameworks.

| Workload | Before median s | After median s | Median reduction |
|---|---:|---:|---:|
| Synthetic 64-layer sector publication receipts | 13.169 | 8.567 | 34.94% |
| Actual four-layer 3,664-parameter, two-row first update | 4.861 | 3.269 | 32.74% |

3/3 wins in each workload, all exact. Only field validation's exact key cardinality and required-key check replaces duplicate reserialization. Raw canonical checks unchanged; no cap or numeric change. The synthetic publication worker is not a 64-layer actual training benchmark, and the actual first-update result does not establish a matched 128-layer or 4.17M improvement. No change of code or RC57 version in this supplement. [Evidence](rc57-field-validation-matched.json).
