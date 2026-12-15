# Metals and units

**9 metals quotable on devnet when fresh — indicative FastForex prices, licence pending. Iron is Coming Soon.**
Devnet test only, test USDC, no real money, not mainnet. A metal quotes only
when its API entry is live, fresh and quotable with source `fastforex`;
stale/halted metals are **Paused** and do not trade. Iron shows no delayed,
substitute or invented price, no quote, no candle chart and no trade buttons.
On the devnet site (<https://osmetalexchange.com>) status may be
**degraded with metals Paused** — iron (Coming Soon) is not an incident.
This is not "10 metals live", not 24/7 trading, and not mainnet. No real
user funds are accepted.

Metal tokens are **synthetic price exposure redeemable in USDC — not
physical metal and not physical redemption**. Devnet mints are classic
SPL Token mints (**not Token-2022**); verify mint addresses via
[Official links & verification](../security/official-links.md).

| Metal | Token | 1 token = | Price source | Status |
|---|---|---|---|---|
| Gold | `mAU` | 1 gram | FastForex XAU/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Silver | `mAG` | 1 gram | FastForex XAG/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Copper | `mCU` | 1 kilogram | FastForex XCU/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Nickel | `mNI` | 1 kilogram | FastForex XNI/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Aluminium | `mAL` | 1 kilogram | FastForex XAL/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Zinc | `mZN` | 1 kilogram | FastForex XZN/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Iron | `mFE` | 1 kilogram | — | **Coming Soon** — no price, no quote, no chart, no trade |
| Platinum | `mPT` | 1 gram | FastForex XPT/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Palladium | `mPD` | 1 gram | FastForex XPD/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Lead | `mPB` | 1 kilogram | FastForex XPB/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |

Fractional amounts are a design goal; exact minimums are shown in each
quote. A metal lists for mainnet trading only when a confirmed licensed feed and a hedge
exist for it — no licensed feed, no hedge, no mainnet listing, and no substitute
price in the meantime. Candle charts, where shown, use the same FastForex feed
data/history as the trade price, label source and timeframe, and show
gaps (never invented candles) when the market is closed or stale.

The spread is a flat **0.25%** on every quotable metal, shown in every
quote before you confirm. See [Fees and spreads](fees.md) and
[Oracle pricing](../concepts/oracle-pricing.md).
