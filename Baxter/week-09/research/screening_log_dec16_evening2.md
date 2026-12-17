# Screening log: Wed Dec 16, 2026, EVENING 2 (8:00pm ET, VM)

*Session 2 of 3. Session 2 writes research docs for names past the chain stage. Nothing real-money is past the chain stage (EVENING 1 killed all 3 chained names), so there's no doc to write. Per the session rule, I started EVENING 3's job early: the Jan 15 - Mar 14 pool diff from queue item 2, on Wednesday's close. This time it also covers the two $100+ band D scans, which the Dec 15 EVENING 3 re-run left out. Inputs: 7 `run_scan` ~01:05 UTC Dec 17, 1 `preview_scan` split, 1 ratings call (2 symbols), 3 earnings pulls (VALN, USAS, DEC). 0 web searches.*

## 1. Bands re-run (Wednesday's close)

| Scan | Window | Rows | Never-worked |
|---|---|---|---|
| `b7b61d9f` band A $1-8.19 | prints Jan 15 - Feb 12 | 67 | 0 |
| `770b42be` band B $8.19-25 | prints Jan 15 - Feb 12 | 146 | 0 |
| `c12d4877` band C $25-100 | prints Jan 15 - Feb 12 | (run in EVENING 1: 280, split at $35.28) | (IFS, worked) |
| `5882814d` band D $100+ | prints Jan 15 - Feb 12 | 106 | FCNCA |
| `01ce0035` band A $1-8.19 | prints Feb 13 - Mar 20 | 188 | VALN |
| `fccfd39a` band B $8.19-25 | prints Feb 13 - Mar 20 | **218 (capped)**, 200th row AEVA $9.00 | 0 visible |
| split (preview) $8.19-9.00 | prints Feb 13 - Mar 20 | 19 | 0 |
| `9387d873` band C $25-100 | prints Feb 13 - Mar 20 | 177 | 0 |
| `49405b99` band D $100+ | prints Feb 13 - Mar 20 | 63 | 0 |

Diff: whole-word grep of every ticker (947 unique) against every `.md` under `Baxter/`, plus research_queue.md and the private journal. There were 58 tickers of one or two letters (AG, AI, AN, ... WY, XP). I checked each against screening_log, full_sweep, sweep and passes table rows, and every one has a prior row. **2 never-worked: FCNCA, VALN.**

The two band D scans were the part nobody had re-diffed since the Nov 21 / Nov 14 sweeps. Every name in them has been worked except FCNCA.

## 2. R3 / R4 proxy (free)

| Ticker | Last | Ratings | Low target (stamp) | Verdict |
|---|---|---|---|---|
| FCNCA | $1,915 | 3/11/2 | $2,081 (Dec 9) | **KILLED** R3 (Buys < Holds, 2 Sells). Paper-size anyway. |
| VALN | $4.55 | 9/0/1 | $4.50 (no stamp) | **KILLED** R4 proxy: the lowest target is under the stock price, so it's under any call's breakeven. Q4 Wed Mar 17 2027 AM `verified: false`. |

## 3. Parked R2 re-pulls (early, free)

- **USAS:** no upcoming quarter in `get_earnings_results` (last print Nov 13 2026). Still parked.
- **DEC:** no upcoming quarter (last print Nov 4 2026). Still parked.
- Next scheduled pull is still Wed Dec 23.

## 4. Tally

9 scans worked, 2 never-worked names moved, 2 killed, 0 chained, 0 advanced, 0 searches. The Jan 15 - Mar 20 date pool is fully worked through Wednesday's close at every price band, and that now includes $100+.

**What it says:** the date pool is exhausted. The only way a new name shows up before February is as a daily crosser or a date correction. The Thursday diff that was planned is done a day early, so EVENING 1 Thursday just runs the crossers.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** a confirmed earnings print that lands before expiry (binder Tab 1 Rule 2, Oct 8 reading).
- **R3:** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds.
- **R4 proxy:** at screening, the lowest analyst target has to sit comfortably above the stock price. If it's below the price, it's below any call's breakeven, so Rule 4 can't pass.
- **Band:** a saved scanner query for one price range and one earnings-date window. Bands are split by price when the scanner caps at 200 rows.
- **Capped / split:** the scanner shows at most 200 rows. When total_items is over 200, the band is re-run (preview) from the bottom of its price range up to the 200th row's price, to see the hidden rows.
- **Never-worked:** a ticker with no prior entry in any Baxter file.
- **earningsYmd:** the scanner's earnings-date field. It holds only the next print, and it isn't the same source as `get_earnings_results`.
- **Paper-size:** too expensive for the real fund's Rule 5 line, so paper book only.
