# Screening log: Wed Dec 16, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Wednesday's close, plus free re-pulls on the gated names. Inputs: 6 saved scans re-run ~23:05 UTC, 1 preview split for the capped band, one free ratings call (14 symbols), 4 earnings pulls, one daily-bar pull (4 symbols, Apr 2025 - Dec 2026), 3 chain lists (IFS has none), 6 option quotes (closing books). 1 web search (NOW's $70 low, paper). passes.md un-staling not due (done Mon Dec 14).*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 94 | 1 (TDAY) |
| Crossers B $7-18.04 | `997e8716` | 75 | 0 |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 44 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 83 | 4 (GHC, BHRB, SPB, TTAN) |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 49 | 1 (MLKN) |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **280 (capped)**, 200 shown down to $35.28 | 1 (IFS) |
| Band C split, $25-35.28 (preview, not saved) | | 81 | 0 |

Wednesday was a smaller selloff than Tuesday (crossers 703 -> 296). Nothing new was hidden in the split.

Diff: whole-word grep of every ticker against every Baxter .md file plus research_queue.md and the journal. Short tickers (B, Z, C, AA, AR, IP, AB, IX, DB, MS, GT, TV, NG, LU, LI, SE, AU, WY, AG, HL, DX, MKC) were checked by hand against table rows and kill lists: all appear in an earlier log with a verdict, **except GL**, whose only prior entries are a June R1 fail and an August PUTS-zone line. GL is at 0.077 of its range now, so it's a re-rate and gets worked tonight. **8 names worked:** TDAY, GHC, BHRB, SPB, TTAN, MLKN, IFS, GL.

## 2. R3 / R4 proxy (free)

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| TDAY, GHC, BHRB, MLKN | | no coverage | | **KILLED** R3 |
| IFS | $45.72 | 7/0/0 | $65 (1.42x) | passes; to R6 |
| SPB | $68.01 | 5/5/0 | $75 (1.10x) | passes (Buys = Holds); to R6 |
| TTAN | $67.33 | 15/3/0 | $76 (1.13x) | passes; to R6 |
| GL | $139.40 | 9/7/0 | $161 (1.15x) | passes; to R6 |

No target stamps came back on these four (the tool only stamps some names), so the R4 proxy is undated. That would have to be fixed with a search before any doc.

Gated / parked re-pulls (free, same call): HL 6/6/0 low $14; COGT 10/2/0 low $30; BAC 21/8/0 low $54 (stamp Dec 5); QFIN 4/3/1 low $3.21; DEC 11/1/0 low $14; USAS 10/0/0 low $4.15 (was $4.18). **Nothing changed enough to open a gate.**

## 3. R6 on daily bars (absolute print-day moves; AM: prior close to print-day close, PM: print-day close to next close)

| Ticker | Next print (tool) | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|---|
| SPB | Thu Feb 4 2027 AM, est. (LY Feb 5) | +3.59, +7.45, +9.71, +10.21, -7.53, +2.12, +0.07 | 7.45 | 11.18 | to the chain |
| TTAN | Thu Mar 11 2027 PM, est. (LY Mar 12) | -6.94, +13.64, +10.47, -6.41, +4.13, -29.98, +8.08 | 8.08 | 12.12 | to the chain |
| GL | Wed Feb 3 2027 PM, est. (LY Feb 4) | +5.38, +0.05, +1.47, +1.80, -7.02, -0.71 | 1.64 | 2.45 | **KILLED R6 structural** |
| IFS | Wed Feb 10 2027 PM, est. (LY Feb 11) | -0.52, +5.55, -3.83, -4.25, +2.09, -4.04, +1.38 | 3.83 | 5.75 | to the chain |

## 4. Chained (3): all dead

R5 line for real money: 10% x $646.97 reserve / 100 = **$0.647** (3.5/5 tier). Closing books (~3:59pm), which widen into the bell, so the R7 spreads are soft. The R6 kills don't depend on the book.

### IFS (Intercorp Financial): KILLED, no listed options.
`get_option_chains` returns no chain. Nothing to buy.

### SPB (Spectrum Brands): Apr16. KILLED R6 + R7 (and R5).
Listed expiries: Dec18, Jan15, Apr16, Jul16. Later date + 21 = Feb 26; the 10-Q deadline (~Feb 6 for a late-Dec quarter end) is far ahead of Apr 16. Jan15 is before the print, so Apr16 is the first that passes R2. Stock $68.01.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| Apr16 $70C | `fd53c91b` | 4.80 / 8.50 | 0 | $76.65 | +12.7% | R5, R6 (cap 11.18%), R7 |
| Apr16 $75C | `9ef0facc` | 2.95 / 6.50 | 1 | $79.73 | +17.2% | R5, R6, R7 |
| Apr16 $80C | `c62b70d4` | 1.30 / 4.10 | 5 | $82.70 | +21.6% | R5, R6, R7 |

### TTAN (ServiceTitan): Apr16. KILLED R6 (and R5, R7 on two of three).
Listed expiries: Dec18, Jan15, Apr16, Jul16 and out. Later + 21 = Apr 1; the 10-K deadline (FY ends Jan 31; ~Apr 1 at 60 days, ~Apr 16 at 75 days) is unconfirmed, so Apr16 may fail R2's backstop too. Stock $67.33.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| Apr16 $70C | `b50c78c2` | 7.20 / 10.00 | 27 | $78.60 | +16.7% | R5, R6 (cap 12.12%), R7 |
| Apr16 $75C | `bd71f299` | 5.80 / 7.50 | 49 | $81.65 | +21.3% | R5, R6, R7 |
| Apr16 $80C | `ca1da54c` | 4.20 / 6.00 | 265 | $85.10 | +26.4% | R5, R6 |

## 5. Paper leftover (one search)

NOW's tool low $70 (paper position): no search result names a $70 target. Canaccord cut to $105 (Buy) on Dec 14; a KeyBanc Underweight at $77 turned up with an unclear date. Counts 46/3/1 and the Oct 29 stamp are unchanged, so the best read is still the one Sell's target. Unresolved, noted in paper_book.md.

## 6. Tally

14 moved (8 never-worked + 6 gated re-pulls), 3 chained, 0 advanced, 1 search. Real-money pipeline: still nothing past the chain stage.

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
- **Re-rate:** a name killed long ago on a rule that has since changed for it (here GL, killed on range in June, now near its low).
- **10-K / 10-Q deadline:** the SEC due date for the annual / quarterly report, used as the worst-case date the print can land.
