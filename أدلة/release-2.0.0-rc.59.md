# 2.0.0-rc.59 — actual 4,170,240 connected parameters, first sealed update

**Operational candidate; actual FP64 CPU training, not descriptor-only.** 128 connected layers, widths [180]×129; two file-backed sectors of 64 layers each, two distinct rows, **4,170,240 independently stored parameters**. 8,340,480 parameter-row products in this update. The parameter/depth axis advances; this is not the product or row record (the separate RC50 staged 262,144×32 fixture has 8,388,608 products). This is distinct from the historical independent 1B bank and not a trillion-parameter claim.

The existing optional segmented entry `واجهة_منسق_طبقات_هرمية.برهان` ran a complete actual first update from deterministic near-balanced weights (diagonal 0.875 plus small independent FP64 off-diagonal values, positive input/bias). Two sectors each produce 64 layers of five raw banks; after file review and sector publication the coordinator emits the root seal. Baseline executable 7b0cfde2300df6b028f314479f3c5e963f8dd13ed45a194e2b4fd559189a4bba; independently rebuilt RC57 fast version 383bc5cfb838a84f4fdbbb08f2cdf0062306a3999e9f3995345590f12a5706b3. The second version is the already qualified faster field-check source, not a new math implementation.

| Actual run | Cold sealed first update s | Mathematical G max abs | Mathematical W max abs | Conditional W/M/V max abs |
|---|---:|---:|---:|---:|
| Initial segmented | 424.659 | 0 | 0 | 0 |
| Independently rebuilt optimized segmented | 292.663 | 0 | 0 | 0 |

All 4,170,240 mathematical G and W values and 12,510,720 conditional W/M/V values **bit-identical** to two independently evaluated Decimal80/160 and conditional oracles per run, zero outside 7e-18. All five decoded raw bank SHA-256 digests and root/successor/publication response hash exactly match across the two actual runs. Response SHA-256 `0fe4aae24e786f3279b3f6cf372ef12f97d6e72f8a7f9208621c71bd1cadfe66`. Captured first-generation W/M/V state also exactly matches both raw digests. No claim of second actual sequential update yet. These are separate observed times, **not a matched A/B**. Prior RC57 matched small proof and RC58 optional native variance path are separate.

## Actual external peers on the same initial fixture

CPU0–3, 4,170,240 parameters, FP64, two actual rows and one actual first update. Both peers use their own native forward/backward/AdamW and flat file-state seal/readback; they omit Jadhwa's per-layer intermediate receipts, low G and segmented publication. Mathematical references from independently evaluated Decimal80/160 at the identical hashed initial fixture, not comparisons between different preceding states.

| Framework | Observed cold step s | Max mathematical W error | W values >7e-18 | Max mathematical G error |
|---|---:|---:|---:|---:|
| Jadhwa (optimized) | 292.663 | 0 | 0 | 0 |
| PyTorch | 7.215 | 2.5222879340702775e-15 | 407,243 | 4.996003610813204e-16 |
| JAX/Optax | 6.454 | 1.8513836297362474e-15 | 455,431 | 6.106226635438361e-16 |

Peers are substantially faster under lighter audit obligations yet exceed the strict mathematical gate. No equal-audit speed, general superiority, time-to-quality, or peer convergence claim. CPU x86-64 only, no accelerator, multihost or stable-production qualification. Existing source, resource bounds, fuel and all prior optional profiles unchanged. Frozen stable 1.2.0 unchanged.

[Machine-readable proof](rc59-segmented-wide-first.json) · [RC57 depth and field optimization](release-2.0.0-rc.57.md) · [RC58 optional native variance](release-2.0.0-rc.58.md).
