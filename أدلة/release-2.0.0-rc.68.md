# 2.0.0-rc.68 — eight-sector binary sealed training

**Operational candidate, not stable.** Isolated optional Burhan-native binary path; 16,680,960 independent connected FP64 parameters, 512 layers (eight sectors of 64), width 180, two physical rows/update, LR 0.00001. Actual four consecutive updates in each of two independent builds, consuming identical verified prior banks and separate outputs. 33,361,920 parameter-row products/update; 133,447,680 over four, not additional independent parameters. CPU Linux x86-64 cores 0–3 only. Stable 1.2.0 and frozen RC67 remain unchanged.

| Step | Pre-update loss | Sealed training s primary / independent | Math W / G max abs | NumPy compute median s | NumPy W / G outside 7e-18 |
|---|---:|---:|---:|---:|---:|
| 1 | 5.192956850890 | 423.947 / 425.416 | 5.049e-29 / 3.944e-31 | 1.143867 | 15,073,874 / 2,929 |
| 2 | 5.191119939869 | 434.384 / 437.820 | 0.000e+0 / 0.000e+0 | 0.564796 | 179 / 100,229 |
| 3 | 5.186183288492 | 436.080 / 427.877 | 0.000e+0 / 0.000e+0 | 0.554957 | 0 / 377,961 |
| 4 | 5.173684851437 | 446.188 / 471.805 | 0.000e+0 / 0.000e+0 | 0.648322 | 0 / 521,567 |

Independent Decimal80/160 mathematical references agree. All conditional W/M/V values bit-exact each generation; entire five-bank outputs (2,560 physical files, 667,238,400 bytes each generation) and sealed receipts byte-identical between builds. Step 1 mathematical W/G max errors below the gate; steps 2–4 zero. No changed fuel, numerical order, precision, default or ignored guard. Both terminal resumers reject generation five with empty stdout and unchanged input inventory (not an actual fifth update). The separate LR 0.0001 trajectory remains safely rejected at its fourth update.

NumPy 2.3.5 computes three independent natural in-memory one-step repetitions from the same **actual Jadhwa prior state** per row of this table, not its own four-step trajectory. Same CPU affinity, inputs and FP64; no sealed publication, canonical audit or compensated arithmetic. The comparison is not speed parity: NumPy is much faster for this lighter contract. NumPy W passes the strict gate in steps 3 and 4 while G does not. Step 4 NumPy peak process RSS 1,864,416 KiB including setup; wait4 Jadhwa RSS 2,666,544 / 1,517,708 KiB may include inherited parent peak, not comparable aggregate PSS. No memory win or general quality/speed claim. The loss is a pre-update fixture loss, not held-out quality.

## Reproduce and choose the path

Use the isolated eight-sector build and binary mode described in [the contract](../توثيق/ثمانية-قطاعات.md) and [binary transport qualification](eight-sector-compact-banks.json); never replace the four-sector sources in the root. Same deterministic fixture, eight equal 64-layer cuts and LR 1e-5, generation-zero initializer followed by assembler, sealed coordinator and resumer. Do not reuse the earlier high-rate chain. Binary bank files use 8-byte little-endian FP64 values with canonical lowercase-hex SHA rules, not a new precision. The old optional legacy path is unchanged.

Raw stage evidence: [step 1](eight-sector-compact-lowrate-step1.json) · [step 2](eight-sector-compact-lowrate-step2.json) · [step 3](eight-sector-compact-lowrate-step3.json) · [step 4](eight-sector-compact-lowrate-step4.json). Fresh clean portable compiler extraction from the pinned Burhan public archive (SHA-256 `93cd9cf1f954112c771c2cc274baf33fa06988c685793a6dd7a3e95ef2bffd57`), verified SHA256SUMS and six source blobs, compiled and executed the README graph example: `[حق، محمول، [2، 2، [58، 64، 139، 154]]، تم]`. Source IDs and result in step 4 evidence.

No qualification of GPU, TPU, NPU, distributed training, a connected billion or trillion independent parameters, or universal stable release.
