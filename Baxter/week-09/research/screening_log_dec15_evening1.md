# Screening log: Tue Dec 15, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Tuesday's close. Inputs: 6 saved scans re-run ~23:05 UTC, 2 preview splits for the capped bands, one free ratings call (25 symbols), 4 earnings pulls, one daily-bar pull (4 symbols, Apr 2025 - Nov 2026), 2 chain lists, 7 option quotes (closing books). 0 web searches. passes.md un-staling not due (done Mon Dec 14).*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 111 | 1 (HEPS) |
| Crossers B $7-18.04 | `997e8716` | 160 | 12 (NVGS, ARCC, CMDB, NX, NWBI, DNOW, VET, NEXA, NMR, KRNY, GPRK, CFFN) |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 183 | 13 (ORRF, ST, UVSP, AROW, CPF, PEBO, NWFL, ING, TILE, BFST, KRG, SMFG, SHBI) |
| Crossers C2 $39.73+ | `1c9033be` | **249 (capped)**, 200 shown down to $53.07 | 6 (AMP, AIT, QCRH, THFF, WFG, JOE) |
| C2 split, $39.73-53.07 (preview, not saved) | | 50 | 4 (DLB, NWN, GABC, UBSI) |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 49 | 4 (AZZ, RPGL, WS, AIFU) |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **282 (capped)**, 200 shown down to $36.34 | 2 new beyond the crossers (SLF, GOLD) |
| Band C split, $25-36.34 (preview, not saved) | | 83 | 0 beyond the crossers (UVSP, AROW, CPF, PEBO, NWFL, ING, BFST already listed) |

Tuesday was a broad selloff: crossers went from 86 (Monday) to 703. Monday was banks; today it was everything (A band alone went 7 -> 111). Both capped bands were split the same session, so nothing is hidden.

Diff: whole-word grep of every ticker against every Baxter .md file. **42 never-worked.** The session cap is 25 names, so the 25 worked tonight are the cheapest bands first (real-money prices), plus AIFU from the near window. The other 17 go to EVENING 2: **SMFG, SHBI, AMP, AIT, QCRH, THFF, WFG, JOE, DLB, NWN, GABC, UBSI, AZZ, RPGL, WS, SLF, GOLD.**

## 2. R3 / R4 proxy (free, 25 names)

| Ticker | Close | Day | Ratings | Low | Verdict |
|---|---|---|---|---|---|
| HEPS, CMDB, NX, NEXA, KRNY, GPRK, CFFN, AIFU, ORRF, UVSP, AROW, CPF, NWFL, TILE, BFST | | | no coverage | | **KILLED** R3 |
| NWBI | $12.58 | -2.9% | 1/7/0 | | **KILLED** R3 (Buys < Holds) |
| VET | $9.52 | -3.4% | 5/6/0 | | **KILLED** R3 (Buys < Holds) |
| PEBO | $32.19 | -2.6% | 2/5/0 | | **KILLED** R3 |
| KRG | $23.99 | -2.1% | 2/9/1 | | **KILLED** R3 |
| ING | $27.77 | -2.0% | 15/5/3 | | **KILLED** R3 (3 Sells) |
| NMR | $8.14 | -1.9% | 6/4/0 | $8.87, stamp **Jan 11 2024** | **KILLED** R4 (stale floor, Tab 6: targets must be dated within 60 days) |
| NVGS | $17.98 | -2.0% | 7/1/0 | $22.50 (1.25x) | passes; to R6 |
| ARCC | $17.66 | -4.7% | 11/1/0 | $20 (1.13x) | passes; to R6 (BDC) |
| DNOW | $12.32 | -2.7% | 6/0/0 | $17 (1.38x) | passes; to R6 |
| ST | $35.19 | -2.3% | 9/6/0 | $40 (1.14x), stamp Nov 18 | passes; to R6 |

## 3. R6 on daily bars (absolute print-day moves; AM: prior close to print-day close, PM: print-day close to next close)

| Ticker | Timing | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|---|
| NVGS | PM (one AM) | +2.12, -1.38, +3.36, -11.55, +0.31, -3.92, +0.74 | 2.12 | 3.18 | **KILLED R6 structural** |
| ARCC | AM | -2.73, -0.70, +1.23, +2.25, +1.67, -1.73, -0.54 | 1.67 | 2.50 | **KILLED R6 structural** |
| DNOW | AM | -8.55, -7.48, -0.27, -19.13, -3.33, +8.23, -10.74 | 8.23 | 12.35 | to the chain |
| ST | PM | +13.76, -3.57, +5.80, +6.06, -4.72, +4.33, -3.40 | 4.72 | 7.08 | to the chain |

## 4. Chained (2): both dead

R5 line for real money: 10% x $646.97 reserve / 100 = **$0.647** (3.5/5 tier). Closing books (~3:59pm), which widen into the bell, so the R7 spreads are soft. The OI and R6 kills don't depend on the book.

### ST (Sensata): Mar19. KILLED R6 + R7 (and R5).
Q4 Thu Feb 18 2027 PM `verified: false`, LY Thu Feb 19 2026 PM. Later + 21 = Mar 12; the 10-K backstop (Mar 1) is 13 trading days before Mar 19. Mar19 passes R2. Stock $35.19.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| Mar19 $35C | `ff0e0722` | 2.45 / 4.50 | 1 | $38.48 | +9.3% | R5, R6 (cap 7.08%), R7 |
| Mar19 $37.5C | `43025b25` | 1.35 / 3.80 | 104 | $40.08 | +13.9% | R5, R6, R7 |
| Mar19 $40C | `552141ff` | 0.10 / 4.70 | 15 | $42.40 | +20.5% | R5, R6, R7 |

### DNOW: May21. KILLED R6 + R7 (and R5).
Q4 Fri Feb 19 2027 AM `verified: false`, LY Fri Feb 20 2026 AM. Listed expiries: Dec18, Jan15, Feb19, May21. Feb19 fails R2 (the print lands on expiry day); May21 is the first that passes (Mar 13 cushion, Mar 1 backstop). Stock $12.32.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| May21 $13C | `43b0e5e4` | 0.15 / 2.90 | 2 | $14.53 | +17.9% | R5, R6 (cap 12.35%), R7 |
| May21 $14C | `1c85afd2` | 0.20 / 2.55 | 26 | $15.38 | +24.8% | R5, R6, R7 |
| May21 $15C | `2223258b` | 0.05 / 2.15 | 40 | $16.10 | +30.7% | R5, R6, R7 |
| May21 $16C | `9e2b5a2a` | 0.00 / 2.10 | 1 | n/a | n/a | no bid, R7 |

## 5. Tally

25 moved, 2 chained, 0 advanced, 0 searches. 17 never-worked names carried to EVENING 2. Real-money pipeline: still nothing past the chain stage.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) the SEC filing deadline for that quarter at least 5 trading days before expiry.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain. A target older than 60 days isn't a floor.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints. "Structural" = the cap is so small that no strike's time value fits under it.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid.
- **Capped band:** the scanner returns at most 200 rows; a band showing more has hidden rows, found by narrowing the price range (a split).
- **BDC:** business development company, a closed-end lender (ARCC). Prints rarely move them much.
- **10-K deadline:** the annual report's SEC due date, which stands in for the 10-Q deadline on a fourth-quarter print.
- **PM reporter:** reports after the close, so the move is measured from that day's close to the next day's close.
