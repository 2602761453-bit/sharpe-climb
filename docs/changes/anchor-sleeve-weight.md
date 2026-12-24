# Give the anchor sleeve the whole baseline book, and trust the reference more

The baseline book mixes the anchor sleeve (robust residual drifts, depth-weighted, with a
persistence-confidence multiplier) at 35% with the primary drift sleeve at 65%. On the public
samples the anchor sleeve is the stronger of the two: raising its share improves Sharpe
monotonically (0.35 -> 0.5 -> 0.65 -> 0.8 -> 1.0), and the same holds on the samples mirrored
(price inverted), which flips every drift's sign and so cannot be fitted by a directional bias.
This change gives the anchor sleeve the whole baseline book (`ANCHOR_W` 1.0), with its QP a
little more risk-averse (`ANCHOR_GAMMA` 12.2 -> 16).

The same direction appears twice more downstream, and this change follows it both times: the
execution layer's raw-head anchor becomes the pure baseline book (`RAW_HEAD_W` 0.5 -> 1.0) with a
slightly stronger pull toward it (`HEAD_ANCHOR` 0.2 -> 0.25), and the joint book weighs the
reference book more against its own forecast (`REFERENCE` 55 -> 90). The execution dead band
widens a little (`BAND` 1.4 -> 1.8), trading less where the expected gain does not clearly pay
the cost. Nothing else changes: same signals, same estimators, same decision times.

Evidence (tools/backtest.mjs). Public samples, 32 paths: Sharpe 6.70 for the head, 6.98 for this
change, a gain of 0.28 (path-cluster SE 0.13) at a return correlation of 0.987, gross 0.57
against 0.55, turnover 0.00289/h against 0.00297/h, and a gain of 0.33 at twice the trading
costs. The 32 samples plus their 32 mirrors: 6.75 against 7.02, a gain of 0.26 (SE 0.09),
0.31 at twice the costs. Each of the six parameter moves is individually non-negative on both
sets; the anchor share is the largest single step.
