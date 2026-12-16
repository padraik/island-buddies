# Screening log: Tue Dec 15, 2026, EVENING 3 (10:00pm ET, VM)

*Session 3 of 3. Session 3's job is the refill. The last full sweep re-run was Sat Dec 12 (4 days old) and the queue has 16 items, so neither refill trigger fires; but Tuesday was a broad selloff, so I re-ran the six saved sweep band scans on Tuesday's close to catch anything that dropped into a print window band without showing up as a crosser. Inputs: 6 `run_scan`, 2 `preview_scan` splits, 1 ratings call (8 symbols), 1 quote call, 1 earnings pull, 1 daily-bar pull (DB, Apr 2025 - Oct 2026), 1 chain list, 5 option quotes (closing books, 20:59 UTC). 0 web searches.*

## 1. Sweep bands re-run (Tuesday's close)

| Scan | Window | Rows | Never-worked |
|---|---|---|---|
| `b7b61d9f` band A $1-8.19 | prints Jan 15 - Feb 12 | 67 | 0 |
| `770b42be` band B $8.19-25 | prints Jan 15 - Feb 12 | 158 | AKO.A, BWB |
| `01ce0035` band A $1-8.19 | prints Feb 13 - Mar 20 | 183 | 0 |
| `fccfd39a` band B $8.19-25 | prints Feb 13 - Mar 20 | 221 (capped, 200th row $9.06) | LWAY |
| split (preview) $8.19-9.06 | prints Feb 13 - Mar 20 | 22 | 0 |
| `c12d4877` band C $25-100 | prints Jan 15 - Feb 12 | 281 (capped, 200th row $36.34) | 0 visible |
| split (preview) $25-36.34 | prints Jan 15 - Feb 12 | 82 | DB, HP |
| `9387d873` band C $25-100 | prints Feb 13 - Mar 20 | 186 | CQP, NWPX, TECK |

Diff: whole-word against every `.md` under `Baxter/` plus `research_queue.md`. Two- and one-letter tickers (B, Z, AA, IP, AR, CG, TR, AB, DB, HP) were re-checked by hand against the screening logs. DB and HP had only appeared as analyst names or in another ticker's text, never screened, so they were added.

Every capped band was split, so no rows are hidden.

## 2. R3 / R4 proxy (free, 8 names)

| Ticker | Close | Ratings | Low target (stamp) | Verdict |
|---|---|---|---|---|
| BWB, LWAY, NWPX | | no coverage | | **KILLED** R3 |
| AKO.A | $21.35 | 6/7/0 | $29.18 | **KILLED** R3 (Buys < Holds) |
| CQP | $58.29 | 0/7/8 | $51 | **KILLED** R3 (8 Sells) |
| TECK | $50.66 | 6/10/3 | $50.67 | **KILLED** R3 (Buys < Holds, 3 Sells) |
| HP | $31.02 | 8/9/2 | $32 (stamp Nov 2024) | **KILLED** R3 (Buys < Holds, 2 Sells) |
| DB | $30.39 | 11/10/1 | $34.70 (Nov 19 2026) | passes; to R2 / R6 |

## 3. DB (Deutsche Bank ADR)

- **R1:** scanner 0.168. Passes.
- **R2:** Q4 Thu Jan 28 2027 AM, `verified: true` (LY Jan 29 2026 AM). 6-K / 20-F filer, so both dates are needed and present. Expirations: Dec18, Jan15, **Apr16**, Jul16. Jan15 is before the print; Apr16 is the first clean month (Jan 29 + 21 = Feb 19). Passes on Apr16.
- **R6 (AM reporter: prior close to print-day close, 7 prints):** +4.04, +7.83, +4.14, -1.06, -4.01, +0.31, +4.33. Median **4.04%**, cap **6.06%** (stock to $32.23).

| Apr16 call | Bid / Ask | Mid | BE at mid | Needs | OI | Spread / mid |
|---|---|---|---|---|---|---|
| $29C | 3.70 / 4.00 | 3.85 | $32.85 | +8.1% | 0 | 8% |
| $30C | 3.10 / 3.30 | 3.20 | $33.20 | +9.2% | 58 | 6% |
| $31C | 2.40 / 2.80 | 2.60 | $33.60 | +10.6% | 1,000 | 15% |
| $32C | 1.90 / 2.30 | 2.10 | $34.10 | +12.2% | 1,328 | 19% |
| $33C | 1.55 / 1.90 | 1.725 | $34.73 | +14.3% | 64 | 20% |

- **KILLED R6** (best is +8.1% vs a 6.06% cap) and R5 (cheapest ask $1.90 vs the $1.29 screening line, 20% of $646.97 reserve / 100). $31C and $32C clear R7, which is the only thing that would interest the paper book, but R6 applies there too.
- R4 would also bite from the $33C up: its $34.73 BE sits over the $34.70 floor.

## 4. Result

8 names moved, 1 chained, 0 advanced, 0 searches. The Jan 15 - Mar 20 bands are worked through Tuesday's close. Nothing new for the real fund or the paper book.

## GLOSSARY

- **Sweep band:** a saved scanner query for stocks in the bottom quarter of their 52-week range with an earnings date inside a set window, split by price (A $1-8.19, B $8.19-25, C $25-100).
- **Capped / split:** the scanner returns at most 200 rows. A band showing more has hidden rows, found by re-running it over the price range below the 200th row.
- **Never-worked:** a ticker that appears nowhere in the fund's research files.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) for 10-Q filers, the SEC deadline at least 5 trading days before expiry. Foreign filers need both dates instead.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve. Screening line = 20% of reserve / 100 ($1.29/share tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium (here at mid).
- **AM reporter:** reports before the open, so the move is prior close to that day's close.
