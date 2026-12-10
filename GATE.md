# GATE — BTC Ledger V7 (10 Dec 2026)

Competition `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4` —
juara 1 $30, total $50, paid 3 ($30/$14/$6). Entries close
11 Dec 2026 19:00 WIB. Server-scored: score = final BTC × (1 − worst DD)
over 288 steps. Prizes are decided by the hidden final replay (11–14 Dec);
the practice/dev score does not decide prizes. A resubmit replaces the
installed entry (Force_Last semantics of the platform).

- Installed entry being replaced: V6, submission
  01a25de6-068b-750b-96da-f17706e9684b, commit fde8fbf (dev 1429528558583,
  prize_rank 16 live 10 Dec 11:47 WIB, field 7505 entries).
- Candidate: V7 = V6 causal core + volatility-adaptive drawdown entry gate
  (1.0% → 0.3% when median |16-step return| > 0.22%) + insurance-position
  guardrails (stop 0.8%, trail 2%, time stop 12) + strong sizing 80
  (100 only when momentum16 > 4%) + pullback veto (DD > 0.2% and median
  |64-step return| > 0.20%). Practice schedule unchanged.

## Method

Exact kit ledger replica (harness from kit harness-src). Suites:
20-window selection suite + 12 held-out + 12 real-DEX windows (GeckoTerminal
15m OHLCV of the exact pools in the rules, 30 Nov–10 Dec 2026) +
8 validation windows = 52 windows inherited from the V6 sprint, plus a
fresh 37-window perturbation suite built for V7 (block bootstrap, noise,
gaps ±5%, candle drops, stale closes, fee×2/×3, weekend-only, synthetic
downtrend, vol×3, mirror, time-reverse; fresh seeds never used in V6
selection). 16 candidate rounds (r1–r16); r14 winner z1-strong-mom40.

## Gate verdict (all required)

- (a) Dev score reproduced: **1429528558583**, Δ 0 vs V6, twice identical
  (deterministic), 52 trades, DD 5312 ppm. PASS.
- (b) BT vs V6 ≥ 0.75: all 90 windows **45W/45T/0L → 0.7500**;
  perturbation suite 21W/16T/0L → **0.784**; inherited 52 windows
  24W/29T/0L → 0.726 with zero losses. PASS (zero losing windows overall).
- (c) Worst Δ ≥ −0.0036: worst Δ **0.00000** across all 90 windows. PASS.
- (d) Flat eligible: flat score 997605035681 with 2 trades. PASS.
- (e) Fee×3 ≥ V6: 1.002065 = V6 exactly; fee×2 1.014296. PASS.

Mean Δ: all +0.01138, perturbation +0.01883, inherited +0.00617.

## Quad Control

1. CHECK: dev grade-local = 1429528558583 exact; gate table above from
   raw result JSON (results-r14-*.json, results-pert-r14.json).
2. RECHECK: independent rerun from raw harness (see RECHECK-V7.md in the
   sprint folder) — verdict recorded in LAPORAN-V7.md.
3. CROSSCHECK: live board 10 Dec — V6 prize_rank 16 at the tied optimum;
   dev tie-break carries no prize value, replay robustness is the only
   lever. V7 loses zero windows vs V6 on 90 windows including fresh
   perturbations; weakest V6 dimensions (quiet/down DEX windows, DD in
   jumpy regimes) improve by construction (adaptive gate + pullback veto).
4. FINAL: this repo, label "Submit ke-7"; V6 remains the rollback
   (commit fde8fbf, submission 01a25de6).
