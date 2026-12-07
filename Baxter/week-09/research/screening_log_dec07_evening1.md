# SCREENING LOG: Mon Dec 7, 2026, EVENING 1 (6:00pm ET, VM)

*All Robinhood numbers pulled this run (23:00-23:25 UTC). Stock and option quotes are Monday's closing quotes. 2 web searches (BAC floor, TAL drift).*

## 1. Account

Nothing held, all cash $715.96 (spendable $715.96, unsettled $0), nothing resting, reconciled. R5 line at 3.5/5 = 10% x $715.96 / 100 = **$0.716**.

## 2. Sources run

| Scan | Rows | Notes |
|---|---|---|
| Crossers A $1-7 `ba004a4f` | 137 | |
| Crossers B $7-18.04 `997e8716` | 138 | |
| Crossers C $18.04+ `1c9033be` | 334 | **Cut at 200** (sorted Last desc, so it stopped at $39.72). Covered the gap with a preview: same filters, Last $18.04-39.73 = 135 rows. |
| Near window `4ce5f377` (prints Dec 2 - Jan 14) | 64 | Nothing new: every name already worked or in the paper book. |

Whole-word diff of all 609 crosser rows vs week-09 and passes.md: **28 never-worked names.** The fourth pass (no-date R1 preview) was not run tonight; it goes to EVENING 3.

## 3. The 28, rated in one free call

| Name | Dir | Last | R1 | Next print (scanner) | Ratings B/H/S | Low tgt | Result |
|---|---|---|---|---|---|---|---|
| CDRO, DJCO, HIFS, HOPE, HTB, NGVT, WSBF, BCML, CBAN, FSUN, GCO, TOWN | CALLS | various | < 0.25 | Jan-Mar | none | - | **No coverage** |
| CBT | CALLS | 71.19 | 0.23 | Feb 3 | 2/4/1 | 68 | R3 |
| CBU | CALLS | 58.80 | 0.24 | Jan 27 | 1/5/0 | 65 | R3 |
| HTLD | CALLS | 10.13 | 0.16 | Feb 3 | 0/4/2 | 10 | R3 |
| PRK | CALLS | 164.94 | 0.24 | Jan 26 | 1/5/0 | 190 | R3 |
| SMBC | CALLS | 62.79 | 0.22 | Jan 21 | 1/5/0 | 74 | R3 |
| BMRC | CALLS | - | < 0.25 | Jan | 1/5/0 | 28 | R3 |
| CVI | CALLS | - | < 0.25 | Feb | 0/4/3 | 29 | R3 |
| FIBK | CALLS | - | < 0.25 | Jan | 1/5/3 | 33 | R3 |
| WSBC | CALLS | - | < 0.25 | Jan | 3/5/0 | 41 | R3 (Buys < Holds) |
| GEV | CALLS | 734.40 | 0.22 | Jan 28 | 31/8/2 | 540 | R3 (2 Sells) |
| CFG | CALLS | 58.35 | 0.16 | Jan 15 | 21/2/0 | 65 (stamp 2023) | Median |
| EFSC | CALLS | 55.81 | 0.24 | Jan 26 | 5/2/0 | 64 | Median |
| HFWA | CALLS | 25.23 | 0.24 | Jan 22 | 3/3/0 | 31 | Median |
| INDB | CALLS | 76.09 | 0.25 | Jan 22 | 5/1/1 | 86 | Median |
| MXL | CALLS | 42.77 | 0.25 | Jan 29 | 8/3/0 | 45 | Median |
| BLTE | CALLS | 139.22 | 0.24 | Mar 2 | 9/0/0 | 200 | Median |

## 4. Medians (5 prints, Oct 2025 - Nov 2026; PM = print-day close to next close, AM = prior close to print-day close)

| Name | Moves | Median | R6 cap | Result |
|---|---|---|---|---|
| CFG | 0.19, 7.11, 1.20, 4.61, 0.11 | 1.20% | 1.80% | **Killed R6 structural** |
| EFSC | 1.77, 2.04, 0.21, 0.97, 1.26 | 1.26% | 1.89% | **Killed R6 structural** |
| HFWA | 0.30, 7.16, 1.34, 0.36, 3.03 | 1.34% | 2.01% | **Killed R6 structural** |
| INDB | 2.86, 2.76, 0.59, 3.05, 3.63 | 2.86% | 4.29% | Chain |
| MXL | 10.84, 9.96, 76.12, 21.54, 2.79 | 10.84% | 16.26% | Chain |
| BLTE | 3.67, 6.68, 2.62, 7.07, 8.99 | 6.68% | 10.02% | Chain |

## 5. Chains (Monday closing quotes)

**R2 month picks.** INDB: Jan 21 PM (f), LY Jan 22; Feb19 clears the 21-day cushion but a Q4 10-K deadline (Mar 1 at best) lands after Feb 19, so **Feb19 fails R2**; May21. MXL: Jan 28 PM (f), LY Jan 29; Mar19 (49 days; 10-K Mar 1 if large accelerated). BLTE (6-K filer): Mar 1 AM (f), LY Mar 2; Mar19 is 17 days (fails cushion), so Jun17.

