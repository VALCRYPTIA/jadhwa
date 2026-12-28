# 2.0.0-rc.55 — Selective wide optimizer preflight

The optional wide Burhan entry point `واجهة_منسق_طبقات_واسعة.برهان` now checks only variance upfront; the ordinary guarded native optimizer runs directly when possible. A rejected ordinary attempt triggers the other moment/gradient checks before the same reversible power-of-two scaling fallback. No precision, formula, fuel or runtime cap change; ordinary RC53 files unchanged. Independent builds produced identical executable SHA-256 1fd47a1d188bfd778075612c1c27e752c3577792c07f59871ed5a404dbd8580b; seven optimizer regression cases passed.

Three interleaved matched 524,288-parameter first-update pairs (same adaptive wide contract, CPU0–3 and FP64, not a comparison to the RC53 default): unconditional preflight median 53.982 s; selective 40.848 s, 24.33% lower. All three pairs have identical state, gradient, raw W/M/V and receipt hashes.

Two actual consecutive updates of 2,085,120 independent connected parameters (64 layers of 180 units, two distinct rows, 4,170,240 parameter-row products per update); initial 137.436 + 155.880 = 293.317 s and independent 159.911 + 159.339 = 319.250 s. RC54's separate earlier runs were 432.910 and 417.834 s respectively; these are separate observations rather than matched A/B speed evidence. Each update's 2,085,120 mathematical G and W and 6,255,360 conditional W/M/V values bit-identical to Decimal80/160 or conditional oracle; all state, gradient, receipts and raw hashes identical to RC54. Four fail-closed guard cases emitted zero stdout.

Prior actual two-update peer comparison (RC54): PyTorch 11.406 s, JAX 7.388 s, both faster under different audit semantics; mathematical W errors 1.4017e-15 and 5.1001e-16 exceed 7e-18. RC55 outputs are bit-identical to RC54; no new peer timings and no broad superiority claim. CPU only; no accelerator or multi-host qualification. The four-update wide run and actual-wide matched A/B are separate in-progress qualifications, not claimed here. Frozen stable 1.2.0 unchanged.

[Machine-readable evidence](rc55-selective-wide.json) · [RC54](release-2.0.0-rc.54.md).

**Subsequent qualified supplement:** [three actual wide matched first-update pairs](rc55-wide-matched-ab.md) show 179.683→153.711 s median (14.45% lower), exact state/gradient/receipt hashes. [Segmented root descriptor validation](segmented-root-contract.md) is research-only, not a larger operational training claim.
