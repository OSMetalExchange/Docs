# Oracle pricing

Metal prices come from live market data via oracle feeds (Pyth). Because
bots attack stale or manipulated prices, quotes are protected by:

- **Multi-source median** pricing with outlier trimming,
- **Divergence halt** — trading pauses if sources disagree beyond a band,
- **Freshness checks** — stale prices are rejected on-chain,
- **TWAP band** — quotes far from the time-weighted average are refused,
- **Quote expiry and anti-replay** — a quote can be used once, briefly,
- **Rate limiting** on quote requests.

The goal is simple: the price you see is the real market price, and nobody
can extract value by trading against a broken feed.
