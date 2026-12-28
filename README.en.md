# Jadhwa | جذوة

**An Arabic deep learning framework written in Burhan — 2.0.0-rc.66 operational candidate (local CPU FP64)**

[العربية](README.md) · [RC66 guide](أدلة/release-2.0.0-rc.66.md) · [Historical repeated-batch SGD/MSE envelope](أدلة/operating-envelope.md) · [MIT](LICENSE)

Jadhwa brings together dense tensors, reverse-mode differentiation, numerical kernels, training and checkpoint/restart, and provider-neutral operation graphs. **Main carries the RC66 operational candidate.** The prior stable 1.2.0 is preserved on [its frozen branch](https://github.com/VALCRYPTIA/jadhwa/tree/release/1.2.0-stable). This integration is not a general stable-release declaration.

## 2.0.0-rc.66 operational candidate

**8,340,480 independent connected parameters | two distinct physical rows per update | 16,680,960 parameter-row products per update.** Four actual consecutive updates in each of two independently rebuilt profiles across 256 layers and four sectors, from generation zero at LR 0.0001, not a continuation of RC65's high-rate trajectory. All five raw banks and responses bit-identical; zero mathematical G/W and conditional W/M/V error versus Decimal80/160 at every step. 66,723,840 products across four updates (not independent parameters). Pre-update loss 5.192857→5.184150; execution times 1045.791 and 1018.630 s (separate observations). [RC66 guide](أدلة/release-2.0.0-rc.66.md). [Low-rate peer comparison](توثيق/مقارنة-أربع-خطوات-رباعية.md) completed: both peers exceeded the W gate in all four steps (1.11e-16), with lower elapsed times under lighter audit contracts; no universal stability or accelerator claim.

## 2.0.0-rc.65 operational candidate (historical)

**8,340,480 independent connected parameters | two distinct physical rows per update | 16,680,960 parameter-row products per update.** Three actual consecutive updates across 256 layers and four sectors at LR 0.02; gradients, weights and conditional moments were bit-exact against the mathematical reference in two independent builds. The 50,042,880 products across three updates are not independent parameters. The fourth update on this high-rate trajectory failed closed without publication. [Release guide](أدلة/release-2.0.0-rc.65.md) · [Actual PyTorch and JAX comparison](توثيق/مقارنة-ثلاث-خطوات-رباعية.md).

A subsequently qualified optional profile for the same first update: median 553.124→254.901 s across two alternating pairs (53.92% lower elapsed time), all five banks and response bit-identical across the four runs. This is an internal matched-contract result, not a competitor speed comparison. [Combined profile guide](توثيق/جمع-فك-التباين-والبصمة.md).

## 2.0.0-rc.64 operational candidate (historical)

Actual second connected update on 8,340,480 parameters from the verified first-generation state; 568.080 and 592.771 s in independent bit-identical builds, zero mathematical G/W and conditional W/M/V error. [Guide](أدلة/release-2.0.0-rc.64.md).

## 2.0.0-rc.63 research operational candidate (historical)

**Four actual consecutive updates on 4,170,240 independently stored connected parameters**, 128 layers, two distinct rows, LR 0.0001 in a separate fixture starting at generation zero. Two bit-identical independent runs, 33,361,920 parameter-row products across four updates (not independent parameter count); pre-update loss 5.190815→5.182125. Observed 1137.898 and 1160.336 s separately. At the time of RC63, RC62 was the larger single-update proof. A separate native variance two-sector matched trial reduced median first/resumed step time by 4.23%/9.31% with exact banks and receipts. [Guide](أدلة/release-2.0.0-rc.63.md).

## 2.0.0-rc.62 research operational candidate

**8,340,480 actual independently stored connected parameters**, 256 layers, four 64-layer file-backed sectors, two distinct rows and 16,680,960 parameter-row products in one actual update. Two separate actual observations (612.047 s and independent 602.267 s), all five raw banks and publication response identical; mathematical G/W and conditional W/M/V bit-exact. PyTorch 9.724 s and JAX 12.455 s with lighter audit obligations; 353,512 and 414,119 weights above 7e-18. No universal speed, second-update or stable claim. [Guide](أدلة/release-2.0.0-rc.62.md).

## 2.0.0-rc.61 research operational candidate

**Two actual consecutive updates on 4,170,240 connected parameters**, 128 layers and two rows. Step 2 ingests exact captured first-generation state; 281.966 and 311.210 s independent replay (separate observations), all five raw banks and publication identical, zero mathematical G/W and conditional W/M/V error. The two peer steps and rejected high-rate third update are [documented](أدلة/rc61-peer2-third-domain-review.json); the lower-rate path is a separate experiment. [Guide](أدلة/release-2.0.0-rc.61.md).

## 2.0.0-rc.60 research operational candidate

**256 actual connected layers**, 5,120 parameters and two rows, four 64-layer file-backed sectors. One actual sealed update and independent exact replay; zero G/W and conditional W/M/V error. Depth proof, not actual 8.34M capacity; connected 4.17M actual size remains documented in RC59. [Guide](أدلة/release-2.0.0-rc.60.md).

## 2.0.0-rc.59 research operational candidate

**4,170,240 actual independently stored connected parameters**, 128 layers, two rows, 8,340,480 parameter-row products. Actual first sealed update and independent replay, all five raw banks and publication receipt identical, zero mathematical G/W and conditional W/M/V error. Observed 424.659 and 292.663 s (separate runs). PyTorch 7.215 s and JAX 6.454 s under lighter audit obligations, 407,243 and 455,431 W values above 7e-18. [Guide](أدلة/release-2.0.0-rc.59.md). No trillion, second-update or stable claim.

## 2.0.0-rc.58 research operational candidate

Separate optional native variance preflight. At 524,288 parameters 40.184→34.678 s (13.70% lower); at 2,085,120 parameters 137.941→127.221 s (7.77% lower); three matched exact actual first-update pairs each. Four consecutive wide updates and independent replay reproduce RC56 exactly; mathematical W and conditional W/M/V bit-exact, step-4 G 1.515e-27 below gate. Existing profiles and caps unchanged. [Guide](أدلة/release-2.0.0-rc.58.md).

## 2.0.0-rc.57 research operational candidate

128 actual connected layers at 2,560 parameters and two rows, two file-backed 64-layer sectors. Three actual sealed updates from the same state: 400.845, 169.556 and 200.543 s (separate functional observations, not matched timing). All mathematical G/W and conditional W/M/V bit-exact and identical response hashes; independently rebuilt exact-field optimization, no cap change. Depth proof only, not 4.17M actual training. [Guide](أدلة/release-2.0.0-rc.57.md).

## 2.0.0-rc.56 research operational candidate

Four actual consecutive sealed updates on 2,085,120 connected parameters, 64 layers and two rows; 612.920 s and independent replay 608.418 s. All mathematical W and conditional W/M/V bit-exact; step-4 G maximum 1.515e-27, zero above 7e-18. PyTorch 20.370 s and JAX 15.976 s have lighter audit obligations and exceed the W gate. [Guide](أدلة/release-2.0.0-rc.56.md). [Segmented boundary proof](أدلة/segmented-boundary-proof.md) is small-scale experimental, not 4.17M training.

## 2.0.0-rc.55 research operational candidate

Selective variance preflight on the optional wide Adam path, same guarded fallback. At 524,288 parameters: 53.982→40.848 s (24.33% lower, three matched adaptive-wide pairs). At 2,085,120 connected parameters: two actual sealed updates and independent replay, 293.317 and 319.250 s (separate observations, not a matched RC54 speed claim). Zero mathematical G/W and conditional W/M/V error, four zero-output rejects; existing default unchanged. [Guide](أدلة/release-2.0.0-rc.55.md).


**Qualified RC55 supplement:** [three matched wide pairs](أدلة/rc55-wide-matched-ab.md), 2,085,120 parameters, 179.683→153.711 s median (14.45% lower). [Experimental segmented root contract](أدلة/segmented-root-contract.md) validates 4,170,240 described parameter positions, not actual allocation or training.

## 2.0.0-rc.54 research operational candidate

**2,085,120 independent connected parameters**, 64 layers and two rows (4,170,240 parameter-row products/update), two consecutive sealed actual updates and independent bit-identical replay. Zero mathematical G/W and conditional W/M/V error. Separate optional wide entry `واجهة_منسق_طبقات_واسعة.برهان`, byte-identical to the qualified executable; RC53 default unchanged. 432.910 s and independent 417.834 s; PyTorch 11.406 s and JAX 7.388 s under different audit obligations, W errors exceed 7e-18. No fuel increase or universal stability claim. [Guide](أدلة/release-2.0.0-rc.54.md).

## 2.0.0-rc.53 research operational candidate

Fast canonical sealed state header with general-reader fallback, unchanged arithmetic and fuel. Three matched pairs per size: 524,288 from 47.011 to 35.122 s (−25.29%); 1,048,576 from 104.012 to 76.497 s (−26.45%), six of six wins, exact output files and receipts. Four sequential updates per size and independent exact replay; mathematical G/W and conditional W/M/V zero error. 22 header cases per build, 14 rejected without stdout. Four million-parameter updates total 306.330 s, independent 363.598 s. Peers faster under different audit obligations; stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.53.md).

