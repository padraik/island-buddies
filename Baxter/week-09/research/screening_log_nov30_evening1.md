# Screening log: Mon Nov 30, 2026, EVENING 1 (6:00pm ET, VM)

**Session job:** queue items 1 and 2: re-run the eight Jan 15 - Mar 31 scans on Monday's close and diff against every week-09 log for names that newly crossed under R1 0.25; the CHRW R1 re-check; the Monday passes.md un-staling review. Nothing held, all cash, reconciled.

## 1. The eight scans, Monday close

| Scan | ID | Rows | Note |
|---|---|---|---|
| A $1-8.19, prints Jan 15 - Feb 12 | `b7b61d9f-7278-4bbb-92bd-c096eddf2ee3` | 57 | |
| B $8.19-25, prints Jan 15 - Feb 12 | `770b42be-6b18-4508-974c-6c2e135e1703` | 95 | |
| A $1-8.19, prints Feb 13 - Mar 20 | `01ce0035-28a6-49c0-aed8-0ee1b83da395` | 150 | |
| B $8.19-25, prints Feb 13 - Mar 20 | `fccfd39a-e704-451e-8e48-72719f90258a` | 184 | |
| A+B $1-25, prints Mar 21 - 31 | `a7226397-cbb5-4ff4-b12d-01f39cd0455a` | 47 | |
| D $100+ | `52c79307-721c-4442-9bad-686be5a0f1c2` | 104 | |
| C $25-100 (capped at 200) | `b6dbd264-4f3b-4ba9-a816-fa326dc28075` | 279 | **now covers only $36.33-100** (was $34.39-100 on Friday) |
| C-low $25-34.39 | `31f26969-4131-4f86-a4fb-4baf4a9dbd15` | 68 | |
| **New: C-gap $34.39-36.40** | `4c789f87-298c-49b1-b2d4-742a82e85fca` | 12 | built tonight to close the gap; all 12 already worked (PDFS, TR, NBHC, GIL, AMKR, LGN, OMCL, B, SENEA/B, GFI, PAAS) |

905 rows over the original eight (plus 12 in the gap). Whole-word diff against every file in `week-09/research/` and `Baxter/*.md`: **8 never-worked names**: VOXR, SAIA, PLPC, UGI, WERN, GDRX, AX, ITRN.

## 2. Ratings (get_equity_analyst_ratings, this run) and medians (daily closes, get_earnings_results dates)

| Ticker | Stock | Print (tool) | Ratings B/H/S | Low target | Moves (last 7) | Median | Verdict |
|---|---|---|---|---|---|---|---|
| PLPC | $276.53 | Mar 4 | no coverage | | | | KILLED R3 |
| ITRN | $46.13 | Mar 5 | no coverage | | | | KILLED R3 |
| WERN | $26.77 | Feb 5 | 5/10/2 | $29 (stamp 2020) | | | KILLED R3 (2 Sells, Buys < Holds) |
| GDRX | $2.25 | Feb 26 | 1/12/1 | $2.50 (stamp 2022) | | | KILLED R3 |
| VOXR | $4.23 | Mar 29 PM (f) | 6/0/0 | $6.31 | -1.2 / -6.8 / -4.9 / +9.4 / +0.6 / +3.7 / -0.6 | 3.7% | KILLED R6 structural |
| SAIA | $328.60 | Feb 9 AM (f) | 15/7/1 | $285 (under the stock) | -30.7 / +7.0 / +2.2 / -6.8 / +6.3 / -11.1 / +5.7 | 6.8% | KILLED R6 structural (R4 proxy fails too) |
| UGI | $33.88 | Feb 3 PM (f) | 4/2/0 | $38 | +4.1 / -2.0 / +7.1 / -6.3 / -7.8 / -3.5 / -7.8 | 6.3% | KILLED R6 structural |
| AX | $86.53 | Jan 28 PM (f) | 6/1/0 | $110 | +3.2 / +1.2 / -1.7 / +4.6 / -9.4 / +3.0 / -2.3 | 3.0% | KILLED R6 structural |

