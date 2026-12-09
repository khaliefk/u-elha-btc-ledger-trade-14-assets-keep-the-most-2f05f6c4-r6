# Strategy

## The problem in one line

The score is the final BTC multiplied by one minus the worst drawdown
of the equity curve. Finishing at 1.05 BTC after a 10% drawdown scores
0.945, which loses to finishing at 1.01 with a 0.5% drawdown. Gains
and drawdown count the same, so this bot buys strength only when the
move is broad across assets, funds positions from a fixed budget
split by relative strength, banks part of a large gain before a
reversal can take it back twice, and leaves a position that has
stopped working instead of hoping it recovers.

Only long positions exist, and the three traded assets (ETH, SOL, RAY)
are quoted in BTC. When alts fall against BTC there is nothing to buy;
the right move is to sit in BTC, and the entry rules below do that.

## Why a sixth version

The fifth version bought the practice window's rally on its wind-up
candle, bought the mid-rally dip in SOL, and banked gains at +7.5%
and +10%. It finished at 1.089936 BTC with a 1.14% worst drawdown
and scored 1.077533. Reviewing its trade log against the equity
curve showed one remaining leak and two soft spots:

1. The pyramid add bought the peak. The fifth version added 20% to
   ETH on a new high at step 250 (fill at 251), when the position
   was 4% in profit. Two candles later the mid-rally dip set the
   whole drawdown: the equity fell from 1.0576 at step 252 to
   1.0456 at step 254 with the fresh add riding at full size. The
   dip tranche then bought SOL at the trough, but the cash the
   pyramid had spent could have bought ETH's dip too, one candle
   of dip cheaper. A new high early in a move is exactly where
   mid-rally dips start; adding there pays the peak price for the
   privilege of a deeper drawdown.
2. The trailing stop (six times volatility) left the lower tail of
   resampled windows slightly soft: in 70 block-bootstrap windows
   the fifth version's worst score was 0.9268, below the fourth
   version's 0.9367.
3. The trend entry's direction test (32-candle efficiency at least
   0.20) admitted a few entries on noisy paths that crash-shaped
   windows then punished.

This version keeps the fifth version's entries, sizing, banking,
dip tranches and fallback, and changes three things: pyramid adds
are gated behind proof of profit (below), the trailing stop
tightens from six times volatility to five, and the trend
efficiency bar rises from 0.20 to 0.25.

## Decision rules

For each asset the bot keeps bias-corrected exponential averages over
7, 28 and 48 candles, the spread between the first two, returns over
4, 8, 16, 24 and 32 candles, an efficiency ratio (the net move over a
lookback divided by the distance travelled candle by candle), a
volatility estimate (a 28-candle exponential average of absolute
one-candle returns), and its position state. On each candle line it
settles the pending order first, updates the readings, then decides.

A buy needs one of three entry paths, plus the guards around them.

Trend entry, all of these at the same candle:

- the spread is above 0.85% and higher than four candles ago;
- the 16-candle return is above 0.5%;
- the 32-candle return is above -0.2%, which keeps the bot out of
  bounces inside a longer fall;
- the 32-candle efficiency ratio is at least 0.25, so the path here
  was directional rather than sideways churn;
- the close is above the 48-candle trend average, and that average
  is higher than eight candles ago;
- at least two of the three assets show a spread above 0.3% right
  now, so the move has company;
- the asset is not the weakest of the three over 24 candles.

Breakout entry, all of these at the same candle:

- the close beats the highest close of the last 32 candles by 0.3%;
- the 4-candle return is at least 1.4% and the 16-candle return at
  least 0.8%;
- the 32-candle return is above -0.5% and the 16-candle efficiency
  ratio is at least 0.25;
- the close is above the 28-candle average;
- the same breadth and relative-strength tests as the trend path.

Coiled entry, all of these at the same candle:

- the strongest asset's 8-candle return is at least 2.2%;
- every asset's 8-candle return is above 0.3%, and this asset's is
  at least 0.5%, so the wind-up is shared;
- the leader's 16-candle return is at least 0.8% and its 32-candle
  return is positive, which keeps the path out of bounces inside a
  longer fall;
- at least two spreads are positive and this asset's spread is
  higher than four candles ago;
- the asset is not the weakest of the three over 24 candles.

A coiled position carries one extra exit. If six candles pass
without ignition (no 4-candle return of 1% and no 1.5% gain over
the fill) and the spread has faded under 0.2%, the position closes
in full. A wind-up that goes nowhere is treated as wrong, not
early, and the exit keeps its cost near the round-trip fee. On the
practice window the coiled path buys RAY at step 229 (fill at the
step 230 open, inside the ignition candle), and ETH and SOL follow
through the normal paths at step 230.

