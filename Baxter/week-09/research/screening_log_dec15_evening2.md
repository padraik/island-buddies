# Screening log: Tue Dec 15, 2026, EVENING 2 (8:00pm ET, VM)

*Session 2 of 3. Session 2's job is research docs for names past the chain stage; there are none, so it worked the 17 never-worked crossers EVENING 1 carried over, then the parked/gated names' free re-pull (USAS / DEC were due Wed, pulled a night early). Inputs: 2 ratings calls (18 + 6 symbols), 2 quote calls, 10 earnings pulls, one daily-bar pull (7 symbols, Apr 2025 - Dec 2026), 3 chain lists, 11 option quotes (closing books, 20:55-20:59 UTC). 0 web searches.*

## 1. R3 / R4 proxy (free, 17 names)

| Ticker | Close | Ratings | Low target (stamp) | Verdict |
|---|---|---|---|---|
| SHBI, THFF, JOE, RPGL, WS | | no coverage | | **KILLED** R3 |
| AMP | | 7/7/2 | | **KILLED** R3 (2 Sells) |
| SLF | | 5/9/2 | | **KILLED** R3 (Buys < Holds, 2 Sells) |
| NWN | | 4/5/0 | | **KILLED** R3 (Buys < Holds) |
| UBSI | | 3/4/0 | | **KILLED** R3 (Buys < Holds) |
| SMFG | $20.86 | 14/1/0 | $15.65 (undated) | **KILLED** R4 proxy (floor 25% under the stock) |
| AIT | $281.43 | 7/2/0 | $350 (undated) | passes; to R6 |
| QCRH | $85.64 | 4/2/0 | $107 (undated) | passes; to R6 |
| WFG | $61.65 | 5/2/0 | $67.93 (Dec 1) | passes; to R6 |
| DLB | $52.29 | 4/2/0 | $60 (undated) | passes; to R6 |
| GABC | $41.91 | 3/3/0 | $53 (undated) | passes (Buys = Holds); to R6 |
| AZZ | $120.51 | 6/5/0 | $145 (undated) | passes; to R6 |
| GOLD | $37.56 | 5/1/0 | $44 (undated) | passes; to R6 |

Most of these tool lows carry no stamp. That only matters at a doc; none got that far.

## 2. R1 + R6 on daily bars (absolute print-day moves, last 7 prints; all PM reporters except AIT, AM)

| Ticker | R1 | Next print (tool) | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|---|---|
| AIT | 0.246 | Jan 26 AM est. | -5.98, -0.97, -0.76, -6.82, 1.05, 1.51, -8.35 | 1.51 | 2.27% | **KILLED** R6 structural |
| QCRH | 0.213 | Jan 26 PM est. | -2.50, -1.21, 3.18, 1.54, -0.46, 1.18, 0.08 | 1.21 | 1.81% | **KILLED** R6 structural (bank) |
| WFG | 0.177 | Feb 10 PM est. | -2.27, -5.95, -1.76, -1.78, 0.30, -4.25, -0.68 | 1.78 | 2.67% | **KILLED** R6 structural |
| GABC | 0.243 | Jan 25 PM est. | 2.61, 0.07, 2.69, 3.65, -1.59, 4.48, -3.74 | 2.69 | 4.04% | **KILLED** R6 structural (bank) |
| DLB | 0.186 | Jan 28 PM est. (LY Jan 29) | -1.72, -6.97, 0.06, 1.84, -10.41, 13.58, -3.49 | 3.49 | 5.23% | to chain |
| AZZ | 0.250 | **Jan 6 PM verified** (LY Jan 7) | 3.14, 5.31, -4.90, 6.56, 8.66, -1.88, 0.69 | 4.90 | 7.35% | to chain |
| GOLD | 0.192 | Feb 4 PM est. (LY Feb 5) | -13.27, -1.68, 1.20, 9.87, 0.95, -5.34, -9.46 | 5.34 | 8.01% | to chain |

R1 uses the official Dec 15 close against the trailing-252-bar high/low. (The bar pull returned a duplicate Dec 15 bar carrying Dec 14's close for six of the seven names; print moves don't touch it.)

## 3. Chains (closing books)

R2 contract: AZZ Feb19 (Jan 7 + 21 = Jan 28; 10-Q deadline ~Jan 9); DLB Mar19 (no Feb listed; Jan 29 + 21 = Feb 19; 10-Q ~Feb 4); GOLD Mar19 (Feb19 is only 14 days after Feb 5; 10-Q ~Feb 9). All pass R2 on those expiries.

