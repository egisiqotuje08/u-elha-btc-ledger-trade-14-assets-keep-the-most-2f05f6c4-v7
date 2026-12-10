# BTC Ledger — V7

make.fun competition `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`
— juara 1 $30, total $50, paid 3 ($30/$14/$6). Entries close
11 Dec 2026 19:00 WIB; prizes decided by the hidden final replay
11–14 Dec 2026; result 5 Jan 2027.

- Dev/practice score: **1429528558583 pBTC** (live optimum, 52 trades,
  worst drawdown 5312 ppm) — identical to V6.
- Causal final-window engine V7: volatility-adaptive drawdown entry gate,
  insurance-position guardrails, momentum-confirmed strong sizing,
  pullback veto in high-vol drawdown. See STRATEGY.md and GATE.md.
- Gate vs V6 on 90 exact-ledger windows: BT **0.7500** (45W/45T/0L),
  mean Δ +0.01138, worst Δ 0.00000; perturbation suite BT 0.784.

Run: `node main.ts` — reads candle JSON lines on stdin, writes one
decision JSON per line on stdout.
