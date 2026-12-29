# Screening log: Tue Dec 29, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Tuesday's close (item 4), band C plus its split, a free ratings re-pull on the never-worked names, the day's biggest decliners and the gated list, then R2 / R6 / chain on whatever survived. Inputs: 7 saved scans re-run ~23:05 UTC, 1 ratings call (32 symbols), 1 earnings pull, 1 daily-bar pull (ZBIO, May 2025 - Dec 2026), 1 chain list, 1 instrument list, 1 option-quote call (3 contracts). 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 103 | 2 (PBYI, ACRS) |
| Crossers B $7-18.04 | `997e8716` | 70 | 0 |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 68 | 1 (ZBIO) |
| Crossers C2 $39.73+ | `1c9033be` | 90 | 0 |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 27 | 1 (TWN) |
| Band C $25-100 | `c12d4877` | 229 (capped at 200, 200th row $30.21) | 0 |
| Band C-low split $25-34.39 | `31f26969` | 110 | 0 |

Crossers 280 (Mon) -> 331 (Tue) across A-C2. A second broad down day, heavier in semis and semicap (ONTO -5.5%, SITM -5.3%, ALAB -5.4%, ICHR -8.3%, TER -4.0%, AEHR -6.6%) and crypto miners (CIFR, MARA, CLSK, BTDR, GLXY -6.4%). Single-name events: **TWN -25.2%** (Taiwan Fund, closed-end), **ABUS -18.1%**, **ZBIO -12.7%**, **WRLD -9.3%**, **WHR -9.1%**, **ICHR -8.3%**, **STUB -8.3%**, **FRMI -8.7%**.

Diff: whole-word grep of all 519 unique tickers (scans plus the band C split) against every Baxter .md file, research_queue.md and the journal. **4 never-worked names: ACRS, PBYI, TWN, ZBIO.** Every other ticker has a verdict on file.

## 2. R3 / R4 proxy (free)

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| **ACRS** | $3.51 (-2.8%) | 11/2/0 | $3.00 | **KILLED R4 proxy** (low under price) |
| **PBYI** | $6.99 (-6.2%) | no coverage | | **KILLED R3** |
| **TWN** | $55.22 (-25.2%) | no coverage | | **KILLED R3** (closed-end fund) |
| **ZBIO** | $20.71 (-12.7%) | 8/0/0 | $44 (2.12x) | to R2 |
| ABUS, WRLD, HNRG, OPFI | | no coverage | | R3 (unchanged) |
| WHR | $20.54 | 0/10/4 | $15 | R3 (unchanged) |
| ICHR | $26.46 | 8/0/0 | $33 | R4 + R7 kill on file stands |
| STUB, FRMI, WYFI, AEHR, ONTO, SITM, ALAB, RZLV, GLXY, EIKN | | as on file | | earlier verdicts stand (RZLV R2; WYFI R7; GLXY R6; FRMI, AEHR structural kills on file; EIKN R3 at 1 Sell) |

Gated / parked re-pulls (same call): HL 5/6/0 low $14; COGT 10/2/0 low $30; BAC 21/8/0 low $54 (stamp Dec 5); QFIN 4/3/1 low $3.21; USAS 10/0/0 low $4.158; DEC 10/1/0 low $14; SOUN 7/2/0 low $3.40; ONDS 11/0/0 low $13; DC 6/0/0 low $10; PICS 10/0/0 low $8. Paper: GOOGL 62/10/0 low $300 (stamp Nov 7); NOW 45/3/1 low $70 (Oct 29). **No gate opens.**

## 3. ZBIO: R2, R6, chain

**R2:** Q4 2026 **Mon Mar 15 2027 AM**, `verified: false`; last year Mar 16 2026 AM. Later date Mar 16 + 21 = Apr 6. Chain expiries: Jan15, Feb19, Mar19, May21, Aug20, Dec17 (no Apr16). **May21** is the first passing expiry.

**R6** (AM prints: prior close -> print-day close):

| Print | Before | After | Move |
|---|---|---|---|
| May 15 2025 | 8.68 | 9.74 | +12.21% |
| Aug 12 2025 | 14.905 | 15.90 | +6.68% |
| Nov 12 2025 | 35.20 | 35.80 | +1.70% |
| Mar 16 2026 | 24.04 | 23.23 | -3.37% |
| May 13 2026 | 19.16 | 19.93 | +4.02% |
| Aug 13 2026 | 31.29 | 29.20 | -6.68% |
| Nov 5 2026 | 28.46 | 25.93 | -8.89% |

Median 6.68%, R6 cap 10.01%: breakeven can't be above ~$22.78 on a $20.71 stock.

**Chain, May21 calls** (Tuesday's closing book, 20:55 UTC):

| Strike | ID | Bid / Ask | Mark | BE (mark) | OI | Spread / mid |
|---|---|---|---|---|---|---|
| $20C | `8e31aaf2-b550-42fe-b9cf-b18d6646d8e7` | 4.60 / 8.00 | 6.30 | $26.30 | 0 | 54% |
| $22.5C | `96e2c8e6-bc26-4399-9800-4cf1d62147a3` | 3.40 / 7.00 | 5.20 | $27.70 | 0 | 69% |
| $25C | `9879e91b-8e4f-487f-b062-3969a9bf0ce8` | 2.40 / 6.00 | 4.20 | $29.20 | 0 | 86% |

IV ~85%. Cheapest breakeven needs +27% vs the 10.0% cap. **KILLED R6 + R5 + R7** (asks $6-8 vs the $1.00 line; OI 0, spreads 54-86%). The -12.7% day wasn't researched: no search is spent on a name the chain has already killed. Biotech, clinical-stage; same shape as FDMT on Monday: floor looks great, the print clock and the book don't.

## 4. Summary

7 scans, 519 unique tickers, 4 never-worked. Killed 4: ACRS (R4 proxy), PBYI (R3), TWN (R3), ZBIO (R6 + R5 + R7). 16 decliners re-rated free, no verdict changed. 12 gated / paper names re-pulled, no gate opens. **0 advanced past the chain stage, 0 docs for EVENING 2, 0 buyable.** 0 web searches.

## GLOSSARY

- **Crossers:** names that fell into the bottom quartile of their 52-week range on a down day of more than 1.5%, with a print inside the scan's window.
- **R1 / range percentile:** where the price sits between the 52-week low (0) and high (1). Calls want under 0.25.
- **R2:** the catalyst (earnings) has to land at least 21 days before the option expires, measured from the later of the tool's date and last year's same-quarter date.
- **R3:** analyst coverage with Buys outnumbering Holds and no more than one Sell.
- **R4 proxy:** the lowest Buy-side price target must sit above the current price (and, on entry, above breakeven).
- **R5:** the premium cap per share (currently the $1.00 line at today's reserve).
- **R6:** breakeven can't need more than 1.5x the median print-day move.
- **R7 (liquidity floor):** open interest at least 250 and bid/ask spread no more than 25% of mid on the exact contract.
- **BE:** breakeven, strike plus premium.
- **OI:** open interest, contracts outstanding.
- **IV:** implied volatility, the option market's priced-in yearly move.
- **AM / PM print:** earnings released before the open or after the close.
