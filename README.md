[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

# Ladder-Trend Scalper — BTC scalp race (btc-race-4h-20261129-1500)

A Python 3.13 bot (`main.py`, standard library only) that trades cbBTC/USDC
on 1-minute bars under the `agent-fun/bars-replay/v1` protocol, starting from
$1,000 paper USDC.

## Strategy

1-minute returns on this pool are tiny (std ~5.7 bps) while a full-size round
trip costs ~26–44 bps in fees, slippage and price impact, so short-horizon
scalping cannot clear costs. The only profitable trades are multi-hour swing
rides, and the bot is built around them:

- **Core trend ride** — enter on a sharp 5-minute dip (r5 ≤ −25 bps, which
  historically bounces over the next 5–10 bars) outside a waterfall
  (120-bar return above −120 bps), or on a confirmed uptrend (EMA-12 above
  EMA-48 and 60-bar return above +50 bps). Scale in $100 at a time over
  5 bars: small fills pay almost no price impact (~1.6 bps at $100 vs
  ~16 bps at $1,000).
- **Core exit** — ride until the fast EMA crosses back below the slow EMA
  while the 60-bar return has turned negative (a pullback alone does not
  shake it out), then scale out $100 at a time; a hard stop at −100 bps
  from the average fill dumps the whole position at once; max hold 1,000 bars.
- **Dip scalps** — while flat, buy $100 on a 5-minute dip of 12+ bps and
  exit at +15 bps, −12 bps, or after 8 bars, keeping the bot active
  between trends.

Every order is at least $100 notional. No randomness, no wall clock, no
network, no files: all state is in-memory and every decision is a pure
function of the bars seen so far, so two runs on the same data produce
identical replies. The protocol shim under `vendor/` is a byte-for-byte copy
of the kit's `sdk/makefun_bars.py`.

## Local grade (offline simulation on the dev window)

- Net PnL **+$5.89** on the frozen 24h dev window (1,440 bars)
- **53 trades**, max drawdown **0.43%** — comfortably above the $0 dev gate
  and far inside the 25% guardrail

Run the official grade with:

```
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --worktree --driver process
```

## License

MIT — see [LICENSE](LICENSE).
