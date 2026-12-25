# Jadhwa | جذوة

**A Burhan-native deep learning framework — integrated experimental candidate.**

[Arabic README](README.md) · [Release qualification](أدلة/alpha-release.md) · [MIT](LICENSE)

Jadhwa implements reverse-mode autodifferentiation, dense tensors, elementwise broadcasting, ReLU, dense networks, and minibatch/full-batch gradient accumulation in Burhan. General matrix arithmetic delegates to Masfufa; the optional native dense-training path uses the pinned Burhan numeric kernel. No Python, C or Rust implementation is part of the Jadhwa source. The PyTorch reference is external and used solely for measurement.

## Verified scope

- 120 checks across 15 test programs per target: native Linux x86-64 (public starter), Wasm/Node, i386, and RV32IMFD (historical pinned compiler).
- 73 gradient and weight values matched the small repeated-block reference for a synthetic 720-row full-batch update.
- A matched native Iris comparison gave 24/24 held-out classifications for both Jadhwa and PyTorch. Fused Jadhwa used about 20 MiB peak process RSS versus 206 MiB for PyTorch; warm update medians were 62.78 ms versus 0.694 ms. This is one fixed CPU workload, not general PyTorch parity.

## Optional post-alpha expansion

The [warm training kernel](أدلة/warm-step.md) is a fixed-network optimization; the [wide dense network engine](أدلة/wide-network.md) supports configurable dense stacks (1–6 layers), multiple linear outputs, compensated shard accumulation and SGD with momentum. Its admission limits are 4,096 parameters and 1,024 rows subject to a per-update work cap. Verified examples include a six-layer, 2,793-parameter update and a separate 1,024-row small-network test. These specialized paths do not expand the general tensor tape or establish PyTorch performance parity. See the reports for accuracy, exact scope, and measured limitations.

