# 2.0.0-rc.53 — Fast canonical layered state header, unchanged mathematical contract

The optional RC51/52 native layered coordinator now recognizes a strictly canonical bank prefix. It separates the three bounded digest arrays, parses the short remaining JSON using the ordinary reader, and demands exact short-header reserialization. Noncanonical, spaced, escaped-key or ambiguous headers fall back to the existing general parser. All digest lengths/lexical checks, shape, bank counts, parameter counts, state seal, optimizer, input/receipt/output validation and file re-read remain in place. Only state-header parsing changes; no native runtime opcode, fuel/memory limit, arithmetic or rounding change.

| Cold same-seed 524,288 independent parameters, two rows, one full sealed update | Old seconds | Fast seconds |
|---|---:|---:|
| pair 1 | 47.506 | 35.775 |
| pair 2 | 47.011 | 35.122 |
| pair 3 | 45.197 | 34.664 |
| median | 47.011 | 35.122 |

25.29% lower median time, 3/3 wins; same CPU0–3, same exact output files and receipts. No speed comparison against peers implied. The separate experimental native review-overlap showed only 0.15% median improvement with one slower pair, so is not promoted.

Four consecutive actual sealed updates (unchanged RC52 states, high/low G, W/M/V and response hashes), each mathematical high-G/W and conditional W/M/V exactly matches Decimal80/160:

| Parameters | Rows | Observed total seconds | Independent replay total seconds |
|---:|---:|---:|---:|
| 524,288 | 2 | 140.167 | 151.461 |
| 1,048,576 | 2 | 306.330 | 363.598 |

Independent builds produce identical coordinator and probe bytes. 22 header cases per build: 14 reject with zero stdout; 8 accepted, including spaced and escaped-key fallback and actual native next-generation stdout accelerated. Four actual training runs each reject tampered input and late occupied output with zero stdout. Full mathematical exactness is fixture-specific. RC52 prior four-update million observations 403.026/442.463 s, timings not matched pairs. Additional three matched million-parameter cold first-update pairs: 117.964→76.497 s, 104.012→68.704 s, 102.410→89.525 s; median 104.012→76.497 s (26.45% lower), three of three wins, exact receipts/state/gradient/WMV on the same CPU0–3 and seed. [Million A/B evidence](rc53-fast-million-ab.json).

The earlier four-step file-state peer measurements (PyTorch 12.671s/JAX 12.206s, W errors 6.6960e-16/4.6421e-15 on their own preceding states) use fewer audit obligations and are faster; not a same-contract speed claim. Frozen stable 1.2.0 remains, no fifth update, broad stability, accelerators, multi-host, authentication or power-loss claim.

[Evidence](rc53-fast-layer-state.json) · [RC52 comparison](release-2.0.0-rc.52.md).
