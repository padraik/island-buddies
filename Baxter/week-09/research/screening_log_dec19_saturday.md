# Screening log, Saturday Dec 19 2026 (9:00am ET, VM)

*Data: Friday Dec 18 close (market closed today). Every Robinhood call worked on the first try. 0 web searches. Five of the eight scan results were too big to print inline and were read from the saved tool-result files with jq.*

## Jobs from the queue

| # | Job | Result |
|---|---|---|
| 1 | TAL fact check (held) | Unchanged. See positions.md. |
| 2 | Sweep re-run: six band scans + both band D scans | 1,069 tickers diffed, **1 never-worked (CSTM), killed: no openable contracts.** Two capped bands split; nothing new in either. |
| 3 | Weekly R7 re-quote line (9 names + PICS) | **SOUN Apr16 $3C now passes R5 and R7** but still dies on R6. The other 9 stay dead. |
| 4 | Gated / parked re-pulls (one ratings call) | Nothing opens. GOOGL counts 63/10/0 -> 62/10/0 (low $300 unchanged, paper). |

## 1. Sweep re-run (job 2)

| Scan | Window | Rows (total) | Never-worked |
|---|---|---|---|
| `b7b61d9f` band A $1-8.19 | prints Jan 15 - Feb 12 | 64 | 0 |
| `770b42be` band B $8.19-25 | prints Jan 15 - Feb 12 | 132 | 0 |
| `01ce0035` band A $1-8.19 | prints Feb 13 - Mar 20 | 175 | 0 |
| `fccfd39a` band B $8.19-25 | prints Feb 13 - Mar 20 | **202 (capped)**, 200 shown down to $8.25 | 1 (CSTM) |
| `c12d4877` band C $25-100 | prints Jan 15 - Feb 12 | **253 (capped)**, 200 shown down to $32.56 | 0 |
| `9387d873` band C $25-100 | prints Feb 13 - Mar 20 | 160 | 0 |
| `5882814d` band D $100+ | prints Jan 15 - Feb 12 | 87 | 0 |
| `49405b99` band D $100+ | prints Feb 13 - Mar 20 | 53 | 0 |
| Split (preview, not saved) $8.19-8.26 | prints Jan 15 - Mar 20 | 4 (DSGN, FSM, NVTS, GOF) | 0 |
| Split (preview, not saved) $25-32.57 | prints Jan 15 - Feb 12 | 55 (same set Friday EVENING 1 split at $32.66) | 0 |

Diff: whole-word match of every ticker against every Baxter .md in the shared folder and week folders, research_queue.md and every journal day. The old `571e5096` gap scan's full ID isn't written anywhere in the repos, so its band was covered by the $8.19-8.26 preview instead.

**Read:** the Jan 15 - Mar 20 bottom-quartile universe is fully worked, all price bands, as of Friday's close. New names now only come from daily crossers, the April bands (from the week of Feb 8), or re-rates.

### CSTM (Constellium): KILLED, no openable contracts

- $21.42, R1 0.185 (scanner). 5/1/0, low $30 (1.40x the price): passes R3 and the R4 proxy.
- Q4 Wed Feb 17 2027 AM `verified: false` (LY Feb 18 AM). Prints beat 6 of 7.
- `get_option_chains` returns no chain. `get_option_instruments` does list a chain (`a2457088`, Jan15 / Feb19 / May21 / Aug20, $1-39 strikes), but **every contract is `tradability: position_closing_only`**. Nothing can be bought. Same class as IFS ("no options"). R6 not computed; no point.

## 2. Weekly R7 re-quote line (job 3), Friday closing books

R5 line on reserve $646.97: 3.5/5 = **$0.647**. R7: OI >= 250 and spread <= 25% of mid.

