# 2.0.0-rc.58 — Optional native variance preflight, qualified wide four-update profile

Separate optional Burhan-generated seed with bounded native variance predicate opcode 1168, and entry `واجهة_منسق_طبقات_تباين.برهان`. This reads the existing exact FP64 variance values in native packed representation to determine whether a strictly positive value is smaller than the existing lower bound; uses the same guarded preflight fallback, same exact optimizer and same fuel cap. Size 1..4096, deterministic per-element fuel charge, no changed numerical formulas/precision, no reduced audit, no fuel resets or increased limits. Existing RC53/55/56 wide pathway and RC57 segmented pathway unchanged; no replacement of default.

## Matched actual first-update proofs

Same seed, CPU4–7, two distinct rows, cold sealed exact output, interleaved order:

| Connected parameters | Prior selective median s | Native variance median s | Reduction |
|---|---:|---:|---:|
| 524,288 | 40.184 | 34.678 | 13.70% |
| 2,085,120 | 137.941 | 127.221 | 7.77% |

3/3 wins at each size; all five raw state/gradient hashes and original receipt exact. These are same-audit within-Jadhwa comparisons, not peer speed claims.

## Four actual updates and independent rebuild

At 2,085,120 independent connected parameters, 64 layers, two rows, four sequential actual sealed updates from generation zero in each of two independently rebuilt native executables: 581.787 s and 595.678 s (separate observations, not matched four-update timing). All G-high/G-low/W/M/V, receipts and state seals match RC56's corresponding updates exactly. Mathematical W and conditional W/M/V bit-exact to independent Decimal80/160 and the conditional oracle. G high bit-exact steps 1–3, fourth max 1.5146129380243427e-27, below 7e-18; 2,076,252/2,085,120 bit-identical, zero values outside the gate. Two zero-stdout guard rejects per build, 13 native predicate boundary fixtures and seven optimizer regression cases.

The two independently rebuilt seeds matched SHA-256 f04d322452b95cd08ec3e2665b54d7423bf6a789ab649e17f11361fe3df66962; coordinator 748f0e2a7440d0940c194004cb6875c2c70ccd3232bbdf97fac2a8656eb2957f. Build from the pinned RC50/RC51 layered seed construction: replace the RC51 coordinator generator `أدوات/ملف_منسق_طبقات_ملفي.برهان` with `أدوات/ملف_منسق_طبقات_تباين.برهان` at the same runtime/compiler generator stage (after the layer-pair primitive 1166, not after the original coordinator generator). Keep the existing compression chain ending in `ملف_ضغط_بذرة_طبقة.برهان`. Compressed compiler 521550 characters, below unchanged 524288 cap. Compile the separate native variance entry and its tests with that seed. Invocation: `coordinate-layered-file inputdir outdir offset` (0 then 2). Runtime and compiler digests in evidence.

RC56 still carries same-initial-model peer evidence: PyTorch 20.370 s and JAX 15.976 s across four actual updates with different audit obligations and W errors above 7e-18; no new external speed claim. CPU x86-64 only. No actual 4.17M qualification yet; prior stable 1.2.0 frozen.

[Machine-readable evidence](rc58-native-variance-wide.json) · [RC56](release-2.0.0-rc.56.md).
