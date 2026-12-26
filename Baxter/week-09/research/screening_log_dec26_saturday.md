# Screening log, Saturday Dec 26 2026 (9:00am ET, VM)

*Data: Thursday Dec 24 close (1pm half day; Fri Dec 25 closed). Every Robinhood call worked on the first try. 0 web searches. Four of the nine scan results were too big to print inline and were read from the saved tool-result files with jq.*

## Jobs from the queue

| # | Job | Result |
|---|---|---|
| 1 | TAL fact check (held) | Unchanged. Jan 28 AM est., `actual: null`; 16/3/0, low $11.50 vs BE $10.70; SEC index since Dec 16 empty. |
| 2 | Sweep re-run: eight band scans + the band C tail split | ~1,060 tickers diffed, **0 never-worked.** One stale verdict re-worked: **LYB** (logged MID-OUT in the summer, now R1 0.12) **killed R3**. |
| 3 | Weekly R7 re-quote line | 3 of 11 quoted (the other 8 have only 8-character IDs on file). SOUN still R6. PICS still R5 + R7. **ONDS Apr16 $4C now passes R6 and R7, dies on R5 alone.** |
| 4 | Gated re-pulls (one ratings call) | Nothing opens. HL 6/6/0 -> **5/6/0** (now Buys < Holds); GOOGL 63 -> 62 Buys; NOW 46/3/1 -> 45/3/1 (paper). |

## 1. Sweep re-run (job 2)

| Scan | Window | Rows (total) | Never-worked |
|---|---|---|---|
| `b7b61d9f` band A $1-8.19 | prints Jan 15 - Feb 12 | 57 | 0 |
| `770b42be` band B $8.19-25 | prints Jan 15 - Feb 12 | 124 | 0 |
| `01ce0035` band A $1-8.19 | prints Feb 13 - Mar 20 | 182 | 0 |
| `fccfd39a` band B $8.19-25 | prints Feb 13 - Mar 20 | 186 | 0 |
| `c12d4877` band C $25-100 | prints Jan 15 - Feb 12 | **214 (capped)**, 200 shown down to $27.40 | 0 (LYB re-worked, below) |
| `9387d873` band C $25-100 | prints Feb 13 - Mar 20 | 149 | 0 |
| `5882814d` band D $100+ | prints Jan 15 - Feb 12 | 80 | 0 |
| `49405b99` band D $100+ | prints Feb 13 - Mar 20 | 51 | 0 |
| `31f26969` band C-low $25-34.39 (tail split) | prints Jan 15 - Mar 31 | 103 | 0 |

Diff: whole-word match of every ticker against every Baxter .md in the shared folder and week folders, research_queue.md and every journal day (1,029 unique from the eight bands, plus the split). Then a check on the 1-3 letter tickers for real verdicts, not stray words: 75 short tickers had no table-style mention. Each was traced by hand: all but one sit in a real verdict list ("no coverage", "killed R3", "R4 proxy", decliner re-rates). The exception was **LYB**: its only mention is a summer "28 MID-OUT, no further work" line. It's in the bottom quartile now, so that verdict is stale, and it got worked.

### LYB (LyondellBasell): KILLED R3

- $47.46, R1 0.121 (scanner). Q4 Fri Jan 29 2027 AM `verified: false` (LY Jan 30 AM).
- Ratings **9 Buy / 13 Hold / 3 Sell**, low $50 (stamp Nov 5). Fails Rule 3 twice: 3 Sells (max 1) and Buys < Holds. Dead; no chain.

**Read:** the Jan 15 - Mar 20 bottom quartile is fully worked again, every price band, as of Thursday's close. New names now come only from daily crossers, re-rates, and the April bands (from the week of Feb 8).

## 2. Weekly R7 re-quote line (job 3), Thursday's half-day closing books

R5 line on reserve $646.97: 3.5/5 = **$0.647**, 4/5 = $1.035, 5/5 = $1.294, all under the **$1.00/share transitional lock** (Tab 6) until reserve reaches $1,500. R7: OI >= 250 and spread <= 25% of mid.