## 2.0.0-rc.52 research operational candidate

Four actual consecutive native sealed updates on **1,048,576 independent connected parameters**, 64 layers, two rows, and 524,288 parameters; independent bit-identical replay of all generations and receipts. Mathematical G/W and conditional W/M/V all exactly match Decimal80/160. Million four-update total 403.026 s, independent 442.463 s. Four consecutive peer trajectories: PyTorch 12.671 s, JAX 12.206 s; maximum mathematical W errors on their own prior states 6.6960e-16 and 4.6421e-15. Peers faster under different audits, both above 7e-18. Same optional RC51 seed; no fuel increase, accelerators, or universal stability claim. [Guide](أدلة/release-2.0.0-rc.52.md).

## 2.0.0-rc.51 research operational candidate

One native invocation per sealed update with **1,048,576 independent connected parameters**, 64 layers and two distinct rows (2,097,152 parameter-row products/update). Two consecutive updates, independent exact replay of G/W/M/V, receipts and seals; zero mathematical G/W error on the fixture. Observed 104.553/100.303 s, independent 95.632/104.910 s. Also qualified 62 and 524,288; 12 zero-output rejections. Optional separate seed, RC50 seeds and stable 1.2.0 retained. PyTorch/JAX are faster with different audits (2.513/2.316 s), but W errors exceed 7e-18. No broad speed, accelerator, or stability claim. [Guide](أدلة/release-2.0.0-rc.51.md).

## 2.0.0-rc.50 research operational candidate

Two consecutive staged sealed updates on **524,288 independent connected parameters across 32 layers × two rows**, plus two updates on **262,144 parameters × 32 rows** (8,388,608 parameter-row products/update). Zero mathematical high-G/W error on fixtures and independent exact replay. Optional selected native reads for 4/8 rows; four-row median 20.097→19.752 s. Native single-call envelope remains 16 rows. Peers are faster with different audit obligations; one million connected parameters is not a qualified two-step sealed profile yet. [Guide](أدلة/release-2.0.0-rc.50.md).

## 2.0.0-rc.49 research operational candidate