[Rise 7: exact training checkpoints](أدلة/rise7.md) adds restartable training across seven separate processes, 112 Iris updates, and an independently verified 4,096-parameter checkpoint.
[Cross-entropy classification and AdamW](أدلة/class-adam.md) add stable softmax, adaptive optimization, exact restart of both moments, and matched five-fold Wine validation.
[Warm-step acceleration](أدلة/step-speed.md) reduces the measured dense AdamW update while keeping gradients and checkpoint compatibility; PyTorch still leads on warm-step time.
[Ordered FP64 contraction](أدلة/ordered-fp64.md): experimental native Linux x86-64 path, 221.40→33.19 ms median over five matched rounds with identical AdamW checkpoint output; requires a separate reproducible Burhan seed.
[Native training kernel](أدلة/native-training.md): 108.77× cumulative matched speedup, experimental compiler patch required; portable path unchanged.
[Integrated guide](أدلة/integrated.md) unifies the general tensor engine, portable training and optional native training; [matched competitor comparison](أدلة/competitors.md) reports warm steps, cold jobs, RSS and parity.
[End-to-end native path](أدلة/complete-native.md): exact checkpoint encoding/decoding, batched evaluation and faster job completion; optional `تدريب_متكامل.برهان` requires the experimental [Burhan d79db70](https://github.com/LeaderX404/Burhan/tree/d79db70617998597af13b03a1e433b8248db7180) compiler.
[Contiguous raw warm kernel](أدلة/raw-warm.md): ordered four-column contraction, scoped workspace, and transactional AdamW, with exact state parity. Requires the experimental [Burhan 55f87cc](https://github.com/LeaderX404/Burhan/tree/55f87cc48da323af7b3e917e5c859a563156f0c0) compiler.
[Exact-zero selective path](أدلة/selective-zero.md): optional sparse row contraction and zero-state AdamW, preserving checkpoint bytes; uses [Burhan f99e94a](https://github.com/LeaderX404/Burhan/tree/f99e94ae9e8949a9f8a2513e00a4d2e5af244338).
[Fresh comparison against PyTorch, JAX and TensorFlow](أدلة/recomparison-2026-12-24.md): 75 independent runs, five participants and three workloads, including sparse training.
[Optional IEEE AVX2 backend, batched matmul and JSON integration](أدلة/ieee-batch.md). Requires the experimental [Burhan 9ff385b](https://github.com/LeaderX404/Burhan/tree/9ff385b5d46b9c5f34949a4485a446742b798504) compiler; the exact legacy path remains available.

## Getting started

[Clean public-dependency verification](أدلة/public-smoke.md): 287/287 assertions passed on Linux x86-64 for the expansion candidate, with only public dependencies.

Download and verify the [pinned Burhan Linux x86-64 starter](https://github.com/LeaderX404/Burhan/tree/231ffa78d6d3877f9cf6b2a3fa534a867ebcdb0f/release-preview/2026-12-23-public). Stage the [exact Masfufa source](https://github.com/LeaderX404/Burhan/blob/36253b9741a1215354538d0d96bec41f1654a8eb/حزم/مصفوفة/مصفوفة.burhan) at `اعتماديات/مصفوفة.برهان`; its Git blob is `3fcdb3bf9d8ca4c5db7305679f37c9ab05b76464`, identical to the pinned standalone library. Compile `اختبار.برهان` with Burhan and run the result; 15 success lines are expected. See the [full test inventory](أدلة/alpha-tests.tsv).

```text
استورد "موتر.برهان"
اجعل شريط = موتر_شريط()
اجعل س = موتر_مدخل(شريط، موتر_أنشئ([2، 1]، [2، 3]))
اجعل ص = موتر_مدخل(شريط، موتر_أنشئ([1، 2]، [4، 5]))
اجعل خرج = موتر_مجموع(شريط، موتر_ضرب_عنصري(شريط، س، ص))
اجعل مشتقات = موتر_رجوع(شريط، خرج)
اطبع_سطر مشتقات[س]
```

Expected gradient: `[[2، 1]، [9، 9]]`.

## Limits and contributions

The current tensor cap is 256 elements and six axes, with 128 tape nodes. No GPU, automatic device interchange, batched matmul or higher-order autodiff is supported. Longer training on 720 rows can exhaust the Burhan runtime's internal allocation arena; do not use this alpha as an unrestricted production training engine. See the qualification report for reproducible numbers and the exact scope of failures. All project code, tests and examples must remain in Burhan. The code is MIT-licensed; experimental datasets retain their documented licenses and attribution.

The [Raisin evaluation](أدلة/raisin-alpha.md) reached 759/900 (84.33%) across five stratified folds after eight updates; the matched nearest-centroid control tied it, and ridge reached 780/900. A 14-update attempt was blocked by the runtime arena.

### Shared numerical kernel
Batched multiplication and explicit gradients now import the pinned Masfufa numerical module; the previous Jadhwa import path remains compatible. [Dependency pin and verification](أدلة/masfufa-shared-kernel.md).

The pinned optional Masfufa modules now support independent contractions up to 256×256, two-axis broadcasting and compensated portable reductions. Wide mode requires experimental Burhan 24c4e2a. The shared integration passed 394 checks; the existing 4,096-parameter, 33-update checkpoint is byte-identical under the new compiler. Neural-network shape limits remain unchanged. [Dependency details](أدلة/masfufa-shared-kernel.md).

The optional 4×8 grid in experimental Burhan 74a2cef accelerated Masfufa's 256×256 contraction 5.13×. The matched Jadhwa 1,720-parameter workload improved warm-step median from 3.957ms to 3.617ms with byte-identical state, loss and predictions across all five rounds. [Results and limits](أدلة/masfufa-shared-kernel.md).

## Experimental resident FP64: warm results and 4× capacity
The [resident capability-check optimization](أدلة/gate-2026-12-24.md) wins 26/28 matched eager PyTorch rounds across the tested smaller workloads; this is not a general performance claim. The public portable starter does not include this experimental backend.

The [expanded resident engine](أدلة/expanded-resident-2026-12-24.md) increases admitted parameters from 4,096 to 16,384 and parameter-row work from 262,144 to 1,048,576, with paired exact checkpoint/restart and unchanged portable limits. For the new 16,382-parameter workload, warm-step medians are 1.486 ms Jadhwa, 1.188 ms PyTorch eager, 1.091 ms PyTorch fused. Peak process RSS is 72.76 versus about 266 MiB. The larger workload therefore exposes a training-speed gap rather than sustaining the smaller-workload wins. Requires [experimental Burhan 8c2e19d](https://github.com/LeaderX404/Burhan/tree/8c2e19d5e79fe3c852ef0ffa436af1ae13ff8d92).

## ×99 initiative: stage 1
The optional [stage 1 resident expansion](أدلة/x99-stage1.md) demonstrates 65,536 parameters in one model, 4,194,304 parameter-row products in one update, and 1,024 rows at 4,096 parameters. The compact v2 FP64 checkpoint restores the complete state byte-identically. The strict independent PyTorch two-step tolerance was not met on the very deep synthetic network; details and raw errors are reported. This is 4× of the previous experimental limits, not completion of the ×99 target.

## ×99 initiative: stage 2
The [wide resident stage](أدلة/x99-stage2.md) demonstrates 262,144 trained parameters (16× the original base), width 256, and byte-identical fresh-process segmented checkpoint restoration. An independent two-step FP64 comparison passes the 1e-10 threshold. The work and row axes remain at 4×; not a claim of completing ×99.

## ×99 initiative: stage 3
[Exact split full-batch accumulation](أدلة/x99-stage3.md) demonstrates 25,344 rows at 4,096 parameters and 103,809,024 parameter-row products in **one** AdamW update: 99× the original work and row axes. Two independent process partitions (25 and 33) produce identical W/M/V bits. The single-model parameter axis remains at 262,144 (16×).

## ×99 initiative: all three measured targets achieved
[Stage 4 compact raw resident training](أدلة/x99-stage4.md) demonstrates one 1,622,016-parameter model, two AdamW steps, and byte-identical replay from disk in reverse block order. Together with stage 3's 25,344-row, 103,809,024-work single-update workload, all three original ×99 targets were measured, in separate workloads (not simultaneous maxima). Independent FP64 comparison passed; no broad performance-superiority claim.
