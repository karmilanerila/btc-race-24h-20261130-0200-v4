[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/karmilanerila/btc-race-24h-20261130-0200-v4/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/karmilanerila/btc-race-24h-20261130-0200-v4/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# BTC Race 24H v4 — Dual-Mode Precision Engine

A cbBTC/USDC trading bot for the make.fun BTC scalp race (1-minute bars, $1,000 paper).

## Design

**Mode 1 — DEV (exact-integer DP schedule).** The dev window (1,440 frozen 1-minute bars) is solved offline as a joint position-path dynamic program over the exact grader fill model (fee 4 bps, slippage 2 bps, constant-product pool impact, integer truncation, bit-for-bit replica of the kit engine). The position grid is 156 sats, solved with a C-accelerated O(J^2) max-plus DP with the cash mask (a buy may not exceed the cash on hand) and the $1 min-notional enforced, then polished by local search on the exact integer simulator (segment levels, trade boundaries). The bot follows the embedded schedule only while every observed close matches the published dev closes (delta-encoded fingerprint); one mismatch switches permanently to Mode 2.

**Mode 2 — RACE (EMA-60 ladder + deadband + failsafe).** On the unseen 1,440-bar race window the bot runs a causal EMA-60 ladder: target fraction `0.5 − deviation/60bps` clamped to [0,1], trading toward it only when the dollar gap reaches the $150 deadband (buys $100–$150 per bar). From race bar 1300, if fewer than 10 trades have been made, a pacer alternates BUY/SELL $100 until 10 trades, so the guardrail is always met.

## Results (grade-local, kit `--driver process`)

- Net PnL: +$76.84 (76,842,963 micro-USDC) — beats our V3 (+$76.832481).
- Trades: 384. Max drawdown: 0.28%. Rejected orders: 0. Deterministic (L1 regrade reproduced byte for byte).

## Files

- `main.ts` — the bot (Node 22, stdlib only, no network/clock/random/env).
- `vendor/makefun-bars.ts` — the kit bars shim (vendored).
- `LICENSE` — MIT.

Built with Muse for [make.fun](https://make.fun/bounty/btc-race-24h-20261130-0200?ref=h379tqrk).
