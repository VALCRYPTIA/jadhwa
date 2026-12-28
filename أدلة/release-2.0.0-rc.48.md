# 2.0.0-rc.48 — optional native sealed eight-row research candidate

CPU FP64, 262,144 independent parameters × eight distinct rows = 2,097,152 parameter-row products/update. Two actual consecutive updates, W and high G true mathematical error zero (524,288 values each), all W/M/V conditioned on actual pair exact. Independent exact build and replay of files and seals, six rejection guards, 14 legacy cases and exact native RC47 four-row replay.

Four two-row shards, bounded process children (4), split request lines, original fuel and 4MiB input/output caps unchanged. Native observed 33.069/34.275 s; independently rebuilt 36.936/34.828 s, concurrent disjoint-core tests; staged second update 29.291 s. No speed improvement claim. Peer same eight-row cold file-state medians 2.037 s PyTorch, 2.341 s JAX with differing intermediate audit responsibilities; mathematical W maxima 5.256e-16 and 2.845e-16 vs zero for Jadhwa. Peers faster on current benchmark.

[Native operating guide](rc48-native-shards-8.md) · [Raw proof and comparison](rc48-native-shards-8.json).

Previous native/staged optional profiles, RC38 default and frozen stable 1.2.0 retained. No native above eight rows, GPU/TPU/NPU, multi-host or directory atomicity/power-loss/authentication qualification.
