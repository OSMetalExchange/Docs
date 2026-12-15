# Roadmap: Phase 0 to Phase 3

We build everything first, then launch. No phase is skipped.

> Today: devnet site only (<https://osmetalexchange.com>, API
> internal API (not published), devnet program
> `43bZVCoQrBULYmiNPw5otAAByV9it81eSvMbpAEUcQ1k`). No mainnet, no real user funds.
> 9 metals quotable on devnet when fresh (indicative FastForex, licence pending), iron Coming Soon. API status may be degraded with metals Paused on stale indicative FastForex prices (licence pending); Iron (Coming Soon) is not an incident.
> External audit, legal/licensing, and hedge gates are pending.

- **Phase 0 — Foundations:** FastForex feed access/licensing, hedge broker, legal
  review, jurisdiction and KYC decisions, waitlist.
- **Phase 1 — Core build:** Anchor program, Rust pricing/oracle/hedge/
  reserve engines, trade frontend, admin system, devnet testing.
- **Phase 2 — Hardening:** security audits, bug bounty, proof-of-reserve
  reporting, load and chaos testing, documentation.
- **Phase 3 — Launch readiness:** final audits, legal sign-off, production
  hosting, monitored rollout with capped limits, then public launch.

Today the 9 metals quote on devnet only from indicative FastForex prices
(licence pending) when live and fresh; stale/halted metals pause. Iron
stays Coming Soon until a benchmark and licensed feed exist for it.
Mainnet trading requires the licence confirmed in writing, a hedge, and
the legal/audit gates. Paused-when-stale is permanent behaviour, not a
launch bug.
Tokens are synthetic USDC-redeemable price exposure; no physical
redemption is offered or promised.
