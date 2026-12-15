# Bug bounty — up to $100,000

> **Docs-only.** This page in the Docs is the only official bug-bounty
> page. There is no bug-bounty page on the website. Report privately
> to contact@osmetalexchange.com (subject: `Security report`).

OS Metal Exchange is a Solana-based exchange for trading metals in small
units, settled in USDC against an on-chain reserve vault. Security is
the product: we would rather pay a researcher than lose user funds.

## Bug bounty — up to $100,000

**Permissionless. Anyone can hunt. Anyone can report.** No invite, no
allowlist, no KYC to submit a report, no account needed. If you can
prove impact, you can earn — whoever you are, wherever you are
(payout may require KYC/sanctions checks depending on amount and law).

**Running PoC is mandatory. No PoC = no payout.** Every report must
include a full, runnable proof of concept — script or test that runs
against devnet or a local fork, with the command to run it and its
output — demonstrating impact permissionlessly: real fund movement,
or freezing/bricking, without anyone's permission. Theory, scanner
output, and code-reading alone do not pay.

We pay for valid, responsibly disclosed vulnerabilities in the scope
below, subject to the honest-status and funding terms in this
document — the ranges are a published policy, not a guaranteed
payout for any individual report. Reward ranges:

| Severity | Reward (USD) | Examples |
|---|---|---|
| **Critical** | **$20,000 – $100,000** | Drain or freeze the reserve vault, mint metal tokens without backing, steal user USDC, bypass oracle verification to settle at a manipulated price, unauthorized fee/reserve withdrawal |
| **High** | **$5,000 – $20,000** | Break global liability coverage, bypass caps/pause, manipulate settlement price within bounds, admin/keeper privilege escalation, steal accrued fees |
| **Medium** | **$1,000 – $5,000** | Griefing/liveness faults that halt trading or redemptions, accounting drift, stale-price settlement in limited conditions, sensitive data exposure |
| **Low** | **$500 – $1,000** | Minor logic errors with limited impact, missing validation with a demonstrable (if small) effect, information disclosure of non-sensitive internals |

Severity is assessed by real impact demonstrated in your proof of
concept — funds at risk, preconditions, and reproducibility — not by
theoretical worst case alone. The final amount within a range is at
our discretion based on impact, quality of the report, and quality of
the PoC.

### Honest status — read before you hunt

- OS Metal Exchange is **pre-mainnet**. The Solana program runs on
  **devnet** today (program
  `43bZVCoQrBULYmiNPw5otAAByV9it81eSvMbpAEUcQ1k`; website
  https://osmetalexchange.com, API
  internal API (not published) — status may be
  degraded with metals halted on stale indicative FastForex prices (licence pending) or Iron (Coming Soon)); there are no
  mainnet user funds yet. Devnet metal mints are classic SPL Token
  (not Token-2022) synthetic price exposure, not physical metal.
  External audit, legal/licensing, and hedge gates are pending.
- The reward ranges above are the program's published ranges. Payouts
  are made after verification and fix, and are subject to the terms in
  this document, applicable law, and — for the top of the Critical
  range — the mainnet launch and bounty funding being in place. We
  will tell you the assessed severity and amount before you are asked
  to do anything further; we will not quietly downgrade a proven
  Critical.
- **External audit pending.** No independent external audit of the
  program has been completed yet; internal review and this bounty are
  not a substitute for one. Do not treat the absence of a published
  finding as proof the code is safe.
- **On-chain security metadata pending.** Solana program security
  metadata (the on-chain `security.txt`/`security.json` contact
  record) is prepared but **not yet written on-chain** — it is pending
  an authority-signed update. Until that write is verified on-chain,
  this document and the website `security.txt` below are the
  authoritative contact record; do not trust a different contact
  claimed for the program elsewhere.
- If a finding is only exploitable on devnet because of a devnet-only
  configuration (e.g. labelled test-oracle metals), tell us — it may
  still qualify if the same code path would matter on mainnet.

## Scope

**In scope — Solana core contracts first.** This bounty pays for bugs
that put funds, fees, or admin control at risk:

| In scope | Why |
|---|---|
| Solana Anchor program: reserve vault, metal mints, buy/sell settlement, oracle verification, caps, pause/guardian, fee withdrawal, migrate/upgrade paths | Direct fund/fee risk |
| Pricing / FastForex feed checks / hedge / reserve logic (Rust core crates) | Mispricing = fund loss. Indicative FastForex prices, licence pending — devnet test only, no real money, not mainnet; a bug that lets a non-FastForex feed, delayed or invented price quote/settle — including for Iron (Coming Soon) — is in scope |
| API / SDK / admin / keeper **only if** the bug leads to fund, fee, or admin compromise (auth bypass, forged quotes settling on-chain, key leakage, maintenance/pause abuse) | Chain to funds |
| Points/leaderboard manipulation **only if** it can be converted to real economic gain at scale | Economic impact |

