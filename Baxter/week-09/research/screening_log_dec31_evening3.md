# Screening log: Thu Dec 31, 2026, EVENING 3 (10:00pm ET, VM)

*Session 3 of 3. Refill check: last sweep Sat Dec 26 (5 trading days), queue 18 items, so no refill trigger; Saturday Jan 2 re-runs the sweep. With the market closed Friday, Thursday's closing book is the book Saturday would have quoted too, so this session pulled Saturday's item (3), the R7 re-quote line (queue item 10), forward. Inputs: 1 option-quote call (10 contracts), 1 equity-quote call (12 symbols), 1 ratings call (12 symbols). 0 web searches.*

## 1. R7 re-quote line (queue item 10), Thursday's closing book

Quotes stamped ~20:50-21:00 UTC Dec 31 (closing book). Stocks at Thursday's last regular trade (official Thursday closes not yet posted at 03:00 UTC). R5 lines on reserve $646.97: 3.5/5 $0.647, the $1.00 lock above that.

| Contract | Stock (Thu last) | Bid / Ask | Spread % mid | OI | R7 | R5 | Ratings (B/H/S, low) |
|---|---|---|---|---|---|---|---|
| FUBO May21 $7C | $5.49 | 0.45 / 0.94 | 70% | 646 | fail (spread) | fail | 7/2/0, $10 |
| ALHC May21 $7.5C | $6.975 | 0.60 / 1.55 | 88% | 144 | fail | fail | 10/7/0, $8 |
| PUMP Mar19 $7.5C | $6.81 | 0.40 / 0.90 | 77% | 546 | fail (spread) | over 3.5/5, under lock | 12/2/0, $9 |
| WVE Apr16 $3C | $2.65 | 0.25 / 3.20 | 171% | 10 | fail | fail | 19/1/0, $8.37 |
| SANA Apr16 $2.5C | $2.31 | 0.40 / 0.95 | 81% | 595 | fail (spread) | fail | 8/2/0, $7 |
| CTMX May21 $2C | $2.005 | 0.10 / 1.10 | 167% | 254 | fail (spread) | fail | 8/0/0, $5 |
| ALLO May21 $1C | $0.698 | 0.10 / 0.25 | 86% | 1,286 | fail (spread) | pass | 11/1/0, $4 |
| ZURA Jun17 $1C | $0.893 | 0.00 / 0.45 | no bid | 2,857 | fail | pass | 7/1/0, $2 |
| PICS May21 $5C | $4.87 | 0.65 / 1.10 | 51% | 63 | fail | fail | 10/0/0, $8 |
| ONDS Apr16 $4C | $4.83 | 1.35 / 1.45 | 7.1% | 5,743 | **pass** | **fail** (1.45 vs 1.00 lock) | 11/0/0, $13 |

ONDS Apr16 $4C on R6: at the ask, BE $5.45 = +12.8% vs the 13.2% cap (passes, by 0.4 points); at the mid, BE $5.40 = +11.8%. Same verdict as Dec 26, 28 and 29: R5 only. The $1.00 transitional lock binds regardless of tier.

Thursday's year-end closing books were wider than Tuesday's on 8 of 10 (FUBO 43% -> 70%, PUMP 57% -> 77%, WVE 120% -> 171%); ONDS tightened (9.7% -> 7.1%). PUMP's OI rose 350 -> 546, now over the R7 OI leg; the spread still fails.

Watch lines (not R7 names): SOUN 7/2/0, low still $3.40, stock $2.515 (R6 + R4 proxy kill stands). CWH 11/3/0, low $5, stock $4.43; EVENING 1 quoted the Mar19 $5C tonight (0.35 / 0.55, OI 192), verdict unchanged (R6 by 10c, R7 both legs).

**0 advanced.** No R3 count changed on any of the 12.

## 2. Summary

12 re-quoted / re-rated, 0 verdicts changed, 0 advanced, 0 docs, 0 searches. Saturday's plan drops item (3) (no new book before Monday). Monday PREMARKET / OPEN plans confirmed in `research_queue.md`.

## GLOSSARY

- **R3:** analyst coverage with Buys at least equal to Holds, at least 3 Buys, and no more than one Sell.
- **R4 proxy:** the lowest Buy-side price target must sit above the current price (and, on entry, above breakeven).
- **R5:** the premium cap per share: tier percentage of reserve (3.5/5 = 10%, so $0.647 tonight), never above the $1.00 transitional lock.
- **R6:** breakeven can't need more than 1.5x the median print-day move.
- **R7 (liquidity floor):** open interest at least 250 and bid/ask spread no more than 25% of mid on the exact contract.
- **Reserve:** spendable settled cash at entry ($646.97 tonight).
- **BE:** breakeven, strike plus premium.
- **OI:** open interest, contracts outstanding.
- **Mid:** halfway between bid and ask.
