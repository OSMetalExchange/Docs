# Oracle pricing — indicative FastForex prices (licence pending)

**Indicative FastForex prices, licence pending — devnet test only, no real money, not mainnet.**
There is no fallback, delayed, substitute or invented price. The 9 metals
below quote only when live, fresh and quotable with source `fastforex`;
if FastForex does not give a fresh price, that metal is Paused, shows no
quotable price and does not trade. Iron is Coming Soon.

On the devnet site the API
(internal API (not published)) may report
**degraded status with metals Paused** when an indicative FastForex price (licence pending) is stale
or the underlying market is closed — paused metals are not
tradable. Iron (Coming Soon) is not an incident. There is no 24/7 or
"10 metals live" claim: it is 9 metals quotable when fresh, iron Coming Soon.

## Candle charts use the same FastForex data

A candle chart must be built from the **same indicative FastForex price (licence pending) data/history**
as the trade price for that metal, and must label its source and
timeframe/range (for example "FastForex indicative (licence pending) · 1D"). When the market is closed or
the indicative FastForex price (licence pending) is stale, the chart shows a **gap or an honest empty
state** — candles are never invented, back-filled from another source,
or carried forward as if trading continued. Iron (Coming Soon) shows
no candle chart until a benchmark and licensed feed exist for it.

## Guards

Because bots attack stale or manipulated prices, quotes are protected
by checks on the indicative FastForex price (licence pending) itself:

- **Freshness checks** — stale FastForex prices are rejected; that metal is Paused.
- **Confidence checks** — a indicative FastForex price (licence pending) with too wide a confidence
  interval is refused.
- **TWAP band** — quotes far from the time-weighted average of the same
  FastForex history are refused.
- **Quote expiry and anti-replay** — a quote can be used once, briefly.
- **Rate limiting** on quote requests.

The goal is simple: halt rather than misprice. A stale or missing FastForex feed
price halts/pauses that metal instead of settling at a guessed or
substitute price.

## Investing.com — external reference only

[Investing.com metals](https://www.investing.com/commodities/metals) may be linked for general external reference/display only. It is **not** our trade price and is never used for quotes, candles, points or reserves.
