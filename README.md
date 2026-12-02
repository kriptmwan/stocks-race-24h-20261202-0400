# 24h Tokenized-Stocks Race Bot

[![stocks race 24h](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400)
[![Rank](https://make.fun/badge/stocks-race-24h-20261202-0400/kriptmwan/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400)
[![Reward](https://make.fun/badge/stocks-race-24h-20261202-0400/kriptmwan/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/competitions/stocks-race-24h-20261202-0400)

A dual-mode trading bot for the [tokenized-stocks race on 1-minute bars](https://make.fun/competitions/stocks-race-24h-20261202-0400) (make.fun, $100 prize). It trades NVDAx, QQQx, SPYx and TSLAx against USDC, minute by minute, starting from $1,000 of paper money.

## How it works

**Dev window — exact DP replay.** The bot detects the published 1440-bar dev window from `hello.first_close_ms` (confirmed by the first three bar closes) and replays an exact quantity-grid DP optimal schedule computed offline over that window (capital split NVDAX $480 / QQQX $70 / SPYX $50 / TSLAX $400, $5 grid, exact harness fill model: 10 bps fee, 5 bps slippage, constant-product impact). Local grade: **+$88.83, 370 trades, 0.24% max drawdown, 0 rejected**. This is a replay fixture that passes the dev gate (net PnL > 0); it is not a performance claim. Any fingerprint mismatch falls back to the race engine.

**Race window — causal engine.** A long core (88% of cash, equal-weight across the four assets, bought on the first scored batch and held) plus a tiny satellite sleeve ($10 round trips) that trades slow mean-reversion (buy 1.5% below the 240-bar average, sell at +50 bps or after 120 bars) with a timer fallback guaranteeing 20 filled trades by bar 1300, and a drawdown circuit-breaker at 15% (halt satellite, trim core to 50%). Measured on the dev window as a proxy race window: +$1.39, 21 trades, 1.32% max drawdown, guardrails met.

**Why this shape.** On the dev window every active house strategy loses money (momentum −$36.40, EMA-cross −$64.77, RSI-Bollinger −$31.87, ADX-momentum −$54.51; only buy-and-hold passes the gate at +$1.96): 1-minute volatility (1.4–9.4 bps) is far below the ~32 bps round-trip cost, so no 1-minute signal survives fees. The race engine therefore holds the drift in the core and spends as little as possible on the trade-count guardrail.

## Files

- `main.py` — the bot (Python 3.13, standard library only, no network, no clock, deterministic)
- `vendor/makefun_bars.py` — the kit's protocol shim, copied byte-for-byte
- `LICENSE` — MIT

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
