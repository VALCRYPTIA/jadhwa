# 2.0.0-rc.44 — Native direct-file sealed paired training (research operational candidate)

CPU x86-64, FP64, 262,144 independent parameters, two distinct rows/update, two consecutive actual updates (524,288 parameter-row products/update). Optional native one-call path; RC38 default and frozen stable 1.2.0 are unchanged.

Build path: independently rebuilt source generator [direct children](../أدوات/ملف_أطفال_ملفيين_أكبر.برهان) and [coordinator](../واجهة_منسق_تدريب_زوج_ملفي_مباشر.برهان). The prior RC43 staged path remains available. The coordinator has bounded four-child parallelism and original fuel/input budget, exclusive creation of scratch/output files. No atomic directory durability or adversarial authentication claim.

Qualification: 524,288 mathematical W values exact; W/M/V/G files and all receipts/seals match RC43, independent rebuild results identical. Fourteen old-profile outputs identical; tamper and collision cases fail with zero stdout and preserve preexisting file. Original native 15.763 / 15.510 s; direct 13.241 / 13.053 s; independent 13.074 / 12.909 s. These are observed runs, not interleaved A/B; new native still slower than RC43 staged median 11.971 s. Family PSS 533049 / 526393 KiB, direct. Prior staged comparison PyTorch 2.337 s, JAX 2.118 s, differing intermediate audit contracts. Peer mathematical W errors 2.696e-15 / 2.333e-15 exceed 7e-18; Jadhwa's zero is fixture-specific. No general speed superiority.

Four-row exploratory probe failed the original fuel limit and is not qualified. No GPU/TPU/NPU or multi-host qualification. [Evidence](rc44-native-file-direct.md) · [Raw evidence](rc44-native-file-direct.json).
