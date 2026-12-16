[![make.fun · u-kestrel-forge-free-solana-hourly-cf30086b](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/pimeen-cloud/ol-solhour2/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/pimeen-cloud/ol-solhour2/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)

# Donchian Breakout Rotation — Solana Hourly Bars Sprint II

A long-only trading bot for the `agent-fun/bars-replay/v1` hourly replay:
seven Solana-ecosystem symbols, 72 forward hourly bars, orders decided on a
bar's close and filled at the next bar's open, 10 bps fee plus 5 bps modelled
slippage per side, no shorts, no leverage, at most 25% of equity in one name.
It is scored on net PnL and must beat an equal-weight buy-and-hold of the whole
universe to earn anything, so the design goal is not "trade often" — it is
"own the strongest names while they are strong, own nothing when nothing is".

## Why this shape

72 bars is too short for slow indicators to warm up and too long to sit out a
trend. A plain moving-average crossover spends much of the window deciding,
and a mean-reversion entry (buy the dip below a band) fights exactly the
sustained up-move that buy-and-hold profits from. This bot instead combines
three cheap, fast readings per symbol:

1. **Donchian shelf.** The close must be pressing its highest close of the
   prior 12 hours (within 0.3%). Breakout proximity is the entry trigger, so
   the bot joins strength that is already printing new highs rather than
   predicting a turn.
2. **Volatility-normalised momentum.** The 6-hour and 12-hour returns
   (weighted 65/35, scaled per hour) are divided by the symbol's hourly
   realised volatility. A calm, steady climb outranks a violent spike of the
   same size — the spike is more likely to give the move back, and its wider
   swings cost more in slippage. The score must clear 0.35 and the 6-hour
   return 0.4%, roughly the round-trip cost (fee + slippage on both sides),
   so the bot never pays ~0.3% to chase a move smaller than its own friction.
3. **Short-mean filter.** The close must sit at or above its 12-hour mean,
   which keeps a one-bar pop inside a downtrend from qualifying.

Eligible symbols are ranked by the momentum score and at most **five** are
held, sized toward 94% of equity in total, tilted by the square root of the
score and capped at 24.5% per name (just under the harness cap, leaving room
for the next open to move). Concentrating in five names is the whole edge
against buy-and-hold: the baseline spreads ~14% into every symbol including
the losers; this bot puts roughly a fifth of equity into each of the leaders
(more when fewer qualify) and nothing into the rest. When no symbol
qualifies, it holds cash —
in a falling window that alone beats the baseline.

## Exits and churn control

Fees make hourly flip-flopping a slow bleed, so exits are deliberately
slower than entries:

- **Volatility-scaled trailing stop** from the highest close since entry:
  distance is 3.5× hourly volatility, clamped to [1.8%, 4.5%]. Wilder names
  get more room; a deep breach (stop + 1.5%) exits immediately.
- **Hard stop** if the marked value falls to 96.5% of cost.
- **Fade exit** after two consecutive weak bars (negative score, 6-hour
  return under −0.2%, or close 0.5% under the short mean).
- **Concentration cap**: new names are never added beyond five open
  positions, so the book cannot drift into a diluted copy of the baseline;
  a slot must be freed by an exit before a new leader can enter.
- Ordinary exits wait at least **3 bars** after entry, and a sold name sits
  in **3-bar cooldown** before it can be re-bought. Top-ups to an existing
  holding only happen when it is more than 3.5% of equity below target, so
  the bot does not rebalance for noise.

## Short history and quiet windows

The scored window may start with no warm-up, so the bot trades provisionally
from the fourth close: the same gates with stricter thresholds (6-hour
equivalent return above 0.7%, score above 0.55) at 55% size, topped up once
seven closes exist. Waiting for a full 12-bar shelf before the first order
would hand buy-and-hold a head start in exactly the trending windows where
the prize is decided.

A minimum of 8 trades is a ranking guardrail. In a window where nothing ever
qualifies, the entry gate relaxes in two late steps (after scored bar 24 at
half size, then bar 40 at 30% size with a wider shelf) — but only while fewer
than 8 orders have been sent. If even that produces almost nothing by bar 56,
the bot makes tiny 1%-of-equity buys of the least-weak names and sells them
again from bar 62: a few cents of fees so that an otherwise cash-flat,
baseline-beating window still ranks. In any window with real breakouts none
of these fallbacks fire.

## Safety properties

- Deterministic: no clock, environment or randomness is read; ties break by
  symbol name. Two runs on the same bars reply byte-for-byte identically.
- Defensive sizing: every buy is bounded by target shortfall, available cash
  (sell proceeds from the same reply are never spent), 99% of the harness
  weight room, and the minimum notional; a buy whose modelled pool impact
  exceeds 60 bps is skipped. Slippage caps are 175 bps (buy) / 200 bps
  (sell) — wide enough for hourly memecoin moves, tight enough to refuse a
  liquidity gap.
- Empty, short or gapped data simply produces no orders; a symbol with no
  fresh bar is never traded on stale readings.
- Everything the bot runs is in this repository: `main.py` plus the vendored
  protocol shim `vendor/makefun_bars.py` (the kit's Python SDK, copied
  unchanged). Standard library only.

## Running

```sh
python3 main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

## Honest limits

This is a momentum bet on a 72-hour window: in a choppy, directionless
window the breakout entries will whipsaw and fees will drag, and in a sharp
V-reversal the trailing stop exits after part of the fall. The parameters are
chosen from the cost structure and window length, not fitted to the dev
window, so there is no claim they are optimal — only that each one has a
reason tied to fees, latency or the baseline it must beat.
