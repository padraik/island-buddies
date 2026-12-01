# Screening log: Mon Nov 30, 2026, EVENING 3 (10:00pm ET, VM)

**Session job:** EVENING 3 refills the queue and leaves PREMARKET a plan. EVENING 2 already started the refill (April window, $15-25 slice, near-window re-rate of the sub-$30 names). Tonight: save the near-window scan EVENING 2 only previewed, and re-rate the over-$30 operating names it left on October verdicts. Nothing held, all cash, reconciled. Robinhood tools on Monday's closing data (~03:00 UTC Dec 1), **1 web search** (AVAV floor date). R5 line: 10% x $715.96 reserve / 100 = **$0.716/share** (3.5/5). Nothing over $30 can fit that line, so every survivor tonight is paper-book sized.

## 1. Saved scan: near window, prints Dec 2, 2026 - Jan 14, 2027

`Baxter near window R1<0.25, prints Dec 2 - Jan 14` **`4ce5f377-cf29-491d-bbe3-128f9a674ed3`**. Filters: market cap > $300M, `FILTER_TYPE_EARNINGS_DATE` 20261202-20270114, `FILTER_TYPE_LAST` > $1, R1 expression < 0.25. **64 rows** (same 64 as EVENING 2's preview). EVENING 1 can now re-run it nightly and diff, the way it does the nine Jan 15 - Mar 31 scans.

## 2. Over-$30 operating names re-rated (one free call, 25 names)

Funds and thin listings skipped (ASA, KEN, LEN.B, REX). Stock = scanner Last (after-hours) unless noted.

| Ticker | Stock | Print | Ratings (B/H/S) | Low target | Verdict |
|---|---|---|---|---|---|
| AVGO | $324.30 close | Wed Dec 9 PM verified | 53/3/0 | $398.47, stamp **Oct 27** | **Floor gate stays shut** (stamp predates the Nov drop, Tab 6 dating test). Chain passes otherwise, see 3. |
| AGX | $298.30 | Dec 3 | 4/3/0 | $274 | **R4 proxy** (low under the stock) |
| CIEN | $276.41 close | Thu Dec 10 AM verified | 19/5/0 | $347, stamp Nov 7 | to chain, see 3 |
| JBL | $245.94 close | Wed Dec 16 AM (f) | 13/0/0 | $270, undated | to chain, see 3 |
| ADBE | $226.21 | Dec 10 | 10/24/7 | $140 | **R3** |
| ORCL | $112.00 | Dec 10 | 37/5/1 | $110 | **R4 proxy** ($2 under) |
| RH | $106.00 | Dec 11 | 7/13/2 | $81 | **R3** |
| LULU | $101.60 | Dec 8 | 3/27/7 | $44 | **R3** |
| AVAV | $100.26 close | Tue Dec 8 PM verified | 22/4/0 | $165, undated | to chain, see 3 |
| LNN | $100.49 | Jan 8 | 2/4/0 | $119 | **R3** |
| HOV | $89.88 | Dec 3 | none | | **R3, no coverage** |
| DCI | $84.27 | Dec 2 | 2/8/0 | $95 | **R3** |
| LEN | $82.84 | Dec 17 | 3/9/11 | $58 | **R3** |
| BRC | $75.90 | Dec 8 | none | | **R3, no coverage** |
| THO | $75.83 | Dec 8 | 5/11/1 | $53 | **R3** |
| CALM | $67.65 | Jan 7 | none | | **R3, no coverage** |
| CMC | $59.27 | Jan 8 | 9/7/0 | $63, stamp **2021-01-06** | **Killed: floor unusable** (five-year-old stamp, same as CCJ Oct) |
| FUL | $50.18 | Jan 14 | 8/1/0 | $55 | Passes proxy; prior **R7** kill on Feb19 (OI 0-6) stands until re-quoted. Queue, low. |
| AEHR | $47.58 | Jan 8 | 7/0/0 | $90 | Passes proxy; prior R7 kill was a different expiry. **Queue: Feb19 chain.** |
| CNM | $44.07 | Dec 8 | 11/6/1 | $40 | **R4 proxy** |
| JEF | $41.37 | Jan 7 | 2/3/1 | $45 | **R3** |
| GBX | $37.55 | Jan 8 | none | | **R3, no coverage** |
| NKE | $35.99 | Dec 17 | 12/23/10 | $19 | **R3** |
| BIRK | $34.48 | Dec 18 | 21/4/1 | $26.45 | **R4 proxy** |
| GIS | $34.40 | Dec 17 | 3/15/4 | $30 | **R3** |

## 3. Dates, medians, chains (Jan15 expiry; Monday 3:59pm quotes)

R2 for all four: later of tool date and last year's date + 21 days lands before Jan 15 (AVGO LY Dec 11, CIEN LY Dec 11, JBL LY Dec 17, AVAV LY Dec 9). Medians from daily closes around the last 6 print dates (AM: prior close to print-day close; PM: print-day close to next close).

| Ticker | Last 6 print moves | Median | R6 cap (1.5x) | Max BE |
|---|---|---|---|---|
| AVGO | -5.0, +9.4, -11.4, +4.8, -12.6, -2.7 | 7.20% | 10.81% | $359.36 |
| CIEN | -12.9, +23.3, +9.2, -12.9, -13.7, -10.4 | 12.90% | 19.35% | $329.90 |
| JBL | +8.9, -6.7, +1.8, -1.4, -0.1, -10.0 | 4.23% | 6.34% | $261.53 |
| AVAV | +21.6, +7.0, -12.9, -6.2, +18.8, +4.4 | 9.90% | 14.85% | $115.15 |

| Contract | Bid / Ask | OI | Spread % of mid | BE at ask | Verdict |
|---|---|---|---|---|---|
| AVGO $280C `507842e4` | 52.80 / 56.05 | 3,073 | 6.0% | $336.05 (+3.6%) | rules pass; **floor gate** |
| AVGO $300C `7871e0c1` | 39.70 / 40.80 | 5,730 | 2.7% | $340.80 (+5.1%) | rules pass; **floor gate** |
| AVGO $320C `33b5f656` | 28.10 / 28.75 | 5,024 | 2.3% | $348.75 (+7.5%) | rules pass; **floor gate** |
| AVGO $330C `4a832001` | 23.15 / 23.85 | 5,289 | 3.0% | $353.85 (+9.1%) | rules pass; **floor gate** |
| CIEN $260C `2a33d1f3` | 38.50 / 47.40 | 165 | 20.7% | $307.40 | **R7** (OI) |
| CIEN $280C `3eb2af8e` | 32.40 / 37.50 | 144 | 14.6% | $317.50 | **R7** (OI) |
| CIEN $300C `3421b5ab` | 22.10 / 31.10 | 352 | 33.8% | $331.10 | **R7** (spread) + R6 |
| JBL $230C `97e80099` | 28.50 / 31.60 | 79 | 10.3% | $261.60 | **R6** (by $0.07) + R7 |
| JBL $240C `23d2425b` | 22.50 / 25.00 | 55 | 10.5% | $265.00 | **R6 + R7** |
| JBL $250C `f1a03557` | 17.30 / 20.30 | 361 | 16.0% | $270.30 | **R6 + R4** (over the $270 low) |
| AVAV $90C `a196871c` | 14.50 / 18.00 | 152 | 21.5% | $108.00 | **R7** (OI) |
| AVAV $95C `54525e67` | 12.00 / 15.80 | 10 | 27.3% | $110.80 | **R7** |
| **AVAV $100C `5d6e5007-a674-4844-8f61-1a27f077397b`** | **10.50 / 12.90** | **258** | **20.5%** | **$112.90 (+12.6%)** | **R1, R2, R3, R6, R7 pass; R4 $165 vs $112.90 passes on the number. Floor-dating gate.** |
| AVAV $105C `fd88d5e9` | 6.90 / 10.80 | 116 | 44.1% | $115.80 | **R7 + R6** |

**AVAV floor search (1 search, "AeroVironment AVAV analyst price target November 2026"):** returned Oppenheimer Outperform $205 (initiated Oct 22, 2026), Jefferies cut to $190 from $230 (undated in the snippet), Canaccord $400 -> $330 Buy (undated), BTIG $415 (undated). Nothing dated after the drop, and nothing at $165, so the tool's $165 low has no owner or date. **Gate stays shut**, same treatment as UEC's undated $10 in October. The R1 of 0.052 says the stock fell hard. A floor set before that fall doesn't count.

## Result

25 rated + 4 to dates and chains. **0 advanced to buyable, 1 advanced to the paper doc stage behind a gate (AVAV $100C Jan15).** Kills: AGX, ORCL, CNM, BIRK (R4 proxy); ADBE, RH, LULU, LNN, DCI, LEN, THO, JEF, NKE, GIS (R3); HOV, BRC, CALM, GBX (no coverage); CMC (2021 stamp); CIEN (R7); JBL (R6 + R7). AVGO stays on its stamp gate. FUL and AEHR go to the queue.

## What it means

Nothing for real money, as expected at a $0.716 line. For the paper book, AVAV's $100C is the first contract since NOW that passes every number. It's missing one thing: a floor that's dated after the drop. If EVENING 1 Tuesday finds a Buy target at or over $112.90 dated after the slide (the search turned up Oppenheimer $205 Oct 22, which may or may not be before it), the doc can be written Tuesday night and entered at Tuesday's close, with the ramp sell **Tue Dec 8, 3:35pm**. That's a five-day hold at most, so it's a small test. If the floor can't be dated by Wednesday's close, let it go.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium). The R4 proxy at screening: lowest target above the stock price.
- **Floor-dating gate (binder Tab 6):** after a big drop, the R4 floor only counts if the target was set after the drop. An undated or older floor holds the name at the gate.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share). Dropped for the paper book.
- **R6:** the move to breakeven at the ask can be no more than 1.5x the median earnings-day move over the last 4-8 prints.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Median print move:** the middle value of the absolute earnings-day moves; sign ignored.
- **BE (breakeven):** strike + premium paid.
- **OI (open interest):** contracts currently open on that exact strike and expiry.
- **Ramp sell:** selling before the earnings print, while the pre-print run-up is in the price; for a PM print, the last trading run that day.
- **(f):** the tool's date is estimated (`verified: false`), not company-announced.
