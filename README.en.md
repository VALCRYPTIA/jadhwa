# Jadhwa | جذوة

**An Arabic deep learning framework written in Burhan — 1.1.0 stable release (CPU FP64)**

[العربية](README.md) · [Release and setup guide](أدلة/release-1.1.0.md) · [Operating envelope](أدلة/operating-envelope.md) · [MIT](LICENSE)

Jadhwa brings together dense tensors, reverse-mode differentiation, numerical kernels, training and checkpoint/restart, and provider-neutral operation graphs. This stable release qualifies CPU paths only; unqualified accelerator export remains on the experimental branch.

## Entry points

The pinned MIT Masfufa source is vendored here; no private repository or separate account is needed to resolve it. Use the pinned Burhan compiler described in the [setup guide](أدلة/release-1.1.0-rc.1.md).

| Entry point | Use |
|---|---|
| `جذوة_تشغيل.برهان` | Portable tensor, differentiation and training; existing API retained |
| `جذوة_أصلية.برهان` | Native Linux x86-64 CPU FP64 training and checkpoint/restart |
| `جذوة_رسم.برهان` / `جذوة_رسم_أصلية.برهان` | Lightweight graph execution and plan transport; training, differentiation, tiling and accumulation are separate opt-in modules |
| `جذوة_تدفق.برهان` | File-backed sharded layers and explicit repeated-batch flow library |
| `واجهة_دفعات.برهان` | JSON batch matmul and explicit backward integration |
| `واجهة_طبقة_ملفية.برهان` / `واجهة_تدفق_ملفي.برهان` | Ingest actual FP64 data, initialize, train, resume, audit and strictly publish |

```text
استورد "جذوة_رسم.برهان"
اجعل خطة = محرك_خطة([[2،3]،[3،2]]،[["ضرب"،0،1]]،2)
اجعل ر = محرك_نفذ(محرك_اختر("CPU"،"FP64-ordered"،باطل)،خطة،[[2،3،[1،2،3،4،5،6]]،[3،2،[7،8،9،10،11،12]]])
اطبع_سطر ر
```

Numerical output: [58,64,139,154]. Native IEEE/vector use is explicit; the portable and native graph providers are mutually exclusive imports.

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

[Full numerical verification](أدلة/trillion-repeated-flow.md) · [Measured speed and memory](أدلة/operating-efficiency.md). The trillion figure measures logical repeated-batch work, not distinct rows or a trillion materialized Jadhwa operations. The earlier physically expanded tiled PyTorch reference took 181.385 s. In the [newer comparison](أدلة/comparison-1.1.0.md), the mathematically equivalent compressed PyTorch baseline took 10.117 s including verification but without sealed publication. Neither has the same execution/publication contract as Jadhwa's 246 s file pipeline; neither is a matched speed ratio. No generalized superiority or qualified GPU/TPU/NPU training is claimed. The operating ceiling is unchanged.

[Previous release 1.0.0](أدلة/release-1.0.0.md) · [Changelog](CHANGELOG.md) · [Evidence](أدلة) · [Masfufa license](اعتماديات/مصفوفة-LICENSE.txt).

**Release gate:** 105 successful test programs and one expected overflow rejection; the public CLI repeated the full qualified update in 246 seconds with all 4,356 destination files byte-identical and the independent FP64 gate passed. [Qualification evidence](أدلة/release-1.1.0-rc.1-tests.json).

[1.1.0 competitor comparison](أدلة/comparison-1.1.0.md): five warm rounds on two workloads and three compressed full-shape runs per reference, including numerical parity and explicit performance limitations.

## Experimental packed bank (not the stable release ceiling)

This branch contains an independently verified 128-million-parameter FP64 bank of 128 linear experts, with every stored parameter updated. It is not a connected trillion-parameter model. The maximum weight discrepancy against the PyTorch reference is 6.938893903907228e-18; the two generations occupy 2.048 GB of raw payload in 256 binary files. [Experiment evidence](أدلة/packed-parameter-bank.md) · [Readiness and two-host qualification gate](أدلة/packed-bank-readiness.md). The qualified 1.1.0 operating envelope remains unchanged.

[Strict promotion gate](أدلة/packed-bank-strict-promotion.md): traverses the sealed tree and re-verifies each binary payload before publication; requires the new experimental compiler extension.

## Experimental billion-parameter qualification
[Whole-expert packed bank](أدلة/billion-packed-bank.md): **1,000,000,000 independent physical FP64 parameters updated, sealed and verified** (1,000 independent experts, one SGD update per expert). Maximum weight difference versus PyTorch: 6.9389e-18; post-update loss difference: zero. Single CPU host experimental qualification, not a connected model or stable release.
