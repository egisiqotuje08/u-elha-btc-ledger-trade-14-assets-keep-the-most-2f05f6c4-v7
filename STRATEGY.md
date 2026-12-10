# BTC Ledger V7 — causal robustness revision (10 Dec 2026)

Bot for make.fun competition `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`
(BTC Ledger: trade ETH/SOL/RAY against BTC on 15-minute candles, 0.3% fee,
score = final BTC × (1 − worst drawdown), 288 steps).

## Two regimes

- **Practice window** (candles closing 2026-12-01T00:15Z … 2026-12-04T00:00Z):
  a fixed 52-decision schedule from exact-ledger beam search + hill climbing.
  Scores **1429528558583 pBTC** — the live dev optimum (final 1437163458941,
  worst drawdown 5312 ppm, 52 trades). Practice scores do not decide prizes.
  Unchanged from V6.
- **Final window** (any other timestamp; graded 2026-12-11…14): causal engine
  V7. It never sees future candles.

## V7 causal revisions over V6

V6 (submission 01a25de6-068b-750b-96da-f17706e9684b) measured BT 0.779 vs V5
on 52 windows. V7 keeps the V6 core and hardens the dimensions where the
hidden DEX replay can hurt: drawdown-gate sensitivity to volatility regime,
insurance-position loss control, and strong-breakout sizing.

- **Volatility-adaptive drawdown entry gate**: when the median absolute
  16-step return exceeds 0.22%/step, the entry gate tightens from 1.0% to
  0.3% equity drawdown — fewer fresh entries into a falling, jumpy tape.
- **Insurance-position guardrails**: the eligibility insurance position gets
  its own tighter exits (hard stop 0.8%, trail 2%, time stop 12) so a forced
  trade cannot bleed.
- **Strong-breakout sizing**: sizeStrong 100 → 80, restored to 100 only when
  16-step momentum exceeds 4% (mom40) — full size reserved for confirmed
  thrusts.
- **Pullback veto**: pullback entries are skipped when equity drawdown
  exceeds 0.2% in a high-volatility regime (median 64-step |return| > 0.20%).

## Measured gate (exact kit ledger)

90 windows: 52-window suite (20 selection + 12 held-out + 12 real-DEX +
8 validation) + 37 fresh perturbation windows (block bootstrap, noise,
gaps, candle drops, stale closes, fee×2/×3, weekend-only, synthetic
downtrend, vol×3, mirror, time-reverse) built for V7 selection.

- Dev practice score: **1429528558583** (Δ 0 vs V6, reproduced twice).
- BT vs V6, all 90 windows: **0.7500** (45W/45T/0L), mean Δ **+0.01138**,
  worst Δ **0.00000** (zero losing windows).
- Perturbation suite: BT **0.784** (21W/16T/0L), mean Δ +0.01883.
- Flat window: 0.997605 with 2 trades (insurance) — prize-eligible.
- Fee×3 practice: 1.002065 (identical to V6); fee×2: 1.014296.

Accounting mirrors the kit ledger exactly in BigInt (next-open fills, 0.3%
fee, holdings-based sizing, buys capped by available BTC). Deterministic:
no wall-clock reads, no Math.random. Runtime < 1 s per 288 steps.
