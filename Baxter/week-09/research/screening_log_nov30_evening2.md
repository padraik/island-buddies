# Screening log: Mon Nov 30, 2026, EVENING 2 (8:00pm ET, VM)

**Session job:** EVENING 2 writes docs for names past the chain stage. Nothing was past the chain (EVENING 1 advanced 0), so per the queue this session started EVENING 3's refill: (b) the April scans, (c) a low-IV / unworked price slice, then a re-sweep of the nearest print window. Nothing held, all cash, reconciled. Robinhood tools only, ~00:55-01:05 UTC on Monday's closing data. 0 web searches. R5 line: 10% x $715.96 reserve / 100 = **$0.716/share** (3.5/5).

## 1. April-print scans (refill option b)

| Scan | ID | Rows | Note |
|---|---|---|---|
| A+B $1-25, prints Apr 1-30 | `42772e1a-5c4a-439e-b539-b615b3fd611c` | 15 (14 Sat) | 13 already worked; never-worked: **MHD, MYN** (BlackRock muni closed-end funds, out of universe) |
| C+D $25+, prints Apr 1-30 | `f6919fee-23b3-4729-a565-6c35dc37b2cf` | 0 | still empty |

0 live names. The April window still can't be swept properly: the scanner only knows the *next* print, and for nearly everyone that's Q4 in Feb/Mar.

## 2. $15-25 slice, prints Jan 15 - Mar 31 (refill option c)

Preview scan (not saved): market cap $300M+, stock, earnings 2027-01-15 to 2027-03-31, Last $15-25, R1 expression < 0.25, IV column. **113 rows. Whole-word diff against every file in `week-09/research/`: 0 never-worked.** This band is fully fished out, same as the $3-15 low-IV slice on Nov 24.

## 3. Near window re-sweep: prints Dec 2, 2026 - Jan 14, 2027, all prices

Preview scan (not saved): market cap $300M+, stock, earnings 2026-12-02 to 2027-01-14, Last $1+, R1 < 0.25, IV column. **64 rows, 0 never-worked**, but most verdicts were from October, and ratings move. Funds skipped (NXP, EVV, EAD, HIX). Everything over $30 was left on its earlier verdict (R3 on RH / LULU / LEN / NKE / GIS etc., R4 at the strike on ORCL / BIRK; none of it is real-money sized).

**31 sub-$30 operating companies re-rated in one free `get_equity_analyst_ratings` call** (over the 25-name cap; it was one call, so it cost nothing extra, but noted):

| Verdict | Names |
|---|---|
| No coverage (R3) | BBW, PLAB, OXM, DAKT, BMNR, SIFY, YB, ANGO, AVO, VZLA, VFS, UROY, OIO, WDH |
| R3 fail | KRUS 4/5/0, HUBG 2/6/0, PXED 3/5/0, INFY 21/24/7, ACI 4/14/4, DRVN 3/6/2, FCEL 7/3/2, CSIQ 2/6/3, SFIX 1/5/0, WOOF 2/8/3 |
| R4 proxy, effectively | **CHWY** 22/10/0, low $21 vs $20.18 (passes the proxy by $0.82, but stamp Oct 1, and no Jan15 call has a BE under $21). Killed. |
| R6 structural (earlier kill stands) | **UEC** 8/3/0, low $8 vs $6.20; median 5.42% (Nov 12) |
| **Pass the screen, to dates + chain** | **MAMA** 9/0/0 low $18 ($11.12); **PL** 9/5/0 low $17 ($11.75); **MOMO** 6/0/0 low $6.755 ($4.23); **APLD** 17/2/0 low $22 ($13.88); **NNE** 8/1/0 low $18 ($10.17) |

### Dates (get_earnings_results)

