# 2.0.0-rc.50 — optional sealed layered and 32-row staged operational candidate

CPU x86-64 FP64, three independently qualified profiles, each with actual consecutive updates, mathematical high-G/W maximum error zero on the fixtures, and exact replay of files/seals:

- [524,288 independent connected parameters](rc50-layered-sealed-524k.md), 32 layers, two distinct rows, 1,048,576 parameter-row products/update. Staged forward/backward/review/publication; not a native single call. Four rejection guards per execution, four malformed targets rejected and two valid target cases.
- [262,144 parameters × 32 rows](rc50-sealed-shards-32.md), 16 two-row shards, 8,388,608 products/update. Staged contract/worker/publisher, two actual updates, six reject guards per run, independent reassembly. The native one-call envelope remains 16 rows (RC49).
- [Selective native reads, 4/8 rows](rc50-selective-shards.md): two updates each, six guards per build and 14 legacy cases. Four-row median 20.097→19.752 s in three interleaved pairs; application requested bytes 112→28 MiB, not physical disk reads. No eight-row matched speed claim.

[New cold file-state peer evidence](rc50-layer-file-peers.json): same FP64 initial input file fixtures and W/M/V/high-G reread with no per-layer intermediate receipts or residual low gradient. 524K median PyTorch 2.495 s/JAX 1.430 s, W mathematical error 6.2884e-16/1.2117e-15; 1M median 2.513/2.316 s, W errors 2.5674e-16/6.4011e-16. Peers are faster; differing audit obligations and concurrent disjoint-core activity preclude a same-contract speed claim.

1,048,576 connected parameters are still a mathematical diagnostic verified at one actual update, not yet a two-step sealed operational profile. The frozen stable 1.2.0 and previous optional/default profiles remain. No GPU/TPU/NPU, multi-host, physical power-loss, or authentication qualification. Inputs at generation four and beyond are not currently supported by the layered contract.
