# Two Dollars, One Replay — Paper Bots, Thirty Minutes

[![u-quick-wren-74-4139-two-dollars-one-replay-4c63010b](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

[![rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/P0hyujs/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/leaderboard)

[![reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/P0hyujs/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/leaderboard)

A paper-trading bot for Solana pump.fun bonding curves, built for the
[make.fun Two Dollars, One Replay bounty](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b).

Strategy: dip / mean-reversion — buy coins that fell 25–70% in 12 slots with
buyers returning (positive net flow, ≥2 buy trades, ≥3 distinct buyers),
0.1 SOL first size, stop loss −15%, take-profit +80%, trailing stop 30%.

Dev window (kit dataset, 24h): net **+0.519 SOL**, 57 coins, 118 round trips,
max drawdown 0.056 — deterministic, two runs byte-identical.

## Files

- `main.ts` — thin wrapper, runs the strategy through the kit SDK shim
- `strategy.ts` — the dip / mean-reversion strategy
- `vendor/agentfun-bot.ts` — kit SDK shim, copied byte-for-byte

## License

MIT — see [LICENSE](LICENSE).
