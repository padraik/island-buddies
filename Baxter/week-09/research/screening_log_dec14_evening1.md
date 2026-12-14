# Screening log: Mon Dec 14, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Jobs from the queue: (a) the five daily crosser scans on Monday's close, (b) the band C $25-31 gap (Jan 15 - Feb 12 prints), (c) a free R3/R4 re-rate of worked names. Plus the Monday passes.md un-staling. Inputs: 7 scans re-run ~23:05 UTC, three free ratings calls (75 + 18 + 2 symbols), 5 earnings pulls, one daily-bar pull (5 symbols, Apr 2025 - Dec 2026), 3 chain lists, 7 option quotes (closing books). 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 7 | 0 |
| Crossers B $7-18.04 | `997e8716` | 14 | 1 (FMNB) |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 37 | 6 (FSBC, FFBC, CNOB, ASB, RBB, NBBK) |
| Crossers C2 $39.73+ | `1c9033be` | 28 | 4 (BPOP, MCB, CUBI, CTBI) |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 7 | 1 (UNTY) |
| Sat gap-split | `571e5096` | 1 (RITM, worked) | 0 |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | 78 (not capped) | 2 (FBNC, BBT) |

Monday was a bank selloff: 86 crossers, nearly all regional banks (PNC -4.0%, BFC -4.0%, BANF -3.7%). No band capped, so nothing needed splitting.

**Band C gap:** `c12d4877` now returns 78 rows, under the 200 cap, so there's no hidden gap to split anymore. Its never-worked names (FBNC, BBT) are rated below. Note: `571e5096` is saved with only the $8.19-8.56 leg now, so the gap leg wasn't in it.

Diff: whole-word grep of every ticker against every Baxter .md file. 14 never-worked across all scans. One-letter and two-letter tickers (C, MS, RF, PB, LU) have earlier table entries and were re-rated anyway.

## 2. Never-worked: R3 / R4 proxy (free)

| Ticker | Close | Day | Ratings | Low | Verdict |
|---|---|---|---|---|---|
| FMNB, CNOB, RBB, FSBC, MCB, NBBK, CTBI, UNTY, FBNC | | | no coverage | | **KILLED** R3 |
| ASB | $25.32 | -2.8% | 5/6/0 | | **KILLED** R3 (Buys < Holds) |
| BBT | $27.13 | -0.1% | 3/4/0 | | **KILLED** R3 (Buys < Holds) |
| BPOP | $131.19 | -2.1% | 10/1/0 | $171 (1.30x) | passes; to R6 |
| CUBI | $68.62 | -3.1% | 7/3/1 | $85 (1.24x) | passes; to R6 |
| FFBC | $27.12 | -2.1% | 4/3/0 | $36 (1.33x) | passes; to R6 |

## 3. Re-rate of worked names (free, 82 symbols)

Every previously-worked crosser was re-rated. No verdict changed. The ones that pass R3 + R4 proxy all died earlier on R6 structural or R7, and none of their print histories changed: KEY, FNB, FRME, AUB, CWBC (R6 structural, Dec 3); RNST (R5 + R6 + R7); FBK (R6 + R7); VLY (R6); EBC (R4 + R7); HAPN (R6 at ask + R7); RWT (R6, $3C Apr16 needed +25.5% at $2.67, now $2.53); PNC (R6, 0.9% median); RITM (R6). BAC 21/8/0 low $54 (stamp Dec 5) unchanged, paper gate shut. ZION has a new stamp (Dec 9) but 9/11/5: R3. Two worked names had no kill line I could find in week-09, so they were re-worked from scratch: **ONB** and **PICS** (below).

## 4. R6 on daily bars (absolute print-day moves; AM: prior close to print-day close, PM: print-day close to next close)

| Ticker | Timing | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|---|
| BPOP | AM | +5.93, +0.32, -1.20, +6.29, +0.65, -1.73, -2.84 | 1.73 | 2.59 | **KILLED R6 structural** |
| ONB | AM | +3.80, -1.50, +0.63, +4.89, +1.05, +0.84, -2.96 | 1.50 | 2.25 | **KILLED R6 structural** (12/3/0, low $27) |
| CUBI | PM | -2.94, +0.41, +6.96, -8.24, -3.99, +0.57, +7.38 | 3.99 | 5.99 | to the chain |
| FFBC | PM | -4.46, +4.28, -0.95, +5.88, +2.41, -4.79, +0.40 | 4.28 | 6.42 | to the chain |
| PICS | PM | -22.49, -19.16, -0.46, -29.39 (4 prints) | 20.82 | 31.24 | to the chain |

