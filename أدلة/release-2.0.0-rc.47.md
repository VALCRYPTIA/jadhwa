# 2.0.0-rc.47 — direct-part sealed training research candidate

CPU x86-64 FP64, 262,144 independent parameters. Native single-call 4-row optimization, and staged 8-row qualification. Both profiles complete two consecutive physical updates with independent exact replay, zero mathematical W and high G errors, and exact files/seals. Four-row native 1,048,576 parameter-row products/update; eight-row staged 2,097,152. These are not independent parameter counts.

Native direct-part removes 20 MiB hex transport of worker payloads to the parent. Exclusive 80 worker part files, bounded parallel bank publishers, checked receipts, part validation and reread. Three interleaved matched cold pairs: RC46 native 22.673 s vs direct 19.930 s median (12.10% lower time, 3/3 wins), family PSS 553223→546735 KiB median. Six reject guards; 14 legacy cases and exact RC46/RC44 native replay. Independent direct runs 19.387/19.282 s. Staged 8-row second complete step 29.291 s; first with six guards 46.145 s. Peer 4-row file-state medians PyTorch 1.911 s and JAX 2.125 s with different intermediate audit obligations; no general speed superiority. Peer 8-row comparison pending.

[Native direct guide](rc47-native-direct-shards-4.md) · [Native A/B and qualification](rc47-native-direct-shards-4.json) · [Staged eight-row guide](rc47-sealed-shards-8.md) · [Eight-row raw proof](rc47-sealed-shards-8.json).

Native 8 rows not yet qualified in this release. RC46/45/44 previous optional profiles, RC38 default and frozen stable 1.2.0 preserved. Original fuel/child/input bounds; no GPU/TPU/NPU, multi-host, atomic directory commit, power-loss durability, or attacker authentication claim.
