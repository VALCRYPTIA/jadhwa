# 2.0.0-rc.46 — optional native single-call four-row sealed research candidate

CPU x86-64 FP64, 262,144 independent parameters, four distinct rows per update, two actual consecutive updates (1,048,576 parameter-row products/update). All mathematical W and high G exact, zero error; full files and seals exactly match RC45 staged and independently rebuilt executable. Four bounded child processes, unchanged fuel and input/output bounds, native exclusive-create staged output. Four reject guards, 14 old compatibility cases plus the earlier RC44 native two-row route replayed exactly.

Observed native 24.726/23.747 s and independent 21.899/21.776 s; previous staged second update 19.283 s remains faster in observed runs, not interleaved A/B. Process-family PSS 524835/546603 KiB sampled. No general speed superiority. Same 4-row peer file-state comparison from RC45: PyTorch 1.911 s, JAX 2.125 s, different intermediate audit responsibilities and mathematical W error above 7e-18 on the fixture. Native Jadhwa W math zero.

[Native guide](rc46-native-shards-4.md) · [Raw qualification](rc46-native-shards-4.json) · [Prior peer comparison](rc45-peer-sealed-state-4.json).

RC45 staged four-row and RC44 native two-row profiles remain available, RC38 default and stable 1.2.0 frozen. 32-row diagnostic is not sealed capacity. No GPU/TPU/NPU, multi-host, directory atomicity, power-loss, or adversarial authentication qualification.
