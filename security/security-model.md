# Security model

> **Status: pre-launch.** Nothing is live, no user funds are being
> accepted, and there is no deployed program to trade with yet. The
> controls below marked *(launch gate)* must be in place before real
> trading starts — we publish them now so you can hold us to them.

- **On-chain guards:** pause controls, price freshness/confidence
  checks, reserve-coverage checks, checked arithmetic and per-metal
  limits on every buy and sell. Your trade carries a price bound
  (maximum price on a buy, minimum USDC out on a sell) and the program
  rejects the trade if execution would cross it — a bot cannot make
  you fill at a worse price than you agreed.
- **Oracle verification in the trade itself** *(launch gate)*: the
  program will verify the Pyth price inside your trade transaction —
  fresh, tight confidence, the exact pinned feed for that metal — so
  no compromised server can settle a trade at a fake price. Prices
  that are stale or where sources disagree halt trading instead of
  guessing. See [Oracle pricing](../concepts/oracle-pricing.md).
- **Bot/MEV protection:** short-lived firm quotes, the on-chain price
  bound above, per-transaction and daily caps, and global limits that
  bind even if a bot splits across many wallets. Because price comes
  from an oracle rather than a trading pool, there is no pool price
  for a bot to move against you.
- **Reserve protection:** buys only execute while the USDC reserve
  stays at or above its coverage target for outstanding metal tokens.
  Reserve principal has no withdrawal path; only accumulated fees can
  ever be withdrawn. Redemptions stay open even when buys are paused
  or a metal is halted.
- **Admin separation:** administration lives in a separate private
  system; no admin keys exist in the public frontend. Sensitive
  actions require multisig approval, and parameter changes are
  timelocked *(launch gate — the devnet skeleton still uses a single
  admin key)*. The only instant admin powers are risk-reducing ones
  (pause buys, halt a metal); no admin action can block redemptions
  or move reserve principal.
- **Audit before launch:** repeated internal review and audit passes,
  with a public bug bounty planned before mainnet trading.
- **No custody of your keys:** you always sign from your own wallet.
  We never ask for a seed phrase or private key — anyone who does is
  a scammer. See [Avoid scams](anti-scam.md) and
  [Official links & verification](official-links.md).

Found a security issue? Please report it privately to the team rather
than disclosing it publicly. A dedicated security contact will be
published here before launch.
