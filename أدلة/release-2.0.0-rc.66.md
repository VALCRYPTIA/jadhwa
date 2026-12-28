# 2.0.0-rc.66 — four actual consecutive connected updates at 8,340,480 parameters

Independent FP64 parameters: 8,340,480. Distinct rows per update: two. Parameter-row products per actual update: 16,680,960; over four updates: 66,723,840 (not independent parameter count). 256 connected layers, four sectors of 64 layers, width180. Separate generation-zero fixture with learning rate 0.0001, not a continuation of the rejected fourth high-rate RC65 attempt.

Stages 615/616: four consecutive actual updates in each independently rebuilt combined profile, taking the preceding step's actual W/M/V, never replacing state with the oracle. Combined executable SHA-256 4bce63f32f8dd02615d6a448eb36abc4317e0ae81188f287c5f1c5773343e3c1. Each step on each build matched fresh Decimal80/160 mathematical G/W (8,340,480 cells each) and conditional W/M/V (25,021,440 cells) bit-for-bit, zero outside 7e-18. All five actual bank SHA-256 values and publication responses match across builds; final response fc1d2c20e280581df8c3b669b2d5cc238e9af660a33dd3d1a8ebe7993f10f83d. Fixture ad19f94fc1131a863238bfa54207c340659c47968e6676ef287d396d376dc71e.

| Step | Pre-update loss | Primary seconds | Independent seconds |
|---|---:|---:|---:|
| 1 | 5.192856907076667 | 266.186 | 245.841 |
| 2 | 5.189256648060858 | 260.457 | 254.035 |
| 3 | 5.186454651015248 | 263.834 | 256.428 |
| 4 | 5.184149953365416 | 255.314 | 262.326 |
| Total | — | 1045.791 | 1018.630 |

Separate observations, not a matched benchmark. Loss shown before each actual update. [Raw evidence](rc66-four-sector-low-rate-four.json).

## Qualification and limits

The same optional combined seed and four-sector executable were independently built in stage617; 12 small actual updates, two 256-layer/5,120-parameter updates exact, eight sector guards rejected with no output. [Functional evidence](combined-four-sector-small.json). Stage618's two alternating matched pairs on the separate RC62 first-update high-rate fixture produced 553.124→254.901 s and all five banks/response identical; 53.92% lower elapsed time, not a four-step speed ratio. [Wide evidence](combined-four-sector-wide.json). Stage614 medium 2,085,120 parameter updates 173.849→65.622 s, 16/16 exact in four balanced four-arm rounds. [Medium evidence](combined-sha-variance-medium.json).

[Low-rate peer trajectory comparison](../توثيق/مقارنة-أربع-خطوات-رباعية.md) is complete: both peers exceeded the W gate (1.110223e-16 in each of four steps), with total cold times 42.369 s and 54.472 s under lighter audits; the existing [high-rate comparison](../توثيق/مقارنة-ثلاث-خطوات-رباعية.md) uses different audit contracts and cannot establish equivalent-contract speed. RC65 high-rate fourth guard is unchanged. This is a bounded CPU x86-64 operational candidate, no source/cap/default changes, no general stability or GPU/TPU/NPU claim. Frozen stable 1.2.0 remains unchanged.
