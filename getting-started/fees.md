# Fees and spreads

Every quote is all-in. Before you confirm you will see:

- the **indicative FastForex reference price** for the metal (Indicative FastForex prices, licence pending — devnet test only, no real money, not mainnet),
- the **spread** applied to that price (flat 0.25% on every quotable metal),
- the **trading fee**, and
- the **total USDC** you pay or receive.

There are no hidden charges after confirmation: if the executed price
would differ from the quoted guard band, the trade aborts instead.

> Devnet site only: test funds, no mainnet or real user funds. A
> a paused metal (stale/absent indicative FastForex price, licence pending) has no quote and cannot
> be traded — the 0.25% spread never overrides a pause. Iron (Coming Soon)
> has no quote at all.

**The spread is a flat 0.25% on every quotable metal.** The 9 metals quote on devnet only when their indicative FastForex price (licence pending) is live and fresh; iron is Coming Soon with no price, so there is no quote — and no spread — for it yet. One simple number, shown in every quote before you confirm.