One native sealed call on 262,144 independent parameters × 16 distinct rows, 4,194,304 parameter-row products/update. Two consecutive actual updates, zero mathematical G/W error, independently exact replay, six reject guards, 14 legacy cases and RC48 native replay. Observed 60.747/61.243 s; peers faster with differing audit obligations (2.124/2.387 s). Separate diagnostic of 1,048,576 connected parameters across 64 layers, two rows and one actual update, zero mathematical error; not a sealed million-parameter claim. [Guide](أدلة/release-2.0.0-rc.49.md).

## 2.0.0-rc.48 research operational candidate

One native call for sealed training, 262,144 independent parameters × eight distinct rows, 2,097,152 parameter-row products/update, two consecutive actual updates with zero mathematical G/W error and independently identical files/seals. Six reject guards and 14 legacy cases plus native RC47 replay. Observed 33.069/34.275 s, staged second step 29.291 s remains faster; peers 2.037/2.341 s under different file-state audit obligations. [Guide](أدلة/release-2.0.0-rc.48.md).

## 2.0.0-rc.47 research operational candidate

Native direct-part 262,144 parameters × four rows, and staged eight-row qualification. Two consecutive physical updates each, zero mathematical G/W error and independently exact replay. Three interleaved same-contract native pairs: 22.673→19.930 s median (12.10% lower time, 3/3 wins), removing 20 MiB worker payload transport; median family PSS 553223→546735 KiB. Staged eight rows means 2,097,152 parameter-row products/update, not a native eight-row claim. Previous optional profiles, RC38 default and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.47.md).

## 2.0.0-rc.46 research operational candidate

One native call for sealed training, 262,144 independent parameters × four rows, two consecutive updates, zero mathematical G/W error and independently identical files/seals. Four bounded children, four reject guards, 14 legacy cases plus the exact RC44 native two-row replay. Observed 24.726/23.747 s and independent 21.899/21.776 s; the prior RC45 staged second step 19.283 s remains faster in observed runs. No broad speed claim, GPU qualification, or sealed 32-row capacity. [Guide](أدلة/release-2.0.0-rc.46.md).

## 2.0.0-rc.45 research operational candidate

Staged file-sealed training of 262,144 independent parameters × four distinct rows, two consecutive actual updates, zero mathematical W and high G error. Independent exact rebuild, re-ingestible compact state, six reject guards. Worker 19.189→5.846 s, second full step 32.746→19.283 s observed. Prior peer cold file-state comparison faster (PyTorch 1.911 s, JAX 2.125 s), differing intermediate audit contracts. 32 rows remain an unsealed diagnostic, not sealed capacity. RC44 native two-row, RC38 default and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.45.md).

## 2.0.0-rc.44 research operational candidate

Native single-call file-sealed paired training, 262,144 independent parameters × two rows, two consecutive updates, zero mathematical W error, independently identical files and seals. Four bounded children, exclusive file creation, 14 prior compatibility cases. Direct path 13.241 and 13.053 s vs original native 15.763 and 15.510 s; prior staged median 11.971 s remains faster. Four-row probe rejected at unchanged fuel. No GPU or directory atomicity qualification. Prior peer comparison below has differing audit responsibilities. [Guide](أدلة/release-2.0.0-rc.44.md).

## 2.0.0-rc.43 research operational candidate

Complete staged file-sealed paired training at 262,144 independent parameters, two rows and two consecutive actual updates: 524,288 high G and mathematical W bit-exact, 1,572,864 W/M/V bit-exact conditioned on the actual pair. Independent exact execution, four parallel gradient groups, three bounded assembler slices, 16 batched workers and lighter publisher; five fail-closed guards. Prior physical block/publish profiles repeat exact (last parallel profile used external lanes).

Three matched cold FP64 file-state rotations: RC43 11.971 s vs prior 26.309 s (54.50% less time), PyTorch 2.337 s, JAX 2.118 s. Jadhwa's mathematical W error is zero on the fixture; peers exceed 7e-18, with differing intermediate audit contracts and no universal speed claim. 262,144 × 2 = 524,288 parameter-row products. Staged, not one native call; RC38 default and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.43.md).

## 2.0.0-rc.42 research operational candidate

Paired residual gradient sealed through AdamW: ten full actual updates on 65,536 independent parameters, eight or ten rows. All 655,360 high G and mathematical W bit-exact; 1,966,080 W/M/V bit-exact conditioned on the actual pair. Independent exact rebuild, 17 reject guards, 27 prior regressions and 13 builds, 112 prior-profile Digits updates exact in 37.916 s. New full physical optimizer repeat is pending. Independent 262,144-parameter diagnostic is not a sealed training service at that size.

Cold sealed CPU0–3 FP64 (65K×10): RC42 1.548 s, RC41 1.520 s, RC38 0.266 s, PyTorch 2.289 s, JAX 1.728 s. Natural peer W gate remains open; parent RSS is not a qualified process-family peak. RC38 default and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.42.md).

## 2.0.0-rc.41 research operational candidate

Light coordinator: four workers instead of 16, identical RC40 seed and fuel contract. Twenty-four paired complete replies exact across two identical builds; 65K×10 1.919→1.476 s, independent 2.015→1.493 s. Five malformed batch guards reject without output; previous rounded profiles exact. Fourth-step extension found one mathematical W cell outside 7×10⁻¹⁸ (1.388×10⁻¹⁷ on eight rows), despite all G bit-exact and W/M/V exact conditioned on actual G.

Cold sealed CPU0–3 FP64 (65K×10): RC41 1.632 s, rounded 2.018 s, RC38 0.266 s, PyTorch 2.383 s, JAX 1.605 s. Natural peer W gate remains open; sampled coordinator RSS is not a qualified process-family peak. RC38 default and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.41.md).

