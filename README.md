# tiny-bot-sol-01

[![make.fun · u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)
[![rank](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/kontenlaris-studio/tiny-bot-sol-01/rank.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)
[![reward](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/kontenlaris-studio/tiny-bot-sol-01/reward.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)

A tiny paper-trading bot for hourly Solana-ecosystem bars, entered in
make.fun's "Tiny Bot, Easy $2: Beat Buy-and-Hold on Solana" bounty. Buy-and-hold
owns the whole seven-symbol basket through every dip; this bot trades only on
events — it buys a symbol when its fast average crosses above its slow one and
leaves the position alone until an exit event.

## Strategy

- Per symbol, keep two EMAs (fast 8, slow 21), each seeded by the plain mean
  of its first closes, so no signal exists until a symbol has 21 bars of
  history; warm-up bars build that history for free.
- Enter once, at the harness weight cap, on the bar the fast average crosses
  above the slow one. When several symbols cross on the same bar, the open
  slots (at most four positions) go to the strongest 12-hour momentum first,
  and a fresh entry is skipped for a bar after a one-hour jump over 12%.
- Exit on the cross back down, on a 15% stop under the position's cost, or
  on a 35% take-profit over it. No topping up, no rebalancing churn.
- A portfolio brake flattens everything and rests twelve bars if equity
  falls 15% under its peak, keeping the run far from the 25% drawdown
  guardrail.
- A trade-count floor adds small SOL round trips late in the window if the
  event book stayed too quiet to reach the contest's eight-trade minimum.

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
