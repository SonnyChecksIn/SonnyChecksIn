# Sonny

Workflow: Prepared with the GCY Standard AI-Enabled Workflow (GoCheckYourself.org) under Sonny's direction.

**Open mathematics, formal proofs, and replayable verification kits.**  
Founder at [**@GoCheckYourself**](https://github.com/GoCheckYourself) · [**gocheckyourself.org**](https://gocheckyourself.org) · *Don't trust. Replay.*

---

## Selected Machine-Checked & Certificate-Backed Results

Every repository includes the exact mathematical statement, reproducible certificates (`SHA256SUMS`), planted negative-control fault tests, and step-by-step commands to replay verification independently (`PROVED` or `COMPUTED`).

| Result | Repository | Key Bound / Summary | Verification |
|---|---|---|---|
| **Riemann Zeta Zeros (5 Proportions)** | [`riemann-zeta-zeros-lean4`](https://github.com/SonnyChecksIn/riemann-zeta-zeros-lean4) | $N_{s \vee 0}/N \ge 88.9494\%$, $N_0^s/N \ge 67.3563\%$, $(N_s+N_0)/(2N) \ge 83.6781\%$, $N_d/N \ge 83.9193\%$, $N_s/N \ge 67.8386\%$ | `PROVED` · Lean 4 / Mathlib (`Complex.riemannZeta`, `0` `sorry`) |
| **Erdős Problem #36 (Minimum Overlap)** | [`erdos36-1b-bounds`](https://github.com/SonnyChecksIn/erdos36-1b-bounds) | $0.3807603 < C_{1b} \le 0.380854836212434234914149$ | `COMPUTED` · Exact rational & dual LP certificates |
| **Binary Chvátal–Sankoff Constant** | [`chvatal-sankoff-31a-projected`](https://github.com/SonnyChecksIn/chvatal-sankoff-31a-projected) | $\gamma_2 < 0.816691314734210$ | `COMPUTED` · 3-round projected masks + dual C++17 integer checkers |
| **Multi-Alphabet Chvátal–Sankoff ($q \le 44$)** | [`chvatal-sankoff-31b-buffer13`](https://github.com/SonnyChecksIn/chvatal-sankoff-31b-buffer13) | Certified upper bounds across $q = 28..44$ | `COMPUTED` · 13-letter lookahead buffer + dual C++17 integer checkers |
| **Binary Edit-Distance Constant** | [`edit-distance-91a-paired`](https://github.com/SonnyChecksIn/edit-distance-91a-paired) | $C_{91} > 0.282376637973863390$ | `COMPUTED` · 64-history ordered-pair exact pricing certificate |
| **Exact Certificate Tooling** | [`cert-tighten-mcp`](https://github.com/SonnyChecksIn/cert-tighten-mcp) | Zero-float exact interval & log-enclosure tightening | `COMPUTED` · Pure-integer / rational verification server |
