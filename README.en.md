# Jadhwa | جذوة

**An Arabic deep learning framework written in Burhan — 2.0.0-rc.7 operational candidate (local parallel CPU FP64)**

[العربية](README.md) · [Operational candidate guide](أدلة/release-2.0.0-rc.7.md) · [Operating envelope](أدلة/operating-envelope.md) · [MIT](LICENSE)

Jadhwa brings together dense tensors, reverse-mode differentiation, numerical kernels, training and checkpoint/restart, and provider-neutral operation graphs. The 1.2.0 stable release on main qualifies CPU paths only and adds an optional local packed parameter bank. Unqualified accelerator export and network transport remain experimental.

## 2.0.0-rc.7 operational candidate

Local x86-64 CPU FP64 operational candidate, not a full stable release. Byte-identical seed rebuild, sixteen regression tests and four direct tests matching RC6. A connected model with 1,622,016 parameters ×64 distinct real rows executes 103,809,024 parameter-row products in one real AdamW update, using four local workers, ordered block reduction and packed row maps. Outputs are bit-identical to RC6. [Qualification and rebuild](أدلة/release-2.0.0-rc.7.md) · [Peer comparison](أدلة/raw-accumulation-interface.md). Natural weight agreement at 7e-18 and physical accelerators remain unqualified; stable main remains 1.2.0.

## Which entry point should I choose?

- **Local parallel training, one packed map per row:** [fast packed map interface](واجهة_خرائط_محزومة_سريعة.برهان), within the RC7 contract.

- **Ordered sealed accumulated training:** [accumulation interface](واجهة_تدريب_خام_تراكمي.برهان), within the RC6 contract.

- **Atomic session receipt and recovery:** [receipt interface](واجهة_إيصال_جلسة_ذري.برهان).
- **Training up to 1,024 rows:** [V2 normalization](واجهة_تهيئة_بيانات_متسعة.برهان) and [AdamW interface](واجهة_تصنيف_آدم.برهان) using dataset-1024.
- **Staged connected raw training:** [sealed interface](واجهة_تدريب_خام_مرحلي.برهان) under its stated contract.

- **Sealed file-backed inference and multi-request sessions:** [streaming session service](واجهة_خدمة_جلسة_متدفقة.برهان) and [strict client](واجهة_عميل_جلسة_متدفقة.برهان); follow the [fixture and operating guide](أدلة/release-2.0.0-rc.7.md).
- **Small resident classifier (up to 16,384 parameters):** [duplex service](واجهة_خدمة_تصنيف_ثنائي.برهان) and [session client](واجهة_جلسة_عميل.برهان).
- **First neural network or learning experiment:** [portable runtime](جذوة_تشغيل.برهان).
- **Native FP64 training and checkpoint/restart on Linux x86-64:** [native runtime](جذوة_أصلية.برهان).
- **Operation graphs or plan transport:** pick either portable or native graph runtime, not both.
- **Larger file-backed data:** pick the flow and file interfaces.
- **Physically stored independent experts:** use the packed bank within its separate qualification envelope.

## Getting started

The unified bank entry point requires the pinned native Burhan build described in the [2.0.0 qualification report](أدلة/release-2.0.0-rc.1.md); other Burhan binaries must not be assumed to include those optimizations.

The pinned MIT Masfufa source is vendored here; no private repository or separate account is needed to resolve it. Use the separately pinned Burhan compilers in the [1.2.0 setup guide](أدلة/release-1.2.0.md). Existing 1.1.0 paths retain their compiler pins; the bank uses a specific native extension. [Running tests](اختبارات/README.md) · [Ecosystem review](أدلة/ecosystem-2026-12-26.md).

| Entry point | Use |
| :--- | :--- |
| [`جذوة_تشغيل.برهان`](جذوة_تشغيل.برهان) | Portable tensor, autodiff and training |
| [`جذوة_أصلية.برهان`](جذوة_أصلية.برهان) | Native Linux x86-64 FP64 training and checkpoints |
| [`جذوة_رسم.برهان`](جذوة_رسم.برهان) | Portable graph runtime |
| [`جذوة_رسم_أصلية.برهان`](جذوة_رسم_أصلية.برهان) | Native FP64 graph runtime |
| [`جذوة_تدفق.برهان`](جذوة_تدفق.برهان) | Sharded layers and file-backed flow |
| [`واجهة_دفعات.برهان`](واجهة_دفعات.برهان) | JSON batch matmul and explicit backward |
| [`واجهة_طبقة_ملفية.برهان`](واجهة_طبقة_ملفية.برهان) | Real FP64 ingest, initialize, train and checkpoint |
| [`واجهة_تدفق_ملفي.برهان`](واجهة_تدفق_ملفي.برهان) | Flow, resume, audit and strict publication |
| [`واجهة_بنك_ثنائي.برهان`](واجهة_بنك_ثنائي.برهان) | Independent expert bank, one-row SGD, strict sealing |
| [`واجهة_بنك_موحدة.برهان`](واجهة_بنك_موحدة.برهان) | Resident worker, shared strict publisher and bounded node-range candidate |

