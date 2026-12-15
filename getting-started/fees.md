# Fees and spreads

Every quote is all-in. Before you confirm you will see:

- the **oracle reference price** for the metal,
- the **spread** applied to that price (flat 0.25% on every metal),
- the **trading fee**, and
- the **total USDC** you pay or receive.

There are no hidden charges after confirmation: if the executed price
would differ from the quoted guard band, the trade aborts instead.

> Devnet preview only: test funds, no mainnet or real user funds. A
> halted metal (stale/delayed feed, degraded API status) has no quote
> and cannot be traded — the 0.25% spread never overrides a halt.

**The spread is a flat 0.25% on every metal** — all ten metals — gold, silver, copper, nickel, aluminium, zinc, iron, platinum, palladium and lead. One simple number, shown in every quote before you confirm.
