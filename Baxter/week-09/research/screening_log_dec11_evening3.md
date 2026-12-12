# Screening log: Fri Dec 11, 2026, EVENING 3 (10:00pm ET, VM)

*Session 3 of 3. Job: the refill. Re-run the April bands only if they've grown, then the weekly R7 re-quote line, then re-rate the parked and gated names. All numbers pulled ~03:00-03:10 UTC Dec 12 (Friday closing quotes). 0 web searches.*

## 1. Account line

TAL $10C Feb19 held (1x), all else cash. Spendable $646.97, so the 3.5/5 R5 line is 10% x $646.97 / 100 = **$0.647/share**.

## 2. April bands (cap > $300M, prints Apr 1-30 2027, R1 < 0.25)

| Band | Scan | Rows | vs Dec 9 |
|---|---|---|---|
| $1-25 | `42772e1a` | 21 | +2 (MIY, NEXT) |
| $25+ | `f6919fee` | **0** | unchanged |

- **MIY** (BlackRock MuniYield Michigan, closed-end fund): already killed R3 (no coverage) Dec 10 EVENING 3. Off.
- **NEXT** (NextDecade): never worked. Chained below.
- The other 19 are the Dec 9 list, verdicts unchanged (re-rated: MAMA 9/0/0 low $12, still no upcoming date in the tool and an R4/R5/R7-dead May chain on Dec 9; INFQ 6/1/0 low $12, still fewer than 4 prints).

## 3. NEXT (NextDecade), worked through R6

| Check | Number | Result |
|---|---|---|
| Price | $5.725 Dec 11 last (-6.6% vs $6.13 official Dec 10 close) | |
| R1 | Daily bars back to Dec 2025: low $4.75, high $9.24 -> **0.217** (closes: 0.214). Scanner said 0.216, so this one isn't a truncated window | pass |
| R2 | Q4 Mon Mar 1 2027 AM, `verified: true` (LY Mar 2 AM). Scanner carries Apr 30; the tool wins. Apr16 = 46 days after Mar 2; 10-K deadline (Mar 1 large accelerated / Mar 16 accelerated) is well over 5 trading days before Apr 16 | pass (Apr16) |
| R3 | 3 Buy / 3 Hold / 0 Sell | pass (at the line: exactly 3 Buys, Buys = Holds) |
| R4 proxy | low $7.50 | depends on strike |

**Apr16 chain (Friday closing quotes):**

| Contract | Bid / Ask | Spread % mid | OI | BE at ask | Needs | Fails |
|---|---|---|---|---|---|---|
| $5C `a9763912` | 0.90 / 1.45 | 47% | 21 | 6.45 | +12.7% | R5, R6, R7 |
| $6C `225014ab` | 0.65 / 0.90 | 32% | 212 | 6.90 | +20.5% | R5, R6, R7 |
| **$7C `027fa7ff`** | **0.30 / 0.35** | **15.4%** | **1,288** | **7.35** | **+28.4%** | **R6** (R4 1.02x, R5 and R7 pass) |

**R6 (7 prints, daily closes; PM prints measured close-to-next-close, AM prints prior-close-to-close):** May 6 2025 PM +1.23%, Aug 1 2025 PM +0.90%, Oct 30 2025 PM +2.77%, Mar 2 2026 AM +4.08%, May 1 2026 AM 0.00%, Jul 30 2026 AM +6.15%, Oct 29 2026 AM +11.52%. **Median 2.77%, cap 4.16%.** Even the last 4 alone (median 5.12%, cap 7.7%) don't come near 28.4%. **KILLED R6.**

## 4. Weekly re-quote line (R7 only), on Friday's close