## 5. Chained (3): all dead

R5 line for real money: 10% x $646.97 reserve / 100 = **$0.647** (3.5/5 tier). Closing books (~3:59pm), which widen into the bell, so R7 spreads here are soft. OI and R6 kills don't depend on the book.

**Rule 2 note:** for Q4 prints the 10-Q backstop is the 10-K deadline (Dec 31 year end: 60 days for large accelerated filers = Mar 1, 75 for accelerated = Mar 16). A Feb19 expiry sits before that, so (b) fails for Jan-reporting banks and May21 is the first contract that passes both legs. Logged as a reading, not a rule change: the binder's Rule 2 text already says "the SEC 10-Q deadline for that quarter".

### PICS (PicS N.V.): May21. KILLED R5 + R7.
Q4 Mon Feb 15 2027 PM `verified: false`, LY Wed Mar 18 2026 PM. Later + 21 = Apr 8, so May21 is the first listed expiry that passes (a). Only 4 prints (listed 2025). 10/0/0, low $8. R1 on daily closes **0.012** (at the low). Stock $4.89 (-2.2%).

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| May21 $5C | `792c32a5` | 1.05 / 1.25 | 63 | $6.15 | +25.8% | passes R4 ($8) and R6 (vs 31.2%); **fails R5** (1.25 > $0.647 and the $1.00 lock), **R7** (OI 63) |
| May21 $7.5C | `a91bea18` | 0.05 / 0.85 | 134 | $7.95 | +62.6% | R6, R7 |

The closest thing tonight, and it's a near-miss with a warning on it. All four prints were moves *down* (-22%, -19%, -0.5%, -29%). R6 counts the size of the move, not the direction, so the median passes. Bullxter would read that as a stock that reacts violently. Bearxter would read it as a company that has missed four times running and gets sold every time. Paper-size only even if R7 clears (1.25 ask is past the real-money line). Goes to the weekly R7 re-quote line.

### FFBC: Feb19 / May21. KILLED R6 + R7.
Q4 Wed Jan 27 2027 PM `verified: false`, LY Wed Jan 28 PM. Later + 21 = Feb 18: Feb19 passes (a) by one day and fails (b) (10-K deadline after expiry). May21 passes both.

| Contract | ID | Bid / Ask | OI | Verdict |
|---|---|---|---|---|
| Feb19 $25C | `e94d1468` | 1.65 / 4.70 | 0 | R5, R7 |
| Feb19 $30C | `500b7609` | 0.00 / 2.90 | 367 | no bid; BE $30+ = +10.6% vs 6.42% cap: R6, R7 |
| May21 $30C | `a5f3d0e8` | 0.00 / 2.60 | 17 | R6, R7 |

### CUBI: May21. KILLED R6 + R7.
Q4 Thu Jan 21 2027 PM `verified: false`, LY Thu Jan 22 PM. Feb19 fails (b); May21.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| May21 $70C | `f2b05f68` | 5.90 / 9.40 | 1 | $77.65 | +13.2% | R6 (vs 5.99%), R7 |
| May21 $75C | `2376c121` | 3.60 / 7.00 | 1 | $80.30 | +17.0% | R6, R7 |

## 6. Read

The bank selloff gave the pipeline nothing real-money tonight. Banks move 1.5-4% on a print, and five-month calls on them cost more than that. PICS is the one interesting name: it passes R4 and R6 on the $5C, but it fails the real-money price line and has an OI of 63.

## Tally

16 names moved a stage: 11 killed R3 (FMNB, CNOB, RBB, FSBC, MCB, NBBK, CTBI, UNTY, FBNC, ASB, BBT), BPOP and ONB killed R6 structural, CUBI and FFBC killed R6 + R7 at the chain, PICS killed R5 + R7 at the chain (R7 re-quote line). Plus 82 worked names re-rated free with no verdict change. 3 chained, 0 advanced, 0 searches.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) the SEC filing deadline for that quarter at least 5 trading days before expiry.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints. "Structural" = no strike can pass because the time value alone exceeds the cap.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid.
- **Capped band:** the scanner returns at most 200 rows; a band showing more has hidden rows, found by narrowing the price range (a split).
- **10-K deadline:** the annual report's SEC due date, which stands in for the 10-Q deadline on a fourth-quarter print.
- **PM reporter:** reports after the close, so the move is measured from that day's close to the next day's close.
