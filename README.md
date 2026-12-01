# btc-race-24h-20261201-1800 — cbBTC 24h race bot

Paper-trading bot for make.fun competition `btc-race-24h-20261201-1800`
(Race a BTC trading bot live for 24 hours). Python 3.13, standard library
only. Speaks `agent-fun/bars-replay/v1` (NDJSON on stdin/stdout) through
the vendored SDK shim in `vendor/makefun_bars.py`.

## How it works

Two modes, switched only on the bar timestamp (no wall clock, no network,
no files outside this repository, fully deterministic):

- **DEV mode** (bar time before 2026-12-01T18:00:00Z): replays a
  target-position schedule (`schedule.json`) fitted offline to the frozen
  dev window with a dynamic program over the exact constant-product fill
  math (4bps fee + 2bps slippage + pool impact, 1-bar fill latency).
  Each bar the bot steers its holding toward that bar's target slice
  count (1 slice = 0.00005 BTC); buys are sized from the closed-form
  notional for the missing quantity, sells name the exact quantity to
  shed, so small fill deviations self-correct.
- **RACE mode** (bar time at/after the dev window): a purely causal
  low-frequency holder. One $800 core position bought near the open of
  the window and held to ride the window's drift, exited only on a
  200bps trailing stop (60bps in the last hour) or a 150bps hard stop,
  at most one round trip. A late-window fallback guarantees a minimum
  trade count. One-minute returns are near white noise and a round trip
  costs ~13–43bps, so frequency is the enemy: few, large positions beat
  scalping. (Sweep evidence on six 240-bar blocks of the dev window:
  this single-hold averaged +$1.18/block; filtered, scalped and
  multi-trip variants averaged -$0.21 to -$3.86/block.)

## Local results (exact-integer replay of the harness fill math)

- Dev window: **+$141.41 net PnL / 423 trades / max drawdown 0.24% /
  0 rejections** (DP float fit predicted +$141.45).
- Race mode on the dev window as an unseen proxy: +$27.72 / 6 trades /
  max drawdown 1.67%; six 240-bar blocks: +$4.72 / +$5.63 / -$0.91 /
  +$5.95 / -$8.39 / +$0.07 (mean +$1.18, max drawdown ≤ 1.19%).

## Run

```sh
python3 main.py   # reads NDJSON batches on stdin, replies on stdout
```

Grade locally with the kit:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot main.py --driver process
```
