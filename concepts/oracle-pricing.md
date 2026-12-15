# Oracle pricing

Metal prices are intended to come from market oracle feeds (Pyth where
available and licensed; interim/delayed reference feeds for some metals
until licensing is confirmed). On the devnet preview the API
(<https://osmetal-api.osmetalexchange.workers.dev>) may report
**degraded status with metals halted** when feeds are stale or delayed —
a halted metal is not tradable, and there is no 24/7 or "10 metals live"
claim. Because bots attack stale or manipulated prices, quotes are
protected by:

- **Multi-source median** pricing with outlier trimming,
- **Divergence halt** — trading pauses if sources disagree beyond a band,
- **Freshness checks** — stale prices are rejected on-chain,
- **TWAP band** — quotes far from the time-weighted average are refused,
- **Quote expiry and anti-replay** — a quote can be used once, briefly,
- **Rate limiting** on quote requests.

The goal is simple: halt rather than misprice. A stale, delayed, or
divergent feed halts that metal instead of settling at a guessed price.
