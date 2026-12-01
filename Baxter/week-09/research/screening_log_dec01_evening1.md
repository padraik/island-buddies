# Screening log: Tue Dec 1, 2026, EVENING 1 (6:00pm ET, VM)

**Session job:** EVENING 1 moves names through the funnel, top of the queue down. Nothing held, all cash, reconciled. Robinhood tools on Tuesday's closing data (~23:00 UTC), **1 web search** (AVAV floor date). R5 line: 10% x $715.96 reserve / 100 = **$0.716/share** (3.5/5). Not a Monday and passes.md was reviewed Nov 30, so no un-staling review tonight.

## 1. AVAV $100C Jan15 `5d6e5007-a674-4844-8f61-1a27f077397b` (paper): floor-dating gate

- **The slide, from daily closes:** $163.38 (Sep 17) -> $117.70 (Oct 22) -> $134.88 (Oct 29) -> $102.08 (Nov 5) -> $126.96 (Nov 9) -> **$86.79 (Nov 20, the low)** -> $100.26 (Nov 30) -> **$102.86 (Dec 1)**. The last leg down was Nov 4 - Nov 20.
- **Ratings (tool):** 22/4/0, low $165, high $261, mean $209.63, no stamp.
- **Search (1, "AeroVironment AVAV price target lowered November 2026 analyst"):** KeyCorp $220 -> $200 Overweight, **Nov 2** (before the Nov 4-20 leg). Baird $220 -> **$146** Outperform, **undated**. Jefferies $230 -> $190 Buy, Canaccord $400 -> $330 Buy, BofA $225 -> $185 Buy, all undated. Oppenheimer $205 Outperform initiated Oct 22 (mid-slide, before the last leg).
- **Verdict: gate stays shut.** No Buy target is dated after Nov 20. New wrinkle: Baird's $146 Outperform is under the tool's $165 low, so the tool's low and the street don't agree. $146 would still clear any BE under ~$117, but an undated number can't open the gate either way.
- **R7 at tonight's close also fails:** 9.20 / 16.90, spread 59% of mid (13.05). OI 642 (up from 258), vol 108. R6 at the ask: BE $116.90, +13.6% vs 14.85% cap, passes.
- Deadline unchanged: dated by **Wed Dec 2 EVENING 3** or AVAV comes off the queue.

## 2. Near-window scan re-run (`4ce5f377-cf29-491d-bbe3-128f9a674ed3`, prints Dec 2 - Jan 14)

**67 rows** (64 last night). Whole-word diff against November logs: 4 new.

| Ticker | Last | R1 | Print | Ratings | Verdict |
|---|---|---|---|---|---|
| COO | 58.02 (-4.6%) | 0.181 | Dec 2 | 6/13/1, low $58 | **R3** (Buys under Holds). Also prints tomorrow, so no ramp window. |
| VLGEA | 33.24 (-13.7%) | -0.028 | Dec 2 | none | **R3** (no coverage) |
| DBI | 5.01 (-16.2%) | 0.183 | Tue Dec 8 AM verified | none | **R3** (no coverage) |
| NBB | 14.18 | 0.195 | Dec 4 | none | **R3** (no coverage; muni fund) |

**AEHR** is no longer in the scan: +16.5% Tuesday to $54.01 took it back over R1 0.25. **R1 out.** Stays on 7/0/0, low $90, in case it falls back.

## 3. New saved scan: daily crossers, prints Jan 15 - Mar 31

`Baxter daily crossers: R1<0.25, down >1.5% on the day, prints Jan 15 - Mar 31` **`1c9033be-96e0-4109-8043-8db133e94eb8`**. Filters: market cap > $300M, earnings 20270115-20270331, Last > $1, `FILTER_TYPE_PERCENT_CHANGE_FROM_CLOSE` (1d, Close) **< -0.015** (the value is a ratio, not percent: -1.5 returned 0 rows), R1 expression < 0.25.

**Why:** the nine Jan 15 - Mar 31 band scans return ~900 rows (Nov 30: 905), and pulling all of them every night is what's eating the usage budget. A name that newly crosses under 0.25 almost always does it on a down day, so this one scan catches the night's crossers in one call. It misses a name that crosses on a flat day from just above the line; the full band re-run on Saturday covers that.

**167 rows** tonight. Whole-word diff against all week-09 files: **7 never-worked.**

| Ticker | Last | Day | R1 | Print | Ratings | Verdict |
|---|---|---|---|---|---|---|
| ENVA | 161.02 | -4.0% | 0.230 | Jan 27 | none | **R3** (no coverage) |
| CBSH | 49.74 | -7.4% | 0.198 | Jan 22 | 2/8/1 | **R3** |
| RF | 26.62 | -4.0% | 0.245 | Jan 22 | 7/15/3 | **R3** |
| CENTA | 31.14 | -2.7% | 0.193 | Feb 4 | none | **R3** (no coverage) |
| EZPW | 23.24 | -3.2% | 0.233 | Feb 4 | none | **R3** (no coverage) |
| **CE** | 46.68 | -1.6% | 0.229 | Tue Feb 16 PM (f), LY Feb 17 PM | 13/9/1, low $52, stamp Nov 7 | to chain, see 4 |
| **PCVX** | 49.55 (50.00 close) | **-23.8%** | 0.148 | Tue Feb 23 PM (f), LY Feb 24 PM | 9/1/0, low $75 | to chain, see 4 |