| Out of scope | Examples |
|---|---|
| Website / UI bugs | Design, layout, broken links, typos, SEO, accessibility, browser quirks |
| Frontend-only issues | Display bugs, stale UI numbers, chart rendering — unless they trick users into signing a harmful transaction (then show that chain) |
| Social media / community | X/Discord/GitHub account issues, impersonation reports (tell us, no bounty) |
| Third-party services | Indicative FastForex price provider (pending), Cloudflare, Solana client/validator — report to them; our misuse of them is in scope |
| Known / documented issues | Anything in our public gate board, audit notes, or SECURITY.md control table, without new impact |
| Theoretical, no PoC | Scanner output, code-reading, "could possibly" — running PoC mandatory |
| DoS / spam | Volumetric flooding, rate-limit noise, griefing with no bug |
| Self-loss | Loss you cause yourself by documented behaviour (wrong address, ignored warnings, market movement) |
| Price movement | Metal prices going up/down, spread, slippage within documented bounds |
| Devnet test funds | Claiming devnet test USDC/tokens as "stolen funds"; devnet-only config issues with no mainnet code-path impact |
| Social engineering / physical | Phishing team/users, SIM swap, office access |
| Self-XSS, clickjacking with no sensitive action, missing headers with no demonstrated impact | — |

## Rules

1. **Devnet/test only.** Never test against mainnet user funds. There
   is no mainnet deployment today; anything claiming to be one is a
   scam.
2. **No real fund theft.** If you find a way to move funds, prove it
   with the minimum necessary on devnet and stop. Do not drain,
   freeze, or grief other users, even on devnet.
3. **No DoS, no social engineering, no privacy violation.** Do not
   access, modify, or exfiltrate other users' data. If you encounter
   personal data, stop and report.
4. **Responsible disclosure.** Report privately first. Do not publish
   details until we confirm the fix is deployed, or 90 days pass
   without a fix, whichever comes first. We will credit you (below)
   unless you prefer anonymity.
5. **Running PoC mandatory — no PoC, no payout.** Full runnable
   script/test (devnet or fork) + run command + verbatim output +
   tx signatures where applicable. Impact must be demonstrated
   permissionlessly: fund movement, or freezing/bricking, counts;
   asserted impact does not.
6. **First reporter wins.** Duplicates are paid to the first valid
   report we received. If your report adds material new impact to a
   known issue, we may pay the difference.
7. **One vulnerability per report**, unless chaining is the point —
   then show the chain.
8. **Safe harbor.** We will not pursue legal action against
   researchers who follow these rules in good faith. This does not
   authorize testing against third-party systems or breaking the law.
9. **Payout.** Paid in USDC (or USD equivalent) after verification
   and fix. KYC/identity and tax documentation may be required
   depending on amount and jurisdiction; sanctioned persons/jurisdictions
   cannot be paid. Team members, contractors, and auditors already
   engaged on the same scope are not eligible for the same findings.

## How to report

Email **contact@osmetalexchange.com** (subject: `Security report`)
with:

- Title and affected component (program / API / admin / frontend).
- Severity you claim and why (impact, funds at risk, preconditions).
- Steps to reproduce + runnable PoC + devnet tx signatures if any.
- Suggested fix, if you have one.
- How you want to be credited (name/handle, or anonymous).

Do **not** open a public GitHub issue for a vulnerability.

> Mailbox note (honest status, 2026-12-15): `contact@osmetalexchange.com`
> is the only official contact address. Mailbox operation is not
> yet fully verified, so mail may bounce. If your report
> bounces, reach the team via the GitHub org
> (https://github.com/OSMetalExchange) and say you have a security
> report — do not post details publicly.
>
> Machine-readable contact (RFC 9116):
> https://osmetalexchange.com/.well-known/security.txt
> (canonical; an identical copy is served at `/security.txt` and kept
> at `security.txt` in the MetalExchange repo — the website file is
> the source of truth if copies ever differ).
>
> GitHub private vulnerability reporting: if the Security tab of the
> relevant repository offers "Report a vulnerability", you may use
> that instead of email. We do not claim it is enabled on every
> repository — check the Security tab; never open a public issue.

## Response timelines

| Step | Target |
|---|---|
| Acknowledgement | within 2 business days |
| Triage & severity assessment | within 5 business days |
| Fix for Critical/High | as fast as safely possible; status updates at least weekly |
| Payout | within 14 days of fix verification (subject to KYC/funding terms above) |

## Hall of Fame

Researchers who have helped secure OS Metal Exchange will be listed
here (with permission).

_No reports yet — be the first._

## Official links — everything else is a scam

- Website (devnet): https://osmetalexchange.com
- Docs: https://docs.osmetalexchange.com
- X: [@osmetalexchange](https://x.com/osmetalexchange) — the only official X account; we never DM first
- Security contact: contact@osmetalexchange.com — the only official
  contact email; anyone writing from another address claiming to be
  us is unverified
- security.txt (RFC 9116):
  https://osmetalexchange.com/.well-known/security.txt
- Bug bounty: this Docs page is the only official bug-bounty page (Docs-only; no website page)
- GitHub: https://github.com/OSMetalExchange
- Devnet program: `43bZVCoQrBULYmiNPw5otAAByV9it81eSvMbpAEUcQ1k`

We will **never** DM you first, ask for a seed phrase or private key,
or ask you to "validate"/"sync" a wallet.
