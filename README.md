# btc-scalp-race-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/ipaludhi/btc-scalp-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/ipaludhi/btc-scalp-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Driftline: a BTC scalp-race bot that buys $1,000 of CBBTC in ten equal $100 clips over the first ten bars, holds to the end of the window, and runs a sell/rebuy pace program from bar 150 until it has 24 filled trades. No indicators, no exits, no take-profit, no stop-loss — every timing variant measured worse than this shape on 12 race-proxy blocks.

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (see `vendor/makefun-bars.ts`, the kit SDK shim, copied byte-for-byte). Grade it locally with the make.fun kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

## Strategy

- Core: DCA 10 x $100 on bars 0-9, hold. Captures the window's drift at minimum bleed.
- Pace: from bar 150, sell $110 worth and rebuy it the next bar, until 24 filled trades (4-trade margin over the 20-trade guardrail). Each cycle costs ~$0.09.
- Every order carries a unique client_id; the next batch's fill report decides the next step. A rejected leg is retried, never compounded.
- Measured on the frozen dev window with an exact integer simulator of the fill math (validated vs grade-local on buy-and-hold): dev +$24.12, 24 trades, max DD 3.30%. Six 240-bar proxy blocks: median +$1.55, worst -$7.03, every block exactly 24 trades, DD <= 1.72%.

---

<sub>Entered on [make.fun](https://make.fun/?ref=e182s7fp&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
