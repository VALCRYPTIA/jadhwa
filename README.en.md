# Jadhwa | جذوة

**Arabic-native deep learning in Burhan**: tensors, reverse-mode differentiation, computation graphs, FP64 training and sealed checkpoints. Library sources, tests and examples are Burhan; the MIT Masfufa dependency is vendored. *إطار تعلم عميق عربي ببرهان، بتأهيل عددي وتشغيلي صريح.*

[العربية](README.md) · [Evidence and benchmarks](أدلة/) · [Release history](توثيق/RELEASE_HISTORY.en.md) · [MIT](LICENSE)

## Release status

| Version | Status | Qualified scope |
|---|---|---|
| **[2.0.0-rc.68](أدلة/release-2.0.0-rc.68.md)** | Operational candidate on `main` | Eight sectors, 16,680,960 independent connected parameters, 512 layers, two rows, four actual consecutive updates in two independent builds. Max W error 5.049×10⁻²⁹; last three exact. |
| **[1.2.0](أدلة/release-1.2.0.md)** | [Frozen stable](https://github.com/VALCRYPTIA/jadhwa/tree/release/1.2.0-stable) | One billion physical independent FP64 parameters across 1,000 independent experts, not a connected billion-parameter model. |

RC68: 33,361,920 parameter-row products per step, 133,447,680 over four; neither is an independent parameter count. Strict gate 7×10⁻¹⁸, Linux x86-64 CPU only. [NumPy comparison](أدلة/release-2.0.0-rc.68.md) has a lighter audit contract; no general speed superiority. [Frozen RC67](أدلة/release-2.0.0-rc.67.md) · [RC66 with PyTorch/JAX comparison](أدلة/release-2.0.0-rc.66.md).

[Shareable native evidence gallery](docs/community/index.html) · [Public URL after Pages deployment](https://valcryptia.github.io/jadhwa/community/) · [Reproduction and badge](docs/community/README.md). Recorded native results, not a live engine.

## Start in 30 seconds

Download the [pinned portable Burhan compiler archive (Linux x86-64)](https://github.com/LeaderX404/Burhan/blob/231ffa78d6d3877f9cf6b2a3fa534a867ebcdb0f/release-preview/2026-12-23-public/Burhan-Linux-x86_64.tar.gz) from its GitHub file page, verify [SHA256SUMS](https://github.com/LeaderX404/Burhan/blob/231ffa78d6d3877f9cf6b2a3fa534a867ebcdb0f/release-preview/2026-12-23-public/SHA256SUMS), and extract it. The compiler is `Burhan-Linux-x86_64/burhan`; this archive was tested with the example below in a clean directory. See the [portable runtime contract](أدلة/release-1.1.0-rc.1.md).

Complete [portable graph example](أمثلة/رسم_محمول.برهان):

```burhan
استورد "جذوة_رسم.برهان"

اجعل خطة = محرك_خطة([[2،3]،[3،2]]،[["ضرب"،0،1]]،2)
اجعل مزود = محرك_اختر("CPU"،"FP64-ordered"،باطل)

اجعل أ = [2،3،[1،2،3،4،5،6]]
اجعل ب = [3،2،[7،8،9،10،11،12]]

اجعل ر = محرك_نفذ(مزود،خطة،[أ،ب])

اطبع_سطر ر
```

From the repository root, set `BURHAN` to the absolute path of the pinned portable compiler, then stage and run in an isolated directory:

```bash
work=$(mktemp -d)
cp ./*.برهان "$work/"
cp أمثلة/رسم_محمول.برهان "$work/"
cp -R اعتماديات "$work/"
(
  cd "$work" || exit 1
  "$BURHAN" رسم_محمول.برهان -o رسم || exit 1
  ./رسم
)
```

Numerical result: `[58,64,139,154]`. The portable and native graph entry points must not be imported together.

## Which entry point should I choose?

| Goal | Entry point | Guide |
|---|---|---|
| First small network, tensors and autodiff | [Portable runtime](جذوة_تشغيل.برهان) | [Portable compiler](أدلة/release-1.1.0-rc.1.md) |
| Portable or native operation graph | [Portable graph](جذوة_رسم.برهان) / [Native graph](جذوة_رسم_أصلية.برهان) | [Previous paths](توثيق/RELEASE_HISTORY.en.md) |
| Native FP64 training | [Native runtime](جذوة_أصلية.برهان) | [Stable contract](أدلة/release-1.2.0.md) |
| Deep connected four-sector network | [Four-sector coordinator](منسق_رباعي.برهان) | [RC66](أدلة/release-2.0.0-rc.66.md), [Combined seed](توثيق/جمع-فك-التباين-والبصمة.md) |
| One or four sealed training steps with 64 rows | [Raw-zero audit interface](واجهة_تدريب_صفر_خام.برهان) | [RC23 contract](أدلة/single-zero-audit-training.md) |
| Streaming inference | [Session service](واجهة_خدمة_جلسة_متدفقة.برهان) | [Historical guide](توثيق/RELEASE_HISTORY.en.md) |
| Independent expert bank | [Binary bank](واجهة_بنك_ثنائي.برهان) | [1.2.0 contract](أدلة/release-1.2.0.md) |
| Estimate FP64 payload before allocating resources (planning only) | [Resource preflight](خطة_موارد.برهان) | [Resource contract](توثيق/خطة-موارد-FP64.md) |
| Balance four connected sectors before execution (planning only) | [Four-sector planner](خطة_قطاعات.برهان) | [Shape contract](توثيق/خطة-قطاعات-رباعية.md) |
| Assemble a request from trusted W/M/V banks (read-only) | [Request assembler](واجهة_طلب_رباعي.برهان) | [Native assembly contract](توثيق/تجميع-طلب-رباعي.md) |
| Assemble large requests with bounded read workers (optional; measured at 8.34M) | [Chunked request assembler](واجهة_طلب_رباعي_مجزأ.برهان) | [Contract and evidence](توثيق/تجميع-طلب-رباعي-مجزأ.md) |
| Allocation-free initial assembly (optional) | [Initial validation interface](واجهة_طلب_رباعي_فحص_مباشر.برهان) | [Qualification and metrics](توثيق/تجميع-أولي-بلا-تخصيص.md) |
| One-command isolated initial sealed step (optional) | [Isolated interface](واجهة_خطوة_رباعية_معزولة.برهان) | [Contract and matched evidence](توثيق/خطوة-أولية-معزولة.md) |
| Generate new deterministic W/M/V banks (optional) | [Native initializer](واجهة_تهيئة_بنوك_رباعية.برهان) | [Initialization contract](توثيق/تهيئة-بنوك-رباعية-أصلية.md) |
| Resume directly from sealed publication without copying (optional) | [Resume interface](واجهة_استئناف_رباعي.برهان) | [Qualification and contract](توثيق/استئناف-رباعي-مباشر.md) |
| Allocation-free direct resume validation (optional) | [Direct validation interface](واجهة_استئناف_فحص_مباشر.برهان) | [Qualification and matched metrics](توثيق/استئناف-بلا-تخصيص.md) |
| One-command isolated sealed resume (optional) | [Isolated resume](واجهة_استئناف_رباعية_معزولة.برهان) | [Contract and matched evidence](توثيق/استئناف-معزول.md) |
| Eight connected sectors (experimental; 512 layers and 16,680,960 independent parameters; four consecutive qualified steps per build) | [Separate sources](مسارات/ثمانية_قطاعات/مصادر/) · [Complete receipt](مسارات/ثمانية_قطاعات/مراجعة_معزولة/) | [Contract and evidence](توثيق/ثمانية-قطاعات.md) |

## Documentation and benchmarks

- [RC23–67 release history and earlier operating paths](توثيق/RELEASE_HISTORY.en.md) · [CHANGELOG](CHANGELOG.md).
- [RC68 evidence](أدلة/release-2.0.0-rc.68.md) · [RC67 evidence](أدلة/release-2.0.0-rc.67.md) · [RC66 raw evidence](أدلة/rc66-four-sector-low-rate-four.json) · [Peer comparison](توثيق/مقارنة-أربع-خطوات-رباعية.md) · [Coordinator phase profile](توثيق/قياس-مراحل-رباعية.md) · [Optional parallel publication and limits](توثيق/نشر-رباعي-متواز.md).
- [Physical billion proof](أدلة/billion-packed-bank.md) · [Logical repeated work](أدلة/operating-envelope.md) (not a trillion physical parameters).
- [Tests](اختبارات/README.md) · [Benchmarks](قياسات/README.md) · [Documentation](توثيق/) · [Evidence](أدلة/) · [Dependencies](اعتماديات/).

The root houses public interfaces and their compatible imported library modules, including the actual `تدريب_مقيم_99` components. Standalone test, verification and benchmark programs are separated. [MIT license](LICENSE).