| Contract | ID | Bid / ask | OI | BE at mid | Needs | Fails |
|---|---|---|---|---|---|---|
| AZZ Feb19 $120C | `9405a365` | 7.10 / 11.00 | 86 | $129.05 | **+7.1%** | R5, R7 (OI 86, spread 43%) |
| AZZ Feb19 $125C | `166fde8e` | 5.70 / 7.70 | 0 | $131.70 | +9.3% | R5, R6 (cap 7.35%), R7 |
| AZZ Feb19 $130C | `4202c312` | 3.70 / 6.10 | 174 | $134.90 | +11.9% | R5, R6, R7 |
| AZZ Feb19 $135C | `0c11d617` | 2.45 / 4.60 | 2 | $138.53 | +15.0% | R5, R6, R7 |
| DLB Mar19 $50C | `4f386148` | 4.20 / 6.50 | 10 | $55.35 | +5.9% | R5, R6 (cap 5.23%), R7 |
| DLB Mar19 $55C | `0163e928` | 1.80 / 4.20 | 3 | $58.00 | +10.9% | R5, R6, R7 |
| DLB Mar19 $60C | `11cc16b4` | 0.15 / 3.40 | 40 | $61.78 | +18.1% | R5, R6, R7 |
| GOLD Mar19 $39C | `8b860f86` | 2.90 / 4.60 | 65 | $42.75 | +13.8% | R5, R6 (cap 8.01%), R7 |
| GOLD Mar19 $40C | `4dbc8f94` | 2.50 / 4.30 | 79 | $43.40 | +15.6% | R5, R6, R7 |
| GOLD Mar19 $44C | `08bb25d3` | 0.55 / 3.10 | 13 | $45.83 | +22.0% | R4 ($44 < BE), R5, R6, R7 |
| GOLD Mar19 $45C | `7d1a5ab1` | 1.25 / 2.05 | 600 | $46.65 | +24.2% | R4, R5, R6, R7 (spread 48%) |

R5 line tonight: 3.5/5 = 10% of $646.97 = **$0.647/share** (screen line $1.29). Nothing within reach is close.

**AZZ was the closest:** the $120C passes R6 at mid (+7.1% vs 7.35%) and R2 cleanly (verified Jan 6 print), but OI 86 and a 3.90-wide book on a $9 option fail R7, and a $11 ask is 17x the R5 line. Not a paper candidate either (R7 applies to paper). The closing book could be tighter live, but OI won't reach 250 in three weeks on a strike with 86. **KILLED** R7 (+R5).

DLB, GOLD: **KILLED** R6 (+R5, R7).

## 4. Parked / gated re-pull (free)

| Ticker | Ratings | Low | Close | Note |
|---|---|---|---|---|
| USAS | 10/0/0 | **$4.18** (was $4.91) | $1.77 | low moved down, still 2.4x the stock. No upcoming print in the tool (last Nov 13): stays parked R2 |
| DEC | 11/1/0 | $14 | $12.09 | no upcoming print in the tool: stays parked R2 |
| COGT (paper) | 10/2/0 | $30 | $26.40 | unchanged; gate closed |
| HL (paper) | 6/6/0 | $14 | $11.68 | unchanged |
| BAC (paper) | 21/8/0 | $54 (Dec 5) | $44.21 | unchanged |
| QFIN | 4/3/1 | $3.21 | $6.74 | unchanged, still under ~$7.50: stays killed R4 proxy |

## 5. Tally

17 never-worked moved (9 R3, 1 R4 proxy, 4 R6 structural, 3 chained and killed) + 6 parked/gated re-pulled = 23. 3 chained, 0 advanced, 0 searches. Tuesday's 42 never-worked crossers are all worked. Real-money pipeline: still nothing past the chain stage.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) the SEC filing deadline for that quarter at least 5 trading days before expiry.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints. "Structural" = the cap is so small that no strike's time value fits under it.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid (here at mid).
- **Parked R2:** a name that passes the free checks but has no upcoming earnings date in the tool, so no contract can be proven to cover a print.
- **Gated (paper):** a paper-book name waiting on one specific fact (a fresh Buy target, a count change) before it's worked again.
- **PM / AM reporter:** reports after the close (move = that day's close to next close) or before the open (move = prior close to that day's close).
