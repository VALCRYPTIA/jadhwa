# 2.0.0-rc.57 — 128 actual connected layers, segmented narrow profile

Optional file-backed segmented path `واجهة_منسق_طبقات_هرمية.برهان`. Exactly two sectors of 64 layers, [4]×129, 2,560 independently stored connected parameters, 2 distinct rows (5,120 parameter-row products). One actual sealed optimizer update per run with full file-bank readback, actual root publication and independent Decimal80/160 oracle. This is a demonstrated depth increase, **not** a 4.17M numerical capacity claim.

| Run | Actual step s | Mathematical G | Mathematical W | Conditional W/M/V |
|---|---:|---:|---:|---:|
| Original segmented | 400.845 | 0 | 0 | 0 |
| Fast exact-field validation | 169.556 | 0 | 0 | 0 |
| Fast independently rebuilt | 200.543 | 0 | 0 | 0 |

All three root/successor/publication response hashes are identical: a9eced2195f695da028f293d363a2e61457247ed68ac1d9f9b1930c409aaeb14. All 2,560 G and W and 7,680 conditional W/M/V per run bit-exact. Fast executable independently rebuilt from two existing pinned seeds, SHA-256 383bc5cfb838a84f4fdbbb08f2cdf0062306a3999e9f3995345590f12a5706b3. timings are separate functional observations on a shared CPU, **not matched speed evidence**. The new exact-field check uses actual dictionary cardinality plus required-key presence instead of duplicate reconstruction and serialization; canonical raw checks remain. No precision, kernel, bank contract, fuel, worker count or runtime limit change.

Both fast builds also pass 20 root cases, 16 bridge cases, 12 synthetic worker cases (including 64-layer receipt checks), and twelve actual four-layer updates each, all five raw banks matching unsegmented and Decimal80/160. Four zero-output guards per build. Optional segmented path only; RC56 wide 2.085M operating source unchanged, stable 1.2.0 frozen.

RC56 peer times / strict gate comparison remain [documented](release-2.0.0-rc.56.md). No new peer speed ranking from this narrow functional proof; full 4.17M actual trial separately in progress. No multihost or accelerators qualified.

[Machine-readable evidence](rc57-segmented-depth.json) · [File-backed proof](segmented-file-small.md).

**Subsequent matched follow-up:** [stage502 exact-field validation](rc57-field-validation-matched.md) shows 34.94% lower median on synthetic 64-layer sector publication and 32.74% lower median on an actual four-layer 3,664-parameter first update; 3/3 wins in each, exact outputs. No matched 128-layer or wider claim.
