# Screening log: Thu Dec 17, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Thursday's close, plus free re-pulls on the gated names. Inputs: 6 saved scans re-run ~23:05 UTC, 1 preview split for the capped band, one free ratings call (14 symbols), one quote call (6), 1 earnings pull, one daily-bar pull (ESTA, May 2025 - Nov 2026), 1 chain list, 5 option quotes (closing books). 0 web searches. passes.md un-staling not due (done Mon Dec 14).*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 15 | 1 (TCPC) |
| Crossers B $7-18.04 | `997e8716` | 9 | 1 (CRD.B) |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 19 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 10 | 1 (ESTA) |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 45 | 0 |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **252 (capped)**, 200 shown down to $32.23 | 0 |
| Band C split, $25-32.23 (preview, not saved) | | 53 | 0 |

Thursday was a quiet tape for the crossers (296 on Wednesday, 53 tonight across A-C2). MLKN fell 21.8% and FICO 4.0%, both already killed (MLKN R3 no coverage Dec 16, re-pulled tonight: still none; FICO R3, 4 Sells).

Diff: whole-word grep of every ticker against every Baxter .md file plus research_queue.md and the journal. One- and two-letter tickers were checked by hand against table rows. All have an earlier verdict (AA, BG, FR, IP, ON R6 structural; BC, MC, Z, AB R3; MS R6 structural Dec 7; SR R4; YB R3; SW, AR, CG worked) **except PB, SF, TR**, whose only hits are inside lists without a clear verdict. Those three are worked tonight with the three never-worked names. **6 names worked:** TCPC, CRD.B, ESTA, PB, SF, TR.

## 2. R3 / R4 proxy (free)

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| TCPC, CRD.B, TR | | no coverage | | **KILLED** R3 |
| PB | $61.89 | 7/6/2 | $70 | **KILLED** R3 (2 Sells) |
| SF | $63.94 | 4/5/0 | $70 (stamp Oct 21) | **KILLED** R3 (Holds > Buys) |
| ESTA | $63.56 | 10/0/0 | $90 (1.42x), no stamp | passes; to R6 |

Gated / parked re-pulls (free, same call): HL 6/6/0 low $14; COGT 10/2/0 low $30; BAC 21/8/0 low $54 (stamp Dec 5); QFIN 4/3/1 low $3.21; DEC 11/1/0 low $14; USAS 10/0/0 low $4.15; PAYP 11/2/0 low $17 (stamp Nov 5). MLKN: still no coverage. **Nothing changed. No gate opens.**

## 3. R6 on daily bars (absolute print-day moves; AM: prior close to print-day close, PM: print-day close to next close)

| Ticker | Next print (tool) | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|---|
| ESTA | Tue Feb 23 2027 AM, est. (LY Feb 24) | +4.60, -13.95, +22.49, +6.28, +5.00, -13.37, -0.81 | 6.28 | 9.43 | to the chain |

(The tool lists the Aug 6 2026 print with `actual: null` but `verified: true`; the bar move is counted.)

## 4. Chained (1): dead

R5 line for real money: 10% x $646.97 reserve / 100 = **$0.647** (3.5/5 tier).

### ESTA (Establishment Labs): May21. KILLED R6 + R7 (and R5).
Listed expiries: Dec18, Jan15, Feb19, May21, Jun17, Aug20, Dec17. Later date + 21 = Mar 17, so Feb19 fails R2; May21 is the first that passes (the 10-K deadline for a Dec FY is ~Mar 1-16, far ahead). Stock $63.56. R6 line: breakeven <= $69.55.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| May21 $60C | `1f31119f` | 10.10 / 14.20 | 4 | $72.15 | +13.5% | R5, R6 (cap 9.43%), R7 |
| May21 $62.5C | `83bc6300` | 8.70 / 12.80 | 11 | $73.25 | +15.2% | R5, R6, R7 |
| May21 $65C | `8f11146a` | 8.00 / 11.70 | 0 | $74.85 | +17.8% | R5, R6, R7 |
| May21 $67.5C | `bda88595` | 6.60 / 11.00 | 0 | $76.30 | +20.0% | R5, R6, R7 |
| May21 $70C | `86a5c2e5` | 5.70 / 10.00 | 0 | $77.85 | +22.5% | R5, R6, R7 |

IV ~60% on a five-month contract means the time value alone outruns a 9.4% cap at every strike. Not close.

## 5. Tally

14 moved (6 worked + 7 gated re-pulls + MLKN re-pull), 1 chained, 0 advanced, 0 searches. Real-money pipeline: still nothing past the chain stage.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) the SEC filing deadline for that quarter at least 5 trading days before expiry.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain. A target older than 60 days isn't a floor.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid.
- **IV (implied volatility):** the yearly move the option price assumes; high IV means expensive time value.
- **Capped band:** the scanner returns at most 200 rows; a band showing more has hidden rows, found by narrowing the price range (a split).
