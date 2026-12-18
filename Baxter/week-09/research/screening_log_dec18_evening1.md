# Screening log: Fri Dec 18, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Friday's close, plus free re-pulls on the gated names. Inputs: 6 saved scans re-run ~23:10 UTC, 1 preview split for the capped band, one free ratings call (17 symbols), one quote call (8), 4 earnings pulls, one daily-bar pull (PRGS, BANR, DBVT, Jan 2025 - Dec 2026), 2 chain lists, 2 instrument lists, 6 option quotes (closing books). 0 web searches. passes.md un-staling not due (done Mon Dec 14).*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 48 | 0 |
| Crossers B $7-18.04 | `997e8716` | 51 | 1 (DBVT) |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 35 | 1 (PRGS) |
| Crossers C2 $39.73+ | `1c9033be` | 38 | 2 (ABVX, RBCAA) |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 39 | 1 (NBTX) |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **254 (capped)**, 200 shown down to $32.66 | 1 (BANR) |
| Band C split, $25-32.66 (preview, not saved) | | 55 | 0 (PRGS again) |

Friday was a broad down day for the bottom quartile: crossers went from 53 (Thu) to 172 across A-C2. Homebuilders (DFH, LGIH, LEN, MTH, CCS, GRBK, HOV, MHO, KBH, NVR) and semis (TER, LRCX, ONTO, MKSI, TSEM, CRDO, SNDK) dominate; all already have verdicts.

Diff: whole-word grep of every ticker against every Baxter .md file plus research_queue.md and the journal. Single- and two-letter tickers (C, MS, CE, AB, Z, IP, DB) have earlier verdicts in week-09 tables. **6 names worked:** ABVX, BANR, DBVT, NBTX, PRGS, RBCAA.

## 2. R3 / R4 proxy (free)

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| RBCAA | $74.26 | no coverage | | **KILLED** R3 |
| ABVX | $77.06 | 18/2/0 | $75.25 | **KILLED** R4 proxy (low under price) |
| NBTX | $19.59 (-39.5% today) | 8/1/0 | $30 | to R2 |
| BANR | $61.11 | 5/2/0 | $70 (1.15x) | to R2 |
| PRGS | $29.15 (-21.8% today) | 6/1/0 | $40 (1.37x), no stamp | to R2 |
| DBVT | $8.545 | 8/0/1 | $24.35 (2.85x) | to R2 |

Gated / parked re-pulls (free, same call): HL 6/6/0 low $14; COGT 10/2/0 low $30; BAC 21/8/0 low $54 (stamp Dec 5); QFIN 4/3/1 low $3.21; DEC 11/1/0 low $14; USAS 10/0/0 low $4.15; PAYP 11/2/0 low $17 (stamp Nov 5); ESTA 10/0/0 low $90; MLKN still no coverage. Paper: GOOGL 63/10/0 low $300 (Nov 7); NOW 46/3/1 low $70 (Oct 29). **Nothing changed. No gate opens.**

## 3. R2

| Ticker | Next print (tool) | LY | First expiry passing R2 | Verdict |
|---|---|---|---|---|
| NBTX | none (tool has only stale 2021-labelled rows; 6-K filer) | none | n/a | **KILLED** R2 (6-K filer needs both dates; neither exists). Today's -39% was a non-earnings event. |
| PRGS | Tue Jan 19 2027 PM, `verified: true` | Jan 20 | Feb19 (Jan 20 + 21 = Feb 10; FY ends Nov 30, 10-K due ~Jan 29 at 60 days) | to R6 |
| BANR | Wed Jan 20 2027 PM est. | Jan 21 | Mar19 (10-K due ~Mar 1, so Feb19 fails (b)) | to R6 |
| DBVT | Thu Mar 25 2027 PM est. | Mar 26 | May21 (Mar 26 + 21 = Apr 16; listed expiries skip April) | to R6 |

## 4. R6 on daily bars (absolute print-day moves; PM prints: print-day close to next close)

| Ticker | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|
| BANR | +1.36, +0.57, -0.32, +0.15, +6.56, -1.11, +3.01 | 1.11 | 1.67 | **KILLED** R6 structural (no call with premium fits 1.67%) |
| DBVT | -4.44, -4.12, -2.19, -1.04, -5.38, -1.08, -3.38 | 3.38 | 5.07 | to the chain (expected dead) |
| PRGS | -13.03, +3.10, +10.62, -9.27, +16.62, -8.48 | 9.95 | 14.92 | to the chain |

## 5. Chained (2): both dead

R5 line for real money: 10% x $646.97 reserve / 100 = **$0.647** (3.5/5 tier).

### PRGS (Progress Software): Feb19. KILLED R5 + R7.
Stock $29.15 (closed -21.8% on Friday; cause not looked up). R6 line: breakeven <= $33.50.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| Feb19 $27.5C | `ed7fb35f` | 3.30 / 5.10 | 0 | $31.70 | +8.7% | R6 ok; R5 (5.10 vs 0.647), R7 (OI 0, spread 43%) |
| Feb19 $30C | `015be1ed` | 1.75 / 3.60 | 0 | $32.68 | +12.1% | R6 ok; R5, R7 (OI 0, spread 69%) |
| Feb19 $32.5C | `5550f8f3` | 0.90 / 2.95 | 0 | $34.43 | +18.1% | R5, R6, R7 |
| Feb19 $35C | `189ac15f` | 1.00 / 1.45 | 0 | $36.23 | +24.3% | R5, R6, R7 |

The only real-money story here is R5: two strikes reach the clock, and both cost 5-8x the line. R7 is also an issue at every strike (OI 0 Friday; the post-drop volume, 144 on the $35C, will show up in Monday's OI). There's a Rule 4 problem underneath too: the $40 low has no stamp and the stock just fell 22%, so it's very likely a pre-drop target (Tab 6: a floor is only as good as its publication date). **Paper only, and only if** Monday's OI clears 250 on the $27.5C or $30C and a post-drop target is found. Queued.

### DBVT (DBV Technologies): May21. KILLED R6 + R7 + R5.
Stock $8.545. R6 line: breakeven <= $8.98.

| Contract | ID | Bid / Ask | OI | BE at mid | Move needed | Verdict |
|---|---|---|---|---|---|---|
| May21 $7.5C | `567ad99f` | 0.10 / 5.00 | 0 | $10.05 | +17.6% | R5, R6, R7 |
| May21 $10C | `5fccd058` | 1.00 / 4.30 | 68 | $12.65 | +48.0% | R5, R6, R7 |

Five months of time value at 94-141% IV against a 5% reachability cap. Not close.

## 6. Tally

15 moved (6 worked + 9 gated re-pulls), 2 chained, 0 advanced, 0 searches. Real-money pipeline: still nothing past the chain stage.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) the SEC filing deadline for that quarter at least 5 trading days before expiry. 6-K filers (foreign issuers) need both dates.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain. A target older than 60 days, or published before the drop, isn't a floor.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid.
- **IV (implied volatility):** the yearly move the option price assumes; high IV means expensive time value.
- **OI (open interest):** contracts currently open on that strike; updated overnight.
- **Capped band:** the scanner returns at most 200 rows; a band showing more has hidden rows, found by narrowing the price range (a split).