## 2.0.0-rc.40 research operational candidate

Optional full-residual wide parallel path 1154–1156: six actual sealed updates on 65,536 independent parameters, eight or ten rows; 393,216 G bit-exact, 393,216 W within 7×10⁻¹⁸, 1,179,648 W/M/V bit-exact conditioned on actual G. Independent exact rebuild, 27 regressions, 13 builds, four optimizer profiles and 112 previous-profile Digits updates exact in 37.218 s.

Cold sealed CPU0–3 FP64 (65K×10): RC40 1.980 s, rounded 1.856 s, RC38 0.267 s, PyTorch 2.223 s, JAX 1.923 s. Natural peer W gate remains open; sampled coordinator RSS is not a qualified process-family peak. RC38 default and stable 1.2.0 retained; unchanged precision and per-process fuel. [Guide](أدلة/release-2.0.0-rc.40.md).

## 2.0.0-rc.39 research operational candidate

Optional rounded wide sealed coordinator 1153: one request, at most 18 fixed self-executed children, unchanged per-process fuel. Four full sealed replies exact to the separate stages (65K×8 and ×10, two updates). First mathematical W max 5.2042×10⁻¹⁸ and 6.9389×10⁻¹⁸, zero exceedances; second fails at 1.7868×10⁻¹⁶ and 2.5587×10⁻¹⁷. All W/M/V exact conditioned on actual G. Independent 27 regressions, 13 builds, four optimizer profiles, 112 prior-profile Digits updates exact in 36.543 s.

Cold sealed CPU0 FP64 one step 65K×10: Rounded 3.475 s, RC38 0.269 s, PyTorch 2.460 s, JAX 2.156 s. Sampled parent RSS only; child-family peak not qualified. No universal speed or stability claim; RC38 default and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.39.md).

## 2.0.0-rc.38 operational candidate

Optional native packed bank reader 1151: 65K×10 0.308→0.259 s (−15.9%) with exact full reply; 16K one step 0.122→0.102 s. 20 direct valid reads and 24 rejects, three accepted separator/EOF variants, six production guards and eight wide guards including four resealed malformed inputs. Independent 27 regressions, 13 builds, four optimizer profiles, 112 exact Digits updates in 36.976 s.

Sealed cold CPU0 FP64: Digits 0.323 s vs PyTorch 2.136 s and JAX 1.589 s; 16K two steps 0.131 s vs 1.910 s and 1.425 s; 65K×10 0.268 s/23.4 MiB vs 2.055 s/289.1 MiB and 1.933 s/275.4 MiB. Includes process start and import/JIT; input cap, fuel and precision unchanged. Natural W gate remains open; RC37 and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.38.md).

## 2.0.0-rc.37 operational candidate

Optional native canonical seal and wide mathematical audit: 65,536×10, 0.548→0.336 s (−38.7%) with exact complete reply; 16K one step 0.170→0.118 s. 28 direct seal checks, 27 regressions, 13 builds, four physical optimizer profiles, all 112 Digits updates exact in 37.086 s. Wide mathematical audit: all 131,072 G values within 7×10⁻¹⁸; 393,216 W/M/V values bit-exact conditioned on actual G. Natural W gate remains open.

Sealed cold CPU0 FP64: Digits 0.320 s vs PyTorch 2.009 s and JAX 1.504 s; 16K two steps 0.140 s vs 1.932 s and 1.429 s; 65K×10 one step 0.327 s/23.6 MiB vs 2.080 s/289.1 MiB and 1.874 s/276.1 MiB. Includes process start and import/JIT. Precision and fuel unchanged, 11–16 row resume rejects; RC36 and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.37.md).

## 2.0.0-rc.36 operational candidate

Optional native verified data and initialization: 65,536 independent parameters, initialization 2.015→0.178 s (11.32×), actual initial training on 16 rows in 0.274 s (1,048,576 parameter-row products). Largest measured resume is 10 rows; 16-row resume rejects without output. 196,608 W/M/V values exact against an isolated reference, not a complete sealed high-level reference. All 112 Digits updates exact in 37.568 s versus 58.122 s; exact independent rebuild, 27 regressions, 13 builds and four physical optimizer profiles.

Sealed cold CPU0 FP64 comparison: Digits 0.323 s versus PyTorch 2.160 s and JAX 1.570 s; 16K two steps 0.189 s versus 1.882 s and 1.415 s; 65K×10 one step 0.598 s/24.4 MiB versus 1.953 s/289.2 MiB and 1.754 s/277.4 MiB. Includes process start and import/JIT, not kernel-only speed. Natural peer W gate remains open; precision and fuel unchanged. RC35, RC34, RC26 and stable 1.2.0 retained. [Guide](أدلة/release-2.0.0-rc.36.md).

## 2.0.0-rc.35 operational candidate

Optional wide connected training: 65,536 independent FP64 parameters, 16 layers, 8 measured rows per update, 524,288 parameter-row products per update. Two real single-step updates, resume, export and prediction; exact independent rebuild and replay of state, seals, export and prediction. Sealed cold one-step CPU0: Jadhwa 0.566 s/24.4 MiB, PyTorch 1.991 s, JAX 1.726 s. Sixteen rows and a grouped two-step request rejected without output under the unchanged fuel cap. Full high-level 65K reference never completed under the bound; its complete-response parity is not claimed. Natural peer W gate remains open. [Guide and evidence](أدلة/release-2.0.0-rc.35.md).

`واجهة_آدم_حالة_عريضة.برهان`, optional wide entry only. RC34 narrow, RC26 default and stable 1.2.0 retained; 27 regressions, 13 builds, four physical optimizer profiles, 112 exact Digits updates in 58.122 s.

## 2.0.0-rc.34 operational candidate

