# Reserves and proof of reserve

OS Metal Exchange starts with a hedged model:

- User USDC is held in an on-chain reserve vault.
- Metal exposure is hedged so token liabilities track the reserve.
- Buy orders are rejected on-chain if reserve coverage would fall below
  the required ratio.
- Proof-of-reserve reports will publish reserve balance, outstanding
  metal liabilities and coverage ratio on a regular schedule.

Physical redemption for gold and silver is a later-phase goal and will be
documented separately if and when it is offered. Until then, tokens are
redeemable for USDC through the exchange.
