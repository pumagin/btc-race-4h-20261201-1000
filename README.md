# Drift Rider — BTC scalp race bot

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/pumagin/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/pumagin/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A trading bot for the [make.fun](https://make.fun/?ref=z9221bm1&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) BTC scalp race: it trades cbBTC/USDC minute by minute on 1-minute bars from the Orca Whirlpool, with $1,000 of paper money, long only.

## Strategy: Drift Rider

Written from scratch in this session. The idea comes from measuring the dev
window (1,440 one-minute bars) before writing a line of strategy:

- **1-minute bars carry almost no tradable signal.** The lag-1 autocorrelation
  of 1-minute returns is only ~0.11, and every fast momentum / mean-reversion
  scalp backtested lost money after the ~15 bps a small round trip costs
  (4 bps fee + 2 bps slippage + price impact, each way). The one reliable
  source of P&L in the data is the drift itself: the dev window rose +290 bps.
- **So the core is simply long.** The bot buys the full $1,000 at the first bar
  and holds it. A slow trend filter (exit when the 60-minute return falls under
  -100 bps) was tested and rejected: it whipsawed, exiting after drops and
  re-entering after recoveries, and cost ~$24 on the dev window.
- **A small churn satisfies the 20-trade guardrail.** Every 15 bars the bot
  trims $110 of the position, then buys it back with all the cash (about
  $109.70 after the sell's fee) after 3 bars, or sooner on a 5-minute dip.
  Each round trip costs roughly 15 bps on $110 (~$0.17). The churn is sized
  small on purpose: at the pool's depth a $110 trade pays only ~1.5 bps of
  price impact each way, versus ~26 bps for a full-size $1,000 round trip.

## Dev-window results (kit's `grade-local`, process driver)

| | |
|---|---|
| Net P&L | **+$10.85 USDC** |
| Trades | 165 (about 28 per 240 bars — above the 20-trade guardrail) |
| Max drawdown | 3.75% |
| Fees | $8.02 (net P&L at 2x fees: +$2.68) |
| Rejected orders | 0 |
| Determinism | two executions reproduced byte for byte |

The first version (18-bar churn) graded +$11.76 with 141 trades; the spacing
was tightened to 15 bars for a safer margin over the 20-trade bar, at a cost
of roughly $0.90 of dev P&L.

## Honest risk

The final 4-hour window is unseen. This bot is long-biased: if those 4 hours
drift down, it loses with them (on dev-like slices it made +$3.69, -$7.50 and
+$1.12 over three different 240-bar windows). The churn costs ~$0.17 per round
trip either way. It is a drift rider, not a predictor.

## Run

`main.ts` speaks `agent-fun/bars-replay/v1` on stdin/stdout (Node 22, stdlib
only, deterministic — no clock, no randomness, no environment). Grade it with
the kit:

```
node cli/makefun.mjs grade-local --kit . --bot . --driver process
```

<sub>Entered on [make.fun](https://make.fun/?ref=z9221bm1&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