Optional integrated native packed state and direct restoration: seven four-way actual complete responses byte-identical, 16K one step 0.765→0.222 s (3.45×), 112 exact real Digits updates in 59.258 s. Independent rebuild: 27 regressions, 13 interface builds, four physical optimizer profiles, exact 58.446 s replay. Sealed cold CPU0: Digits Jadhwa 0.565 s/12.2 MiB, PyTorch 2.151 s, JAX 1.702 s; 16K two steps Jadhwa 0.270 s/9.7 MiB, PyTorch 2.026 s, JAX 1.559 s. [Guide and evidence](أدلة/release-2.0.0-rc.34.md).

`واجهة_آدم_حالة_متكاملة.برهان`, same FP64-v2 domain. No fuel or precision change; natural peer W gate remains open. RC26 default and stable 1.2.0 preserved.

## 2.0.0-rc.33 operational candidate

Optional native packed FP64 state decode and direct publication, opcode 1144: seven four-way complete responses byte-identical; 16K one step 1.218→0.752 s (−38.24%); 112 real Digits updates in 60.511 s versus 64.863 s RC32, all weights, state, losses, seals and model exact. Independent rebuild: 27 regressions, 13 builds, four physical optimizer profiles and exact 61.510 s replay. Sealed cold CPU0: Digits Jadhwa 0.534 s/12.8 MiB, PyTorch 2.224 s, JAX 1.581 s; 16K two steps Jadhwa 0.789 s/17.1 MiB, PyTorch 2.033 s, JAX 1.399 s. [Guide and evidence](أدلة/release-2.0.0-rc.33.md).

`واجهة_آدم_حالة_أصلية.برهان`, same RC32 checkpoint domain and packed FP64-v2. Native canonical type/finite/negative zero/negative V checks, unchanged fuel cap. Natural peer W gate remains open; RC26 default and stable 1.2.0 preserved, no universal stable claim.

## 2.0.0-rc.32 operational candidate

Optional reference-exact native loss: all 112 real Digits update seals, losses, state and final model bit-identical to RC31; 64.863 s versus 240.280 s (3.70×), 11 rejection guards. Independent rebuild exact, 27 regressions, 13 builds and four physical optimizer profiles; 64.268 s exact replay. Sealed cold CPU0 comparison: Digits one step Jadhwa 0.574 s/13.9 MiB, PyTorch 1.954 s/274.0 MiB, JAX 1.553 s/243.3 MiB; 16K two steps Jadhwa 1.250 s/28.5 MiB, PyTorch 2.038 s, JAX 1.365 s. [Guide and evidence](أدلة/release-2.0.0-rc.32.md).

`واجهة_آدم_خسارة_أصلية.برهان` with `math_profile: residual-full-compensated-moments-v1` and `packed-fp64-v2`; stage 242 correction mandatory, same RC31 seal domain and fuel bound. Natural peer W gate remains unqualified; RC26 default and stable 1.2.0 retained; no universal stable claim.

## 2.0.0-rc.31 operational candidate

Full-residual FP64 training: 112 real Digits updates; all 110,320 mathematical gradient values within 7×10⁻¹⁸ against independent Decimal80/160, max 3.46945×10⁻¹⁸. All 330,960 W/M/V values bit-exact to the mathematical oracle **given the same actual gradient**. Held-out 739/773 (95.60%). 112 resident single-step requests; all checkpoint endpoints, losses and final model exact; 11 rejection guards. Independent rebuild exact, 27 regressions, 13 builds, four physical optimizer profiles and exact full replay. [RC31 guide and peer results](أدلة/release-2.0.0-rc.31.md).

`واجهة_آدم_بواقي_مقيم.برهان` requires the optional seed, `math_profile: residual-full-compensated-moments-v1` and `packed-fp64-v2`. Separate checkpoint domain, step limit 128; Digits two-step fuel-rejected, connected 16K two-step verified. RC26 default and previous candidates preserved. Natural PyTorch/JAX W agreement remains unqualified; no tolerance change or general stable-release claim.

## 2.0.0-rc.30 operational candidate

Optional sparse resident AdamW with compensated weights and both moments. 112 real Digits updates; all 330,960 W/M/V values bit-exact to the independent Decimal80/160 oracle **given the same actual gradient**. Max error zero for all three; held-out 739/773 (95.60%). 88 successful requests in 176.95 s versus 237.58 s for individual diagnostics in sequential runs, plus three rejected fuel attempts (~4.06 s). Independent rebuild exact, 27 passing regression tests, 13 builds, four physical optimizer profiles and exact full replay. [Guide and peer results](أدلة/release-2.0.0-rc.30.md).

`واجهة_آدم_صفر_عزوم_مقيم.برهان` requires the optional seed, `math_profile: sparse-four-lane-compensated-moments-v1` and `packed-fp64-v2`. Separate checkpoint domain and step limit 128; RC26 default and earlier candidates retained. Natural mathematical gradient sample: 6,890/6,895 within tolerance, five violations (max 1.04×10⁻¹⁷). Natural PyTorch/JAX W agreement remains unqualified. No tolerance change or universal stable-release claim.

## 2.0.0-rc.29 operational candidate

Optional resident adaptive-target AdamW with compensated W. 112 real Digits updates; all 110,320 weight updates bit-exact to the independent mathematical oracle **given the same actual gradient**. Max W error zero; M=6.93889×10⁻¹⁸ and V=1.35525×10⁻²⁰ within the specified bound. Held-out 739/773 (95.60%). 28 four-step requests in 55.54 s versus 221.38 s for individual diagnostics; all grouped checkpoint states, losses and final model exact, 9 rejection guards. [Evidence](أدلة/adaptive-resident-compensated-training.md).

