# Screening log: Tue Dec 29, 2026, EVENING 2 (8:00pm ET, VM)

*Session 2 of 3. Nothing real-money cleared the chain stage tonight or in EVENING 1, so there is no doc to write. Per the session rule, this session started EVENING 3's job: the R7 re-quote line (queue item 10) pulled forward on Tuesday's full-day closing book, and Wednesday's PREMARKET / OPEN plans. Inputs: 1 option-quote call (10 contracts), 1 equity-quote call (11 symbols), 1 ratings call (11 symbols). 0 web searches.*

## 1. R7 re-quote line (queue item 10), Tuesday's closing book

Quotes stamped ~20:59 UTC Dec 29 (the closing book; ZURA's last update 14:31 UTC). Stocks at the official Dec 29 close. R5 lines on reserve $646.97: 3.5/5 $0.647, the $1.00 lock above that.

| Contract | Stock (Dec 29) | Bid / Ask | Spread % mid | OI | R7 | R5 | Ratings (B/H/S, low) |
|---|---|---|---|---|---|---|---|
| FUBO May21 $7C | $5.81 | 0.77 / 1.19 | 43% | 601 | fail (spread) | fail | 7/2/0, $10 |
| ALHC May21 $7.5C | $6.97 | 0.75 / 1.60 | 72% | 144 | fail | fail | 10/7/0, $8 |
| PUMP Mar19 $7.5C | $7.01 | 0.50 / 0.90 | 57% | 350 | fail (spread) | over 3.5/5, under lock | 12/2/0, $9 |
| WVE Apr16 $3C | $2.69 | 0.25 / 1.00 | 120% | 10 | fail | fail | 19/1/0, $8.37 |
| SANA Apr16 $2.5C | $2.43 | 0.35 / 1.10 | 103% | 595 | fail (spread) | fail | 8/2/0, $7 |
| CTMX May21 $2C | $2.00 | 0.20 / 1.20 | 143% | 254 | fail (spread) | fail | 8/0/0, $5 |
| ALLO May21 $1C | $0.707 | 0.10 / 0.35 | 111% | 1,278 | fail (spread) | pass | 11/1/0, $4 |
| ZURA Jun17 $1C | $0.928 | 0.00 / 0.40 | no bid | 2,857 | fail | pass | 7/1/0, $2 |
| PICS May21 $5C | $5.05 | 0.75 / 1.15 | 42% | 63 | fail | fail | 10/0/0, $8 |
| ONDS Apr16 $4C | $4.98 | 1.38 / 1.52 | 9.7% | 5,900 | **pass** | **fail** (1.52 vs 1.00 lock) | 11/0/0, $13 |

ONDS Apr16 $4C on R6: at the ask, BE $5.52 = +10.8% vs the 13.2% cap (passes); at the mid, BE $5.45 = +9.4%. Same verdict as Saturday and Monday: R5 only, and it would take reserve of roughly $1,520 at 3.5/5 before the ask fits under a percentage line (the $1.00 lock binds first regardless). SOUN (not an R7 name; R6 + R4 proxy kill): 7/2/0, low still $3.40, stock $2.68. No R3 count changed on any of the 11.

**0 advanced.** Every name except ONDS still dies on the R7 spread, the same verdicts as Monday's book.

## 2. Summary

11 re-quoted / re-rated, 0 verdicts changed, 0 advanced, 0 docs, 0 searches. Wednesday's PREMARKET / OPEN plans drafted in `research_queue.md` for EVENING 3 to confirm.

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
