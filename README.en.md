# Jadhwa | جذوة

**First operational release 1.0.0 — a deep learning framework written entirely in Burhan.**

[Arabic](README.md) · [Release and verification guide](أدلة/release-1.0.0.md) · [MIT](LICENSE)

Jadhwa combines Masfufa numerical kernels, dense tensors, reverse-mode autodiff, dense training, AdamW and checkpoint/restart. Earlier interfaces remain available. Backend selection is explicit; numerical reduction contracts are not switched silently.

| Path | Entry point | Qualified scope |
|---|---|---|
| Portable | `جذوة_تشغيل.برهان` | Tensor ranks up to 6, 256 elements and 128 tape nodes; dense networks up to 4,096 parameters within the work limit |
| Native | `جذوة_أصلية.برهان` | Pinned Linux x86-64 Burhan build, resident FP64 training, ordered/batched contractions, checkpoint and large-model stages |
| Integration | `واجهة_دفعات.برهان` | Standalone local JSON process for batched matmul and explicit backward |

The portable path uses the public Burhan starter. The native path requires the pinned public source build described in the [release guide](أدلة/release-1.0.0.md); the upstream Burhan branch itself remains experimental and is not merged into Burhan main. This release is qualified only for the stated scope.

## Quick start

Stage the exact public Masfufa source and compile `اختبار_تشغيل.برهان` with the portable starter or `اختبار_تشغيل_أصلي.برهان` with the qualified native seed. See the [build and verification guide](أدلة/release-1.0.0.md) for exact pins and fingerprints. Jadhwa source, tests and examples are Burhan only; external competitor measurement is not part of the library.

```text
استورد "جذوة_تشغيل.برهان"
اجعل شريط = موتر_شريط()
اجعل س = موتر_مدخل(شريط، موتر_أنشئ([2، 1]، [2، 3]))
اجعل ص = موتر_مدخل(شريط، موتر_أنشئ([1، 2]، [4، 5]))
اجعل خرج = موتر_مجموع(شريط، موتر_ضرب_عنصري(شريط، س، ص))
اجعل مشتقات = موتر_رجوع(شريط، خرج)
اطبع_سطر مشتقات[س]
```

Expected gradient: `[[2، 1]، [9، 9]]`.

## Measured capacity

| Metric | Measured result |
|---|---:|
| Parameters in one model | 1,622,016 |
| Parameter-row products in one AdamW update | 103,809,024 |
| Rows at 4,096 parameters | 25,344 |

These are separate workloads, not simultaneous maxima. [Stage 3](أدلة/x99-stage3.md) and [stage 4](أدلة/x99-stage4.md) document exact restart and numerical parity. Largest-model maximum weight difference against PyTorch after two updates was 1.29e-14; bit identity against PyTorch and broad performance superiority are not claimed. [Measured speed](أدلة/gate-2026-12-24.md) and [competitor comparison](أدلة/recomparison-2026-12-24.md).

## Supported limits

This is a bounded operational release, not full PyTorch compatibility. GPU, qualified distributed training, and higher-order autodiff are not supported. Batched matmul and explicit backward are separate from the general tensor tape. Large workloads require the native path and local checkpoint files; integrity seals do not authenticate origin or guarantee power-loss durability. Older multi-target experiments do not qualify this release on those targets.