| Contract | Bid / Ask | OI | BE at ask | Needs | R4 low | Result |
|---|---|---|---|---|---|---|
| MXL $35C Mar19 `99248198` | 12.90 / 14.60 | 5 | 49.60 | +16.0% vs 16.26% | $45 | R4, R7 |
| MXL $40C Mar19 `d1269eb4` | 10.40 / 12.00 | 37 | 52.00 | +21.6% | $45 | R4, R6, R7 |
| MXL $45C Mar19 `9f3b505b` | 8.30 / 9.30 | 132 | 54.30 | +27.0% | $45 | R4, R6, R7 |
| INDB $70C May21 `eb74124a` | 6.50 / 11.00 | 0 | 81.00 | +6.5% vs 4.29% | $86 | R6, R7 |
| INDB $75C May21 `1e3eb17d` | 3.20 / 8.00 | 0 | 83.00 | +9.1% | $86 | R6, R7 |
| INDB $80C May21 `7cf1ffac` | 1.15 / 5.50 | 0 | 85.50 | +12.4% | $86 | R6, R7 |
| BLTE $130C Jun17 `9360c1aa` | 33.50 / 38.30 | 10 | 168.30 | +20.9% vs 10.02% | $200 | R6, R7 |
| BLTE $135C-$145C Jun17 | 26.60-31.10 / 31.40-35.90 | 0-5 | 168.5-176.4 | +21-27% | $200 | R6, R7 |

**MXL KILLED R4 + R6 + R7** (IV 107-115% after a -7.8% day; every BE over the $45 low). **INDB KILLED R2 (Feb19) + R6 + R7 (May21).** **BLTE KILLED R6 + R7** (Jun17 only).

## 6. Gates and the Monday passes.md review

- **HL Mar19 $12C `e4041192`:** 6/6/0, low $15, no stamp. **Gate shut, unchanged.** Close: stock $13.115, $12C 2.27 / 2.57 (OI 654), BE at ask $14.57.
- **BAC Mar19 $45C `4af4166a`:** 21/8/0, low $54 unchanged; **stamp moved Nov 7 -> Dec 5 09:55 UTC** with no change in low or counts. One search: results were BAC notes dated Dec 12-18 with no year (later than today, so prior-year items). Nothing dates the $54. **Gate shut.** Close: stock $46.555, $45C 3.85 / 4.05 (OI 412), BE at ask $49.05.
- **passes.md Monday review:** Keep Watching was empty (COUR left Dec 5). Near-miss scorecard re-marked (TAL row). **TAL re-opened** by its own addendum C conditions; see section 7.
- **Paper (positions-style):** SNPS print still Tue Dec 8 PM `verified: true`, 28/1/0, low $475 (stamp Nov 24). GOOGL 63/9/0 low $300; NOW 45/4/1 low $80. Unchanged.

## 7. TAL $10C Feb19 `447f04ca`: RE-OPENED (real money)

Close $9.40 (R1 0.115), 15/3/0, low $11.50 (stamp Nov 1), FQ3 Jan 28 AM (f) / LY Jan 29. $10C Feb19 **0.45 / 0.60**, OI **493**, IV 43.9%. BE at ask $10.60: R4 by $0.90, R6 +12.8% vs 14.0%, R5 0.60 vs $0.716. **R7 spread 28.6% fails on the closing quote.** Addendum D written in `research_TAL_feb19.md`. OPEN Tue re-checks the live book; at 25% or tighter, with every row re-passed and addendum E committed, it buys 1.

## 8. Result

28 never-worked names rated free (12 no coverage, 10 R3), 6 to medians (3 R6 structural), 3 chained and killed (MXL, INDB, BLTE). HL and BAC gates shut. TAL re-opened and is one gate (R7 spread) from a real-money buy. 2 searches. **0 entries, 1 real-money candidate.**

## What it means

The crossers were a mostly bank and industrial list again, and banks don't move enough on earnings. The real find came from re-marking the scorecard: TAL drifted back under its line while open interest built past 250, which was the gate that blocked it in November. The spread is the last thing between it and a buy.

## GLOSSARY

- **R1-R7:** the binder's Iron Rules: range percentile, earnings before expiry, analyst consensus, bear floor, price cap, reachability, liquidity.
- **Crossers:** stocks that dropped into the bottom quartile of their 52-week range on a down day.
- **Never-worked:** a ticker that appears in no week-09 log or in passes.md.
- **No coverage:** the ratings tool returns no analyst data, so R3 and R4 can't be checked.
- **Median print move:** the middle absolute one-day move on the stock's recent earnings days. Rule 6 caps the breakeven move at 1.5x that.
- **R6 structural:** the median is so small that no contract's time value fits inside 1.5x of it.
- **BE:** breakeven, strike plus premium paid at the ask.
- **OI:** open interest. Rule 7 needs 250+.
- **Spread % of mid:** (ask - bid) / midpoint. Rule 7 needs 25% or less.
- **(f) / verified: false:** the earnings date is the tool's estimate, not company-confirmed.
- **LY:** last year's same-quarter report date.
- **10-K deadline:** the SEC's last day to file the annual report (Mar 1 large accelerated, Mar 16 accelerated, Mar 31 others). Rule 2 wants it 5+ trading days before expiry.
- **6-K filer:** a foreign company; no 10-Q deadline, so both dates are required.
- **Floor dating (Tab 6):** the lowest Buy target counts only if published within 60 days and after the stock's fall.
- **Stamp:** the ratings record's `updated_at`; a batch refresh changes it without any analyst publishing anything.
- **IV:** implied volatility; high IV means expensive time value.
- **Ramp sell:** selling into the pre-earnings premium instead of holding through the print.
