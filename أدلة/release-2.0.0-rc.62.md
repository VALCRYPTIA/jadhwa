# 2.0.0-rc.62 — actual 8,340,480 connected parameters in four sectors

RC60's four-sector architecture now has a physical wide first-update qualification, not just descriptor or narrow depth coverage. Four consecutive 64-layer sectors, widths [180]×257, 256 connected layers, 8,340,480 independently stored FP64 weights and biases, two distinct rows, 16,680,960 parameter-row products in one actual update. No padding, repetition or confusion with independent parameter count. Seed and code unchanged; local CPU x86-64 only. Both independently rebuilt four-sector executables have SHA-256 c66238e4b695059fdc1f44910fbbb4d5c0560aa73ba648598f19d6df2cbe1cae.

The actual output headers, decoded G-high/G-low/W/M/V banks, and full publication response matched between two runs. Each run independently evaluated mathematical Decimal80/160 for G and W (8,340,480 values each), and conditional W/M/V (25,021,440 values); every value bit-exact, zero above 7e-18. Response SHA-256 e589afe47d430952cadfbe2092844add8601d5809d7d5a8b79a26b7739d2651b. The actual first W/M/V state was captured for a separate consecutive-update trial.

| Path | Observed seconds | max absolute W difference vs mathematical reference | W values above 7e-18 |
|---|---:|---:|---:|
| Jadhwa first | 612.047 | 0 | 0 |
| Jadhwa independent replay | 602.267 | 0 | 0 |
| PyTorch 2.9.1+cpu | 9.724 | 1.5959456e-16 | 353,512 |
| JAX 0.12.2 / Optax 0.2.9 | 12.455 | 1.1969592e-16 | 414,119 |

All use the same initial deterministic fixture and CPU affinity 4–7. Competitors perform a flat physical file audit without the segmented low-gradient/per-layer receipts; comparisons are not identical end-to-end contracts. No speed superiority or matched optimization claim. Peer mathematical G maximums are 4.71845e-16 and 5.55112e-16 with 181 and 222 above gate, respectively. No second-update, trillion, accelerators, distributed, or stable-release claim. RC61's smaller two-step qualification remains intact; its third high-rate rejection and own-state peer evidence are separately documented. Optional review/variance paths remain separate experiments without new defaults.

[Raw evidence](rc62-four-sector-wide-first.json).
