# Screening log: Fri Dec 11, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job: the five saved daily scans on Friday's close, re-rate the never-worked free, chain only what passes R3 + R4 proxy. Inputs: scans re-run ~23:05 UTC, one free ratings call (21 symbols), 5 earnings pulls, 2 daily-bar pulls for print history (plus one weekly pull at the wrong grain, discarded), 10 option quotes. 1 web search (the WRAP's NOW question, section 5).*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 45 | 1 (JOUT) |
| Crossers A $1-7 | `ba004a4f` | 72 | 1 (KOS) |
| Crossers B $7-18.04 | `997e8716` | 69 | 3 (CRGY, EBC, VLY) |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 81 | 9 (BUSE, IBCP, LQDT, TRMK, VNOM, AR, HP; plus RH re-rated) |
| Crossers C2 $39.73+ | `1c9033be` | 105 | 8 (AXS, EIG, JXN, NOG, SFST, SMBK, SYBT, UCB) |

No band capped, so nothing needed splitting. Friday was a milder red day than Thursday: 327 crossers vs 783. Energy (oil services, E&Ps) and regional banks made up most of the pool.

372 unique tickers, diffed by whole-word grep against every Baxter file and the research queue: **18 never-worked**. 24 one- and two-letter tickers checked by hand against prior table entries; AR (0 records) and HP (1 stray hit, no verdict) counted as never-worked. **20 names rated**, plus RH re-rated because it fell 22.7% today.

## 2. Never-worked: R3 / R4 proxy (one free call)

| Ticker | Close | Day | Ratings | Low | Verdict |
|---|---|---|---|---|---|
| EIG, IBCP, JOUT, JXN, LQDT, SFST | | | no coverage | | **KILLED** R3 |
| BUSE | $25.22 | -1.8% | 2/5/0 | | **KILLED** R3 (Buys < Holds) |
| SMBK | $40.43 | -2.3% | 2/4/0 | | **KILLED** R3 |
| SYBT | $66.71 | -2.4% | 0/6/0 | | **KILLED** R3 |
| TRMK | $39.12 | -2.4% | 0/6/0 | | **KILLED** R3 |
| UCB | $31.11 | -1.8% | 3/4/0 | | **KILLED** R3 |
| KOS | $1.43 | -8.9% | 6/5/3 | | **KILLED** R3 (3 Sells) |
| NOG | $19.58 | -9.2% | 5/5/2 | | **KILLED** R3 (2 Sells) |
| HP | $31.74 | -9.0% | 9/8/2 (stamp Nov 2024) | | **KILLED** R3 (2 Sells) |
| RH (re-rate) | $64.40 | -22.7% | 4/17/2 | | **KILLED** R3, unchanged |
| AXS | $96.33 | -4.8% | 7/6/0 | $104 (1.08x) | passes, barely; paper-size only, thin R4. Not chained |
| AR | $34.00 | -5.7% | 24/5/0 | $40 (1.18x) | passes; paper-size only |
| VNOM | $39.14 | -6.0% | 22/1/0 | $46 (1.18x) | passes; paper-size only |
| EBC | $19.29 | -2.0% | 6/2/0 | $23 (1.19x) | passes, chained |
| VLY | $12.23 | -1.9% | 12/2/0 | $16 (1.31x) | passes, chained |
| CRGY | $9.335 | -9.5% | 18/3/0 | $14 (1.50x) | passes, chained |

## 3. Chained (3): all dead

R5 line for real money: 10% x $645.94 reserve / 100 = **$0.646** (3.5/5 tier). Closing books (~3:59pm), which have widened into the bell all week (TAL Dec 9-11), so R7 on these quotes is soft. R6 kills don't depend on the book.

**Print history (R6), daily closes, absolute reaction moves (PM prints: close to next close; AM: prior close to print-day close):**
- CRGY (PM, 7 prints): -3.40, +5.41, -5.74, +4.95, +1.53, -1.31, -3.41. **Median 3.41%, cap 5.12%.**
- VLY (AM, 7 prints): +1.16, -1.75, +4.24, +3.26, +3.92, -0.48, +6.07. **Median 3.26%, cap 4.89%.**

### CRGY: Apr16 (no Feb or Mar listed). KILLED R6 (+ R5 / R7 on the closing book).
Q4 Tue Feb 24 2027 PM `verified: false`, LY Wed Feb 25 PM. Later + 21 = Mar 18, Apr16 passes R2.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| Apr16 $10C | `44b2f0ea` | 0.40 / 1.10 | 133 | $10.75 | +15.2% | R5, R6, R7 |
| Apr16 $11C | `698f26d2` | 0.20 / 0.75 | 920 | $11.475 | +22.9% | R6, R7 (spread 116%) |
| Apr16 $12C | `bf55995e` | 0.05 / 0.60 | 505 | $12.325 | +32.0% | R6, R7 |

