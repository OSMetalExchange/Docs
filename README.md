<div align="center">

# <img src="assets/logo.svg" alt="OS Metal Exchange logo" width="48" height="48" valign="middle"> OS Metal Exchange

### Documentation

**Buy and sell metal exposure on Solana — in small units, settled in USDC,
priced from real exchange markets through a guarded oracle.**

Gold by the gram. Copper by the kilogram. One flat **0.25% spread** on all
ten metals. Self-custody wallet, no account, no hidden fees — and a price
that is re-verified on-chain in the same transaction that settles your trade.

![Status: Pre-launch](https://img.shields.io/badge/status-pre--launch-orange?style=for-the-badge) ![Solana](https://img.shields.io/badge/Solana-Anchor-9945FF?style=for-the-badge&logo=solana&logoColor=white) ![Spread: 0.25% flat](https://img.shields.io/badge/spread-0.25%25%20flat%20·%20all%20metals-2ea44f?style=for-the-badge) ![License: UNLICENSED](https://img.shields.io/badge/license-UNLICENSED-lightgrey?style=for-the-badge)

[**Website (devnet preview)**](https://os-metal-exchange.pages.dev) ·
[**GitHub org**](https://github.com/OSMetalExchange) ·
`osmetalexchange.com` — domain not yet attached

> **Status: pre-launch, devnet only.** No mainnet program, no live
> trading, and no real user funds. The devnet preview is at
> <https://os-metal-exchange.pages.dev> (API: <https://osmetal-api.osmetalexchange.workers.dev>); its status
> can be **degraded, with some metals halted** when price feeds are stale
> or delayed — halted means not tradable, never "10 metals live".
> External audit, legal/licensing, and hedge gates are still pending.
> See [Roadmap](#roadmap-phase-03).

</div>

---

## Overview

OS Metal Exchange is being built as a Solana-based metals exchange: buy and
sell **ten metals** — gold, silver, copper, nickel, aluminium, zinc, iron,
platinum, palladium, and lead — in small units, settled in **USDC**, priced
from real exchange markets through a guarded oracle, from a self-custody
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
> above are a devnet preview using test funds only, and may show degraded
> status with halted metals. Every build phase (Phase 0–3), including a
> 2-week shadow run, an external audit, legal/licensing clearance, and a
> live hedge arrangement, completes before any mainnet launch. Start with
> [How it works](getting-started/how-it-works.md), then
> [Metals and units](getting-started/metals.md) and
> [Risks and disclosures](reference/risks.md).

## Architecture (target design; devnet preview today)

```mermaid
flowchart LR
    U[User wallet<br/>self-custody] -->|connect + sign| FE[Trade frontend<br/>TypeScript]
    FE -->|quote request| API[Rust API<br/>Axum]
    API --> PE[Pricing engine<br/>0.25% flat spread · caps]
    OR[Oracle aggregation<br/>Pyth + secondary · divergence halt] --> PE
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

## The ten metals

| Metal | Token | 1 token = | Reference market | Price feed status (pre-launch) |
|---|---|---|---|---|
| Gold | `mAU` | 1 gram | XAU/USD spot | Pyth feed; in-transaction verification is a launch gate; halted when stale |
| Silver | `mAG` | 1 gram | XAG/USD spot | Interim feed; Pyth/licence confirmation pending; halted when stale |
| Copper | `mCU` | 1 kilogram | COMEX HG / copper index | Interim feed; index licence confirmation pending; halted when stale |
| Nickel | `mNI` | 1 kilogram | LME Nickel | Delayed reference only — **halted when stale**; no live listing until licensed feed + hedge |
| Aluminium | `mAL` | 1 kilogram | LME Aluminium | Delayed reference only — **halted when stale** |
| Zinc | `mZN` | 1 kilogram | LME Zinc | Delayed reference only — **halted when stale** |
| Iron | `mFE` | 1 kilogram | Iron/steel reference | Delayed reference only — **halted when stale**; feed + hedge venue unconfirmed |
| Platinum | `mPT` | 1 gram | NYMEX Platinum (PL) | Interim feed; Pyth/licence confirmation pending; halted when stale |
| Palladium | `mPD` | 1 gram | NYMEX Palladium (PA) | Interim feed; Pyth/licence confirmation pending; halted when stale |
| Lead | `mPB` | 1 kilogram | LME Lead | Delayed reference only — **halted when stale**; LME data licence required |

> Feed status is stated exactly as it is. A delayed or unlicensed feed never
> silently becomes a tradable price: that metal stays halted. No feed, no
> hedge, no listing. On the devnet preview the API status may be degraded
> and some of the ten metals halted at any time — check the site status
> before assuming a metal is tradable. There is no "10 metals live" or
> 24/7 trading claim.

**Spread: a flat 0.25% on every metal**, shown in every quote before you
confirm — reference price, spread, fee, and total USDC, with no hidden
charges after confirmation. Detail:
[Fees and spreads](getting-started/fees.md) ·
[Metals and units](getting-started/metals.md)

## How it works

1. **Connect a wallet.** No account, no login, no password — a self-custody
   Solana wallet is the identity. The exchange never holds your keys.
2. **Request a quote.** The pricing engine reads the oracle reference price,
   applies the flat **0.25% spread** (25 bps, every metal, open or closed
   reference market), checks per-user / per-metal / global caps, and returns
   an all-in quote: reference price, spread, fee, and total USDC — shown
   before you sign. No hidden fees.
3. **Sign one transaction.** Settlement re-verifies the oracle price
   **inside the transaction** (freshness, confidence interval, divergence
   vs. secondary sources, guard band vs. your quote). If the price moved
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
  TWAP/divergence bands in aggregation. Sandwiching a quote outside its
  band makes the transaction fail, not fill worse.
- **Stale-price halts.** Stale, wide-confidence, divergent, or
  single-source prices halt that metal. Halt, don't misprice — including
  delayed LME/reference feeds for Ni/Al/Zn/Fe/Pb.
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

There is nothing to install. A devnet preview (test funds only, status
may be degraded with halted metals) is at <https://os-metal-exchange.pages.dev>;
official addresses are pinned in
[Official links](security/official-links.md), never sent via DM.

## Repository map

```
README.md                    this page (GitBook introduction)
SUMMARY.md                   GitBook table of contents
getting-started/             how-it-works · metals · fees
concepts/                    oracle-pricing · reserves
security/                    security-model · official-links · anti-scam
reference/                   roadmap · risks · faq
assets/                      official logo only (logo.svg, small header use; no cover/banner)
gitbook-docs.yaml            GitBook site configuration (Git Sync)
.gitbook.yaml                GitBook space configuration
```

## Roadmap (Phase 0–3)

| Phase | Scope | Exit gate (all must pass) | Status |
|---|---|---|---|
| **0 — Validation** | Oracle/data licensing, hedge counterparty, legal memo (jurisdiction, classification, KYC/AML, geo-fencing), brand/domain, waitlist | Licensed price + live hedge + legal path for every launch metal | In progress — legal & licensing pending |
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
| API (devnet) | <https://osmetal-api.osmetalexchange.workers.dev> — status may be degraded, with metals halted on stale/delayed feeds |
| Website (devnet preview) | <https://os-metal-exchange.pages.dev> |

> ⚠️ Devnet only: test funds, no real user funds, no mainnet trading.
> Token name, symbol, and logo prove nothing — only addresses published
> here and on the official verify page are real. Any other program ID or
> metal mint circulating under this name is fake.

Verify before you trust: [Official links & verification](security/official-links.md).

## Contributing

Corrections are welcome via pull request — especially anything that
overstates what is live. Every claim in these docs must match the shipped
system: pre-launch means pre-launch, delayed feed means halted-when-stale,
and tokens are described as synthetic USDC-redeemable exposure, never
as physical metal.
Security issues: report privately to **contact@osmetalexchange.com**
(subject: `Security report`), never in a public issue. Canonical
machine-readable contact: <https://os-metal-exchange.pages.dev/.well-known/security.txt> ·
Bug-bounty policy: <https://os-metal-exchange.pages.dev/bug-bounty/> (also
[Bug bounty](security/bug-bounty.md)).

## Official links

| Channel | Link |
|---|---|
| Website (devnet preview) | <https://os-metal-exchange.pages.dev> |
| API (devnet) | <https://osmetal-api.osmetalexchange.workers.dev> |
| Domain | `osmetalexchange.com` — not yet attached to the website |
| Contact | contact@osmetalexchange.com |
| security.txt (canonical) | <https://os-metal-exchange.pages.dev/.well-known/security.txt> |
| Bug bounty | <https://os-metal-exchange.pages.dev/bug-bounty/> |
| GitHub org | <https://github.com/OSMetalExchange> |
| Docs | GitBook site linked from the website/org once connected — see the `Docs` repo |
| Discord / X | Coming soon — no official accounts yet; anyone DMing you as OS Metal Exchange is a scammer |

We will **never** DM you first, ask for a seed phrase or private key, ask
you to "validate"/"sync" a wallet, or airdrop tokens you must claim via a link.

## License

UNLICENSED — all rights reserved while pre-launch. A license decision is
published here before any public release.