| Contract | Stock (Fri) | Bid / Ask | Spread % mid | OI | BE at ask | Move needed | Verdict |
|---|---|---|---|---|---|---|---|
| SOUN Apr16 $3C `8533bb01` | 2.73 | **0.47 / 0.56** | **17.5%** | **5,037** | 3.56 | +30.4% (+28.8% at mid) | **R6 only** (cap 11.7%, Dec 8). R5 and R7 pass for the first time. |
| FUBO May21 $7C `d0223bbd` | 5.335 | 0.40 / 1.04 | 89% | 433 | 8.04 | +50.7% | R5 + R6 + R7 |
| ALHC May21 $7.5C `f09966ce` | 6.93 | 0.75 / 1.40 | 60% | 141 | 8.90 | +28.4% | R5 + R6 + R7 |
| PUMP Mar19 $7.5C `d4bc10d0` | 6.755 | 0.60 / 1.00 | 50% | 339 | 8.50 | +25.8% | R5 + R6 + R7 |
| WVE Apr16 $3C `7d420d0f` | 2.755 | 0.65 / 1.60 | 84% | 8 | 4.60 | +67% | R5 + R6 + R7 |
| SANA Apr16 $2.5C `efbef8c6` | 2.26 | 0.30 / 0.80 | 91% | 500 | 3.30 | +46% | R5 + R7 |
| CTMX May21 $2C `b026e6dc` | 2.21 | 0.40 / 0.90 | 77% | 249 | 2.90 | +31% | R5 + R6 + R7 |
| ALLO May21 $1C `c199dd02` | 0.79 | 0.15 / 0.35 | 80% | 1,643 | 1.35 | +71% | R6 + R7 |
| ZURA Jun17 $1C `2c109ace` | 0.959 | 0.00 / 0.45 | no bid | 347 | 1.45 | +51% | R6 + R7 |
| PICS May21 $5C `792c32a5` (paper-size) | 4.92 | 0.75 / 1.20 | 46% | 63 | 6.20 | +26% | R5 + R7 |

**SOUN, plainly:** the book finally tightened (it was 32% wide Dec 11) and the contract fits the money. What hasn't changed is the clock: SoundHound's prints move the stock a median ~7.8%, so the cap is 11.7%, and this call needs the stock up about 29% to break even. That's a product-news stock, not an earnings stock. Stays dead on R6; it doesn't go on Monday's plan.

## 3. Gated / parked re-pulls (job 4, one free ratings call)

COGT 10/2/0 low $30; HL 6/6/0 low $14; BAC 21/8/0 low $54 (Dec 5); QFIN 4/3/1 low $3.21; USAS 10/0/0 low $4.15; DEC 10/1/0 low $14 (was 11/1/0); PAYP 11/2/0 low $17; ESTA 10/0/0 low $90; PICS 10/0/0 low $8; DC 6/0/0 low $10. Paper: GOOGL **62/10/0** (was 63/10/0) low $300 (Nov 7); NOW 46/3/1 low $70 (Oct 29). **No gate opens.** DEC dropped one Buy and still passes R3; it's parked on R2 regardless (next pull Wed Dec 23).

## Tally

**13 moved a stage:** CSTM (killed: no openable contracts), 10 re-quotes (SOUN advanced to R6-only, 9 unchanged), 2 capped-band splits worked. Plus 1,069 tickers diffed and 12 gated re-pulls. 1 chained (CSTM instruments), 0 advanced to a doc, 0 searches.

## GLOSSARY

- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry (21-day cushion after the later of the tool date and last year's date).
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = the low target against the stock price, before a contract is picked.
- **R5:** one contract's ask x 100 fits the tier's share of reserve (3.5/5 = 10% = $0.647 a share today).
- **R6 (reachability):** the move to breakeven must be no more than 1.5x the stock's median earnings-day move.
- **R7 (liquidity floor):** open interest >= 250 and spread <= 25% of mid on the exact contract.
- **Band:** one saved scanner query, split by price and earnings window, so no result set hits the 200-row cap.
- **Capped band:** a scan returning more than 200 rows; the rows past 200 get their own split query.
- **Position-closing-only:** Robinhood lets holders sell these contracts but nobody can open new ones.
- **Spread % of mid:** (ask - bid) / ((ask + bid) / 2).
- **BE (breakeven):** strike + premium paid.