The most interesting name of the night: 18 Buys, a $14 floor 50% over the price, down 9.5% on the oil selloff. But it moves about 3.4% on a print, and no strike under the line gets within four times that.

### VLY: Mar19 (no Feb listed). KILLED R6 (+ R7).
Q4 Thu Jan 28 2027 AM `verified: false`, LY Thu Jan 29 AM. Later + 21 = Feb 19, Mar19 passes R2.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| Mar19 $12C | `a5b47a78` | 0.55 / 1.15 | 15 | $12.85 | +5.1% | R5, R6 (barely), R7 |
| Mar19 $13C | `ff2b3981` | 0.30 / 0.65 | 21 | $13.475 | +10.2% | R6, R7 (OI) |
| Mar19 $14C | `903e33ef` | 0.05 / 0.50 | 568 | $14.275 | +16.7% | R6, R7 |

### EBC: Feb19. KILLED R4 + R7.
Q4 Thu Jan 21 2027 PM `verified: false`, LY Thu Jan 22 PM. Later + 21 = Feb 12, Feb19 passes R2.

| Contract | ID | Bid / Ask | OI | Verdict |
|---|---|---|---|---|
| Feb19 $20C | `f0f6a373` | 0.00 / 2.55 | 0 | R7 (no bid, no OI) |
| Feb19 $22.5C | `2c5f0826` | 0.00 / 0.75 | 184 | R4 (BE $23.25 at the ask > $23 low), R7 |

## 4. Paper-size passers: R6 before the chain

- **VNOM** (PM, 5 real prints; RH history is interpolated flat before Aug 18 2025): -2.96, +1.18, -1.92, -3.09, -3.39. **Median 2.96%, cap 4.44%.** Q4 Mon Feb 22 2027 PM est. Mar19 would pass R2. **KILLED R6**: a three-month at-the-money call on a ~35-45% IV name costs roughly 7-9% of the stock, so its breakeven sits past the cap before any strike is picked. Inferred from typical pricing, not quoted. Re-quote only if VNOM ever shows a print over 5%.
- **AR** (PM, 5 prints): -5.03, -3.70, +0.64, +0.46, -2.16. **Median 2.16%, cap 3.24%.** Q4 Wed Feb 10 2027 PM est. **KILLED R6**, same reasoning.
- **AXS:** not chained. R4 floor only 1.08x, and Buys barely clear Holds (7/6). Insurers move little on prints. Low priority; Saturday only if time remains.

## 5. NOW's two-day slide (the WRAP's question, 1 search)

One search: "ServiceNow stock falls December 11 2026". Every dated result was about earlier drops (the Oct 29 2026 Q3 miss, -26.8% per MarketBeat; a Jan 29 2026 piece). The search tool's summary credited a record 25% fall "on December 11" to a bookings miss. That is the Oct 29 print, misdated, so I discarded it. **No Dec 10-11 NOW news found.** NOW closed $75.55 (-5.5%) and was $75.72 after hours. Read for now: the same broad software and growth selloff that took GOOGL down. Unverified. Paper Rule 4 is unchanged (45/4/1, low $80 is the KeyBanc Sell, not a Buy floor).

## Tally

20 never-worked rated (+1 re-rate), 3 chained, 2 paper-size R6 checks, **0 advanced**, 1 search. Nothing real-money is past the chain stage, so EVENING 2 has no doc to write.

## GLOSSARY

- **R1-R7:** the Iron Rules (binder Tab 1). R1 range percentile, R2 earnings before expiry, R3 analyst consensus, R4 lowest Buy target above breakeven, R5 price cap, R6 reachability vs median print move, R7 liquidity (OI >= 250, spread <= 25% of mid).
- **R4 proxy:** a free screen check that the lowest analyst target sits above today's price with room for a breakeven.
- **BE:** breakeven, strike plus premium paid.
- **OI:** open interest, contracts outstanding on that exact strike.
- **Cap (R6):** 1.5x the median absolute print-day move. The move needed to reach breakeven must be at or under it.
- **Crossers:** names in the bottom quartile of their 52-week range that fell more than 1.5% on the day.
- **Closing book:** the bid/ask in the last minutes of the session. This week it has widened into the bell on most small contracts, so an R7 kill on it alone gets a daytime re-quote.
- **Paper-size only:** passes the free screen, but no contract can ever fit the real fund's R5 line, so it can only feed `paper_book.md`.
- **Interpolated bars:** price history the tool fills in where it has no real trades. They don't count as prints.
