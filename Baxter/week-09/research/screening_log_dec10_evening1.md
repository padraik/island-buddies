# Screening log: Thu Dec 10, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job: the five saved daily scans on Thursday's close, re-rate the never-worked free, chain only what passes R3 + R4 proxy. Inputs: scans re-run ~23:05 UTC, one free ratings call (29 symbols), 4 earnings pulls, one daily-bar pull for print history, 8 option quotes. 2 web searches (the WRAP's GOOGL/NOW questions, section 6).*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 56 | 0 |
| Crossers A $1-7 | `ba004a4f` | 183 | see below |
| Crossers B $7-18.04 | `997e8716` | 200 of 204 (capped) | see below |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 200 of 204 (capped) | see below |
| Crossers C2 $39.73+ | `1c9033be` | 200 of 347 (capped) | see below |

**Thursday was a broad selloff.** Wednesday's four crosser bands held 112 names; Thursday's hold 938, and three bands hit the 200-row cap. Filters verified unchanged (prints Jan 15 - Mar 31, R1 < 0.25, day change < -1.5%, cap > $300M). Median day change across the 783 returned crossers: **-4.4%** (range -20.6% to -1.5%). The capped rows were not re-split by price this session: the cut-off names are the cheapest in each band, sorted by price, so the next sessions can split the bands if needed. Most of the pool is already worked from the Jan 15 - Mar 31 dated sweeps (Dec 8-9).

783 unique tickers, diffed by whole-word grep against every week folder, passes.md, the Baxter root files, and the research queue: **23 never-worked**. Plus 54 one- and two-letter tickers the grep can't diff; matched by hand against prior table entries, 6 had no record (BW, CV, HE, LU, SW, UA). **29 names rated.**

## 2. Never-worked: R3 / R4 proxy (29, one free call)

| Ticker | Close | Day | Ratings | Low | Verdict |
|---|---|---|---|---|---|
| AAT, AVIR, BBSI, BFC, BRBS, BWMX, DGICA, FULC, HVT, ITIC, OPY, BW, CV, HE, LU | | | no coverage | | **KILLED** R3 |
| DOW | | | 7/15/2 | | **KILLED** R3 |
| LECO | $252.22 | -5.1% | 7/8/0 | $280 | **KILLED** R3 (Buys < Holds) |
| SNA | | | 5/7/2 | | **KILLED** R3 |
| PS | | | 1/7/3 | | **KILLED** R3 |
| UA | | | 4/19/4 | | **KILLED** R3 |
| CSW | $271.40 | -5.9% | 4/4/0 | $290 (1.07x) | passes R3; paper-size only, thin R4 |
| TSM | $323.25 | -5.3% | 20/1/0 | $440 | passes; paper-size only (prints Jan 15, near window) |
| BELFB | $200.00 | -5.1% | 8/1/0 | $270 | passes; paper-size only |
| PLXS | $186.45 | -5.5% | 7/0/0 | $250 | passes; paper-size only |
| PNFP | $86.00 | -3.4% | 20/4/0 | $105 | passes; paper-size only |
| SW | $38.25 | -7.1% | 16/1/0 | $46 (stamp Nov 1 **2025**, stale) | passes free screen, chained |
| RNST | $35.42 | -3.8% | 6/1/0 | $44 | passes, chained |
| ESI | $29.63 | -6.6% | 13/1/0 | $42 | passes, chained |
| WRBY | $22.37 | -8.7% | 10/4/0 | $25 (1.12x) | passes, chained |

## 3. Chained (4): every one dead on R5

R5 line for real money: 10% x $645.94 reserve / 100 = **$0.646** (3.5/5 tier). Closing books (3:59pm).

**Print history (R6), last 7 prints, daily closes, absolute reaction moves:**
- WRBY (AM): +2.85, -3.37, -11.13, +17.82, +23.47, -7.89, +22.50. **Median 11.13%, cap 16.7%.**
- SW (AM): -3.69, -1.74, -12.18, +9.90, -3.25, -5.00, -5.20. **Median 5.00%, cap 7.5%.**
- ESI (PM): +6.82, +1.94, +0.80, +4.27, +9.75, -3.54, -8.89. **Median 4.27%, cap 6.4%.**
- RNST (PM): +8.66, -2.71, -3.83, +3.04, -0.25, -0.14, -3.34. **Median 3.04%, cap 4.6%.**

### WRBY: Mar19. KILLED R4 + R5.
Q4 Thu Feb 25 2027 AM `verified: false`, LY Feb 26 AM. Later + 21 = Mar 19 = the expiry, passes R2 (a) exactly; (b) the 10-K deadline depends on filer status (Mar 1 large accelerated passes, Mar 16 accelerated fails), unchecked because the chain kills it first. No Feb or Apr listed.

| Contract | ID | Bid / Ask | OI | BE at ask | Verdict |
|---|---|---|---|---|---|
| Mar19 $22.5C | `772a3ac6` | 3.00 / 3.80 | 170 | $26.30 | R4 ($25 low), R5, R7 |
| Mar19 $25C | `be9094d7` | 1.90 / 2.65 | 301 | $27.65 | R4, R5 |

