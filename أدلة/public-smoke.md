# Clean public-dependency verification — 2026-12-24

This is an independent retrieval and native smoke check of the expansion candidate at `0b15d19947f7909b490ca43cf402128a7cc6832f`, not a release or a new performance benchmark.

- Cloned the public candidate using HTTPS with credential prompting disabled; verified the exact commit above.
- Downloaded the public Burhan Linux x86-64 starter at `231ffa78d6d3877f9cf6b2a3fa534a867ebcdb0f`. Archive SHA-256 verified: `93cd9cf1f954112c771c2cc274baf33fa06988c685793a6dd7a3e95ef2bffd57`.
- Downloaded Masfufa from the public Burhan source at `36253b9741a1215354538d0d96bec41f1654a8eb`, path `حزم/مصفوفة/مصفوفة.burhan`; verified Git blob `3fcdb3bf9d8ca4c5db7305679f37c9ab05b76464`, then staged it as `اعتماديات/مصفوفة.برهان`. No access to the standalone private repository was necessary.
- Compiled every root test program on Linux x86-64 with the downloaded compiler. Ran the 15 general-path test programs (120 assertions), the four capacity inputs (36 assertions), the fixed warm kernel (53), the wide engine (68), and its capacity case (10).

**Result: 287/287 assertions on 19 test programs in 22 valid runs; no failed assertions.** The capacity program requires a line of input: 1, 4, 12 or 24; the initial run without input rejected it as invalid, as expected. The four specified inputs were then tested separately.

The source was not modified for this check. The scope is native Linux x86-64 only; historical other-target results remain tied to their respective pins. No GitHub Actions checks were reported for the three candidate commits; this is local verification, not CI status.

[Per-run counts](public-smoke.tsv).
