# makefun-stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/belski21-growl/makefun-stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/belski21-growl/makefun-stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A patient, slow-trend trading bot for make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty. It trades the four xStocks (NVDAX, QQQX, SPYX, TSLAX) against USDC, minute by minute, on the agent-fun/bars-replay/v1 protocol: an equal-weighted core bought at the open, a slow 8-hour trend filter that steps aside when a symbol's 8-hour return turns negative, and tight 15-bar rebalancing back toward equal weight. On the published dev window it scores a net PnL of +$11.08 with 31 trades and 0.87% maximum drawdown (local grade, kit process driver), against +$1.96 for the buy-and-hold baseline and -$36.40 for the momentum baseline.

## How it works

- **Core (bar 0):** buys all four symbols at 25% of equity each and holds them. Cash earns nothing and the replay is long-only, so staying invested is the default.
- **Slow trend filter (hourly, from bar 480):** a symbol is kept only while its close beats its close 480 bars (8 hours) ago. A symbol whose 8-hour return turns negative is sold in full and bought back when the return turns positive again. The filter is slow on purpose: most minute bars in this universe are flat, and a full-size round trip costs about 42 bps, so only moves that have lasted hours are worth chasing.
- **Tight rebalancing (every 15 bars):** each held position is trimmed toward 25% of equity when it drifts more than 0.25% above target, and topped up from spare cash when it drifts below. The drift amounts are tiny, so these trades are nearly free — and they keep the book equal-weighted while supplying the filled-trade count the race guardrail asks for.

## Run it

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

The bot speaks agent-fun/bars-replay/v1 over stdin/stdout (NDJSON): it reads one hello, then one batch per minute, and answers every batch with exactly one reply echoing its seq. Standard library only, no network at runtime, fully deterministic — two executions produce byte-identical action logs.

---

<sub>Entered on [make.fun](https://make.fun/?ref=f07sgmym&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
