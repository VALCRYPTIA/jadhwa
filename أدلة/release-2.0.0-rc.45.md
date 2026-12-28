# 2.0.0-rc.45 — staged file-sealed four-row training (research operational candidate)

CPU x86-64, FP64, 262,144 independent parameters, 4 distinct rows/update, two consecutive actual updates. 1,048,576 parameter-row products per update. Zero mathematical W and high G error (524,288 values each across both updates); all 1,572,864 W/M/V conditioned on the actual paired G match independently. Exact independent build and full replay, compact state passed directly into the next step. Six rejection guards and four contract guards. Optional staged profile, RC44 native two-row path, RC38 default, frozen 1.2.0 stable preserved.

Worker phase 19.189/19.028 → 5.846/5.619 s; second complete step 32.746 → 19.283 s, observed not interleaved A/B. Peer cold read/verify sealed file-state, actual update, checked output W/M/V state-file medians PyTorch 1.911 s and JAX 2.125 s (3 repetitions each); different intermediate gradient receipt duties and no rotated matched Jadhwa timing on this comparison. Mathematical W maximum errors 1.886e-15 / 1.931e-15 vs zero for Jadhwa on the fixture; peers faster, no broad speed conclusion. Diagnostics up to 32 rows have independent exact math, but sealed training capacity only four rows.

[Operational guide](rc45-sealed-shards-4.md) · [Raw qualification](rc45-sealed-shards-4.json) · [Peer file-state comparison](rc45-peer-sealed-state-4.json) · [32-row diagnostic](rc45-hierarchical-32.md).

Not a general stable release, not a one-native-call four-row path yet. No GPU/TPU/NPU/multi-host or directory atomicity/power-loss/authentication qualification.
