<div align="center">

# <img src="assets/logo.svg" alt="OS Metal Exchange logo" width="48" height="48" valign="middle"> OS Metal Exchange

### Documentation

**Buy and sell metal exposure on Solana — in small units, settled in USDC,
priced from indicative FastForex prices (licence pending) through a guarded oracle.**

**9 metals quotable on devnet when fresh (indicative FastForex, licence pending), iron Coming Soon.** Gold, silver, platinum and palladium by the gram; copper, nickel, aluminium, zinc and lead by the kilogram. One flat
**0.25% spread** on every quotable metal. Self-custody wallet, no account, no hidden fees — and a price
that is re-verified on-chain in the same transaction that settles your trade.

![Status: Pre-launch](https://img.shields.io/badge/status-pre--launch-orange?style=for-the-badge) ![Solana](https://img.shields.io/badge/Solana-Anchor-9945FF?style=for-the-badge&logo=solana&logoColor=white) ![Spread: 0.25% flat](https://img.shields.io/badge/spread-0.25%25%20flat-2ea44f?style=for-the-badge) ![License: UNLICENSED](https://img.shields.io/badge/license-UNLICENSED-lightgrey?style=for-the-badge)

[**Website (devnet)**](https://osmetalexchange.com) ·
[**Docs**](https://docs.osmetalexchange.com) · [**X @osmetalexchange**](https://x.com/osmetalexchange) ·
[**GitHub org**](https://github.com/OSMetalExchange)

> **Status: pre-launch, devnet only.** No mainnet program, no live
> trading, and no real user funds. The devnet site is at
> <https://osmetalexchange.com>; its status
> can be **degraded, with some metals halted** when indicative FastForex prices (licence pending) are stale
> or absent — paused metals are not tradable; iron (Coming Soon) is not an incident. Never "10 metals live" — it is 9 metals quotable when fresh, iron Coming Soon.
> External audit, legal/licensing, and hedge gates are still pending.
> See [Roadmap](#roadmap-phase-03).

</div>

---

## Overview

OS Metal Exchange is being built as a Solana-based metals exchange: buy and
sell **9 metals on devnet when fresh** (gold, silver, platinum,
palladium, copper, nickel, aluminium, zinc, lead; iron Coming Soon) — in small units,
settled in **USDC**, priced
from indicative FastForex prices (licence pending) through a guarded oracle, from a self-custody
wallet with no account and no login.

Metal tokens are **synthetic price exposure redeemable in USDC — not
physical metal, not ownership of vaulted metal, and not physical
redemption**.

These pages are the user documentation (published via GitBook). The product
surface is [`MetalExchange`](https://github.com/OSMetalExchange/MetalExchange);
the Anchor program and Rust backend are in the private `OsMetalCore` repo;
operations are in the private `OsMetalAdmin` repo.

> **Pre-launch.** No mainnet trading is live, no real user funds are
> being accepted, and details may change before launch. The website/API
> above are a devnet site using test funds only, and may show degraded
> status with halted metals. Every build phase (Phase 0–3), including a
> 2-week shadow run, an external audit, legal/licensing clearance, and a
> live hedge arrangement, completes before any mainnet launch. Start with
> [How it works](getting-started/how-it-works.md), then
> [Metals and units](getting-started/metals.md) and
> [Risks and disclosures](reference/risks.md).

## Architecture (target design; devnet site today)

```mermaid
flowchart LR
    U[User wallet<br/>self-custody] -->|connect + sign| FE[Trade frontend<br/>TypeScript]
    FE -->|quote request| API[Rust API<br/>Axum]
    API --> PE[Pricing engine<br/>0.25% flat spread · caps]
    OR[indicative FastForex prices (licence pending)<br/>freshness/confidence halt] --> PE
    PE -->|signed quote + guard band| FE
    FE -->|buy / sell tx| PRG[Anchor program<br/>in-tx oracle verification]
    OR -->|price verified in-tx| PRG
    PRG --> VAULT[(USDC reserve vault<br/>principal untouchable)]
    PRG --> MINT[Classic SPL Token metal mints<br/>mAU … mPB]
    PRG -.events.-> IDX[Indexer + proof of reserve<br/>coverage · liability · reconciliation]
    IDX --> POR[Public reserve page]
    ADM[Admin console<br/>zero keys] -->|proposals only| MS[Multisig + timelock<br/>hardware-wallet signers]
    MS -->|pause · params · fee withdrawal| PRG
    PE -.delta.-> HEDGE[Hedge engine<br/>broker / market maker]
```

## Metals: 9 metals quotable when fresh, iron Coming Soon

| Metal | Token | 1 token = | Price source | Status (pre-launch) |
|---|---|---|---|---|
| Gold | `mAU` | 1 gram | FastForex XAU/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Silver | `mAG` | 1 gram | FastForex XAG/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Copper | `mCU` | 1 kilogram | FastForex XCU/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Nickel | `mNI` | 1 kilogram | FastForex XNI/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Aluminium | `mAL` | 1 kilogram | FastForex XAL/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Zinc | `mZN` | 1 kilogram | FastForex XZN/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Iron | `mFE` | 1 kilogram | — | **Coming Soon** — no price, no quote, no chart, no trade |
| Platinum | `mPT` | 1 gram | FastForex XPT/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Palladium | `mPD` | 1 gram | FastForex XPD/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |
| Lead | `mPB` | 1 kilogram | FastForex XPB/USD (indicative, licence pending) | Quotable on devnet when live/fresh; stale halts |

> **Indicative FastForex prices, licence pending — devnet test only, no real money, not mainnet.**
> The 9 metals above quote only when the API entry is live, fresh and quotable
> with source `fastforex`; stale/halted metals pause with no quote. Iron is
> **Coming Soon**: no delayed, substitute or invented price, no quote, no candle
> chart and no trade buttons. No licensed feed, no hedge, no mainnet listing.
> Coming Soon is not an incident. There is no "10 metals live" or 24/7 trading claim.

**Spread: a flat 0.25% on every quotable metal**, shown in every quote before you
confirm — reference price, spread, fee, and total USDC, with no hidden
charges after confirmation. Detail:
[Fees and spreads](getting-started/fees.md) ·
[Metals and units](getting-started/metals.md)

## How it works

**Market is Trade** — on the website, Market and Trade are the same
page: Market is where you buy and sell metals.

1. **Connect a wallet.** No account, no login, no password — a self-custody
   Solana wallet is the identity. The exchange never holds your keys.
2. **Request a quote.** The pricing engine reads the oracle reference price,
   applies the flat **0.25% spread** (25 bps on every quotable metal; a closed/stale FastForex feed market pauses instead), checks per-user / per-metal / global caps, and returns
   an all-in quote: reference price, spread, fee, and total USDC — shown
   before you sign. No hidden fees.
3. **Sign one transaction.** Settlement re-verifies the oracle price
   **inside the transaction** (freshness, confidence interval,
   guard band vs. your quote). If the price moved
   outside the band, is stale, or sources diverge, the trade **aborts** —
   it never settles at a guessed price.
4. **Hold or redeem.** Buys mint the metal token (classic SPL Token — **not Token-2022** — 6 decimals)
   against the on-chain USDC reserve; sells burn it and pay USDC from the
   reserve at the same oracle-anchored process. Redemptions are never
   pausable by admin action.
5. **Verify the reserve.** Vault balance, outstanding liability per metal,
   coverage ratio, and reconciliation are published as proof of reserve —
   checkable on-chain, not taken on trust.

Detail: [How it works](getting-started/how-it-works.md) ·
[Oracle pricing](concepts/oracle-pricing.md) ·
[Reserves and proof of reserve](concepts/reserves.md)

## Security model (launch gates marked in detail page)

Controls below are the launch design; any item not yet live on devnet is a launch gate, not a current mainnet guarantee. See [Security model](security/security-model.md) for devnet-vs-launch status.

- **In-transaction oracle verification.** The program — not the frontend,
  not an API — re-checks price freshness, confidence, and the quote guard
  band at settlement. A compromised website or API cannot settle a bad trade.
- **MEV / bot bounds.** Short-lived quotes with anti-replay, slippage guard
  bands enforced on-chain, per-user and per-metal caps, rate limiting, and
  TWAP bands from the same FastForex history. Sandwiching a quote outside its
  band makes the transaction fail, not fill worse.
- **Stale-price halts.** Stale or wide-confidence indicative FastForex prices (licence pending) halt that
  metal. Halt, don't misprice. Iron has no FastForex benchmark and is Coming Soon with no price at all.
- **Reserve principal is untouchable.** Only accumulated fees are
  withdrawable, enforced by the program. Coverage below 100% halts buys;
  redemptions stay open.
- **Multisig + timelock admin.** Every privileged action is a multisig
  proposal signed by humans with hardware wallets; spread, cap, feed, and
  status changes queue on-chain behind a public timelock. Pause is instant;
  unpause requires the full multisig. The admin app holds **zero keys**.
- **Integer math only** in the money path. No floats for prices, amounts,
  spreads, or P&L.
- **Honest labelling.** A token is labelled exactly what it is —
  synthetic price exposure redeemable in USDC, not physical metal and
  not physical redemption.

Detail: [Security model](security/security-model.md) ·
[Official links & verification](security/official-links.md) ·
[Avoid scams](security/anti-scam.md)

## Quickstart (read the docs locally)

```bash
git clone https://github.com/OSMetalExchange/Docs.git
cd Docs
# Pages are plain Markdown wired for GitBook via .gitbook.yaml + SUMMARY.md.
# Preview with any Markdown renderer, e.g.:
python3 -m http.server 8082   # then open README.md via your renderer of choice
```

There is nothing to install. A devnet site (test funds only, status
may be degraded with halted metals) is at <https://osmetalexchange.com>;
official addresses are pinned in
[Official links](security/official-links.md), never sent via DM.

## Repository map

```
README.md                    this page (GitBook introduction)
SUMMARY.md                   GitBook table of contents
getting-started/             how-it-works · metals · fees · airdrop (Docs-only) · points · tokenomics
concepts/                    oracle-pricing · reserves
security/                    security-model · official-links · anti-scam · bug-bounty (Docs-only)
reference/                   roadmap · risks · faq
assets/                      official logo only (logo.svg, small header use; no cover/banner)
gitbook-docs.yaml            GitBook site configuration (Git Sync)
.gitbook.yaml                GitBook space configuration
```

## Roadmap (Phase 0–3)

| Phase | Scope | Exit gate (all must pass) | Status |
|---|---|---|---|
| **0 — Validation** | Oracle/data licensing, hedge counterparty, legal memo (jurisdiction, classification, KYC/AML, geo-fencing), brand/domain, waitlist | Indicative FastForex price + live hedge + legal path for every launch metal | In progress — legal & licensing pending |
| **1 — Core engines** | Rust pricing / oracle / hedge / reserve / engine crates, shadow trading | **2 weeks shadow mode** on live feeds; simulated P&L vs. hedge inside spread assumptions | In progress |
| **2 — On-chain program** | Anchor program: reserve vault, classic SPL Token mints (not Token-2022), in-tx oracle buy/sell, caps, pause, fee-only withdrawal; devnet drills, invariant/fuzz tests | **External audit** with no unresolved High/Critical; pause & recovery drilled on devnet | In progress — devnet only |
| **3 — Product surface** | Trade UI (charts, order-book-style market view), API + SDK, admin console, proof-of-reserve & status pages, runbooks rehearsed | End-to-end devnet journey by a non-engineer; incident runbooks rehearsed | In progress |

**Not mainnet.** There is no mainnet program, no live trading, and no user
funds. A capped mainnet-beta is considered only after Phase 0–3 gates —
including the 2-week shadow run, external audit, and legal clearance —
all pass. Anything claiming live OS Metal Exchange trading today is a scam.

Detail: [Roadmap](reference/roadmap.md)

## Devnet addresses

| Item | Address |
|---|---|
| Program ID (devnet) | `43bZVCoQrBULYmiNPw5otAAByV9it81eSvMbpAEUcQ1k` |
| Program ID (mainnet) | Not deployed — no mainnet program exists |
| Metal mints `mAU` … `mPB` (devnet) | Classic SPL Token mints (**not Token-2022**); verify each mint in the official registry linked from [Official links](security/official-links.md) and the website — do not trust a mint from a DM, ad, or token name/logo |
| API (devnet) | internal API (not published) — 9 metals quotable on devnet when fresh (indicative FastForex, licence pending), iron Coming Soon; status may be degraded with metals Paused on stale indicative FastForex prices (licence pending) |
| Website (devnet) | <https://osmetalexchange.com> |

> ⚠️ Devnet only: test funds, no real user funds, no mainnet trading.
> Token name, symbol, and logo prove nothing — only addresses published
> here and on the official verify page are real. Any other program ID or
> metal mint circulating under this name is fake.

Verify before you trust: [Official links & verification](security/official-links.md).

## Contributing

Corrections are welcome via pull request — especially anything that
overstates what is live. Every claim in these docs must match the shipped
system: pre-launch means pre-launch, Coming Soon means no price, paused metals means no trade,
and tokens are described as synthetic USDC-redeemable exposure, never
as physical metal.
Security issues: report privately to **contact@osmetalexchange.com**
(subject: `Security report`), never in a public issue. Canonical
machine-readable contact: <https://osmetalexchange.com/.well-known/security.txt> ·
Bug bounty is **Docs-only**: [Bug bounty](security/bug-bounty.md) in
these docs is the only official bug-bounty page — there is no
bug-bounty page on the website.

## Official links

| Channel | Link |
|---|---|
| Website (devnet) | <https://osmetalexchange.com> |
| API (devnet) | internal API (not published) |
| Domain | `osmetalexchange.com` — official website (live, devnet) |
| Contact | contact@osmetalexchange.com |
| security.txt (canonical) | <https://osmetalexchange.com/.well-known/security.txt> |
| Bug bounty | Docs-only: [Bug bounty](security/bug-bounty.md) — no website page |
| GitHub org | <https://github.com/OSMetalExchange> |
| Docs | <https://docs.osmetalexchange.com> |
| X | [@osmetalexchange](https://x.com/osmetalexchange) — only official X account; we never DM first |
| Discord | No official Discord yet; anyone DMing you as OS Metal Exchange is a scammer |

We will **never** DM you first, ask for a seed phrase or private key, ask
you to "validate"/"sync" a wallet, or airdrop tokens you must claim via a link.

## License

UNLICENSED — all rights reserved while pre-launch. A license decision is
published here before any public release.
