# BTC Ledger — Strategy

## Goal

Keep the most BTC over 72 hours of 15-minute candles of ETH, SOL and RAY quoted
in BTC. Score = final BTC × (1 − worst drawdown). One BTC of paper money,
0.3% fee per trade, every trade at least 20% of total holdings, fills at the
next candle's open.

## What the data says

The practice window (1–4 Dec 2026) is flat for the first half (ETH +0.06%,
SOL −0.88%, RAY +0.39%) and a steady rally in the second (all +8–9% vs BTC).
15-minute moves are small (mean |return| 0.21–0.35%) against a 0.3% fee, so
every round trip must capture >0.6% just to break even. The 1-candle momentum
baseline churns 440 trades, pays 0.23 BTC in fees and scores 0.621. The
practice leaderboard's top entries (≈1.43) are dynamic-programming schedules
fitted to the known practice data — that foresight does not transfer to the
final window, which is recorded after entries close. This bot is built to
generalize, not to overfit practice.

## The bot

`main.ts` (Node 22, no dependencies, one file) is a trend-follower with an
exact mirror ledger and an equity drawdown guard:

1. **Trend entry.** Per asset, an 8-candle EMA above a 24-candle EMA with the
   close above the fast EMA is an uptrend. On the first uptrend signal the bot
   buys 100% of total holdings into that asset (the first asset to trend gets
   the money). It buys once and holds — it does not chase every candle.
2. **Trailing stop.** Once in, it tracks the highest close since entry and
   sells everything if the close falls 4% below it.
3. **Drawdown guard.** The bot mirrors the engine's ledger exactly (BTC
   balance, quantities, pending orders, all in BigInt with the same floors as
   the rules), so it knows its own equity at every line. If equity falls 2%
   below its peak it sells everything and stays out until equity has recovered
   above the trigger and 24 steps (6h) have passed since the guard fired.
4. **Cooldown.** After any sell it waits 8 steps before buying the same asset
   again, so a whipsaw cannot make it buy straight back into a falling knife.

## Why this shape (evidence, exact simulator replicating the kit's engine)

| Variant | Practice | Reversed window | Shuffled candles |
|---|---|---|---|
| 1-candle momentum baseline | 0.621 | — | — |
| Buy-and-hold ETH | 1.069 | 0.815 | 0.894 |
| This bot (EMA 8/24, buy 100%, stop 4%, guard 2%) | **1.068** | **0.949** | **1.034** |

Practice score 1.068 (final 1.088 BTC, worst drawdown 1.81%, 1 trade) beats
the momentum baseline by +72%. The guard costs nothing on practice (it never
fires — the practice path's worst drawdown is 1.81%) and is what keeps the bot
alive if the final window turns down instead: on the practice window run
backwards (a decline) it keeps 0.949 where buy-and-hold keeps 0.815, and on
shuffled candles 1.034 where buy-and-hold keeps 0.894. Selling on every EMA
flip was tested and rejected (0.92–0.94: churn eats the edge); entry filters
(slope/gap/breakout) were tested and rejected (they delay entry and lose
upside); partial profit-taking was tested and rejected (it cuts the rally).

## Determinism

No randomness, no wall-clock, no network. The only floats are the two EMAs
(IEEE-754 doubles, the same operations every run, so the two executions agree
exactly). All prices, balances and quantities are BigInt. The bot answers
every line, including malformed ones, with a hold, so it stays in lockstep.

## Limits respected

One decision per candle line, fills inferred from the next line's timestamp
(t + 15 min ⇒ filled at that open; later ⇒ rejected, no candle). A buy is
capped at the BTC balance less pending buy spend, so it is never rejected for
insufficient BTC. Exits before EOF never happen; nothing is written to stderr.