Sizing allocates the budget by rank. Total exposure (open positions
plus pending buys) is capped at 100% of holdings, and one asset at
65%. The strongest asset over 24 candles is sized at 48% of the
budget, the second at 38%, the third at 30%, each multiplied by a
volatility adjustment (the 0.22% reference volatility over the
asset's own, clamped between 0.82 and 1.12). Trend and breakout
entries add a spread boost (600 times the spread's excess over
0.85%); coiled entries do not, because their spread is still small
by design.

Adds come in two kinds, at most two per position, at least four
steps apart, and never after a banking trim:

- Dip tranche: the close sits 1.2-2.8% under the position's peak,
  the spread is above 0.5%, the 16- and 32-candle returns are
  positive, and the position is at least 2% in profit. This buys
  weakness inside a trend that is still working.
- Pyramid tranche: the close makes a new high with the spread at
  least 0.3 points above its entry value, and the trend has proved
  itself — the position is at least 5% in profit, or at least 3%
  in profit with an 8-candle return of at least 4% or a 16-candle
  return of at least 5%. The proof gate is the sixth version's
  main change: on the practice window it blocks the step-250 ETH
  pyramid (4.0% profit, 1.5% 8-candle return) and both dip
  tranches buy the step-254 trough instead.

Banking trims a winner twice: at +7.5% over the fill the bot sells
25% of holdings, at +10% another 20%. The first trim does most of
the drawdown protection; the second keeps the remainder riding
without giving the whole tail back.

Exits close a position in full when any of these prints: the
spread falls under -0.1%; the close falls a trailing distance
under its peak (five times the volatility estimate, clamped
between 2% and 4%); the close drops 3% under the fill price; or
56 candles pass without the close ever reaching 0.2% over the
fill. After an exit the asset cools down for 12 candles and its
spread must reset under 0.1% before it can be bought again, which
keeps the bot from re-buying the same failed move.

If no trade has filled by step 250, the bot buys 20% of the asset
with the strongest spread. The prize bar needs at least one filled
trade, and in a flat window this fallback is the trade; a tight
0.8% trailing stop guards it, and a real entry signal tops it up
by a further 20% and converts it into a normal position. Later
fallback timings and lowest-volatility asset choices were tested
and rejected: they scored worse on mirrored and chop windows,
because the fallback's option to top up into a late signal is
worth more than the exposure it saves.

## How the parameters were picked

Every change was measured against the fifth version on the same
suite: the full practice window, cold-start segments, a mirrored
window, a reversed window, the five segment reorderings, 70
block-bootstrap windows (blocks of 12/24/48/96, fixed seeds),
20 chop windows (the two flat segments resampled), 20 trend
windows (the rally segment resampled) and 20 crash windows (the
rally mirrored). A change was adopted only if it improved the
full window without giving back the bootstrap tail, and parameter
values sit in the middle of the ranges that produce identical
results, not at the edge that happens to score best.

Measured on that suite, this version against the fifth:

| suite | sixth | fifth |
|---|---|---|
| full window score | 1.081234 | 1.077533 |
| full final / drawdown | 1.091926 / 0.98% | 1.089936 / 1.14% |
| bootstrap x70 median / p10 / min | 1.0025 / 0.9713 / 0.9382 | 1.0005 / 0.9711 / 0.9268 |
| chop x20 median / p10 / min | 0.9968 / 0.9748 / 0.9551 | 0.9964 / 0.9748 / 0.9551 |
| trend x20 median / p10 / min | 1.1059 / 1.0439 / 1.0286 | 1.1213 / 1.0541 / 1.0149 |
| crash x20 median / p10 / min | 0.9963 / 0.9814 / 0.9807 | 0.9963 / 0.9807 / 0.9600 |
| mirrored / reversed | 0.998986 / 1.011975 | 0.998986 / 1.011741 |
| segment reorderings | 1.0790-1.0812 | 1.0753-1.0775 |

The pyramid gate trades a little pure-trend upside (the trend
suite's median, where resampled rallies rarely dip, drops by
0.015) for a shallower drawdown everywhere else: the full
window's drawdown falls by 0.16 points, the bootstrap worst case
rises by 0.011, and the crash suite's worst case rises by 0.021.
Since the score multiplies the final balance by one minus the
drawdown, that trade pays on any window whose rally pauses once.

Rejected after measurement: removing pyramid adds entirely (same
full-window score, weaker trend suite); re-adding after the first
banking trim (higher final balance, but the drawdown more than
doubles back); larger dip tranches (the first dip buy starves the
second of exposure room); an earlier, smaller "pre-coil" entry
(fires on the second segment's lone RAY spike and loses); a
failed-trend exit at 24 candles (cuts positions that resampled
windows later reward); later or lowest-volatility fallbacks
(worse on mirrored and chop windows).

## Ledger mirror

The bot tracks balances with the replay's own integer arithmetic:
pBTC units, floored value and fee formulas, fills at the next
candle's open. A buy decided while another asset's fill from the
previous step is still unseen is shrunk until it clears the
replay's balance check under a conservative bound on that unseen
fill (holdings at most 1% of the pending notional higher, sell
proceeds at most 2% lower), so the replay never refuses a buy the
bot has booked. Repeated or out-of-order candle lines get a hold
and leave the trackers untouched; a line the bot cannot parse
also gets a hold.
