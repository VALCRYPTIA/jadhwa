# 2.0.0-rc.51 — Native sealed connected million-parameter operational candidate

CPU x86-64 FP64; optional **separate seed**, not a replacement for RC50's earlier profiles. Actual 64 connected layers, [64] followed by 64×128, exactly 1,048,576 independent parameters and two distinct rows, 2,097,152 parameter-row products per update. Two consecutive updates; both independent native builds reproduced every staged G-high/G-low/W/M/V file, receipt and seal exactly. Mathematical G/W maximum error was zero in the independently checked staged oracle, inherited by exact replay. No general accuracy guarantee beyond these fixtures.

| Native parameters | Run 1 step 1 / 2 (s) | Independent run step 1 / 2 (s) |
|---:|---:|---:|
| 62 | 0.762 / 1.085 | 0.872 / 0.864 |
| 524,288 | 39.307 / 38.992 | 41.481 / 43.369 |
| 1,048,576 | 104.553 / 100.303 | 95.632 / 104.910 |

The native coordinator self-executes fixed child modes for forward, backward/update, review and publication (15–18), exclusive bounded file part opcode 1167. Review is bounded to at most four workers. Each of six executions tested corrupt input digest and late output collision; both rejected with zero stdout, no final seal. Partial output directories may remain; no atomic directory rollback, power-loss or author authentication claim.

Build this optional profile from the pinned RC50 layered seed chain, applying `أدوات/ملف_منسق_طبقات_ملفي.برهان` to the runtime and compiler after the layered primitive generator and before the prior compiler compression chain (final `ملف_ضغط_بذرة_طبقة.برهان`). Compile `واجهة_منسق_طبقات_أصلية.برهان` with the resulting seed. Independently reconstructed runtime/hex/compiler/seed/executable digests are recorded in the JSON. Compressed compiler 520989 characters, below 524288. Invocation contract: `coordinate-layered-file inputdir outdir offset` (initial offset 0, subsequent sealed output offset 2). The combined seed with earlier native shard modes exceeded the unchanged runtime buffer; rejected, not published. Preserve RC50 profiles and stable 1.2.0 separately; no cap increases, fuel resets, GPU, TPU, NPU, multi-host qualification, or beyond-two-step claim.

Peer file-state medians already measured on the same million-parameter fixture: PyTorch 2.513s / JAX 2.316s; mathematical W error 2.5674e-16 / 6.4011e-16 (both exceed 7e-18). Native timings above are observations, not matched A/B speed results. Peers omit per-layer receipts and low-G; they are substantially faster under their contract, not an equal-contract speed comparison. No independent parameter claim beyond the connected million, distinct from historical 1B independent bank.

[Native evidence](rc51-native-million.json) · [Staged mathematical evidence](rc51-million-sealed.json) · [Prior peer evidence](rc50-layer-file-peers.json).