`واجهة_آدم_هدف_تكيفي_مقيم.برهان` requires the optional seed, `math_profile: adaptive-target-compensated-w-v1` and `packed-fp64-v2`; separate checkpoint domain, step limit 128. Independently qualified: 27 exact tests, 13 builds, four physical optimizer profiles, exact full retraining. RC26 default and RC27/RC28 optional seeds retained.

Natural peer agreement at ≤7×10⁻¹⁸ remains unqualified. On the two measured fixtures the natural PyTorch and JAX weights themselves differ by more than twice this tolerance, so a third weight cannot satisfy both bounds simultaneously. The tolerance is not changed, and no general superiority is claimed. [RC29 guide](أدلة/release-2.0.0-rc.29.md).

## 2.0.0-rc.28 operational candidate

Optional resident compensated AdamW, FP64 with the existing fuel bound. 112 real Digits updates (985 parameters, 1,024 training rows); all 110,320 weight updates bit-exact to the independent Decimal80/160 mathematical oracle **given the same gradient**. Maximum W error zero. Held-out 739/773 (95.60%); this is not exact mathematical moment or natural peer-gradient agreement. [Proof](أدلة/compensated-digits-112.md).

28 resident four-step requests in 52.62 s versus 212.92 s for individual diagnostic requests, a 4.05× internal improvement. All grouped checkpoints, loss endpoints and final model are identical; seven rejection cases, and two actual connected updates on 16,384 parameters × 64 rows match diagnostics. [Evidence](أدلة/compensated-resident-training.md).

`واجهة_آدم_تعويض_مقيم.برهان` requires the optional new seed, `math_profile: compensated-w-v1` and `packed-fp64-v2`; separate checkpoint domain, step limit 128. Independent qualification: 27 exact tests, 13 builds, four physical optimizer profiles, exact full Digits replay. RC26 default and RC27 optional seed retained. Natural peer W gate ≤7×10⁻¹⁸, physical accelerators and multi-host remain unqualified. [RC28 guide](أدلة/release-2.0.0-rc.28.md).

## 2.0.0-rc.27 operational candidate

Optional native seed moves FP64-symbol fingerprint composition into the Burhan runtime, using the same exact integer operations without a temporary symbol list. 93 direct assertions, 12 matched pairs, four rejection pairs. Digits export 3.16×, four sealed updates −22.96% time and −29.30% sampled memory. Connected 16K four-update time −3.99%; workload-specific. [Evidence](أدلة/native-fp64-symbol-fingerprint.md).

112 real Digits updates: 53.99 s compared with historical 991.40 s (18.36× across sequential runs), plus 34.70 s for extra verification conversions. All packed and converted V1 seals, loss endpoints, final packed checkpoint, weights and model match exactly. [Full replay](أدلة/native-fingerprint-full-replay.md).

RC26 remains the default source/seed. To opt in, use the Burhan generator `أدوات/ملف_بصمة_عشرية_أصلية.برهان` and helper with the optional pinned seed in the [RC27 guide](أدلة/release-2.0.0-rc.27.md), staging the generated library separately. Total fuel unchanged (128 units per cell for the new service). Independent qualification: 27 exact tests, 13 builds, four physical optimizer profiles. Natural peer W agreement at ≤7×10⁻¹⁸, physical accelerators and multi-host remain unqualified.

## 2.0.0-rc.26 operational candidate

Optional packed FP64 AdamW state with reversible V1/V2 conversion and exactly matching weights, moments and converted seals. 132 direct checks and 15 malformed requests rejected. On a connected 16,384-parameter × 64-row model: sealed update 6.320→1.503 s (4.21×), sampled memory −72.86%, checkpoint lines 2,051→385. [Format](أدلة/packed-adamw-state.md) · [16K qualification](أدلة/packed-adamw-state-16k.md).

Full Digits retraining: 112 real updates in 28 packed requests in 71.54 s versus 991.40 s historical reference (13.86× across separate runs), plus 53.06 s for separately verifying all 28 conversions back to V1. Every converted seal, weight and loss endpoint matches. [Full replay](أدلة/packed-digits-full-replay.md).

In `واجهة_تصنيف_آدم.برهان`, select optional `state_format: packed-fp64-v2` or keep default V1; `convert` with `target_state_format` converts either way. Integrity seals, domains and fuel bounds preserved. Independent rebuild, 27 exact direct/regression tests, 13 other builds and four true optimizer profiles. Natural peer W gate ≤7×10⁻¹⁸ remains open; no general stable, accelerator or multi-host qualification. [Qualification](أدلة/release-2.0.0-rc.26.md).

## 2.0.0-rc.25 operational candidate

Native classifier data copy: 8,237 checks, −19.27% sealed-update time versus RC24 with identical outputs and seals. Optional canonical FP64 decoding on the qualified seed: 4,119 checks and a further −10.13% sealed-update time. The original default remains available. [Data copy](أدلة/native-classifier-data-copy.md) · [Canonical decoder](أدلة/canonical-classifier-decode.md).

Complete real Digits retraining (112 updates; 985 independent parameters × 1,024 rows): historical reference 991.40 s, RC24 106.40 s, native copy 88.26 s, optional canonical profile 79.92 s (12.40× across sequential runs). Checkpoint lines, each four-step seal and loss endpoints, weights and exported model match exactly. Not a universal kernel benchmark. [Full replay](أدلة/digits-canonical-full-replay.md).

The interface `واجهة_تصنيف_آدم.برهان` accepts `dataset-1024-canonical` as opt-in on this pinned seed; `dataset-1024` retains the reference behavior. Independently rebuilt, 26 exact regression/direct tests, 13 other builds and four physical optimizer profiles. Natural peer W agreement at ≤7×10⁻¹⁸ has not passed; no general stable or accelerator/multi-host qualification. [Qualification](أدلة/release-2.0.0-rc.25.md).

