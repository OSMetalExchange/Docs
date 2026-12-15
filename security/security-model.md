# Security model

> **Status: pre-launch, devnet only.** No mainnet trading is live and
> no real user funds are being accepted. The devnet program is
> `43bZVCoQrBULYmiNPw5otAAByV9it81eSvMbpAEUcQ1k` (website <https://osmetalexchange.com>, API
> internal API (not published); status may be degraded with metals
> halted on stale indicative FastForex prices (licence pending) or Iron (Coming Soon)). Devnet mints are classic SPL Token,
> not Token-2022. The controls below marked *(launch gate)* must be in
> place before real trading starts — we publish them now so you can
> hold us to them. External audit, legal/licensing, and hedge gates
> are pending.

- **On-chain guards:** pause controls, price freshness/confidence
  checks, reserve-coverage checks, checked arithmetic and per-metal
  limits on every buy and sell. Your trade carries a price bound
  (maximum price on a buy, minimum USDC out on a sell) and the program
  rejects the trade if execution would cross it — a bot cannot make
  you fill at a worse price than you agreed.
- **Oracle verification in the trade itself** *(launch gate)*: the
  program will verify the indicative FastForex price (licence pending) inside your trade transaction —
  fresh, tight confidence, the exact pinned feed for that metal — so
  no compromised server can settle a trade at a fake price. Prices
  that are stale or wide-confidence halt trading instead of
  guessing. Indicative FastForex prices, licence pending — devnet test only, no real money, not mainnet; metals without a FastForex feed
  Metals pause when stale/halted; iron is Coming Soon with no price.
  See [Oracle pricing](../concepts/oracle-pricing.md).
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

Found a security issue? Please report it privately to
**contact@osmetalexchange.com** (subject: `Security report`) rather
than disclosing it publicly; see the [bug bounty](bug-bounty.md) for
scope and terms. Machine-readable contact (RFC 9116, canonical):
https://osmetalexchange.com/.well-known/security.txt
Bug bounty is Docs-only: [Bug bounty](bug-bounty.md) in these docs.
Note: mailbox operation for `contact@osmetalexchange.com` is not yet
fully verified, so mail may bounce — if it bounces, reach the team via the
GitHub org (https://github.com/OSMetalExchange) without posting
details publicly. No independent external audit has been completed
yet, and on-chain program security metadata is pending an
authority-signed write (not yet on-chain).