### Portable graph example

```burhan
استورد "جذوة_رسم.برهان"

اجعل خطة = محرك_خطة([[2،3]،[3،2]]،[["ضرب"،0،1]]،2)
اجعل مزود = محرك_اختر("CPU"،"FP64-ordered"،باطل)
اجعل أ = [2،3،[1،2،3،4،5،6]]
اجعل ب = [3،2،[7،8،9،10،11،12]]
اجعل ر = محرك_نفذ(مزود،خطة،[أ،ب])

اطبع_سطر ر
```

Numerical output: [58,64,139,154]. Native IEEE/vector use is explicit; the portable and native graph providers are mutually exclusive imports.

## Repository layout

- Root: public entry points and compatible library module imports.
- [اختبارات/](اختبارات): Burhan tests and their helpers.
- [اعتماديات/](اعتماديات): pinned Masfufa dependency and license.
- [أدلة/](أدلة): qualification evidence, measurements and operational contracts.

## Qualified operating envelope and performance

| Measure | Result |
|---|---:|
| Parameters in one sharded layer | 4,259,840 |
| Physical base rows | 2,048 |
| Explicit repetition of the same batch | 128× |
| Logical expanded rows | 262,144 |
| Logical parameter-row products per SGD update | 1,116,691,496,960 |
| Maximum absolute weight discrepancy against PyTorch FP64 | 6.938893903907228e-18 |
| Prior → optimized file pipeline, same sealed model and data | 902 → 246 s |
| Prior → optimized peak RSS per worker | 77,772 → 43,736 KiB |

[Full numerical verification](أدلة/trillion-repeated-flow.md) · [Measured speed and memory](أدلة/operating-efficiency.md). The trillion figure measures logical repeated-batch work, not distinct rows or a trillion materialized Jadhwa operations. The earlier physically expanded tiled PyTorch reference took 181.385 s. In the [newer comparison](أدلة/comparison-1.1.0.md), the mathematically equivalent compressed PyTorch baseline took 10.117 s including verification but without sealed publication. Neither has the same execution/publication contract as Jadhwa's 246 s file pipeline; neither is a matched speed ratio. No generalized superiority or qualified GPU/TPU/NPU training is claimed. The previous layer/flow ceiling is unchanged; the local packed bank has a separate qualification envelope.

[Previous release 1.0.0](أدلة/release-1.0.0.md) · [Changelog](CHANGELOG.md) · [Evidence](أدلة) · [Masfufa license](اعتماديات/مصفوفة-LICENSE.txt).

**Historical 1.1.0 release gate:** 105 successful test programs and one expected overflow rejection; the public CLI repeated the full qualified update in 246 seconds with all 4,356 destination files byte-identical and the independent FP64 gate passed. [Qualification evidence](أدلة/release-1.1.0-rc.1-tests.json).

[1.1.0 competitor comparison](أدلة/comparison-1.1.0.md): five warm rounds on two workloads and three compressed full-shape runs per reference, including numerical parity and explicit performance limitations.

## Local physical billion-parameter bank (1.2.0)

[Setup and release scope](أدلة/release-1.2.0.md) · [Physical billion evidence](أدلة/billion-packed-bank.md). **1,000,000,000 independent physical FP64 parameters** were updated, sealed and independently verified in one experiment across 1,000 linear experts, one SGD step on one synthetic row per expert. Maximum weight discrepancy against PyTorch: 6.938893903907228e-18; post-update loss difference: zero; 998,714,197 bit-identical values. Two generations occupy 16 GB raw across 2,000 physical payload files.

The trillion-address space is not materialized storage. Bank plans are capped at 1,000 experts and four distinct real local storage roots per generation, on one CPU host with exclusive file ownership during execution. This envelope is not a connected billion-parameter model, is separate from the earlier connected-layer bound, and does not qualify accelerator training, distributed publishing or power-loss durability. Historical 64M, 128M and loopback research evidence remains available; the network transport is not shipped in this release.
