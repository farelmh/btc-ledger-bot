# BTC Ledger — trend-gated bot (@farelmh)

Strategy: per asset (ETH/SOL/RAY, BTC-quoted 15m closes), buy 33% of total
holdings when EMA(8) closes above EMA(64), sell 100% on cross-under.
Warmup guard: if no trade sent by line 600, buy 20% once (eligibility bar:
>=1 filled trade).

Why: on practice window (2026-12-01..04) local replay scored 1.008
(final 1.0445 BTC, worst DD 3.46%), and in reversed/inverted stress windows
0.907-0.933 vs buy-and-hold 0.79-0.82. The 1-candle momentum baseline scored
0.62 on practice (fee bleed: 0.3% per flip). Fixed params, BigInt only,
no floats, one JSON decision per input line.

Honest limit: practice window was a strong uptrend vs BTC (+7..10%); slow
EMA may miss a short final spike. Chosen for drawdown-penalty score shape:
score = final x (1 - worst DD), so avoiding a big drawdown beats chasing
the last percent.

Run: `node main.ts` (stdin/stdout NDJSON protocol agent-fun/btc-ledger/v1).

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/farelmh/btc-ledger-bot/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/farelmh/btc-ledger-bot/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
Bounty: https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4
