# 2.0.0-rc.56 — Four actual wide connected updates

RC56 qualifies the **unchanged RC55 optional wide executable**: 2,085,120 independent connected parameters, 64 layers [180]×65, two distinct rows, 4,170,240 parameter-row products per actual update, 16,680,960 across four updates. Four sequential actual sealed updates from generation zero and a second independently built replay: state, gradient, raw W/M/V, high/low gradient, and response hashes identical across both runs. Four zero-stdout rejection guards in total.

| Run | Step 1 s | Step 2 s | Step 3 s | Step 4 s | Total s |
|---|---:|---:|---:|---:|---:|
| Initial | 155.354 | 158.609 | 140.935 | 158.021 | 612.920 |
| Independent | 151.776 | 158.001 | 146.929 | 151.712 | 608.418 |

All mathematical W values (2,085,120 per update) and conditional W/M/V (6,255,360 per update) bit-exact to the independent Decimal80/160 and conditional oracle on all eight actual updates. High mathematical G exact in steps 1–3; at step 4, max absolute 1.5146129380243427e-27, 2,076,252/2,085,120 bit-exact, zero errors above 7e-18. Both runs have identical raw G high/low. No formula, precision, fuel or source changes from RC55.

## Four actual external peer updates

Same initial model, each peer's own preceding state checked against its mathematical oracle; read/write sealed cold W/M/V and high G, but no low G or per-layer intermediate receipts. Different audit obligations; not direct trajectory parity or a like-for-like speed comparison.

| Framework | Four cold updates s | Worst mathematical W error across steps | Step 4 W >7e-18 |
|---|---:|---:|---:|
| Jadhwa | 612.920 | 0 | 0 |
| PyTorch | 20.370 | 1.4016565685892601e-15 | 137,567 |
| JAX | 15.976 | 1.0755285551056204e-15 | 137,053 |

PyTorch/JAX are much faster under their different audit scope but fail the strict mathematical W gate. Jadhwa's prior three matched first-update wide pairs versus RC54: 179.683→153.711s median (14.45% lower), exact state. No broad speed, time-to-quality or universal superiority claim. CPU x86-64 only; no accelerator, multi-host, or production-stable qualification.

Separate [segment root](segmented-root-contract.md) and [bidirectional boundary](segmented-boundary-proof.md) research passed descriptor and 24 small actual updates; 4,170,240 described parameter positions are **not** a trained 4.17M model. Frozen stable 1.2.0 unchanged.

[Machine-readable evidence](rc56-four-wide.json) · [RC55](release-2.0.0-rc.55.md).
