# Metals and units

Ten metals are planned. On the devnet preview
(<https://os-metal-exchange.pages.dev>, API
<https://osmetal-api.osmetalexchange.workers.dev>) status may be
**degraded with some metals halted** when feeds are stale or delayed —
this is not "10 metals live", not 24/7 trading, and not mainnet. No real
user funds are accepted.

Metal tokens are **synthetic price exposure redeemable in USDC — not
physical metal and not physical redemption**. Devnet mints are classic
SPL Token mints (**not Token-2022**); verify mint addresses via
[Official links & verification](../security/official-links.md).

| Metal | Token | 1 token = |
|---|---|---|
| Gold | `mAU` | 1 gram |
| Silver | `mAG` | 1 gram |
| Copper | `mCU` | 1 kilogram |
| Nickel | `mNI` | 1 kilogram |
| Aluminium | `mAL` | 1 kilogram |
| Zinc | `mZN` | 1 kilogram |
| Iron | `mFE` | 1 kilogram |
| Platinum | `mPT` | 1 gram |
| Palladium | `mPD` | 1 gram |
| Lead | `mPB` | 1 kilogram |

Fractional amounts are a design goal; exact minimums are shown in each
quote. A metal lists for real trading only when a reliable, licensed
oracle feed and a hedge exist for it — no feed, no hedge, no listing.
Delayed-reference metals stay halted when their feed is stale.

The spread is a flat **0.25%** on every metal, shown in every quote
before you confirm. See [Fees and spreads](fees.md).
