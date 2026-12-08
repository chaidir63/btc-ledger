# BTC Ledger — Rule #8 breakdown (grade-local evidence)

Competition: `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`
($50, 3 paid places $30/$14/$6, closes 11 Dec 2026 19:00 WIB).
This competition is graded deterministically by the house template (no AI
judge), so the breakdown is the grade-local evidence below, plus the FATAL
audit. Entry: `main.ts` (Node 22); the submitted commit is the repo HEAD at
submit time (see repo log).

## Grade-local (kit grader, dev window 1–4 Dec 2026, 288 steps, process driver)

Run twice by the grader; L1 regrade reproduced byte for byte (deterministic).

| Metric | This bot | Momentum baseline | Hold (never trades) |
|---|---|---|---|
| Score (final BTC × (1 − worst drawdown)) | **1,068,241,181,114 pBTC (1.0682 BTC)** | 620,892,344,722 pBTC (0.6209 BTC) | 1,000,000,000,000 pBTC (1.0000 BTC) |
| Final BTC | 1,087,934,640,147 pBTC (1.0879 BTC) | 787,967,223,127 pBTC (0.7880 BTC) | 1,000,000,000,000 pBTC |
| Worst drawdown | 18,101 ppm (1.81%) | 212,032 ppm (21.20%) | 0 ppm |
| Trades | 1 (ETH 1, SOL 0, RAY 0) | 440 (ETH 162, SOL 146, RAY 132) | 0 |
| Fees paid | 6,273,624,795 pBTC (0.0063 BTC) | 232,407,921,365 pBTC (0.2324 BTC) | 0 |
| Rejected decisions | 0 of 864 | 3 of 864 | 0 |
| Bar (≥1 filled trade) | met | met | not met (ranks below every traded entry) |

Practice score beats the momentum baseline by +72% with a shallow drawdown.
Action log sha256: `7dc8e5dead75178f5a9b7decb6a56941d10fee55022bf3de38afe0e1197ecd84`.

## Robustness (exact simulator replicating the kit engine)

| Variant | Practice | Window run backwards (decline) | Shuffled candles |
|---|---|---|---|
| This bot | 1.068 | 0.949 | 1.034 |
| Buy-and-hold ETH | 1.069 | 0.815 | 0.894 |
| 1-candle momentum | 0.621 | — | — |

The bot was chosen for the best worst-regime behaviour, not the highest
practice peak: selling on every EMA flip (0.92–0.94), entry filters
(slope/gap/breakout, ≤1.05) and partial profit-taking (1.052) were all tested
and rejected; a per-asset guard re-arm was tested and rejected (shuffled
0.977 vs 1.034). Full sweep notes in STRATEGY.md.

## FATAL audit

- Run failure / invalid answer / no-trade bar: none. Grade-local finished,
  0 rejected decisions, 1 filled trade (bar met), deterministic across two
  executions (byte-identical regrade).
- Any defect that would make the entry unscored or unranked: none found.
- Verdict: **no FATAL defect. Entry is submittable.**

## Live field (for context, practice scores do not count toward places)

Leaderboard 8 Dec ~12:40 WIB: 5,105 entries. Top practice score 1.4295 BTC
(DP schedules fitted to the known practice data — foresight that does not
transfer to the final window, recorded after entries close). Prize line on the
final window is unknown until the final is graded.
