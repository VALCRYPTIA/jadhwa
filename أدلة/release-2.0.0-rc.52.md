# 2.0.0-rc.52 — Four consecutive connected native sealed updates

Same optional native layered seed as RC51; no changed arithmetic, resource/fuel limits, or previous profile defaults. Independent identical seed builds reused and replayed from identical actual initialization on CPU x86-64 FP64. Each update carries the actual preceding generation, not a repeated initial state. A separate Decimal80/160 oracle on the actual preceding state checked every high gradient and mathematical weight; conditional AdamW W/M/V checked against actual high/low gradient.

| Independent parameters | Layers | Rows/update | Products/update | Four updates, observed total s | Independent replay s |
|---:|---:|---:|---:|---:|---:|
| 62 | 2 | 2 | 124 | 3.011 | — |
| 524,288 | 32 | 2 | 1,048,576 | 163.384 | 184.602 |
| 1,048,576 | 64 | 2 | 2,097,152 | 403.026 | 442.463 |

Each update in all five runs had zero mathematical max G/W error and zero conditional W/M/V error, bit-identical values; all four sealed generations and gradient/WMV/receipt hashes match independent replay for the large profiles. Ten fail-closed guards (tampered input and late existing output per run) returned no stdout. At 1M, four generations = 4,194,304 high-G and mathematical W checks each and 12,582,912 conditional W/M/V values per run. Parameter-row work is 8,388,608 across four updates, not independently stored parameters.

## Four-update peer comparison — distinct audit contract

Same million connected FP64 initial state, rows, AdamW configuration and four sequential updates; each peer carries its **own** previous state. Each peer's G/W compared to Decimal80/160 on its own preceding state (not direct natural trajectory parity against Jadhwa). Cold file-state timings sum four subprocesses; peers reread sealed W/M/V and high G, omit per-layer receipts and low G. Observations under different audit obligations, not a same-contract speed contest.

| Framework | 4-update cold total s | Maximum mathematical W error across steps | W above 7e-18 in step 4 | Maximum mathematical G error across steps |
|---|---:|---:|---:|---:|
| Jadhwa | 403.026 | 0 | 0 | 0 |
| PyTorch | 12.671 | 6.6960e-16 | 55,573 | 3.8858e-16 |
| JAX/Optax | 12.206 | 4.6421e-15 | 55,713 | 2.7756e-16 |

Both peers are faster on their file-state contract and exceed the strict accuracy threshold on this fixture. No reduced precision, FMA or relaxation of the gate. No general superiority, no fifth-update qualification, no accelerators or multi-host, no physical power-loss or authentication guarantee. The previous 1.2.0 stable remains frozen.

[Full evidence: four native updates and peer trajectories](rc52-native-four-step.json) · [RC51 seed guide](release-2.0.0-rc.51.md).
