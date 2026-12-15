# How it works

> **Devnet preview only** (<https://os-metal-exchange.pages.dev>, API <https://osmetal-api.osmetalexchange.workers.dev>):
> test funds, no mainnet, no real user funds. Status may be degraded and
> some metals halted when feeds are stale/delayed — a halted metal cannot
> be traded. Metal tokens are synthetic price exposure redeemable in
> USDC, not physical metal or physical redemption.

1. **Connect a Solana wallet** (for example Phantom or Solflare). OS Metal
   Exchange never asks for your seed phrase or private keys.
2. **Pick a metal and amount** — for example 10 grams of silver or 1 kg of
   copper.
3. **Review the quote.** Every quote shows the oracle reference price, the
   spread, the fee, and an expiry time. If the price moves beyond the
   guard band before you confirm, the quote is rejected rather than filled
   at a bad price.
4. **Confirm in your wallet.** You pay USDC and receive metal tokens
   (classic SPL Token, **not Token-2022**) representing synthetic
   metal price exposure.
5. **Sell when that metal is not halted** back into USDC at the quoted price,
   or hold and transfer your tokens like any Solana asset.

All trades are checked on-chain: pause state, price freshness, reserve
coverage and per-metal limits must pass before a buy or sell executes.
