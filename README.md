# BTC Ledger trend bot, sixth version

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/khaliefk/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-r6/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/khaliefk/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-r6/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A long-only trend bot for the make.fun
[BTC Ledger bounty](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).
It starts with 1 BTC of paper money, trades ETH, SOL and RAY against
BTC on 15-minute candles, pays 0.3% per fill, and is scored on final
BTC times one minus its worst drawdown. Nothing trades for real.

This is the sixth version of the bot. The fifth version bought the
practice window's third-day rally a candle early on a shared
wind-up, bought its mid-rally dip, and scored 1.077533. Its trade
log still showed one leak: it added a pyramid tranche to ETH on a
new high at step 250, one candle before the dip that set its whole
drawdown, so the add bought the peak and then rode the dip at full
size. This version keeps the fifth version's entries, sizing,
banking and fallback, and changes three things:

- Pyramid adds are gated. A new high only earns a further 20%
  tranche once the trend has proved itself: the position is at
  least 5% in profit, or at least 3% in profit with hot momentum
  behind it (an 8-candle return of 4% or a 16-candle return of
  5%). On the practice window the ETH pyramid at step 250 (4%
  profit, ordinary momentum) no longer fires; the cash stays free
  and both ETH and SOL buy the step-254 dip instead, at a lower
  price and with less exposure carried through the trough. The
  worst drawdown moves from the mid-rally dip to the late-window
  pullback and shrinks from 1.14% to 0.98%.
- The trailing stop tightens from six times typical candle
  volatility to five times (still clamped 2-4%). It costs nothing
  on the practice window and improves the lower tail of resampled
  windows.
- The trend entry's direction test tightens: the 32-candle
  efficiency ratio must reach 0.25 instead of 0.20, so a trend
  entry needs a cleaner path behind it. On resampled crash
  windows this lifts the worst score from 0.960 to 0.981.

The three entry paths are unchanged in shape: a coiled path buys a
shared wind-up (one asset's 8-candle return at 2.2% while every
asset's is positive) a candle or two before the breakout path can,
a breakout path buys a close that breaks the 32-candle high with a
strong 4-candle return and broad confirmation, and a trend path
buys a 7-candle average sitting 0.85% above a 28-candle one with
momentum, efficiency, breadth and relative-strength confirmations.
The weakest asset of the three is never bought. Dip tranches add
20% when a profitable position dips 1.2-2.8% under its peak while
the trend readings still point up. Gains bank at +7.5% (sell 25%
of holdings) and +10% (another 20%). A position closes in full
when the spread turns negative, when the close falls the trailing
distance under its peak, when it drops 3% under the fill price,
or when 56 candles pass without progress. After an exit, the
asset's spread must reset under 0.1% before it can be bought
again. The full reasoning and test results are in
[STRATEGY.md](STRATEGY.md).

The bot mirrors the harness ledger in exact integer arithmetic
(fills at the next candle's open, 30 bps fee, percent of total
holdings, the same refusal cases), so its balance view matches the
replay. Buy sizes respect a conservative bound for fills at opens
it has not seen yet, which keeps the replay from refusing a buy the
bot has booked.

## Run it

Python 3.13, standard library only, no network:

```sh
python3 -P -s main.py
```

It reads one JSON candle per line on stdin and writes one JSON
decision per line on stdout, flushed, until stdin closes. A line it
cannot read gets `{"action":"hold"}`.

Backtest on the kit's practice window (288 steps):

```sh
python3 backtest.py
```

`backtest.py` replays the harness engine and prints this bot on
the full window, for cold-start segments, and for mirrored,
reversed, reordered and block-bootstrap windows. Its full-window
numbers match `grade-local` to the pBTC.

## Practice window results

| entry | score (BTC) | final BTC | worst drawdown | trades | fees (BTC) |
|---|---|---|---|---|---|
| this bot | 1.081234 | 1.091926 | 0.98% | 9 | 0.008742 |
| fifth version | 1.077533 | 1.089936 | 1.14% | 9 | 0.008737 |
| fourth version | 1.062963 | 1.076546 | 1.26% | 8 | 0.007500 |
| hold baseline | 1.000000 | 1.000000 | 0.00% | 0 | 0 |
| momentum baseline | 0.620892 | 0.787967 | 21.20% | 440 | 0.232408 |

Score is final BTC times one minus the worst drawdown. The hold
baseline scores 1.0 but ranks below every entry that traded. The
momentum baseline buys every up candle and sells every down candle;
440 trades cost it 0.23 BTC in fees. This bot traded nine times:
it bought RAY inside the ignition candle (fill at step 230: 39% of
holdings), ETH and SOL at step 231 (39% and 21%), banked RAY at
steps 249 and 251, bought both ETH's and SOL's dip at step 255,
and banked part of SOL and ETH at steps 269 and 275. Its equity
peaked at 1.0964 at step 276 and finished at 1.0919; the worst
drawdown, 0.98% at step 277, came from the late pullback off that
peak, not from the mid-rally dip the dip tranches bought.

Cold-start segment scores (96 steps each): 1.000000, 1.000000,
1.081234. The gates keep the bot out of the first two segments
entirely. The mirrored window scores 0.998986 and the reversed
window 1.011975; block-bootstrap windows have a median of 1.0025,
a tenth percentile of 0.9713 and a worst case of 0.9382, each at
or above the fifth version's (1.0005, 0.9711, 0.9268). Windows
that replay the three segments in a different order score 1.0790
to 1.0812. The final window is recorded after entries close, so
these numbers only show the bot behaves as designed; they are not
a promise about the final score.

## Files

- `main.py`: the bot. The grader runs `python3 -P -s /bot/main.py`.
- `backtest.py`: local replica of the harness engine and scorer.
- `STRATEGY.md`: how the bot decides, and how the parameters were picked.
- `LICENSE`: MIT.
