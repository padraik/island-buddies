# Screening log: Sat Dec 5, 2026, SATURDAY (9:00am ET, VM)

**Session job:** Saturday deep research. Queue item 1 (the rest of the scanner-date hole), item 2 (DEC), WSE (left over from EVENING 3), the Keep Watching list, and a full R1 sweep of the whole bottom quartile diffed against everything worked in week-09. Nothing held, all cash $715.96, reconciled. Robinhood tools on Friday's closing data (~14:00-14:30 UTC Dec 5). **1 web search** (SNPS Friday drop). R5 line: 10% x $715.96 reserve / 100 = **$0.716/share** (3.5/5).

## 1. Stale-past scanner dates (one preview)

R1 < 0.25, market cap > $300M, Last > $1, `FILTER_TYPE_EARNINGS_DATE` 20240101-20261204. **11 rows.** 9 are funds, trusts or SPACs (CEF, PHYS, PSLV, MCI, NBB, NXP, MTAL, CLBR, HYAC). The two operating names are **FTW** (Presidio Production) and **SWRD** (Stewards Inc); both were already in week-09 logs, and tonight's rating call shows **no analyst coverage** for either: R3. The stale-past half of the hole is closed: it held nothing.

## 2. Names with no scanner date

An expression filter `fundamental.earningsYmd < 20000101` returned 0. So I counted the whole pool two ways: R1 < 0.25, cap > $300M, Last > $1 with **no** date filter = **398**; the same with dates 2000-2099 = **398**. Equal counts, and the undated rows (HONA, CBRS, IOND, GBC) appear in both, so a wide date filter lets blank dates through. A narrow window (the band scans) presumably doesn't, which is why these four were never seen. The diff in section 3 catches them either way.

## 3. Full bottom-quartile diff (two previews, 400 unique tickers)

Pulled in two price slices (Last >= $62.76: 200 rows; $1-62.75: 197 rows), then a whole-word grep of every ticker against every week-09 research file, passes.md and paper_book.md. **7 never worked:** HONA, CBRS, IOND, GBC (no scanner date: new listings / spin-offs), SNPS (prints Dec 8), UTG and TYG (closed-end funds, dropped).

## 4. The batch (13 names moved, one free ratings call)

| Ticker | Direction | Stock | Ratings (B/H/S) | Low target | Print | Verdict |
|---|---|---|---|---|---|---|
| HONA | CALLS | $164.95 | 6/13/0 | $170 | no date | **R3** (Buys under Holds) |
| CBRS | CALLS | $101.85 | 14/2/0 | $100 | no date | **R4 proxy** (low under the stock) |
| IOND | CALLS | $53.74 | none | -- | -- | **R3** (no coverage) |
| GBC | CALLS | $33.97 | none | -- | -- | **R3** (no coverage) |
| FTW | CALLS | $10.25 | none | -- | -- | **R3** (no coverage) |
| SWRD | CALLS | $1.42 | none | -- | -- | **R3** (no coverage) |
| UTG, TYG | -- | -- | -- | -- | -- | dropped (funds) |
| WSE | CALLS | -- | 11/1/0 | $12 | tool Dec 18 (f) for **both** Q2 and Q3, Feb 19 (f); no prior-year rows | **R2** (unprovable: no history, duplicate date) |
| DEC | CALLS | $12.565 | 10/1/0 | $15 | no upcoming row; Q1-Q3 2026 only, no prior-year Q4 | **Parked, R2 unprovable** (same as Friday) |
| CHRW | CALLS | $147.10 | 19/7/0 | **$145, stamp Dec 5** | Q4 Jan 27 2027 PM (f), LY Jan 28 -> Mar19 | **R4** (fresh dated low $2.10 under the stock; every call BE is above it). Median 11.14% on 7 prints, so R6 would have allowed up to $171.70. Leaves Keep Watching. |
| COUR | CALLS | $3.90 | **5/6/0** (was 6/6/0) | $4.50 | Feb 4 (f) | **R3** (Buys under Holds). passes.md: Stop Watching. |
| SNPS | CALLS | $406.35 | 28/1/0 | $475, stamp Nov 24 | **Tue Dec 8 PM verified** | **ADVANCE, PAPER** (section 5) |

## 5. SNPS chain (Jan15; Dec18 fails R2)

Median 6.89% on 6 PM prints (-1.61, -35.84, +0.30, -5.16, -8.61, +13.39), cap 10.33%, max BE $448.31. R1 0.232 (daily closes $367.70-$534.56).

| Strike | Bid / Ask | OI | Spread % mid | BE at ask | Verdict |
|---|---|---|---|---|---|
| $400C `6291cdb9` | 31.80 / 39.80 | 357 | 22.3% | $439.80 (+8.23%) | **PASS R4/R6/R7: paper entry** |
| $410C `be858aa3` | 26.80 / 32.60 | 119 | 19.5% | $442.60 | R7 (OI) |
| $420C `cf7313d5` | 22.20 / 30.00 | 112 | 29.9% | $450.00 | R6 + R7 |
| $430C `c10ee484` | 18.20 / 25.80 | 282 | 34.5% | $455.80 | R6 + R7 |
| $440C `6e6540ff` | 14.40 / 22.00 | 218 | 41.8% | $462.00 | R6 + R7 |

Doc: `research_SNPS_paper.md` (vote 3-2). Paper fill $39.80 at Friday's closing ask. Ramp sell Tue Dec 8 LASTCALL 3:35pm at the bid. Real money: no.

## Result

13 names to a verdict, 1 paper advance (SNPS), 0 real-money candidates. The scanner-date hole is now closed on both sides: the stale-past side held two uncovered micro-caps, and the undated side held four new listings, all dead on R3/R4. The R1 < 0.25 pool (400 names) has now been fully worked in week-09 except DEC.

## GLOSSARY
- **R1-R7:** the binder's Iron Rules (Tab 1). R1 range percentile, R2 earnings before expiry, R3 analyst consensus, R4 lowest Buy target above breakeven, R5 affordability, R6 reachability, R7 liquidity floor.
- **R1 / range percentile:** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R4 proxy:** at the screen, the low target under the stock price means every call's breakeven is over it.
- **Scanner date (`earningsYmd`):** the screener's own earnings-date field, often stale or empty; decisions use `get_earnings_results`.
- **(f):** a tool date with `verified: false` (estimated, not announced).
- **BE:** breakeven, strike + premium at the ask. **OI:** open interest.
- **Median print / cap:** median absolute earnings-day move; R6 allows BE up to 1.5x that.
- **Paper:** tracked-only entry in `paper_book.md`, fills at the ask, exits at the bid, no money.
