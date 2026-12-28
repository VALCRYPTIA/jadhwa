# RC55 — actual wide matched first-update comparison

2,085,120 independent connected parameters, 64 layers and two distinct rows. Three alternating pairs, same seed, four pinned CPUs (0–3), same actual cold sealed file-state and output contract. RC54 unconditional preflight versus RC55 selective preflight.

| Pair | RC54 seconds | RC55 seconds |
|---|---:|---:|
| 1 | 172.734 | 157.762 |
| 2 | 179.683 | 153.711 |
| 3 | 185.668 | 148.356 |
| Median | 179.683 | 153.711 |

14.45% lower median, 3/3 wins, all five bank-related digests and response seals byte-identical to the previously qualified first update. Only the first actual update was matched here; not an equal-audit peer comparison or a four-update qualification. The previous separate two-update observations remain documented in [RC55](release-2.0.0-rc.55.md). [Evidence](rc55-wide-matched-ab.json).
