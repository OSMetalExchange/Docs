# FAQ

**Is OS Metal Exchange live?**
No mainnet trading is live and no real user funds are accepted. A devnet
preview (test funds only) is at <https://os-metal-exchange.pages.dev> with API
<https://osmetal-api.osmetalexchange.workers.dev>; status may be degraded with some
metals halted on stale/delayed feeds. External audit, legal/licensing,
and hedge gates are pending before any mainnet launch.

**Which metals?**
Ten metals are planned (mAU, mAG, mPT, mPD by the gram; mCU, mNI, mAL,
mZN, mFE, mPB by the kilogram), each tradable only with a fresh licensed
feed and a hedge — halted metals cannot be traded.

**What do I pay with?**
USDC on Solana.

**Can I buy a small amount?**
Yes — fractional units are a core design goal.

**Where do prices come from?**
Market oracle/reference feeds with anti-bot and staleness protections;
stale or delayed feeds halt that metal instead of guessing a price.

**Is my metal physically stored?**
No. Tokens are synthetic price exposure redeemable in USDC — not
physical metal, not vaulted metal, and no physical redemption is
offered or promised.

**Is there an OS Metal token?**
Coming soon — no launch date and no price have been announced, and
no token exists yet. Total supply will be 1,000,000,000, with 30%
allocated to the trader airdrop, 20% to a private sale and 10% to
the team. See [Tokenomics](../getting-started/tokenomics.md).

**Is a private sale open?**
No. Anyone offering you a private-sale allocation today is running
a scam. See [Avoid scams](../security/anti-scam.md).

**How does the airdrop work?**
No season has started. Devnet activity earns **0 allocation points** and
no airdrop claim is open. If a season is announced, genuine trading in
that season would earn points; points and tier would determine
eligibility and share of the 30% Airdrop allocation if and when a
distribution takes place. Wash trading and bot/sybil farming earn nothing, and
exact scoring thresholds are not published. The Top Traders
leaderboard ranks traders by points each season. See
[Airdrop & trader points](../getting-started/airdrop.md).

**How do I contact you / report a security issue?**
Email contact@osmetalexchange.com. Canonical security.txt:
<https://os-metal-exchange.pages.dev/.well-known/security.txt> · Bug-bounty policy:
<https://os-metal-exchange.pages.dev/bug-bounty/>