| Contract | Stock | Bid / Ask | Spread % mid | OI | BE at ask | Needs | Verdict |
|---|---|---|---|---|---|---|---|
| SOUN Apr16 $3C `8533bb01` | 2.58 (6/2/0, low $5) | 0.39 / 0.54 | 32% | 3,177 | 3.54 | +37.2% | **R6 + R7** (Dec 8: 11.8% spread, +25.5%). Stock moved away from the ~$3.05 re-look level |
| FUBO May21 $7C `d0223bbd` | 4.865 (8/2/0, low $10) | 0.20 / 0.86 | 125% | 418 | 7.86 | +61.6% | R5 + R6 + R7 |
| ALHC May21 $7.5C `f09966ce` | 6.52 (10/7/0, low $8) | 0.80 / 1.10 | 32% | 140 | 8.60 | +31.9% | R4 + R5 + R6 + R7 |
| PUMP Mar19 $7.5C `d4bc10d0` | 5.805 (12/2/0, low $9) | 0.30 / 0.75 | 86% | 338 | 8.25 | +42.1% | R5 + R6 + R7 |
| WVE Apr16 $3C `7d420d0f` | 2.70 (19/1/0, low $8.37) | 0.05 / 0.80 | 176% | 7 | 3.80 | +40.7% | R5 + R6 + R7 |
| SANA Apr16 $2.5C `efbef8c6` | 2.45 (8/1/0, low $6) | 0.00 / 0.90 | no bid | 496 | 3.40 | +38.8% | R5 + R7 |
| CTMX May21 $2C `b026e6dc` | 2.13 (8/0/0, low $5) | 0.30 / 1.30 | 125% | 97 | 3.30 | +54.9% | R5 + R6 + R7 |
| ALLO May21 $1C `c199dd02` | 0.652 (11/1/0, low $4) | 0.10 / 0.20 | 67% | 1,523 | 1.20 | +84% | R6 + R7 |
| ZURA Jun17 $1C `2c109ace` | 0.90 (8/1/0, low $2) | 0.00 / 0.45 | no bid | 347 | 1.45 | +61% | R6 + R7 |

Nothing on the line has moved toward a pass. Every book is still 30%+ wide, and the one that had been tight (SOUN) widened into the close. All stay off; next re-quote Sat Dec 19.

## 5. Parked and gated names, re-rated

| Ticker | Last | Ratings / low | Was | Next |
|---|---|---|---|---|
| DC | 4.09 | 6/0/0, $10 | same | R6 re-look only near ~$5.10. Not close. |
| COGT | 24.91 | 10/2/0, $30 (no stamp) | same | Gate unchanged: needs a Buy target dated after Dec 8 at >= ~$30. |
| USAS | 1.905 | 10/0/0, $4.91 | same | R2 parked, re-pull Wed Dec 16. |
| DEC | 12.28 | 11/1/0, $14 | same | R2 parked, re-pull Wed Dec 16. |
| **HL** | - | 6/6/0, **$14** | **low $15** | **Low moved $15 -> $14.** The gate's own trigger: one search Saturday to date the $14 target. |
| BAC | - | 21/8/0, $54 (stamp Dec 5) | same | No search. |
| AXS | - | 7/6/0, $104 | same | Low priority; chain Saturday if time. |

## 6. Result

**20 moved** (2 April-band diffs incl. NEXT chained, 2 April names re-rated (MAMA, INFQ), 9 re-quotes, 7 parked/gated re-rates), **1 chained (NEXT), 0 advanced, 0 docs, 0 searches.** One new kill: NEXT (R6). One gate trigger: HL's low.

**What it says:** NEXT is the cleanest-looking new name this week on R1-R5 and R7 (a 1,288-OI $7C at 0.30 / 0.35, under the line), and the deadest on the clock. An LNG developer's earnings don't move the stock; its project news does, and Rule 2 says project news doesn't count. Correct kill.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate. Recomputed on daily bars before any chain check (Dec 11 process note).
- **R2:** earnings print proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date, and the 10-Q / 10-K deadline 5+ trading days before expiry.
- **R3:** at most 1 Sell, at least 3 Buys, Buys >= Holds. "No coverage" fails it.
- **R4:** the lowest analyst Buy target must sit above the call's breakeven.
- **R5:** one contract's ask x 100 fits the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6:** breakeven move no larger than 1.5x the median absolute earnings reaction over the last 4-8 prints ("cap").
- **R7:** open interest >= 250 and spread <= 25% of mid on the exact contract.
- **OI:** open interest, the number of contracts outstanding.
- **BE:** breakeven, strike + premium paid.
- **Closed-end fund:** a fund that trades like a stock; no analyst coverage, outside the universe.
