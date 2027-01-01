# 2.0.0-rc.67 — native initialization to four sealed connected updates

**Operational candidate; not stable.** Optional Burhan-native generation-zero W/M/V initialization, bounded four-sector request assembly, and four actual consecutive connected FP64 updates on 8,340,480 independent parameters, 256 layers, two physical rows/update, 16,680,960 parameter-row products/update and 66,723,840 across four (not an independent parameter count). LR 0.0001, separate deterministic dyadic fixture, not the historical RC66 trajectory. Linux x86-64 CPU only (cores 0–3). Two independent identical builds; no guard, fuel, precision, reduction-order or default change.

| Step | Pre-update loss (Jadhwa) | Sealed seconds primary / independent | Sampled family PSS KiB primary / independent | Mathematical W / G max abs error | NumPy compute seconds | NumPy PSS KiB (samples) | NumPy max W difference | NumPy W outside gate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 5.192956850890 | 223.983 / 216.371 | 172039 / 158999 | 1.615587e-27 / 3.944305e-31 | 0.331360 | 760187 (6) | 2.310892e-14 | 6,961,990 |
| 2 | 5.184849675321 | 230.050 / 218.224 | 174155 / 174140 | 0.000000e+0 / 0.000000e+0 | 0.316505 | 795055 (6) | 2.310999e-14 | 8,329,991 |
| 3 | 4.883664080138 | 223.703 / 222.019 | 166203 / 171539 | 0.000000e+0 / 0.000000e+0 | 0.320182 | 815543 (6) | 2.308594e-14 | 8,338,629 |
| 4 | 1.005744553938 | 240.092 / 209.958 | 171567 / 170015 | 0.000000e+0 / 0.000000e+0 | 0.311317 | 761203 (6) | 6.386254e-14 | 8,340,480 |

All eight actual training runs produced 1,280 files each, all five bank hashes, receipts, next requests and raw values identical between the two builds, original inputs intact. Independent Decimal80 and Decimal160 references agree at each generation. Three later updates have mathematical W/G bit-exact; step 1 maximum W 1.6155871339e-27 and G 3.9443045261e-31 are nonzero but strictly within 7e-18. All conditional W/M/V (using actual gradient high/low) bit-exact at every step. Sealed totals 917.828 s and 866.572 s; separate observations, not a matched speedup vs RC66. Pre-update loss is not a held-out quality measure.

NumPy 2.3.5 same fixture, FP64, same four cores, four actual natural in-memory updates with own moments/weights; no sealed publication, readback, or audit contract. Much faster for compute, but W trajectory differs from Jadhwa, step 4 all 8,340,480 W above 7e-18 (maximum 6.386254e-14); this is a trajectory difference, not a precision claim beyond this experiment. Per-step PSS sampled and not an absolute peak. No fresh PyTorch/JAX/TensorFlow on this trajectory; historical distinct fixture comparisons are retained in [RC66](release-2.0.0-rc.66.md). No equivalent-contract performance comparison.

## Qualification

- [Initializer](../توثيق/تهيئة-بنوك-رباعية-أصلية.md) two independently built identical executables; 16 parent cases per build (6 accepted,10 refused), 9 child/replay/collision checks per build and scope guards. Actual 768 W/M/V files at 8.34M, 83.491/82.130 s, exact bank reference and independent replay; exclusive write, unsealed output until assembly. Failed calls may leave new unsealed files; no success receipt, no overwrite.
- [Chunked read-only assembler](../توثيق/تجميع-طلب-رباعي-مجزأ.md) 21 parent and 8 child guard checks per build, physical 8.34M assembly 12.132/12.098 s with exact request; no fuel change. Resource and topology planners are estimates, not physical capacity.
- [Four-step evidence](rc67-native-initialized-four.json), [first two steps](native-initialized-8m-e2e.json). Final receipt 62f6ca939098eacf680bc3a9c49e087bb593a6e8242d42e09649935703c86a5e; next sealed request f7cd1f3b1122a858fe3986e8e1d8d399fd1dea1de9b28052e22533ebba559848. Independent runtime, compiler seed, initializer, assembler and coordinator fingerprints pinned in evidence.
- Clean portable graph regression from exact main source blobs and pinned compiler archive (SHA256 93cd9cf1f954112c771c2cc274baf33fa06988c685793a6dd7a3e95ef2bffd57): `[58،64،139،154]`, exit 0. Native startup remains optional; existing portable path preserved.

Frozen [RC66](https://github.com/VALCRYPTIA/jadhwa/tree/release/2.0.0-rc.66) and [stable 1.2.0](https://github.com/VALCRYPTIA/jadhwa/tree/release/1.2.0-stable) remain unchanged. No general stable, GPU/TPU/NPU, physical trillion or general speed claim.
