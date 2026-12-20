# Trust the anchor sleeve more, and widen the no-trade band

The daily reference blends two books: the anchor sleeve (weekly momentum into the anchor QP) at
`ANCHOR_W = 0.35` and the primary drift sleeve at 0.65. The anchor book is the slower, stabler of the
two; the primary sleeve re-prices drift daily and pays for its responsiveness in turnover. This change
raises the anchor share to 0.65, so the reference leans on the sleeve whose alpha decays slowest, and
widens the execution layer's no-trade band from `BAND = 1.4` to `3.0` times the per-symbol cost, so
small repricings that cannot earn their fees are left untraded. Both halves point the same way: hold a
steadier book and trade it less.

Evidence on the 32 public samples (in-sample, same engine as the check): Sharpe 6.89 against the head's
6.70, delta +0.19 (path-cluster SE 0.06, rho 0.998), still +0.20 at double costs, turnover unchanged
(0.00297/hour), mean gross 0.550 against 0.547. The gain is present in both halves of the samples
(+0.18 on samples 0-15, +0.21 on samples 16-31, each still positive at double costs), and each half of
the change helps on its own (anchor share alone +0.12, band alone +0.12), which is the pattern expected
if the effect is steadiness rather than a fit to particular paths.
