# How points are calculated

OS Metal Exchange points reward **genuine trading** — real
positions, held with real market risk, traded consistently across
metals. They are deliberately **not** "1 dollar traded = 1 point":
that rule lets a whale buy the leaderboard linearly and rewards
flipping over holding. Instead, points follow a mathematical curve
with diminishing returns for size and real rewards for holding,
breadth and consistency.

> **Season not started — devnet earns 0 allocation points.** No points
> season is running. Any devnet points display is a test display only:
> **0 allocation value**, no airdrop value, and no allocation guarantee.
> The formula below describes how a future announced season would be
> scored. The OS Metal token and trader airdrop are **coming soon** —
> no claim, private sale or snapshot date has been announced. See
> [Airdrop & trader points](airdrop.md).

## The formula

For each wallet, points are recomputed deterministically from its
full on-chain buy/sell history:

```
Total = (Trade + Holding) × Diversity + Consistency
```

### 1. Trade score — square-root daily curve

Each UTC day's effective traded volume `V` (in USDC) scores:

```
Trade(day) = √(10 × V)
```

| Volume in one day | Trade points |
| --- | --- |
| $10 | **10** |
| $250 | **50** |
| $1,000 | **100** |
| $10,000 | **316** |

- A trader who trades **40× more** ($10,000 vs $250) earns only
  about **6.3× the points**. Small traders matter; whales cannot
  buy the board linearly.
- **Splitting trades gains nothing.** One $10,000 trade and
  100 × $100 trades on the same day score exactly the same, because
  the curve applies to the day's total.
- Buys count at full volume. Sells count at a factor that rises
  with how long the position was actually held — rapid round-trips
  count for only a small fraction, long-held exits count in full.
  The exact anti-wash parameters are **not published** (published
  thresholds are a farming manual for bots); the shape above is the
  whole strategy a genuine trader needs.

### 2. Holding score — time-weighted

Each open position (lot) earns holding points at its cost value
`C`, held `d` days (capped at 90 days):

```
Holding(lot) = √(10 × C) × min(d, 90) / 60
```

- A **$250 position held 30 days** earns **+25 holding points** on
  top of its 50 trade points.
- Held the full 90 days, it earns +75.
- **Holding beats flipping.** Points keep growing while a real
  position is open, and stop being "free" the moment it is sold.

### 3. Diversity multiplier

Trading more of the eligible metals multiplies your
`(Trade + Holding)` score:

```
Diversity = 1 + 0.02 × (distinct metals traded − 1)
```

That is ×1.00 for one metal, rising toward a cap of **×1.18** as more
eligible metals trade. Devnet trades in the 9 quotable metals count toward the provisional test score; iron (Coming Soon) cannot add diversity while Coming Soon.

### 4. Consistency bonus

Showing up on more days adds a bonus:

```
Consistency = 5 × √(active days − 1),  capped at +50
```

A $10/day trader for 30 days earns 300 trade points plus about
+27 consistency — and with holding points, **more than a one-day
$10,000 whale (316)**. That is by design: the programme is for
traders as a whole, not for whoever pushes the most volume through
in a day.

## Worked examples

| Trader | Trade | Holding | × Diversity | + Consistency | **Total** |
| --- | --- | --- | --- | --- | --- |
| $10 buy, same day | 10.0 | 0 | ×1.00 | 0 | **10.0** |
| $250 buy, same day | 50.0 | 0 | ×1.00 | 0 | **50.0** |
| $250 buy, held 30 days | 50.0 | 25.0 | ×1.00 | 0 | **75.0** |
| $10,000 whale, one day | 316.2 | 0 | ×1.00 | 0 | **316.2** |
| $10/day × 30 days, held | 300.0 | ~37 | ×1.00 | +26.9 | **~364** |

In a future announced season, your breakdown — trade, holding,
diversity, consistency and tier — would be shown on the website's
[Top Traders leaderboard](https://osmetalexchange.com/leaderboard/),
your profile, and the airdrop points checker.

## Tiers

| Tier | Points |
| --- | --- |
| Explorer | under 50 |
| Bronze | 50+ |
| Silver | 150+ |
| Gold | 400+ |
| Platinum | 1,000+ |
| Diamond | 2,500+ |

Higher tiers reflect sustained, genuine activity — holding,
breadth and consistency — not a single burst. Tier influences
airdrop eligibility and share alongside points if and when a
distribution takes place; it is not a payout promise.

## Fair play

- **Wash trading earns little or nothing.** Rapid buy–sell
  round-trips are discounted by the holding factor above, and
  repeated abuse can remove points or exclude a wallet.
- **Sybil wallets are treated as one.** Wallets funded, timed or
  operated together share limits and the one-allocation rule.
- **Splitting and churning do not help** — the daily square-root
  curve and holding factor are built so farming costs the real
  0.25% spread at real market risk, for points designed to be
  worth less than the cost.
- Team, admin and market-maker wallets are excluded.

Exact anti-wash and anti-sybil thresholds stay server-side and are
never published. Everything a genuine trader needs is on this
page: **trade genuinely, hold real positions, trade across
metals, trade consistently.**

## FAQ

**Is it 1 dollar = 1 point?**
No. Trade points follow `√(10 × daily volume)`: $10 → 10 points,
$250 → 50, $10,000 → 316.

**Do I earn more by splitting a big trade into many small ones?**
No. The curve applies to each day's total volume, so splitting
changes nothing.

**When do holding points stop growing?**
Each lot's holding score is capped at 90 days. After that the
position keeps its earned holding points but does not add more.

**Do devnet points count for the airdrop?**
No — devnet earns **0 allocation points**. No season has started; any
devnet display is test-only with no airdrop value. Only settled trades
on the official program during a future announced season would count,
under that season's published terms.

**How many tokens will my points get?**
Not fixed in advance. Points are not tokens, have no cash value,
cannot be bought, sold or transferred, and do not guarantee an
allocation or any specific amount. Final eligibility, allocation
and claim terms will be published before any snapshot. The
airdrop is **coming soon**; anyone quoting a date, price or claim
link is not us — see [Avoid scams](../security/anti-scam.md).

**Can the formula change?**
Scoring may change between seasons. Changes are announced before
a season starts, never applied retroactively to a finished one.