## 4. Medians and chains

Medians from daily closes, PM reporters: print-day close to next close.

| Name | Last six prints | Median | 1.5x cap | Max BE |
|---|---|---|---|---|
| CE | -13.1 (Aug 11 '25), +14.4 (Nov 6 '25), -1.6 (Feb 17), -10.0 (May 5), -4.6 (Aug 4), +5.0 (Nov 2) | **7.5%** | 11.25% | $51.93 |
| PCVX | -9.1 (Aug 6 '25), -2.5 (Nov 4 '25), +2.8 (Feb 24), -9.8 (May 6), +5.3 (Aug 5), -5.7 (Nov 4) | **5.5%** | 8.25% | $53.64 (on $49.55) |

R2: CE later date Feb 17 + 21 = Mar 10, so **Mar19**; 10-K deadline Mar 1, well over 5 trading days before. PCVX later date Feb 24 + 21 = Mar 17; **no Mar19 listed**, so **Apr16**.

| Contract | Bid / Ask | OI | Spread | BE at ask | Verdict |
|---|---|---|---|---|---|
| CE $40C Mar19 `c9790dbe` | 8.50 / 10.20 | 11 | 18% | $50.20 (+7.5%) | R4 and R6 pass; **R7** (OI) |
| CE $45C Mar19 `08d66630-27c0-438d-a0dc-16019aa51483` | 5.80 / 6.90 | 56 | 17% | $51.90 (+11.2% vs 11.25%) | R6 by 0.05 pts, R4 by $0.10 vs $52; **R7** (OI) |
| CE $50C Mar19 `d8837feb` | 3.40 / 4.30 | 160 | 23% | $54.30 | **R6, R4, R7** |
| PCVX $40C Apr16 `e18677e0` | 12.00 / 14.50 | 0 | 19% | $54.50 (+10.0% vs 8.25%) | **R6 + R7** |
| PCVX $45C Apr16 `ee107804` | 8.40 / 11.90 | 0 | 34% | $56.90 | **R6 + R7** |
| PCVX $50C Apr16 `65e9c8a3` | 6.30 / 8.20 | 83 | 26% | $58.20 | **R6 + R7** |

**CE killed R7.** It's a paper-sized name anyway (nothing near the $0.716 line), with an R4 margin of a dime on the only strike that clears R6. It goes on the Saturday re-quote line for OI on the $40C / $45C, low priority. **PCVX killed R6 + R7.** Even if it hadn't been, the $75 low predates Tuesday's -23.8% (floor-dating gate). I didn't spend a search on the cause.

## 5. Queue carry-overs

- **NNE** ($10.545, R1 0.078, 7/1/0, low $16 (was $18 / 8 Buys)). Q1 Tue Feb 16 PM (f), LY Feb 17. **Apr16 calls:** $10C 2.05 / 2.70 OI 99; $11C 1.55 / 2.15 OI 101; $12C 1.30 / 1.75 OI 84; $13C 1.00 / 1.30 OI 55; $14C 0.80 / 1.25 OI 158; $15C 0.65 / 1.05 **OI 334** but spread 47% and BE $16.05 (+52%). Nothing under the $0.716 line either. **Killed R7** (R5, R6 on the one liquid strike). Parked to the May print. Side note: the near-window scanner lists NNE's earnings as Dec 30. The earnings tool says Nov 30 was reported and the next is Feb 16 (f). Trust the tool.
- **MAMA $12.5C Jan15 `8eb3bb98`:** 0.30 / 0.70, OI 93, spread 80%. **Still R7.** Stock $11.53. Drop after Dec 4 (Dec 8 PM print).
- **AVGO:** ratings stamp still **Oct 27** (53/3/0, low $398.47). Stock $342.35 (+5.6%). Gate shut.

## Summary

16 names moved: AVAV (gate held, R7 tonight), COO, VLGEA, DBI, NBB (R3), AEHR (R1), ENVA, CBSH, RF, CENTA, EZPW (R3), CE (R7), PCVX (R6 + R7), NNE (R7), MAMA (R7), AVGO (stamp gate). **0 advanced, 0 buyable.** 1 search. New saved scan `1c9033be-96e0-4109-8043-8db133e94eb8`.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date, and the 10-Q/10-K deadline at least 5 trading days before expiry.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds. No coverage = fail.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium).
- **Floor-dating gate (binder Tab 6):** after a big drop, the R4 floor only counts if the target was set after the drop.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share). Dropped for the paper book.
- **R6:** the move to breakeven at the ask can be no more than 1.5x the median earnings-day move over the last 4-8 prints.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Median print move:** the middle value of the absolute earnings-day moves; sign ignored.
- **BE (breakeven):** strike + premium paid.
- **OI (open interest):** contracts currently open on that exact strike and expiry.
- **Crosser:** a name that moved under R1 0.25 since the last check.
- **(f):** the tool's date is estimated (`verified: false`), not company-announced.
