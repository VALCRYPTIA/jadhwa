# 2.0.0-rc.65 — three actual consecutive connected updates at 8,340,480 parameters

256 connected layers, four 64-layer sectors, 180-wide, two distinct rows, 8,340,480 independently stored FP64 parameters. Third actual update starts from verified RC64 generation two W/M/V. This is 16,680,960 parameter-row products per update, 50,042,880 across three actual updates (not independent parameter count).

Stages 604/605: two independent actual executions, 578.743 and 649.344 seconds, separate observations not A/B. All five raw banks (G-high/G-low/W/M/V) and publication response bit-identical. Fresh Decimal80/160 mathematical G and W each match all 8,340,480 cells bit-for-bit and conditional W/M/V match all 25,021,440 cells bit-for-bit, zero outside 7×10⁻¹⁸. Fixture SHA-256 9c2b65307973ba33419ba66b9681718a397cf1eda8194c07b5274013ad099bb0; response SHA-256 1c89ce201f4920294b3259de6fc4c15f01dda229fa4bfdb27cbab2be6d0cad08.

Stages 611/612: fourth actual attempt from that verified generation three with the original high-rate 0.02 fixture failed closed on both builds (status 1, forward execution / sector child framing). Zero stdout, zero output files, every original input bank hash unchanged; identical input root. Observed 24.233 and 24.952s. No fourth update is claimed; no cap or numerical guard is relaxed. This is evidence of rejection on that fixture, not proof of the underlying cause. [Raw evidence](rc65-four-sector-third.json).

## Separate optional performance profile

Combined SHA and contiguous variance decode on CPU8, 524,288 independent parameters × two rows, balanced four-arm four-round actual update benchmark. Medians: baseline 43.279236s, variance 35.745804s, SHA 30.282911s, combined 22.049674s (49.05% lower than baseline and 27.19% lower than fastest isolated median). Combined wins all four rounds vs every arm; all sixteen actual outputs and receipts exact. Independent builds and 24 small actual updates, eight sector guards. No default activation. [Raw evidence](combined-sha-variance-524k.json). SHA-only 2.085M median 195.259→142.907s (26.81% lower, 3/3 matched exact). [Medium evidence](native-bounded-long-sha-medium.json). Combined medium comparison not yet complete.

RC63 separate lower-rate 4.17M four-update proof and peer comparison remain qualified. Fresh high-rate 8.34M peer trajectory comparison is in progress, not a universal speed or cross-engine W parity claim. CPU x86-64 only, stable 1.2.0 unchanged.
