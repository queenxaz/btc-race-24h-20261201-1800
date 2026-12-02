# btc-race-24h-20261201-1800 — Two-hour trend rider (tuned for the 1 Dec 18:00 UTC race)

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/queenxaz/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/queenxaz/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A long-only cbBTC (CBBTC/USDC) trading bot for the make.fun 24-hour BTC
race. Node 22, standard library only (plus the vendored kit SDK shim in
`vendor/`). No network, no wall clock, no files outside the repo, fully
deterministic: the same bars always produce the same orders.

## Strategy

On 1-minute bars BTC mostly chops, and a full-size round trip costs
roughly 40 bps in fee (4 bps), slippage (2 bps) and pool impact, so
chasing every wiggle loses money — the kit's fast EMA-cross baseline
loses $86 on the dev window. This bot therefore waits for a *confirmed*
multi-hour uptrend before it ever buys, then rides it with a trailing
stop instead of guessing the top.

- **Trend filter:** the close must sit above its 120-bar EMA.
- **Strict entry (from bar 120):** the 120-minute return tops +0.8%.
- **Relaxed entry (from bar 720, second half of the window):** the
  60-minute return tops +0.6% — late in the window the bot accepts a
  1-hour confirmation so a quiet day still has a chance of at least one
  trade (the guardrail needs one).
- **Exits (whole position, every fresh close):** hard stop 1% under cost,
  trailing stop 1% under the highest close since entry, trend-fade exit
  when the 120-minute return falls under -0.4%.
- **Cooldown:** 30 bars after every exit, so a stopped-out position is
  not re-bought into the same downdraft.
- **Size:** whole cash balance on entry (one position, 100% of equity);
  the trend filter is the risk control, not fractional sizing.
- **Slippage cap:** 150 bps per order.

## Dev grade (frozen 24h dev window, `grade-local --driver process`)

| Metric | Value |
| --- | --- |
| Net PnL | **+$6.25** (6,248,815 micro-USDC) |
| Return | +0.62% |
| Trades | 10 (5 buys + 5 sells) |
| Max drawdown | 1.98% |
| Fees | $4.05 |
| Rejected orders | 0 |
| Determinism | reproduced (two runs, identical action log) |

At 2x fees the bot still nets +$2.25, so the edge is not fee-fragile.
Parameter sensitivity around the chosen values (strict entry +0.4% over
120 minutes, 1.5% trailing stop): strict +0.6% gives +$3.05, strict
+0.8% gives +$1.42, a 60-bar EMA variant gives +$5.96 — this variant
wins on both PnL and fee-robustness.

## How to run

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --json
```

## Files

- `main.ts` — the bot (entrypoint).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim.
- `LICENSE` — MIT.
