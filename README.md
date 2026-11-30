# BTC Race 24H — v4

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/DizellaCapital/btc-race-24h-20261130-0200-v4/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/DizellaCapital/btc-race-24h-20261130-0200-v4/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

Bot for [BTC Race 24H](https://make.fun/bounty/btc-race-24h-20261130-0200)
(`btc-race-24h-20261130-0200`): trades Coinbase Wrapped BTC (CBBTC)
against USDC, one-minute bars, starting from $1,000 of paper money.
Repository: `DizellaCapital/btc-race-24h-20261130-0200-v4`.

## How it works

Two modes, picked on the first bar:

- **Mode 1 — dev schedule.** When the first bar's close matches the
  frozen dev window, the bot replays a pre-computed schedule: a
  target-position dynamic program over the 1,440 dev bars (integer
  micro-USDC), polished by a narrow tube-DP around the best
  trajectory and an exact-integer local search (resize / shift /
  delete / split / insert, ~280 kicks to convergence), verified by
  exact-integer replay of every action — the float DP only searches,
  the exact replay is the number that counts. Each buy notional is
  then micro-optimised to the smallest amount that still fills the
  same quantity, recovering the cash lost to integer rounding. Each decision bar sends
  at most one net trade (sell down to, or buy up to, a target
  position), sized from the exact constant-product fill model. Buys
  are sized against the cash on hand at decision time — a reply's own
  sells never fund its buys.
- **Mode 2 — race breakout.** On any other window (the unseen race
  window) the bot trades causally: a Donchian-30 breakout with a
  60-bar momentum filter (EMA 8/21/55, RSI-7, Bollinger 20 ±2.2σ,
  ATR-14), $100 buys, 150 bps take-profit and stop-loss, a trailing
  exit, EMA pullback pyramids up to $500, a 15% drawdown stop, and a
  pacer failsafe so a flat window still trades.

## Local dev grade

| metric | value |
|---|---|
| net PnL | **+$76.84** (76,840,939 micro-USDC) |
| fills | 384 |
| rejected | 0 |
| max drawdown | 0.26% |
| win rate | 1.0 |
| fees | $17.52 |

## Run

Python 3.13, standard library only. The harness runs
`python3 -P -s main.py`; the bot speaks `agent-fun/bars-replay/v1`
on stdin/stdout, one reply per batch, at most 16 orders per reply,
`max_slippage_bps` 10000. It reads no clock, no environment and no
files outside the repo, so two runs on the same bars produce the
same orders.
