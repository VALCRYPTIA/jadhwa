# 2.0.0-rc.64 — actual second consecutive connected update at 8,340,480 parameters

256 connected layers, four 64-layer sectors, 180-wide, two distinct rows. The second actual update starts from the verified RC62 first-generation W/M/V, not a synthetic replacement or logical repetition. 8,340,480 independently stored FP64 parameters; 16,680,960 parameter-row products per update, 33,361,920 across the two actual updates.

Stages 547 and 548, two independent actual executions: 568.080 and 592.771 seconds, respectively (separate execution observations, not an A/B). Five raw bank hashes (G-high/G-low/W/M/V) and the publication response match exactly. Fresh Decimal80/160 mathematical G/W each match 8,340,480 bit-for-bit, and conditional W/M/V match all 25,021,440 bit-for-bit; zero error outside 7×10⁻¹⁸. Fixture SHA-256 9c2b65307973ba33419ba66b9681718a397cf1eda8194c07b5274013ad099bb0. Response SHA-256 48d48bc32c6a746430b4fa71ee394586eb63347b66466cfadec18d2eb65ad422.

[Second-update evidence](rc64-four-sector-second.json). Only two updates qualified on this fixture; third update separate and pending; no cross-engine second-update W parity claim, no GPU/TPU/NPU, no cap change, no stable claim. Stable 1.2.0 unchanged.

## Separate optional performance and peer evidence

Contiguous variance file decoder: full 2,085,120 × two-row actual sealed update, median 181.429→119.810s, −33.96%, 3/3 matched wins, raw W/M/V/G and receipt exactly equal. Independent seed/probe and small training qualifications preserved; no default activation. [Decoder evidence](native-contiguous-variance-decode-medium.json).

RC63 low-rate 4.170M fixture, four actual steps each on own trajectory, shared original fixture and fresh mathematical reference. Jadhwa W and G bit-exact all four steps; PyTorch and JAX max W error 1.1102230246251565e−16 in each step, above strict gate. Jadhwa total cold 1137.898s (independent 1160.336s), PyTorch 30.070s, JAX 32.762s. Same host and four pinned cores per engine, different affinity lanes, flat lighter peer audit vs Jadhwa’s sealed sector outputs; these are not equal-contract throughput measurements. [Peer evidence](rc63-low-rate-peer-four.json).