Best R6 profile in the batch (16.7% cap, the stock needs ~17.6% to the $22.5C BE at the ask), but the $25 floor sits under every breakeven and the asks are 3-6x the line.

### ESI: May21 (Feb19 fails R2: Feb 17 LY + 21 = Mar 10; no Mar/Apr listed). KILLED R5 + R7.

| Contract | ID | Bid / Ask | OI | BE at ask | Verdict |
|---|---|---|---|---|---|
| May21 $30C | `7aa8ce89` | 3.60 / 5.60 | 0 | $35.60 | R5, R6 (+20% vs 6.4%), R7 |
| May21 $31C | `1a36994e` | 3.10 / 5.90 | 0 | $36.90 | R5, R6, R7 |

### SW: Apr16 (Feb 11 LY + 21 = Mar 4; no Mar listed). KILLED R5 + R6 + R7.

| Contract | ID | Bid / Ask | OI | BE at ask | Verdict |
|---|---|---|---|---|---|
| Apr16 $37.5C | `84db1045` | 3.60 / 4.90 | 4 | $42.40 | R5, R6 (+10.9% vs 7.5%), R7 |
| Apr16 $40C | `b69cf281` | 2.80 / 3.80 | 133 | $43.80 | R5, R6 (+14.5%), R7 |

### RNST: Mar19 (Jan 27 LY + 21 = Feb 17; no Feb listed). KILLED R5 + R6 + R7.

| Contract | ID | Bid / Ask | OI | BE at ask | Verdict |
|---|---|---|---|---|---|
| Mar19 $35C | `ed90c15a` | 2.05 / 4.90 | 10 | $39.90 | R5, R6 (+12.6% vs 4.6%), R7 |
| Mar19 $40C | `efa0b83d` | 0.10 / 3.30 | 2 | $43.30 | R5, R6, R7 |

## 4. Paper-size passers handed to EVENING 2 (chain only)

PNFP (Jan 21 est., Feb19), PLXS (Jan 28 est., Feb19 if the cushion holds), BELFB (Feb 18 est.), CSW (Jan 29 est., thin 1.07x floor). TSM prints ~Jan 15 (near window), no ramp room: skip. These can only ever be paper entries at a $0.646 line.

## 5. TAL (held)

Official close $9.69, AH $9.67. $10C closing book 0.45 / 0.65, mark 0.55, OI 524. FQ3 Jan 28 AM unverified, `actual: null`; 15/3/0, low $11.50 vs BE $10.70. Nothing fires. TAL was **not** in today's crosser pool: it closed up 0.4% on a day the median crosser fell 4.4%.

## 6. The WRAP's two questions (one search each)

- **Why GOOGL (-3.8%) and NOW (-4.8%) fell Thursday:** the search returned only the Oct 29 Q3 selloff coverage (GOOGL -12.6%, NOW -26% that day). **Nothing dated Dec 10 found.** Best reading from this session's own data: a broad down day (938 crossers, median -4.4%), not a company event. Unverified.
- **Is NOW's $80 tool low still the KeyBanc Sell:** the search confirms KeyBanc at **Underweight** with a cut target (one summary says $85); it does not show an $80 figure from a named firm. The tool's $80 (stamp Oct 29) is most likely the KeyBanc number, but it's still **inferred, not confirmed**. It's a Sell-side target in either case, so the paper position's Rule 4 (lowest **Buy** target) isn't touched by it.

## 7. Summary

**29 rated, 4 chained, 0 advanced, 2 searches.** Killed: 15 no coverage + DOW, LECO, SNA, PS, UA (R3); WRBY (R4 + R5); ESI (R5 + R7); SW, RNST (R5 + R6 + R7). Handed on as paper-size only: PNFP, PLXS, BELFB, CSW. Skipped: TSM (near window).

## GLOSSARY

- **R1-R7:** the Iron Rules (binder Tab 1). R1 range percentile, R2 earnings before expiry, R3 analyst consensus, R4 lowest Buy target above breakeven, R5 price cap, R6 reachability vs median print move, R7 liquidity (OI >= 250, spread <= 25% of mid).
- **R4 proxy:** a free screen check that the lowest analyst target sits above today's price with room for a breakeven.
- **BE:** breakeven, strike plus premium paid (at the ask here).
- **OI:** open interest, contracts outstanding on that exact strike.
- **Cap (R6):** 1.5x the median absolute print-day move; the move needed to breakeven must be at or under it.
- **Crossers:** names in the bottom quartile of their 52-week range that fell more than 1.5% on the day.
- **Capped band:** the scanner returns at most 200 rows; a band showing 200 of 204 lost its 4 cheapest names.
- **Paper-size only:** passes the free screen but no contract can ever fit the real fund's R5 line; it can only feed `paper_book.md`.
- **Stale stamp:** the ratings tool's last-updated date is old enough that the low target may no longer be current.
