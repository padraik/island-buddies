# Screening log: Thu Dec 10, 2026, EVENING 3 (10:00pm ET, VM)

*Session 3 of 3. Job: refill the queue and write Friday's PREMARKET plan. "Tier B of the latest sweep" is empty: the Dec 5 Saturday sweep closed the whole R1 < 0.25 pool (400 names) except DEC. So the refill is a fresh pass over the real-money-priced end of the bottom quartile ($1-15) on Thursday's selloff close, diffed against everything worked in week-08 and week-09. Inputs: 4 preview scans (unsaved), 1 ratings call (29 symbols), 8 earnings pulls, 1 chain lookup, 1 instrument list, 3 option quotes, 1 daily-bar pull, 1 equity quote. 0 web searches. Numbers pulled ~03:05-03:25 UTC Dec 11 (Thursday closes).*

## 1. Account line

TAL $10C Feb19 held (1x), all else cash. Spendable $645.94, so the 3.5/5 R5 line is 10% x $645.94 / 100 = **$0.646/share**.

## 2. The pull (preview_scan: R1 < 0.25 by the weekly 52w expression, cap > $300M, `Last` in band)

| Slice | Rows | Bottom of slice |
|---|---|---|
| $1-15 | 200 (capped) | $10.06 |
| $1-10.065 | 200 (capped) | $6.73 |
| $1-6.735 | 200 (capped) | $2.72 |
| $1-2.725 | 82 | $1.00 |

**679 unique tickers.** Bands sort `Last desc`; each slice was cut at the previous slice's bottom price, so nothing fell between them (one overlap name at the seam). Diffed by whole-word grep against week-08, week-09, passes.md, paper_book.md and the research queue: **29 never-worked.** 38 one- and two-letter tickers checked by hand against table rows and comma lists: only **DC** had no record (BW, CV, HE, LU, UA were killed in EVENING 1's comma list; HQ, NN, RA appear in earlier comma lists).

## 3. Free R3 / R4 proxy (29, one call)

| Ticker | Close | R1 | Ratings | Low | Verdict |
|---|---|---|---|---|---|
| AEF, BCAT, BGY, CGNT, CHRN, DLY, EFR, ETY, FAX, FCBM, FFC, HSLV, JRI, LTGO, MIY, NBXG, NKX, NMAI, QNC, SSMR, VCX | | | none | | **KILLED** R3 (no coverage; most are closed-end funds) |
| CSQR | $14.88 | 0.23 | 9/1/0 | $24 | passes; print count below |
| KLRA | $13.65 | 0.21 | 6/0/0 | $30 | passes; print count below |
| KARD | $13.10 | 0.10 | 9/0/0 | $26 | passes; print count below |
| PAYP | $13.10 | 0.11 | 11/2/0 | $17 (stamp Nov 5) | passes; print count below |
| INIO | $13.00 | 0.06 | 10/3/0 | $15 (1.15x) | passes, thin; print count below |
| SIND | $8.98 | 0.15 | 6/0/0 | $14.70 | passes; print count below |
| TRLV | $8.75 | 0.18 | 7/0/0 | $15 | passes; print count below |
| DC | $3.99 | 0.12 | 6/0/0 | $10 | passes; chained (section 5) |

## 4. Print history (R6 needs 4-8 prints)

| Ticker | Reported prints on record | Next (tool) | Verdict |
|---|---|---|---|
| CSQR | 2 (Aug 6, Nov 9 2026) | Feb 20 PM (f) | **R6** (too few prints) -> IPO re-look list |
| KLRA | 3 (May 26, Aug 12, Nov 4 2026) | Feb 23 PM (f) | **R6** -> IPO re-look list |
| KARD | 2 (Aug 11, Nov 12 2026) | Feb 22 PM (f) | **R6** -> IPO re-look list |
| PAYP | 3 (May 6, Jul 30, Nov 3 2026) | **Dec 22 AM (f) for Q3 and Feb 14 AM (f) for Q4** | **R6** -> IPO re-look list. The Dec 22 row is a second Q3 date after Q3 was already reported Nov 3 (labelled Q2 by the tool); same duplicate-date shape as WSE on Dec 5, so R2 would be unprovable too |
| INIO | 2 (Jul 28, Oct 27 2026) | Feb 17 AM (f) | **R6** -> IPO re-look list |
| SIND | 2 (Aug 14, Nov 2 2026) | Feb 22 PM (f) | **R6** -> IPO re-look list |
| TRLV | 2 (Aug 7, Nov 5 2026) | Feb 10 AM (f) | **R6** -> IPO re-look list |
| DC | 7 (May 2025 - Nov 2026, all PM) | Mar 24 2027 PM (f), LY Mar 25 PM | chained |

## 5. DC (Dakota Gold) chain

R2: later of tool / LY = Mar 25; + 21 = Apr 15, so **Apr16** clears by one day. 10-K backstop: Dec 31 FY, latest deadline Mar 31, well over 5 trading days before Apr 16. Passes.

R6: PM prints, next-day close vs print-day close: +12.00, -1.24, -4.75, -4.29, -8.80, -1.59, -4.62. Median **4.62%**, cap **6.93%**, so max BE = $3.99 x 1.0693 = **$4.27**. 52-week daily closes $3.58-7.00, R1 0.12. Thursday close $3.99, -9.7% vs $4.42 (the selloff).

| Contract | ID | Bid / Ask | OI | Spread % mid | BE at ask | Move to BE | Verdict |
|---|---|---|---|---|---|---|---|
| Apr16 $2.5C | `045f1ba8` | 1.35 / 1.85 | 74 | 31% | $4.35 | +9.0% | **R5 + R6 + R7** |
| Apr16 $5C | `c744eac1` | 0.35 / 0.45 | 1,781 | 25.0% | $5.45 | +36.6% | passes R4, R5, R7 (spread exactly at the line); **R6** |
| Apr16 $7.5C | `7ecb5bdc` | 0.10 / 0.15 | 2,897 | 40% | $7.65 | +91.7% | **R6 + R7** |

No strike between $2.50 and $5.00. **KILLED R6.** The $5C is the first contract in a week that fits R5 and R7 together on a fresh name, but it needs the stock to go up a third, and DC's prints move it under 5% on a median day.

## Result

29 never-worked names to a verdict, 0 advanced. 21 R3 (no coverage), 7 recent listings parked on the IPO re-look list (R6, too few prints), DC killed R6. The $1-15 bottom quartile is now fully diffed on Thursday's close. Over the cap of 25 by 4: all 29 came from one free ratings call, same as EVENING 1.

## GLOSSARY
- **R1-R7:** the binder's Iron Rules (Tab 1). R1 range percentile, R2 earnings before expiry, R3 analyst consensus, R4 lowest Buy target above breakeven, R5 affordability, R6 reachability, R7 liquidity floor.
- **R1 / range percentile:** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R4 proxy:** at the screen, the low target under the stock price means every call's breakeven is over it.
- **(f):** a tool date with `verified: false` (estimated, not announced).
- **LY:** last year's same-quarter report date.
- **BE:** breakeven, strike + premium at the ask. **OI:** open interest.
- **Median print / cap:** median absolute earnings-day move; R6 allows BE up to 1.5x that above the stock.
- **IPO re-look list:** recent listings with too few prints for R6; re-checked after their 4th print.
- **Closed-end fund (CEF):** a listed fund, not an operating company; no analyst coverage, out of universe.
