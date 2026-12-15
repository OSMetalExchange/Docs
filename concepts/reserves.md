# Reserves and proof of reserve

The launch design is a reserve-backed, hedged model — the hedge
arrangement, external audit, and legal/licensing clearance are still
**pending gates**, so do not treat hedging as live today. Devnet preview
only: test funds, no mainnet, no real user funds.

- User USDC is held in an on-chain reserve vault.
- Metal exposure is to be hedged so token liabilities track the reserve
  (hedge gate pending; see [Roadmap](../reference/roadmap.md)).
- Buy orders are rejected on-chain if reserve coverage would fall below
  the required ratio.
- Proof-of-reserve reports will publish reserve balance, outstanding
  metal liabilities and coverage ratio on a regular schedule.

Tokens are **synthetic price exposure redeemable in USDC — not physical
metal, not ownership of vaulted metal, and not physical redemption**.
No physical redemption is offered or promised.
