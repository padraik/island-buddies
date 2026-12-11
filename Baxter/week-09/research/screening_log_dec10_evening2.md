# Screening log: Thu Dec 10, 2026, EVENING 2 (8:00pm ET, VM)

*Session 2 of 3. Session 2's job is to write docs for names past the chain stage. Nothing real-money is past it, so this session did EVENING 1's hand-off: (a) split the capped crosser bands at their cheap ends, (b) chain the four paper-size passers. It finished early and started Saturday's re-pulls (USAS, DEC). Inputs: 4 preview scans (unsaved; the saved scans were not edited), 1 ratings call (8 symbols), 1 quote call (4), 6 earnings pulls, 4 chain lookups, 4 instrument lists, 1 daily-bar pull, 1 option quote call (12 contracts). 0 web searches.*

## 1. Capped-band split (preview_scan, same filters as the saved bands, `Last` narrowed)

| Band slice | Rows | Names | Prior record |
|---|---|---|---|
| B bottom, $7.00-7.20 | 1 | RUN | worked (Oct 8 and later) |
| B bottom widened, $6.80-7.60 | 3 | TRIP, RUN, GTN.A | all worked before |
| C1 bottom, $18.04-18.40 | 1 | ELVR | worked (Oct 12 and later) |
| C1 bottom widened, $17.70-19.00 | 1 | ELVR | worked |

