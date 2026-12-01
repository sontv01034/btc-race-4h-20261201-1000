# BTC scalp race bot — btc-race-4h-20261201-1000

[![bounty](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A trading bot for the [make.fun](https://make.fun/bounty/btc-race-4h-20261201-1000)
BTC scalp race: it trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by
minute, on 1-minute on-chain bars, starting with $1,000 of paper money. It
speaks `agent-fun/bars-replay/v1` on stdin/stdout (`node main.ts`).

## Why this design

The replay fills every order at the next bar's open and charges about 26 bps
for a full-size round trip, while the median 1-minute move is only ~3 bps, so
1-minute noise cannot pay for itself. The edge lives in the slow moves:
hourly swings of 30–140 bps. The bot therefore trades three layers that all
ride the same slow trend at different speeds, each tracked separately because
they share one account position:

- **core** — 55% of equity, 1-minute closes, EMA(50) over EMA(250), 120 bp
  trailing stop. Catches the multi-hour rallies; the profit engine.
- **swing** — 30% of equity, 1-minute closes, EMA(20) over EMA(80), same
  120 bp trailing stop. Re-enters sooner after pullbacks.
- **micro** — $120 fixed size, 5-bar momentum: buys when the last 5 closes
  rose more than 8 bps, exits when they fall 8 bps or after 22 bars. Near
  break-even on its own; it keeps the bot trading through quiet stretches so
  the race's 20-trade bar is met. Small size also pays far less price impact
  than a full-size order.

Both trend layers enter and exit in slices (TWAP-style, 3 slices for core,
2 for swing, one slice per bar). Small slices pay less price impact than one
full-size order, and each filled slice is a real trade.

The race window is only 240 bars and the harness sends no warm-up bars, so
the trend layers may fire once 60 (core) / 30 (swing) closes are in, long
before their slow EMAs are fully warmed. A core that waited for 252 closes
would never trade in the race at all.

## Local dev grade

Graded with the kit's own command (from the bounty kit directory):

```
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process
```

Dev window (24 h, 1,440 bars, frozen in the kit):

| metric | value |
| --- | --- |
| net PnL | **+$5.22** |
| trades | 169 |
| max drawdown | 2.21% |
| fees | $8.97 |

Net PnL above $0 passes the dev gate, so this entry races. In cold-start
240-bar slices of the dev window (the race-window shape) it makes 24–47
trades per slice, clearing the 20-trade bar with margin, at a max drawdown
far under the 25% cap.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only)
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim,
  copied byte-for-byte from the bounty kit
- `LICENSE` — MIT (`SPDX-License-Identifier: MIT`)

## Determinism

Signals come only from bar closes, never from the wall clock, the
environment or randomness, so two runs on the same data produce identical
orders.
