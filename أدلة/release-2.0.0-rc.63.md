# 2.0.0-rc.63 — four actual consecutive 4,170,240 connected-parameter updates

Separate lower-learning-rate experiment, LR 0.0001, starting from the initial generation zero fixture. It does **not** resume RC61's rejected high-rate third step. 128 connected layers, two 64-layer sectors, 4,170,240 independently stored weights/biases, two distinct rows, 8,340,480 parameter-row products per step and 33,361,920 across four actual consecutive steps. RC62 remains the larger **single** update proof on 8,340,480 connected parameters.

Review-only separate seed SHA-256 c341a1080f5890b8e0f66ec2829682075e4c326186559341650845e3fad1d93e; independently rebuilt coordinator141c649ebcd9344088f41a5501e9bff89c89ab5424ed94261997144640428404. All four actual successor states were used as the next input. Five decoded raw banks (G-high/G-low/W/M/V) and full publication responses match exactly across both actual runs; each step has independently evaluated Decimal80/160 mathematical G/W (4,170,240 each) and conditional W/M/V (12,510,720), all bit-exact; zero absolute error and zero outside 7e-18.

| Actual update | Pre-update loss | Initial run seconds | Independent replay seconds |
|---|---:|---:|---:|
| 1 | 5.1908152304 | 281.827 | 281.472 |
| 2 | 5.1872198340 | 286.072 | 300.725 |
| 3 | 5.1844235301 | 277.321 | 284.788 |
| 4 | 5.1821251958 | 292.678 | 293.350 |
| Total | — | 1137.898 | 1160.336 |

Loss across these observations decreases 0.167%, not a convergence or task-quality claim. Separate run observations, not an A/B. Subsequent stage593 peer comparison on the same low-rate initial fixture is documented in [the four-step supplement](rc63-low-rate-peer-four.json); each engine follows its own actual trajectory, and timings have distinct audit contracts. RC62/RC61 peer results pertain to their distinct fixtures.

Actual forward-child diagnostic on the captured generation 3 low-rate state: 128 layers and validated bridge, largest absolute high activation 0.8799050, zero values outside original guard range; output headroom is diagnostic only, not causal proof or additional optimizer publication. High-rate rejection remains documented separately.

## Separate matched optimization and comparator correction

Native variance-only optional two-sector profile (not the review-only seed used for the lower-rate experiment), 4.17M first and resumed high-rate RC59/RC61 actual states: three interleaved pairs each; first median 301.432→288.684s (4.23% lower, 2/3 wins), resumed 303.063→274.859s (9.31% lower, all wins), all five raw bank hashes and publication response exact to previous qualified states. No general speed/default claim.

Merkle earlier physical audit speedup compared to a generic full JSON parser. With the optimized legacy reader used in RC62, metadata 0.0725→0.0963s and physical audit 0.8287→0.8743s (slower); smaller messages remain true but not production speed advantage. Native digest-catalog candidate full 524K median 43.619→43.803s also shows no material benefit. These negative results are preserved rather than promoted.

[Four-update evidence](rc63-low-rate-four-connected.json) · [Matched optimization and corrected audit evidence](rc63-matched-variance-and-audit-correction.json). Existing caps, stable 1.2.0, CPU x86-64-only qualification unchanged.
