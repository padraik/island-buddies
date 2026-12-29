# Screening log: Mon Dec 28, EVENING 2 (8:00pm ET)

*Job handed down by EVENING 1: band C on Monday's close, diff against every Baxter file, work any never-worked name; re-pull GOOGL's low (paper Rule 4); start EVENING 3's job (Tuesday PREMARKET / OPEN plans). No real-money doc to write: nothing is past the chain stage.*

## 1. Scans run (Monday Dec 28 close)

| Scan | ID | Window | Price band | total_items | Returned |
|---|---|---|---|---|---|
| Band C | `c12d4877-c186-416a-a769-d426fb9f8dae` | prints Jan 15 - Feb 12 2027 | $25 - $100 | 217 (capped) | 200, sorted Last desc, 200th row BIRK $28.00 |
| Band C-low split | `31f26969-4131-4f86-a4fb-4baf4a9dbd15` | prints Jan 15 - Mar 31 2027 | $25 - $34.39 | 105 | 105 |

The split covers the capped tail ($25 - $28) of band C and adds Feb 13 - Mar 31 printers in $25 - $34.39. Union: **265 unique tickers.**

## 2. Diff

Every one of the 265 tickers was grepped (whole word) across `island-fund-repo/Baxter/**/*.md`, `research_queue.md` and the journal. **0 never-worked.** Saturday's band C run on Thursday's close also found 0; Monday's broad down day didn't push anything new into the $25+ bottom quartile.

## 3. Free re-rate: the band's decliners and the R3-passing names

| Ticker | Direction | Last | R1 | % day | Buy/Hold/Sell | Low target | Verdict |
|---|---|---|---|---|---|---|---|
| AB | CALLS | $31.20 | 0.154 | -4.3% | 1/6/0 | $33 | R3 (1 Buy), unchanged |
| CG | CALLS | $36.68 | 0.049 | -1.3% | 11/11/2 | $36 | R3 (2 Sells), unchanged |
| MGM | CALLS | $32.92 | 0.250 | -1.2% | 14/11/2 | $26 | R3 (2 Sells), R1 on the line, unchanged |
| SMCI | CALLS | $26.79 | 0.229 | +0.2% | 6/12/4 | $18 | R3, unchanged |
| ASTS | CALLS | $26.58 | 0.043 | +0.3% | 6/10/0 | $25 | R3 (Buys < Holds), unchanged |
| SYM | CALLS | $33.70 | 0.077 | +1.4% | 12/7/2 | $26 | R3 (2 Sells), unchanged |
| ALGM | CALLS | $33.75 | 0.187 | +1.1% | 15/1/0 | $38 | passes R3/R4 proxy; on file (Nov20 $35C parked R6); real money structurally R5 |
| IONQ | CALLS | $31.30 | 0.206 | +5.9% | 14/2/1 | $37.90 | passes R3/R4 proxy; on file R6; real money structurally R5 |
| KTOS | CALLS | $33.12 | 0.061 | +0.8% | 26/2/0 | $42 | passes R3/R4 proxy; on file; real money structurally R5 |
| AAOI | CALLS | $32.00 | 0.010 | +0.5% | 7/2/0 | $37 | on file, killed R7 Oct 22; real money structurally R5 |

**Structural R5 on the $25+ band:** the real-money R5 line on reserve $646.97 is $0.647 at 3.5/5, and the transitional lock caps any tier at $1.00/share. A $26 - $34 stock's nearest-OTM call with a Feb - Apr expiry costs well over $1.00, so nothing in this band can become a real-money doc until the Rule 5 unlock milestone ($1,500 reserve). These names only matter to the paper book.

## 4. Paper GOOGL floor re-pull

`get_equity_analyst_ratings` GOOGL at ~01:01 UTC Dec 29: 62/10/0, high $467.09, **low $280.2533**, mean $360.19, stamp 2026-11-07 01:49 UTC. Second read under the paper BE of $285.95 (EVENING 1 read the same). Written into `paper_book.md` as a **pending paper Rule 4 exit**: PREMARKET re-pulls; still under $285.95 -> OPEN closes it at the bid. Stock closed $290.16. NOW unchanged: 45/3/1, low $70 (stamp Oct 29).

## 5. Totals

265 unique scanned, 0 never-worked, 10 re-rated (no verdict changed), 1 paper floor re-pulled. 0 chained, 0 advanced, 0 web searches.

## GLOSSARY

- **Band C**: the saved scanner query for stocks priced $25 - $100 in the bottom quartile of their 52-week range, reporting inside the Jan 15 - Feb 12 2027 window.
- **Capped**: the scanner returns at most 200 rows; a band reporting more than 200 matches gets split by price so nothing is missed.
- **Never-worked**: a ticker that appears in no Baxter research file, queue or journal; the only names that get new funnel work in a re-run.
- **R1 (range percentile)**: (price - 52-week low) / (52-week high - 52-week low). Calls need 0.25 or less.
- **R3**: at most 1 Sell, at least 3 Buys, Buys at least equal to Holds.
- **R4 proxy / low target**: the lowest analyst price target, used at screening as a stand-in for the lowest Buy target; it must sit above the call's breakeven.
- **R5 line**: the most one contract may cost, per share: tier percent x reserve / 100, never above $1.00 until the unlock milestone.
- **R6**: the move needed to breakeven must be no more than 1.5x the stock's median earnings-day move.
- **R7**: the exact contract needs open interest of 250+ and a spread no wider than 25% of mid.
- **Paper book**: tracked, no-money positions on larger names, used to build and test the strategy.
- **BE (breakeven)**: strike plus premium paid.