| Ticker | Next print | Verified | Contract tested | R2 |
|---|---|---|---|---|
| MAMA | Tue Dec 8 PM | true (LY Dec 8 PM) | Jan15 | passes (Dec 8 + 21 = Dec 29) |
| PL | Thu Dec 10 PM | true (LY Dec 10 PM) | Jan15 | passes |
| MOMO | Mon Dec 7 AM | true (LY Dec 10 AM) | Jan15 | passes |
| APLD | Wed Jan 6 PM | false (LY Jan 7 PM) | **Feb19 (now listed; it wasn't on Nov 2)** | passes (Jan 7 + 21 = Jan 28) |
| NNE | **reported Mon Nov 30 PM** (EPS -0.26 vs -0.29 est.) | true | | **catalyst spent.** Next Tue Feb 16 PM (f): Apr16 territory. After-hours $9.88 vs $10.17 close. |

### Chains (Monday close quotes)

| Contract | Bid / Ask | OI | Spread % of mid | BE at ask | Verdict |
|---|---|---|---|---|---|
| MAMA Jan15 $12.5C `8eb3bb98` | 0.25 / 0.60 | 93 | 82% | $13.10 (+17.8%) | **KILLED R7** (ask fits R5; OI and spread don't). $10C: 1.15 / 2.35, OI 5. Strikes only every $2.50. Same death as Oct 26. |
| PL Jan15 $12C `da5f4375` | 1.00 / 1.85 | 2,400 | 60% | | R5 + R7 |
| PL Jan15 $13C `463cf464` | 0.75 / 1.50 | 71 | 67% | | R5 + R7 |
| PL Jan15 $14C `f0779240` | 0.45 / 1.15 | 101 | 88% | $15.15 (+28.9%) | **KILLED R5 + R7** (every strike's ask over $0.716, IV 88-95%) |
| MOMO Jan15 $4.74C (adjusted) `0d210f30` | 0.00 / 0.20 | 1,527 | n/a | | **KILLED R7**: near-the-money strikes are all adjusted (special dividend), no bid. Next standard strike $8C, +89%. |
| APLD Feb19 $20C `fccef7ec` | 0.94 / 1.03 | 126 | 9% | $21.03 (+51.5%) | **KILLED R5 + R6** (IV ~100%; even the $20C's ask is over the line, and BE needs +51%) |
| APLD Feb19 $14-18C | 2.67-1.18 bids | 0-61 | | $16.76-19.39 | R5 |

**Result: 0 survivors.** 9 names to a new verdict past the free screen (MAMA, PL, MOMO, APLD, NNE, CHWY, UEC, MHD, MYN) + 25 re-killed at the ratings screen. 0 advanced, 0 buyable.

## What it means

Three different ways in tonight (April window, the unworked $15-25 slice, the near window re-rated) and all three came back to the same wall: at a $0.716/share line, the names cheap enough to fit have 70-100% IV and thin books, and the liquid ones cost more than the line. MAMA's $12.5C is the only contract that fit R5, and it has 93 contracts open and an 82% spread.

**NNE goes on the queue for the Feb 16 print** (Apr16 chain; R7 was the Nov 12 kill). It'll show up in the Feb 13 - Mar 20 band A/B scans if Tuesday's close keeps it under 0.25.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date, with the filing deadline 5+ trading days before expiry.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium). The R4 proxy at screening: lowest target above the stock price.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share).
- **R6:** the move to breakeven (strike + ask) can be no more than 1.5x the median earnings-day move over the last 4-8 prints.
- **R6 structural:** the median is so small that no listed strike can pass R6 once time value is paid; killed without quoting the book.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Adjusted strike:** a contract changed by a corporate action (MOMO's special dividend), with an odd strike and a non-standard deliverable. They trade thinly.
- **IV (implied volatility):** the yearly move the option price assumes; 1.00 = 100%.
- **BE (breakeven):** strike + premium paid, the price the stock must reach by expiry to not lose money.
- **OI (open interest):** contracts currently open on that exact strike and expiry.
- **Catalyst spent:** the quarter the trade was built on has already been reported.
- **(f):** the tool's date is estimated (`verified: false`), not company-announced.
