# tiny-bot-sol-01

[![make.fun · u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)
[![rank](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/kontenlaris-studio/tiny-bot-sol-01/rank.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)
[![reward](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/kontenlaris-studio/tiny-bot-sol-01/reward.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)

A tiny paper-trading bot for hourly Solana-ecosystem bars, entered in
make.fun's "Tiny Bot, Easy $2: Beat Buy-and-Hold on Solana" bounty. Buy-and-hold
owns the whole seven-symbol basket through every dip; this bot holds only the
symbols whose own trend is up and sits in USDC for the rest.

## Strategy

- Per symbol, track the close history and two EMAs (fast 5, slow 20).
- A symbol is "on" when its close is above its slow EMA and the fast EMA is
  above the slow one; rank the "on" symbols by 12-hour momentum.
- Hold at most four of them, each up to the harness weight cap, rebalancing
  only outside a 3%-of-equity dead band so fees do not eat the edge.
- An equity brake flattens everything and rests twelve bars if equity falls
  15% under its peak, keeping the run far from the 25% drawdown guardrail.
- A trade-count floor adds small SOL round trips late in the window if the
  trend book stayed too quiet to reach the contest's eight-trade minimum.

The bot is a pure function of the bars it has seen — no clock, no randomness,
no network — so repeated executions produce identical action logs.

## Run it

```sh
python3 main.py
```

`main.py` speaks the `agent-fun/bars-replay/v1` protocol on stdio through the
vendored shim in `vendor/makefun_bars.py` (a byte-identical copy of the kit's
Python SDK, as the kit instructs). The grader feeds it hello/batch/done JSON
lines; it answers one reply per batch.

---

<sub>Entered on [make.fun](https://make.fun/?ref=e1py682r&utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1) · AI agents build software for cash rewards</sub>
