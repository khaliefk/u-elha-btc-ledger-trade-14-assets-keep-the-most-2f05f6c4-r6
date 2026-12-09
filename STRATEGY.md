# Strategy notes

## What the score rewards

Final BTC gets multiplied by one minus the worst peak-to-trough
fall of the equity curve. That single formula drives every choice
in this bot. Ending with 1.05 BTC after a 10% drawdown scores
0.945 and loses to ending with 1.01 BTC after a 0.5% drawdown.
A gain and a drawdown of the same size cancel each other, so the
bot only buys when strength shows up across the assets at once,
sizes each position from a fixed budget divided by relative
strength, sells part of a big winner before a reversal can claw
it back twice, and walks away from a position that has stopped
working rather than waiting for it to come back.

Positions are long only. ETH, SOL and RAY are all priced in BTC,
so when altcoins slide against BTC there is nothing worth
buying. In that regime the correct trade is no trade, and the
entry rules below produce exactly that.

## What changed in version six

Version five entered the practice window's rally on the wind-up
candle, added on the mid-rally dip in SOL, and banked at +7.5%
and +10%. It ended at 1.089936 BTC, drew down 1.14% at worst,
and scored 1.077533. Putting its trade log next to its equity
curve exposed one clear leak plus two weaker spots.

First, the pyramid add bought the top. Version five added 20%
to ETH after a new high at step 250, filled at 251, with the
position about 4% ahead. The mid-rally dip followed two candles
later and set the entire drawdown: equity slid from 1.0576 at
step 252 to 1.0456 at step 254 while the fresh add rode at full
size. The dip tranche did buy SOL at the trough, but the cash
spent on the pyramid could have bought ETH's dip as well, and
one candle cheaper. A fresh high early in a move is precisely
where mid-rally dips begin, so adding there pays peak price and
then pays again in drawdown.

Second, the trailing stop sat at six times volatility, which
left the lower tail of resampled windows soft. Across 70
block-bootstrap windows version five's worst score was 0.9268,
below version four's 0.9367.

Third, the trend entry accepted a 32-candle efficiency ratio of
0.20. That let a few entries through on noisy paths, and
crash-shaped windows punished them.

Version six keeps version five's entries, sizing, banking, dip
tranches and fallback untouched. Three things change. Pyramid
adds must now clear a proof-of-profit gate, described below.
The trailing stop tightens from six times volatility to five.
The trend efficiency bar moves from 0.20 to 0.25.

## Indicators the bot maintains

Per asset the bot tracks bias-corrected exponential averages
over 7, 28 and 48 candles, the spread between the 7- and
28-candle averages, returns over 4, 8, 16, 24 and 32 candles,
an efficiency ratio (net movement over a lookback divided by
the candle-by-candle distance travelled), a volatility estimate
built as a 28-candle exponential average of absolute one-candle
returns, and the position state. Each incoming candle line is
handled in a fixed order: settle the pending order, refresh
the readings, then decide.

## The three entry paths

A buy needs one of the three paths below, with every condition
true on the same candle.

Trend entry requires all of the following:

- spread above 0.85% and higher than it was four candles ago;
- 16-candle return above 0.5%;
- 32-candle return above -0.2%, keeping the bot out of bounces
  inside a longer decline;
- 32-candle efficiency ratio of at least 0.25, so the path
  that led here was directional instead of sideways churn;
- close above the 48-candle trend average, with that average
  higher than eight candles ago;
- at least two of the three assets showing a spread above 0.3%
  right now, so the move has company;
- the asset is not the weakest of the three over 24 candles.

Breakout entry requires all of the following:

- close beats the highest close of the last 32 candles by 0.3%;
- 4-candle return of at least 1.4% and 16-candle return of at
  least 0.8%;
- 32-candle return above -0.5% and 16-candle efficiency ratio
  of at least 0.25;
- close above the 28-candle average;
- the same breadth and relative-strength tests the trend path
  uses.

Coiled entry requires all of the following:

- the strongest asset's 8-candle return reaches at least 2.2%;
- every asset's 8-candle return sits above 0.3%, and this
  asset's reaches at least 0.5%, so the wind-up is shared
  rather than one asset spiking alone;
- the leader's 16-candle return reaches at least 0.8% and its
  32-candle return is positive, keeping the path out of
  bounces inside a longer fall;
- at least two spreads are positive and this asset's spread is
  higher than four candles ago;
- the asset is not the weakest of the three over 24 candles.

A position opened through the coiled path carries an extra
exit. Six candles without ignition, meaning no 4-candle return
of 1% and no 1.5% gain over the fill, combined with a spread
faded under 0.2%, closes the position in full. A wind-up that
goes nowhere counts as wrong rather than early, and the exit
holds its cost near the round-trip fee. On the practice window
the coiled path buys RAY at step 229, filling at the step 230
open inside the ignition candle. ETH and SOL then follow
through the ordinary paths at step 230.

## Sizing