## 2.0.0-rc.24 operational candidate

Shared AdamW restoration and composed data fingerprint: nine matched real Digits pairs (985 independent parameters × 1,024 rows), export −68.55%, one sealed update −55.01%, and four sealed updates in one request at 4.031 seconds versus 35.385 seconds for four old requests (8.78×), with unchanged fuel. Sampled VmHWM for a single update −49.49%. 10,311 exact differential fingerprint checks and matching checkpoint/rejection guards. Independent rebuild, 24 exact regression/direct tests, 13 interface builds and four true optimizer profiles. [Qualification](أدلة/release-2.0.0-rc.24.md) · [Direct benchmark](أدلة/combined-digits-restore.md).

Real held-out Digits test: 739/773 (95.60%) and 773/773 class agreement with PyTorch and JAX after 112 updates, but natural peer W agreement at ≤7×10⁻¹⁸ has not passed. No general stable status, accelerator, or multi-host qualification. [Digits peer comparison](أدلة/digits-multiclass.md).

The classifier interface `واجهة_تصنيف_آدم.برهان` with profile `dataset-1024` supports restore, training, and export. Existing row, parameter, and fuel bounds and prior raw paths remain intact. The following sections retain the earlier raw-training contract.

## 2.0.0-rc.23 operational candidate

Linux x86-64 CPU FP64, not a general stable release. Independently rebuilt seed and interfaces; 20 exact regression/direct tests, 13 successful builds and four physical optimizer profiles. Optional AVX2 raw-zero auditing reduces full-step median time by 4.46% W0 and 2.25% W2 versus RC22 across six pairs. PSS stays near 108 MiB; the three-pair chain median time is effectively tied. Earlier paths remain available. Four connected generations of 1,622,016 parameters and 64 actual rows per step, with all maps, catalog, state, G/W/M/V and seals byte-identical to the references. Natural peer FP64 agreement at ≤7e-18, physical accelerators and multi-host training remain unqualified. [Qualification and rebuild](أدلة/release-2.0.0-rc.23.md) · [Peer comparison](أدلة/single-zero-audit-training.md).

### RC23 optional raw-zero audit path

[Stages 146–147](أدلة/single-zero-audit-training.md) add the [raw-zero audit training interface](واجهة_تدريب_صفر_خام.برهان). The same FP64 and sealed contract applies; 670 direct differential fixtures, 24 paired steps and three actual four-generation chain pairs were byte-exact. No speedup is guaranteed for every run.

## Which entry point should I choose?

| Task | Qualified entry point |
| :--- | :--- |
| One audited training step from actual rows | [واجهة_تدريب_صفر_خام.برهان](واجهة_تدريب_صفر_خام.برهان), `train-rows-resident-single-zero-audit` (opt-in; earlier paths remain available) |
| Four consecutive sealed steps | [واجهة_تدريب_صفر_خام.برهان](واجهة_تدريب_صفر_خام.برهان), `train-chain-resident-single-zero-audit` (opt-in; `train-chain-resident-single-reuse` remains available) |
| First small network or learning experiment | [Portable runtime](جذوة_تشغيل.برهان) |

### Getting started with sealed training

Use the pinned seed in the [RC23 guide](أدلة/release-2.0.0-rc.23.md), invoke the interface in `coordinate` mode, inside a private non-shared directory. A sealed raw `model/` matching the contract is required. The request is one JSON header followed by a little-endian FP64 hexadecimal feature line and one-hot target line per actual row, in order.

- **Single step:** header fields `op=train-rows-resident-single-zero-audit`, `model_seal` (the actual seal), `workers=4`, `profile=first-math` for a step-zero model, `schedule=dynamic`, and `rows=64` for the qualified example. Prepare `plan`, `catalog`, `next`, `gradient`, `updated`, `map0..map63`, and catalog subdirectories `0..24` per the [interface evidence](أدلة/single-zero-audit-training.md). Do not overwrite existing files.
- **Four-step replay:** `op=train-chain-resident-single-zero-audit`, `model_seal`, `workers=4`, `profile_policy=compensated`, `schedule=dynamic`, `rows=64`, `steps=4`. Supply the same rows once, prepare `chain` and `chain0..chain3`, each step's private directories as above plus its sealed model link directory. [Chain contract and actual evidence](أدلة/single-zero-audit-training.md). Final success requires the chain seal; a rejected later generation preserves the preceding sealed generation.

The new route is opt-in, not faster in every run; the earlier operations remain available in the same interface. Qualified example: 1,622,016 connected parameters, 64 actual rows, four local workers. Do not assume arbitrary seed compatibility or enlarged limits. Power-loss durability and concurrent external writers are not qualified.

### Advanced and historical paths

- [Ordered accumulation](واجهة_تدريب_خام_تراكمي.برهان), [historical RC7 fast packed map](واجهة_خرائط_محزومة_سريعة.برهان), [atomic receipt](واجهة_إيصال_جلسة_ذري.برهان) within their own envelopes.
- [V2 normalization](واجهة_تهيئة_بيانات_متسعة.برهان), [AdamW interface](واجهة_تصنيف_آدم.برهان), [sealed staged raw training](واجهة_تدريب_خام_مرحلي.برهان).
- [Streaming inference service](واجهة_خدمة_جلسة_متدفقة.برهان), [strict client](واجهة_عميل_جلسة_متدفقة.برهان), [small duplex service](واجهة_خدمة_تصنيف_ثنائي.برهان).
- Stable and portable entry points below; the independent packed expert bank has a separate qualification envelope.

## Previous entry points and dependencies