R6 structural line: the same as every week-09 session (OSIS 7.3%, NVMI 6.8%, TSEM 6.7% killed). A sub-7.3% median can't pay for 2-5 months of time value on any listed strike.

## 3. CHRW: the R1 re-check fired, then the chain killed it

- Monday close **$143.675** (-2.2%), R1 **0.244**, under the $145.81 line. Straight to the chain, per the queue.
- Ratings 19/7/0, low **$145**, stamp Nov 7. That leaves R4 $1.33 of room over the stock.
- **No Mar19 expiry exists.** Listed: Dec18, Jan15, Feb19, Apr16, May21, ... Feb19 fails R2 leg (b) (10-K deadline Mar 1). So the contract is **Apr16**.
- Apr16 calls, closing quotes:

| Strike | Bid / Ask | OI | BE at ask | vs $145 low |
|---|---|---|---|---|
| $120C `2e34e859-...` | 26.40 / 29.90 | 10 | $149.90 | fails by $4.90 |
| $125C | 23.10 / 26.30 | 0 | $151.30 | fails |
| $130C | 19.60 / 22.90 | 3 | $152.90 | fails |
| $135C | 16.50 / 19.90 | 10 | $154.90 | fails |
| $140C | 13.70 / 17.00 | 5 | $157.00 | fails |
| $145C | 11.10 / 14.50 | 14 | $159.50 | fails |
| $150C | 9.00 / 12.30 | 35 | $162.30 | fails |

- **KILLED R4 (every strike) + R7 (OI 0-35, spreads 12-31%).** R6 would have passed ($120C needs +4.3% vs 16.6% cap), so the floor killed it. CHRW comes off the queue. A $150+ dated Buy low would reopen it.

## 4. passes.md un-staling (Monday)

- **NIO -> Stopped Watching.** Its own Stop line (Mon Nov 30 3:35pm, the ramp line for the Dec 1 AM print) passed. $2.90 close; 16/7/1, low $3.7036, stamp still Nov 18. The floor gate never opened.
- **COUR -> Keep Watching.** $3.71 close. $3C May21 `0a9945fe-e954-410c-8bf2-955fc1d99629` **0.80 / 1.35** (OI 3,015, IV 69%): BE at the ask $4.35 vs $4.50 low (R4 passes by $0.15), needs +17.3% vs 20.4% cap (R6 passes). **R7 spread 51%** (worse than 35.9% last week) and the ask is over the $1.00 lock and the $0.716 line (R5). 6/6/0, low $4.50, no stamp.

## Verdicts

- **Killed (9):** R3 PLPC, ITRN, WERN, GDRX; R6 structural VOXR, SAIA, UGI, AX; R4 + R7 CHRW.
- **Pass tracker (2):** NIO stopped, COUR kept.
- **Tally:** 11 names moved, 0 advanced, 0 docs, 0 buyable (real or paper), 0 searches. Gap scan built and diffed (0 new).

## The finding

CHRW finally crossed its line and died on R4 anyway: the lowest Buy target ($145) sits $1.33 over the stock, and no Apr16 strike has under $1.33 of time value. Monday's fresh supply was 8 names out of 905 rows, and none survived the screen. The Jan 15 - Mar 31 universe is close to worked out. The rest of the week's new names come from fresh R1 crossings each evening.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date, with the filing deadline 5+ trading days before expiry.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium). The R4 proxy at screening: lowest target above the stock price.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share).
- **R6:** the move to breakeven (strike + ask) can be no more than 1.5x the median earnings-day move over the last 4-8 prints.
- **R6 structural:** the median is so small that no listed strike can pass R6 once time value is paid; killed without quoting the book.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Median print move:** the middle value of the absolute earnings-day moves; sign ignored. AM prints: prior close to print-day close. PM prints: print-day close to next close.
- **BE (breakeven):** strike + premium paid, the price the stock must reach by expiry to not lose money.
- **OI (open interest):** contracts currently open on that exact strike and expiry.
- **Time value:** the part of an option's price above what it's worth if exercised today.
- **(f):** the tool's date is estimated (`verified: false`), not company-announced.
