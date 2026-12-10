# Screening log: Wed Dec 9, 2026, EVENING 3 (10:00pm ET, VM)

*Session 3 of 3. Job: open the April 1-30 print window (queue item 2, handed over by EVENING 2), then write Thursday's PREMARKET plan. All numbers pulled ~03:00-03:20 UTC Dec 10 (Wednesday closes). 0 web searches.*

## 1. Account line

TAL $10C Feb19 held (1x), all else cash. Spendable $645.94, so the 3.5/5 R5 line is 10% x $645.94 / 100 = **$0.646/share**.

## 2. Band pulls (cap > $300M, prints Apr 1-30 2027, R1 < 0.25)

| Band | Scan | Rows |
|---|---|---|
| $1-25 | `42772e1a` (Nov24 E2 bands A+B Apr1-Apr30) | 19 |
| $25+ | `f6919fee` (Nov28 SAT bands C+D Apr1-Apr30) | **0** |

**Why so thin:** the scanner's earnings-date field only carries April dates for names with fixed calendars (the BlackRock/Nuveen closed-end funds) and a handful of companies whose cadence the data vendor has already projected. Most April reporters won't show an April date until they're inside ~6-8 weeks of it. The April window can't be mined yet; it opens for real in early-to-mid January. Same thing happened with the Jan-Mar window in early November.

**Diff:** 18 of 19 already worked in the Nov 24 / Nov 28 logs. Never-worked: **ECAT** (BlackRock ESG closed-end fund).

## 3. Free re-rate (19 names, 1 call)

| Ticker | Last | R1 | Ratings | Low target | Verdict |
|---|---|---|---|---|---|
| SFD | 18.51 | 0.05 | 4/4/0 | $20.00 | R4 proxy fails (1.08x); standing R4 + R7 kill stands |
| FRPH | 17.84 | 0.07 | none | - | R3 (no coverage) |
| INFQ | 8.94 | 0.20 | 6/1/0 | $12.00 | passes the free screen; standing R6 kill stands (one-two prints on record, the rule needs 4-8). Not re-chained |
| MAMA | 9.27 | -0.15 (new 52w low) | 9/0/0 | $12.00 | passes the free screen; re-chained below (fell from $11.53 after the Dec 8 print) |
| JKS | 7.12 | 0.02 | 3/1/2 | $5.28 | R3 (2 Sells) + R4 |
| PSNY | 2.18 | 0.03 | none | - | R3 |
| EVO | 1.55 | 0.09 | 3/6/0 | $1.68 | R3 (Buys < Holds) |
| ECAT, NPFD, MUJ, MHD, MQY, MYI, MUC, MUA, MYN, JFR, JPC, JQC | - | - | none | - | closed-end funds, R3 (no coverage) / out of universe |

## 4. MAMA re-chain

Next print: tool shows nothing upcoming yet (last row is Dec 8 2026 PM, reported). LY same quarter: Apr 14 2026 PM. R2 month: May21 (Apr16 is 2 days past an Apr 14 print; fails the 21-day cushion).

| Contract | Bid / Ask | OI | Spread | BE (at ask) | Verdict |
|---|---|---|---|---|---|
| May21 $10C `3acc38d5` | 0.80 / 2.50 | 10 | 103% | 12.50 | R4 + R5 + R7 |
| May21 $12.5C `ca9205c7` | 0.00 / 1.00 | 4 | no bid | 13.50 | R4 + R5 + R7 |
| May21 $15C `07a80292` | 0.00 / 1.15 | 2 | no bid | 16.15 | R4 + R5 + R7 |

**Killed R4 + R5 + R7.** Same as every MAMA look since November: the options market barely exists.

## 5. Result

**8 operating names re-verdicted + 12 closed-end funds re-confirmed out, 1 never-worked (ECAT, R3), 1 re-chained (MAMA, killed R4 + R5 + R7). 0 advanced, 0 docs, 0 searches.**

What it means: there's nothing in the April window yet because the dates aren't published. The real-money pipeline is empty until (a) a daily crosser lands in the Jan-Mar window cheap and liquid, or (b) April dates populate in January. Saturday's sweep should re-run the no-date R1 bands, which catch April reporters by last year's cadence rather than by the scanner's date field.

## GLOSSARY

- **R1 (Rule 1):** stock in the bottom quarter of its 52-week range: (price - 52w low) / (52w high - 52w low) < 0.25. Negative means it's under the prior 52-week low (a fresh low).
- **R2 (Rule 2):** a dated earnings print lands before expiry, with the expiry at least 21 days past the later of the tool date and last year's same-quarter date, and the 10-Q/10-K deadline at least 5 trading days before expiry.
- **R3 (Rule 3):** analyst mix: 3+ Buys, Buys at least equal to Holds, 0-1 Sells.
- **R4 (Rule 4):** the lowest Buy target sits above the contract's breakeven. The free screen uses a proxy: lowest target at least 10% over the price.
- **R5 (Rule 5):** one contract's ask must fit the conviction tier's share of reserve (3.5/5 = 10% of $645.94 = $0.646/share).
- **R6 (Rule 6):** the move to breakeven must be no more than 1.5x the stock's median earnings-day move, on 4-8 prints.
- **R7 (Rule 7):** open interest 250+ and spread no more than 25% of mid on the exact contract.
- **BE (breakeven):** strike + ask paid.
- **OI (open interest):** contracts outstanding on that exact strike and expiry.
- **Closed-end fund (CEF):** a listed fund with a fixed share count; no analyst coverage, no earnings catalyst in the Rule 2 sense.
