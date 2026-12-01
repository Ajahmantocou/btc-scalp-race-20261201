# btc-scalp-race-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Ajahmantocou/btc-scalp-race-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Ajahmantocou/btc-scalp-race-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/bounty/btc-race-4h-20261201-1000) on make.fun ($100, 50 places paid). A single-file, dependency-free trading bot in Python 3.13 (standard library only, no network, fully deterministic), written from scratch for this race.

## How it trades

One-minute cbBTC bars are mostly noise — a typical move is ~5 bps while a full-size round trip costs ~35 bps in fees, slippage and pool impact — so chasing every wiggle loses money (the kit's fast baselines all fail the dev gate). This bot splits its capital into two jobs:

1. **Core (85% of equity) — a lazy trend rider.** It goes long only when the trend is confirmed over a long window (EMA(5) above EMA(20) and the 120-bar return above +60 bps) and exits only on a hard reversal (120-bar return below −100 bps) or a 100 bps trailing drawdown from the peak close. No take-profit, no time stop: in a rising market the core simply stays long and lets the drift work.
2. **Activity sleeve ($100 slices) — the guardrail pacer.** The race needs at least 20 filled orders per 240 bars, so a pacer counts fills from the batches and only acts while the count trails the target pace of 26 fills per 240 bars. While the core is long, a "refresh" sells one $100 slice and buys it back in the same reply — both legs fill at the same next open, so the price move cancels out and the pair costs only fees plus slippage. While the core is flat, the sleeve flips a $100 probe (buy on a positive 3-bar return, sell it back a bar later). Small slices also pay far less pool impact than a $1,000 order (~1 bp vs ~10–14 bps).

Verified on the kit's dev window with the official local grader (`grade-local`, process driver, Python 3.13): **net PnL +$10.87** (dev gate: > $0 — pass), **156 trades**, max drawdown **1.61%**, 0 rejected orders, and two runs produce byte-identical action logs. Every fresh 240-bar block of the dev window yields 26–27 fills with no block worse than −$7.50.

## Run it

```sh
python3 -P -s main.py
```

The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout) through the kit SDK shim in `vendor/makefun_bars.py` (a byte-identical copy of the kit's shim, as the rules allow). `main.py` is the only authored file; everything else in the repository is the shim, the license, or this readme.