| Contract | Stock (Thu) | Bid / Ask | Spread % mid | OI | BE at ask | Move needed | Verdict |
|---|---|---|---|---|---|---|---|
| SOUN Apr16 $3C `8533bb01` | 2.655 | 0.41 / 0.44 | 7.1% | 13,728 | 3.44 | +29.6% | **R6** (cap 11.7%) + R4 proxy (low $3.40 < BE). R5, R7 pass. |
| PICS May21 $5C `792c32a5` | 5.14 | 0.85 / 1.25 | 38% | 63 | 6.25 | +21.6% | R5 + R7 (paper-size) |
| ONDS Apr16 $4C `41f06f57` | 5.165 (+9.9% Thu) | 1.50 / 1.73 | 14.2% | 5,788 | 5.73 | **+10.9%** | **R5 only.** R6 passes (cap 13.2%) for the first time; R7 passes. Ask $1.73 vs $1.00 lock. |
| ONDS Apr16 $5C `8a7a900e` | 5.165 | 1.15 / 1.20 | 4.3% | 4,401 | 6.20 | +20.0% | R6 + R5 |
| ONDS Apr16 $6C `c1305cb4` | 5.165 | 0.81 / 0.87 | 7.1% | 8,953 | 6.87 | +33.0% | R6 + R5 |
| FUBO, ALHC, PUMP, WVE, SANA, CTMX, ALLO, ZURA | | | | | | | **Not quoted:** only 8-character instrument prefixes are on file (Dec 19 log). Holiday book could only confirm kills anyway. Next re-quote resolves full IDs with `get_option_instruments` first. |

**ONDS, plainly:** Thursday's +9.9% pulled the stock up into the $4C, and now the clock works: the breakeven is +10.9% away and Ondas' prints move it a median 8.8%, so the cap is 13.2%. Liquidity is fine. What kills it is the price. $173 for one contract is 27% of reserve, and the $1.00/share lock stops everything above $100. That's the same wall as ZVRA and PRGS. Every strike cheap enough to fit ($6C and up) needs +33% or more. Parked on R5, with a re-quote if the $4C ask ever gets to $1.00 or under. That would take the stock dropping back toward ~$4.40, and then R6 fails again. It's a structural miss, not a near miss.

## 3. Gated re-pulls (job 4, one free ratings call)

COGT 10/2/0 low $30; **HL 5/6/0** (was 6/6/0) low $14; BAC 21/8/0 low $54 (Dec 5); QFIN 4/3/1 low $3.21; USAS 10/0/0 low $4.16; DEC 10/1/0 low $14; PAYP 11/2/0 low $17; ESTA 10/0/0 low $90; SOUN 7/2/0 low $3.40; ONDS 11/0/0 low $13; CDNS 25/2/0 low $300 (still stamped Dec 5). Paper: GOOGL **62/10/0** low $300; NOW **45/3/1** low $70. **No gate opens.** HL now fails R3 outright (Buys < Holds) on top of its undated low.

## Tally

~1,060 tickers swept, 0 never-worked, 1 stale verdict re-worked (LYB, killed R3), 5 contracts quoted (ONDS moved R6 + R5 -> R5 only), 14 re-pulled. **0 advanced, 0 docs, 0 searches.** Real-money pipeline: nothing past the chain stage.

## GLOSSARY

- **R1 (Rule 1):** where the stock sits in its 52-week range; bottom 25% = calls candidate.
- **R2:** an earnings print proven to land before expiry (21-day cushion + 10-Q backstop).
- **R3:** at most 1 Sell, at least 3 Buys, Buys >= Holds.
- **R4 / R4 proxy:** lowest analyst Buy target must sit above the call's breakeven; the proxy compares the tool's lowest target to the stock price before a chain exists.
- **R5:** one contract's ask must fit the conviction-tier percentage of reserve, and (transitional lock) never above $1.00/share until reserve reaches $1,500.
- **R6:** the move to breakeven must be no more than 1.5x the stock's median earnings-day move.
- **R7:** open interest >= 250 and spread <= 25% of mid on the exact contract.
- **BE:** breakeven = strike + premium paid.
- **OI:** open interest, contracts outstanding.
- **Mid:** halfway between bid and ask.
- **MID-OUT:** stock in the middle of its range; no direction, no play.
- **Band:** a price slice of the scanner universe, so no scan hits the 200-row cap.
- **Never-worked:** a ticker with no verdict anywhere in Baxter's files.
- **Paper:** tracked in the paper book only, no real money.
