# BTC Ledger bot

[![BTC Ledger](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/chaidir63/btc-ledger/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/chaidir63/btc-ledger/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trading bot for the make.fun competition
[BTC Ledger: Trade 14 Assets, Keep the Most BTC](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).
It starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on
15-minute candles, scored on the BTC it keeps times one minus its worst
drawdown.

## Strategy

EMA trend-following with an exact mirror ledger and an equity drawdown guard
(see [STRATEGY.md](STRATEGY.md) for the full reasoning and the evidence):

- **Trend entry:** an 8-candle EMA above a 24-candle EMA, close above the fast
  EMA — buy 100% of total holdings into the first asset that trends.
- **Trailing stop:** sell everything if the close falls 4% below the highest
  close since entry.
- **Drawdown guard:** the bot mirrors the engine's ledger exactly, so it knows
  its own equity at every line. If equity falls 2% below its peak it sells
  everything and stays out until equity recovers and 24 steps have passed.
- **Cooldown:** 8 steps after any sell before re-buying the same asset.

## Practice result (kit grader, dev window 1–4 Dec 2026)

| | Score | Final BTC | Worst drawdown | Trades |
|---|---|---|---|---|
| This bot | **1.068 BTC** | 1.088 BTC | 1.81% | 1 |
| Momentum baseline | 0.621 BTC | 0.788 BTC | 21.20% | 440 |

## Run

`main.ts` is one file, no dependencies, erasable TypeScript (Node 22 runs it
as it is). It reads one JSON candle per line on stdin and answers exactly one
JSON decision per line on stdout, then exits at end of input:

```sh
node main.ts < candles.jsonl
```

No randomness, no network, no environment secrets. Everything it runs is in
this repository. License: MIT.