[Historical README](https://github.com/VALCRYPTIA/jadhwa/blob/acc228f05d4a65073d4bff0ee6afcd1037358e2a/README.en.md) · [Backend guide](أدلة/integrated.md) · [Evidence](أدلة) · [Dependency license](اعتماديات/مصفوفة-LICENSE.txt).

### Post-1.0.0 experimental unified execution engine
The [device contract and processor-neutral graph](أدلة/unified-device-engine.md) feature qualified CPU providers, explicit numerical profiles, fail-closed GPU/TPU/NPU requests, and actual native/batched lowering. The same graph source ran on Linux x86-64 and the Burhan Wasm interpreter; builds for i386, AArch64 and RV32IMFD are compile-only. No accelerator support or native-speed parity is claimed.

### Experimental accelerator lowering
The [GPU / TPU / NPU lowering guide](أدلة/accelerator-lowering.md) documents the actual Burhan-native SPIR-V/Vulkan, StableHLO and ONNX emitters from the same graph. Generated artifacts passed external validation and CPU reference checks. **Artifact export is validated; physical accelerator execution, training and performance are not.** The device execution registry remains fail-closed.

### Experimental graph differentiation
The [unified gradient and functional SGD guide](أدلة/unified-gradient.md) documents first-order VJP and functional weight-update graphs compiled from the same Burhan graph, with six explicit precision profiles across GPU/TPU/NPU formats. Numerical validation is CPU-only; physical accelerator execution and larger graph limits are not qualified.

### Experimental segmented graph
[Segmented graph and ordered contraction tiling](أدلة/segmented-unified-graph.md) extend the logical graph through independently validated pieces and bounded CPU tiling. Accelerator artifact replay was performed on CPU references only.

### Experimental billion parameter-row update
[Hierarchical accumulation](أدلة/hierarchical-batch.md) measured one FP64 AdamW update over 262,144 rows and 4,096 model parameters (1,073,741,824 parameter-row products), via a separate optional CPU IEEE path. No physical accelerator or throughput superiority claim.

### Experimental file-backed 4M-parameter layer
[Column-sharded model](أدلة/sharded-model.md) trained a single dense layer with 4,259,840 parameters in 1,024 blocks, including a second SGD step from the sealed first checkpoint. Independent FP64 CPU reference; no physical accelerator qualification.

### Experimental combined sharded flow
[Combined flow evidence](أدلة/combined-sharded-flow.md) measures a single SGD update of 4,259,840 parameters on 256 rows (1,090,519,040 parameter-row products), with maximum weight difference 6.94e-18 against independent PyTorch FP64. CPU-only; other axis maxima are independent workloads.

[Production flow and worker resume](أدلة/production-flow-resume.md) records a 9.8% multi-part group latency reduction with byte-identical output and explicit validated prefix resume.

[Production scale stage 2](أدلة/production-1024-flow.md) measures 4,259,840 parameters × 1,024 rows in one SGD update (4,362,076,160 parameter-row products; maximum weight difference 6.94e-18 against PyTorch FP64).

[Production scale stage 3](أدلة/production-repeat-1024.md) repeats the full 1,024-row update from the sealed model, audits resume byte-for-byte and measures all 512 worker processes.

[Production scale stage 4](أدلة/production-2048-flow.md) measures 4,259,840 parameters × 2,048 rows in one SGD update (8,724,152,320 parameter-row products), with two-stage strict publication and FP64 parity.

[Decisive 7e-18 FP64 gate](أدلة/decisive-fp64-round.md): one full update from a newly initialized 4,259,840-parameter model on 2,048 rows; zero difference against independent PyTorch FP64 and bit identity of every parameter. Controlled full-shape worker latency improved 1.39× against the previous implementation. This is a workload-specific experimental CPU result, not a general performance claim.

[Trillion logical parameter-row gate](أدلة/trillion-repeated-flow.md): update 1→2 from the sealed 4,259,840-parameter model, 262,144 logical rows (1,116,691,496,960 parameter-row products) through explicit 128× repetition of the 2,048-row base batch. An independent FP64 PyTorch reference physically expanded each tile; maximum weight difference 6.938893903907228e-18 passed the 7e-18 gate. This is repeated-batch representation, not a trillion executed Jadhwa products, distinct rows, or a general speed win.

**Accepted operating envelope for the current path:** [Capacity and qualification contract](أدلة/operating-envelope.md) — trillion logical parameter-row ceiling, strict FP64 gate, no automatic expansion.

[Operating-envelope efficiency](أدلة/operating-efficiency.md): the same trillion-logical batch, re-run from the identical sealed snapshot, reduced the full file-pipeline time from 902 to 246 seconds (3.67×) and peak per-worker RSS from 77,772 to 43,736 KiB (-43.76%). All 4,356 destination files were byte-identical and the expanded independent FP64 gate passed. No capacity extension or general performance claim.
