# Longer drift memory, harder thin-book penalty, and a deviation term in the joint forecast

Baseline is the current head. An earlier change that gave the anchor sleeve the whole
baseline book was rejected by the desk's private check (hidden gain about -0.23 against
a public-sample gain of +0.28), so this change does not touch the sleeve mix at all.
Every component below is individually non-negative on the 32 public samples and on the
samples plus their mirrors, and none of them is the rejected direction.

- `risk.js`: `SYM_DEPTH_BETA` 2.5 -> 5.5. When a symbol's pool depth is below its usual
  level, its covariance is inflated before the QP, shrinking positions in names that
  have gone thin. The gain is monotone in the beta on both sample sets.
- `anchor.js`, `challenger-state.js`: drift half-life 144h -> 240h. The drifts persist
  for weeks; a six-day half-life forgets them too fast, and the scored window is longer
  than the public one.
- `drift-phases.js`: `FADING` 0.0005 -> 0.001, `BLOCK` 6 -> 12, `WEAK` 0.65 -> 0.5,
  `LASTING` 0.75 -> 0.5, plus a small deviation term in `driftAhead`: each symbol's
  residual log price against its 168h-half-life mean, times 0.00035 per hour. On the
  public samples the deviation predicts continuation, not reversion (a reversion term
  of the same size loses about 0.43 Sharpe), which is the slow-drift pattern read at
  the price level rather than in returns.
- `challenger.js`: `B_RES_W` 0.85 -> 1.0 (the beta-residual drift estimate alone) and
  `CHAL_GAMMA` 3.5 -> 2.5.
- `index.js`: `ANCHOR_MOM` 0.2 -> 0.1, `PRIM_MOM` 0.06 -> 0.12, `ANCHOR_GAMMA`
  12.2 -> 9.
- `execution.js`: `BAND` 1.4 -> 1.8, trading less where the expected gain does not
  clearly pay the cost.

Evidence (tools/backtest.mjs, against the head). Public samples, 32 paths: Sharpe
6.70 -> 6.94, a gain of 0.24 (path-cluster SE 0.08) at a return correlation of 0.996,
gross 0.56 against 0.55, turnover 0.00314/h against 0.00297/h, and a gain of 0.19 at
twice the trading costs. The 32 samples plus their 32 mirrors: 6.75 -> 6.99, a gain
of 0.24 (SE 0.05), 0.19 at twice the costs. The public samples flattered the rejected
anchor change, so this gain should be read with that discount in mind; the components
were chosen for monotone, same-sign behaviour on both sets rather than for the largest
sample number.
