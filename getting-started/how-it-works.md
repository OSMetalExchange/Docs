# How it works

1. **Connect a Solana wallet** (for example Phantom or Solflare). OS Metal
   Exchange never asks for your seed phrase or private keys.
2. **Pick a metal and amount** — for example 10 grams of silver or 1 kg of
   copper.
3. **Review the quote.** Every quote shows the oracle reference price, the
   spread, the fee, and an expiry time. If the price moves beyond the
   guard band before you confirm, the quote is rejected rather than filled
   at a bad price.
4. **Confirm in your wallet.** You pay USDC and receive metal tokens
   (Token-2022) representing your metal position.
5. **Sell any time the market is open** back into USDC at the live quote,
   or hold and transfer your tokens like any Solana asset.

All trades are checked on-chain: pause state, price freshness, reserve
coverage and per-metal limits must pass before a buy or sell executes.
