# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/nindafahila/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/nindafahila/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A cbBTC mean-reversion bot for make.fun's "Race a BTC trading bot live for 24 hours" bounty: it trades Coinbase Wrapped BTC against USDC, minute by minute, on 1-minute on-chain prices with $1,000 of paper money. It buys all-in when the close dips at least 0.9% below the 90-minute moving average, sells when the bounce fades back to the average (after arming 0.6% above it), takes the rip at +1.0%, and stops out 0.8% below the entry fill; no new buys in the final 2 hours. On the published 24h dev window it scores +$11.14 net PnL after every fee, slippage and pool impact (2 trades, max drawdown ~0.8%), passing the dev gate — and the same parameters score +$17.57 on the 2026-11-18 race's dev window, a falling market.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout: one JSON line per minute bar in, one reply per batch out. No network, no clock, no randomness — a pure function of the closes seen so far, so two runs on the same data produce the same orders.

---

<sub>Entered on [make.fun](https://make.fun/?ref=xqemgw87&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
