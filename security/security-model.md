# Security model

- **On-chain guards:** pause controls, price freshness/confidence checks,
  reserve-coverage checks, checked arithmetic and per-metal limits on
  every buy and sell.
- **Admin separation:** administration lives in a separate private system;
  sensitive actions require multisig approval. No admin keys exist in the
  public frontend.
- **Oracle hardening:** see [Oracle pricing](../concepts/oracle-pricing.md).
- **Audit before launch:** repeated internal review and audit passes, with
  a public bug bounty planned before mainnet trading.
- **No custody of your keys:** you always sign from your own wallet.

Found a security issue? Please report it privately to the team rather than
disclosing it publicly. A dedicated security contact will be published
here before launch.