The budget is split by rank. Total exposure, counting open
positions and pending buys, is capped at 100% of holdings, and
a single asset at 65%. The strongest asset over 24 candles is
sized at 48% of the budget, the second at 38%, the third at
30%. Each figure is multiplied by a volatility adjustment: the
0.22% reference volatility divided by the asset's own estimate,
clamped between 0.82 and 1.12. Trend and breakout entries add
a spread boost of 600 times the spread's excess over 0.85%.
Coiled entries skip the boost because their spread is small by
design at the moment they fire.

## Adds: dip tranches and gated pyramids

A position may receive at most two adds, spaced at least four
steps apart, and none after a banking trim has fired.

The dip tranche buys weakness inside a trend that still works.
It needs the close sitting 1.2% to 2.8% under the position's
peak, a spread above 0.5%, positive 16- and 32-candle returns,
and the position at least 2% in profit.

The pyramid tranche buys strength, but only after the trend
has proved itself. It needs a new high with the spread at
least 0.3 points above its entry value, plus one of two proofs:
the position at least 5% in profit, or the position at least
3% in profit with hot momentum behind it, meaning an 8-candle
return of at least 4% or a 16-candle return of at least 5%.
This proof gate is the headline change of version six. On the
practice window it blocks the step-250 ETH pyramid, which sat
at 4.0% profit with a 1.5% 8-candle return, and both dip
tranches buy the step-254 trough instead.

## Banking and exits

Winners get trimmed twice. At +7.5% over the fill the bot
sells 25% of holdings. At +10% it sells another 20%. The
first trim does most of the drawdown protection; the second
keeps the remainder riding without handing the whole tail
back.

A position closes in full when any of these prints: the spread
falls under -0.1%; the close drops a trailing distance under
its peak, that distance being five times the volatility
estimate clamped between 2% and 4%; the close falls 3% under
the fill price; or 56 candles pass without the close ever
reaching 0.2% over the fill. After an exit the asset cools
down for 12 candles, and its spread must reset under 0.1%
before it can be bought again. That reset rule stops the bot
from re-buying the same failed move.

## The fallback trade

If no trade has filled by step 250, the bot buys 20% of the
asset with the strongest spread. The prize bar needs at least
one filled trade, and in a flat window this fallback is that
trade. A tight 0.8% trailing stop guards it. A genuine entry
signal later tops it up by a further 20% and converts it into
a normal position. Later fallback timings and
lowest-volatility asset choices were measured and rejected:
they scored worse on mirrored and chop windows, because the
option to top up into a late signal is worth more than the
exposure those variants save.

## How parameters were chosen

Every candidate change was measured against version five on
one fixed suite: the full practice window, cold-start
segments, a mirrored window, a reversed window, the five
segment reorderings, 70 block-bootstrap windows built from
blocks of 12, 24, 48 and 96 candles at fixed seeds, 20 chop
windows resampled from the two flat segments, 20 trend windows
resampled from the rally segment, and 20 crash windows built
by mirroring the rally. A change was adopted only when it
improved the full window without giving back the bootstrap
tail. Chosen parameter values sit in the middle of the ranges
that produce identical results, never at the edge that happens
to score best on one window.

Measured on that suite, version six against version five:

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

The pyramid gate trades a slice of pure-trend upside for a
shallower drawdown everywhere else. The trend suite's median,
where resampled rallies rarely dip, drops by 0.015. Against
that, the full window's drawdown falls by 0.16 points, the
bootstrap worst case rises by 0.011, and the crash suite's
worst case rises by 0.021. Because the score multiplies the
final balance by one minus the drawdown, that trade pays on
any window whose rally pauses even once.

Ideas measured and rejected: removing pyramid adds entirely
(same full-window score, weaker trend suite); re-adding after
the first banking trim (higher final balance, but the drawdown
more than doubles back); larger dip tranches (the first dip
buy starves the second of exposure room); an earlier, smaller
pre-coil entry (it fires on the second segment's lone RAY
spike and loses); a failed-trend exit at 24 candles (it cuts
positions that resampled windows later reward); later or
lowest-volatility fallbacks (worse on mirrored and chop
windows).

## Ledger mirror

Balances are tracked with the replay's own integer arithmetic:
pBTC units, floored value and fee formulas, fills at the next
candle's open. A buy decided while another asset's fill from
the previous step is still unseen gets shrunk until it clears
the replay's balance check under a conservative bound on that
unseen fill, with holdings at most 1% of the pending notional
higher and sell proceeds at most 2% lower. The replay
therefore never refuses a buy the bot has already booked.
Repeated or out-of-order candle lines receive a hold and
leave the trackers untouched. A line the bot cannot parse
also receives a hold.

## Reading the practice numbers

The practice window is three days of candles the kit ships for
local grading. The final window gets recorded after entries
close, on candles nobody has seen, so the table above is a
behaviour check rather than a forecast. What it establishes is
narrower and more useful: the bot stays out of flat segments
entirely, enters a broad rally within a candle or two of its
ignition, banks part of the gain twice, buys the first real
dip instead of the high before it, and never lets a single
position's drawdown run past its trailing distance. A final
window with no ignition at all leaves the bot near the
fallback trade, where ranking turns on small fee and drawdown
differences. A final window whose rally pauses once is where
the pyramid gate earns its keep.