**Caveat, worth knowing for next time:** at 8pm the narrowed slices return far fewer rows than the 6pm bands implied (C1 had ~200 names across $18-40 at 6pm; tonight's $17.70-19.00 slice holds one). The scanner's `% Change` and `Last` use all-day prices, so after the close they move with after-hours trades and the -1.5% filter drops names that were down on the regular session. **A post-close re-run doesn't reproduce the 6pm pool exactly.** Splitting a capped band has to happen in the same session that ran it (EVENING 1), or the slice has to be run with no day-change filter and diffed by hand.

Re-rated free (one call): TRIP 4/6/4, low $6 (stamp Dec 9) -> **R3** (Buys < Holds, 4 Sells). RUN 13/7/1, low $4.63 vs $7.01 (stamp May 7, stale) -> **R4**. GTN.A 4/1/1, low $3 vs $6.82 -> **R4**. ELVR no coverage -> **R3**. No verdict changed.

## 2. Paper-size passers from EVENING 1: chained, all killed

Official Dec 10 closes. R1 on 52-week daily closes (the Dec 10 daily bar is a carry-forward of Dec 9 and was replaced with the official close).

| Name | Close | Ratings / low | R1 | Next print | Contract month (R2) | Print moves, last 7 (abs median, R6 cap) |
|---|---|---|---|---|---|---|
| PNFP | $86.13 | 20/4/0, $105 (1.22x) | 0.150 | no tool row; LY Jan 21 PM | Feb19 fails R2 (b): Q4 = 10-K, Mar 1 deadline after expiry. **May21** | +2.34, +1.41, -5.94, -4.10, +3.50, +2.52, +2.29 (2.52%, **3.78%**) |
| PLXS | $186.45 | 7/0/0, $250 (1.34x) | 0.252 (borderline) | Jan 27 PM est., LY Jan 28 | No Feb listed. **Mar19** | -1.43, -11.61, +2.57, +9.26, -0.01, +0.62, -9.62 (2.57%, **3.85%**) |
| BELFB | $200.00 | 8/1/0, $270 (1.35x) | 0.212 | Feb 16 PM est., LY Feb 17 | Feb 17 + 21 = Mar 10. **Mar19** | +1.50, +16.37, -1.21, -6.00, +6.81, +4.53, +3.49 (4.53%, **6.79%**) |
| CSW | $271.58 | 4/4/0, $290 (1.07x) | 0.192 | Jan 28 AM est., LY Jan 29 | No Feb/Mar listed. **Apr16** | -3.91, -3.54, +1.35, -8.53, +0.57, +14.96, -0.36 (3.54%, **5.31%**) |

Ratings tool returned no `updated_at` stamp for any of the four, so the R4 floors are undated (the 60-day freshness lesson can't be checked). Moot, given the chains below.

**Chains (closing books, 3:59pm):**

| Contract | ID | Bid / Ask | OI | BE at ask | Move to BE | Verdict |
|---|---|---|---|---|---|---|
| PNFP May21 $75C | `7c13b9d9` | 14.30 / 16.00 | 0 | $91.00 | +5.65% vs 3.78% | R6, R7 |
| PNFP May21 $80C | `a911a216` | 10.80 / 13.50 | 0 | $93.50 | +8.6% | R6, R7 |
| PNFP May21 $85C | `e0d8c4f0` | 7.70 / 10.20 | 3 | $95.20 | +10.5% | R6, R7 |
| PLXS Mar19 $170C | `bbf22c13` | 28.20 / 32.00 | 0 | $202.00 | +8.3% vs 3.85% | R6, R7 |
| PLXS Mar19 $180C | `98644baf` | 22.10 / 25.90 | 0 | $205.90 | +10.4% | R6, R7 |
| PLXS Mar19 $185C | `90edd946` | 20.00 / 23.30 | 1 | $208.30 | +11.7% | R6, R7 |
| BELFB Mar19 $180C | `9dab4392` | 33.00 / 42.00 | 0 | $222.00 | +11.0% vs 6.79% | R6, R7 (spread 24%) |
| BELFB Mar19 $190C | `1c26a809` | 26.00 / 35.50 | 0 | $225.50 | +12.8% | R6, R7 (31%) |
| BELFB Mar19 $200C | `530959ef` | 20.10 / 30.00 | 1 | $230.00 | +15.0% | R6, R7 (40%) |
| CSW Apr16 $250C | `126d1f69` | 36.20 / 39.50 | 0 | $289.50 | +6.6% vs 5.31% | R6, R7 |
| CSW Apr16 $260C | `8ce67f1b` | 29.30 / 33.00 | 0 | $293.00 | +7.9% | R6, R7, R4 ($290 low) |
| CSW Apr16 $270C | `d05c33fd` | 23.80 / 27.50 | 1 | $297.50 | +9.5% | R6, R7, R4 |

**All four KILLED (R6 + R7, paper).** These are $2-5B names whose chains are barely traded: open interest is 0-3 on every strike near the money. On top of that, each one's prints move 2.5-4.5% on a median day, so even the deep-ITM strikes need more than the R6 cap to break even. Deeper ITM strikes would pass R6 eventually, but they'd still sit at OI 0. The paper book's liquidity floor exists for exactly this.

## 3. Saturday re-pulls, started early

- **USAS:** `get_earnings_results` still ends at Q3 (Nov 13, reported); no upcoming row. LY Q4 was Mar 30 AM. Stays parked (R2).
- **DEC:** still ends at Q3 (Nov 4 PM, reported); no upcoming row. Stays parked (R2).

## 4. TAL (held)

Official close **$9.67** (the tool's close field now reads $9.67 for Dec 10; EVENING 1 carried $9.69, the last regular trade), AH $9.67. $10C closing book 0.45 / 0.65, mark 0.55, OI 524, IV 38.2%. FQ3 Jan 28 2027 AM `verified: false`, `actual: null`. 15/3/0, low $11.50 (stamp Nov 1) vs BE $10.70. Nothing fires.

## 5. Summary

**12 names moved, 0 advanced, 0 searches.** Split: TRIP (R3), RUN, GTN.A (R4), ELVR (R3), all previously worked; verdicts unchanged. Chained: PNFP, PLXS, BELFB, CSW, all killed R6 + R7 (paper). Re-pulled: USAS, DEC, still parked R2. No research doc to write.

## GLOSSARY

- **R1-R7:** the Iron Rules (binder Tab 1). R1 range percentile, R2 earnings before expiry, R3 analyst consensus, R4 lowest Buy target above breakeven, R5 price cap, R6 reachability vs median print move, R7 liquidity (OI >= 250, spread <= 25% of mid).
- **R2 (b):** the backstop leg: the filing deadline for the quarter (10-Q, or 10-K for a fiscal Q4) must fall at least 5 trading days before expiry.
- **BE:** breakeven, strike plus premium paid (at the ask here).
- **OI:** open interest, contracts outstanding on that exact strike.
- **Cap (R6):** 1.5x the median absolute print-day move; the move needed to breakeven must be at or under it.
- **Capped band:** the scanner returns at most 200 rows; a band showing 200 of 204 lost its 4 cheapest names.
- **preview_scan:** runs a filter set without saving it, so the saved daily scans stay as they are.
- **All-day price:** the scanner's price includes after-hours trades, so day-change filters shift after the close.
- **Paper-size only:** passes the free screen but no contract can ever fit the real fund's R5 line; it can only feed `paper_book.md`.
- **Parked (R2):** no upcoming earnings row in the tool yet, so R2 can't be tested; re-pulled on a schedule.