The pinned MIT Masfufa source is vendored here; no private repository or separate account is needed to resolve it. Use the separately pinned Burhan compilers in the [1.2.0 setup guide](أدلة/release-1.2.0.md). Existing 1.1.0 paths retain their compiler pins; the bank uses a specific native extension. [Running tests](اختبارات/README.md) · [Ecosystem review](أدلة/ecosystem-2026-12-26.md).

| Entry point | Use |
| :--- | :--- |
| [`جذوة_تشغيل.برهان`](جذوة_تشغيل.برهان) | Portable tensor, autodiff and training |
| [`جذوة_أصلية.برهان`](جذوة_أصلية.برهان) | Native Linux x86-64 FP64 training and checkpoints |
| [`جذوة_رسم.برهان`](جذوة_رسم.برهان) | Portable graph runtime |
| [`جذوة_رسم_أصلية.برهان`](جذوة_رسم_أصلية.برهان) | Native FP64 graph runtime |
| [`جذوة_تدفق.برهان`](جذوة_تدفق.برهان) | Sharded layers and file-backed flow |
| [`واجهة_دفعات.برهان`](واجهة_دفعات.برهان) | JSON batch matmul and explicit backward |
| [`واجهة_طبقة_ملفية.برهان`](واجهة_طبقة_ملفية.برهان) | Real FP64 ingest, initialize, train and checkpoint |
| [`واجهة_تدفق_ملفي.برهان`](واجهة_تدفق_ملفي.برهان) | Flow, resume, audit and strict publication |
| [`واجهة_بنك_ثنائي.برهان`](واجهة_بنك_ثنائي.برهان) | Independent expert bank, one-row SGD, strict sealing |
| [`واجهة_بنك_موحدة.برهان`](واجهة_بنك_موحدة.برهان) | Resident worker, shared strict publisher and bounded node-range candidate |

### Portable graph example

```burhan
استورد "جذوة_رسم.برهان"

اجعل خطة = محرك_خطة([[2،3]،[3،2]]،[["ضرب"،0،1]]،2)
اجعل مزود = محرك_اختر("CPU"،"FP64-ordered"،باطل)
اجعل أ = [2،3،[1،2،3،4،5،6]]
اجعل ب = [3،2،[7،8،9،10،11،12]]
اجعل ر = محرك_نفذ(مزود،خطة،[أ،ب])

اطبع_سطر ر
```

Numerical output: [58,64,139,154]. Native IEEE/vector use is explicit; the portable and native graph providers are mutually exclusive imports.

## Repository layout

- Root: public entry points and compatible library module imports.
- [اختبارات/](اختبارات): Burhan tests and their helpers.
- [اعتماديات/](اعتماديات): pinned Masfufa dependency and license.
- [أدلة/](أدلة): qualification evidence, measurements and operational contracts.

## Qualified operating envelope and performance

| Measure | Result |
|---|---:|
| Parameters in one sharded layer | 4,259,840 |
| Physical base rows | 2,048 |
| Explicit repetition of the same batch | 128× |
| Logical expanded rows | 262,144 |
| Logical parameter-row products per SGD update | 1,116,691,496,960 |
| Maximum absolute weight discrepancy against PyTorch FP64 | 6.938893903907228e-18 |
| Prior → optimized file pipeline, same sealed model and data | 902 → 246 s |
| Prior → optimized peak RSS per worker | 77,772 → 43,736 KiB |

[Full numerical verification](أدلة/trillion-repeated-flow.md) · [Measured speed and memory](أدلة/operating-efficiency.md). The trillion figure measures logical repeated-batch work, not distinct rows or a trillion materialized Jadhwa operations. The earlier physically expanded tiled PyTorch reference took 181.385 s. In the [newer comparison](أدلة/comparison-1.1.0.md), the mathematically equivalent compressed PyTorch baseline took 10.117 s including verification but without sealed publication. Neither has the same execution/publication contract as Jadhwa's 246 s file pipeline; neither is a matched speed ratio. No generalized superiority or qualified GPU/TPU/NPU training is claimed. The previous layer/flow ceiling is unchanged; the local packed bank has a separate qualification envelope.

[Previous release 1.0.0](أدلة/release-1.0.0.md) · [Changelog](CHANGELOG.md) · [Evidence](أدلة) · [Masfufa license](اعتماديات/مصفوفة-LICENSE.txt).

**Historical 1.1.0 release gate:** 105 successful test programs and one expected overflow rejection; the public CLI repeated the full qualified update in 246 seconds with all 4,356 destination files byte-identical and the independent FP64 gate passed. [Qualification evidence](أدلة/release-1.1.0-rc.1-tests.json).

[1.1.0 competitor comparison](أدلة/comparison-1.1.0.md): five warm rounds on two workloads and three compressed full-shape runs per reference, including numerical parity and explicit performance limitations.

## Local physical billion-parameter bank (1.2.0)

[Setup and release scope](أدلة/release-1.2.0.md) · [Physical billion evidence](أدلة/billion-packed-bank.md). **1,000,000,000 independent physical FP64 parameters** were updated, sealed and independently verified in one experiment across 1,000 linear experts, one SGD step on one synthetic row per expert. Maximum weight discrepancy against PyTorch: 6.938893903907228e-18; post-update loss difference: zero; 998,714,197 bit-identical values. Two generations occupy 16 GB raw across 2,000 physical payload files.

The trillion-address space is not materialized storage. Bank plans are capped at 1,000 experts and four distinct real local storage roots per generation, on one CPU host with exclusive file ownership during execution. This envelope is not a connected billion-parameter model, is separate from the earlier connected-layer bound, and does not qualify accelerator training, distributed publishing or power-loss durability. Historical 64M, 128M and loopback research evidence remains available; the network transport is not shipped in this release.
