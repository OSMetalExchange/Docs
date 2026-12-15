# How it works

> **Devnet site only** (<https://osmetalexchange.com>):
> test funds, no mainnet, no real user funds. Status may be degraded and
> metals Paused when indicative FastForex prices (licence pending) are stale — paused metals cannot
> be traded. Iron is Coming Soon. Metal tokens are synthetic price exposure redeemable in
> USDC, not physical metal or physical redemption.

**Market is Trade.** On the website, **Market** and **Trade** are the
same page — Market is where you buy and sell. There is no separate
trade page to find.

1. **Connect a Solana wallet** (for example Phantom or Solflare). OS Metal
   Exchange never asks for your seed phrase or private keys.
2. **Pick a metal** — for example 10 grams of silver. Prices are
   **indicative FastForex, licence pending**, for the 9 quotable metals
   (all except iron) on devnet only. Iron is Coming Soon with no price
   and no trade buttons.
3. **Review the quote.** Every quote shows the indicative FastForex reference price, the
   spread, the fee, and an expiry time. If the price moves beyond the
   guard band before you confirm, the quote is rejected rather than filled
   at a bad price.
4. **Confirm in your wallet.** You pay USDC and receive metal tokens
   (classic SPL Token, **not Token-2022**) representing synthetic
   metal price exposure.
5. **Sell a quotable metal when not Paused** back into USDC at the quoted price,
   or hold and transfer your tokens like any Solana asset.

All trades are checked on-chain: pause state, price freshness, reserve
coverage and per-metal limits must pass before a buy or sell executes.
