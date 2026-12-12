# Screening log, Saturday Dec 12 2026 (9:00am ET, VM)

*Data: Friday Dec 11 close. Every Robinhood call worked on the first try. 1 web search.*

## Jobs from the queue

| # | Job | Result |
|---|---|---|
| 1 | TAL fact check (held) | Unchanged. See positions.md. |
| 2 | HL $14 low: date it | Not datable. One search found no dated $14 Buy target (results mix a $14.40 -> $14.55 "fair value" narrative with stale $20 lows). Tool: 6/6/0, low $14, no stamp. **Gate stays shut**; no second search. |
| 3 | R1 truncated-window spot check | 14 names on 253 daily bars (Dec 10 2025 - Dec 11 2026). **All 14 full windows, all real new lows.** TEVA was the outlier, not the pattern. |
| 4 | AXS chain | **Killed R6 + R7.** |
| 5 | Sweep re-run | Five saved band scans re-run on Friday's close + one gap split. 1 never-worked name (FRST), killed R3. |

## R1 on daily bars (job 3)

R1 = (close - 52w low) / (52w high - 52w low), daily highs/lows, 253 bars each.

| Ticker | Close | 52w low (date) | 52w high (date) | R1 | Scanner said |
|---|---|---|---|---|---|
| COGT | 24.90 | 24.58 (Dec 11) | 43.39 (Aug 4) | 0.017 | negative |
| NOW | 75.55 | 75.475 (Dec 11) | 175.00 (Dec 11 2025) | 0.001 | negative |
| BAC | 45.33 | 45.03 (Dec 11) | 65.225 (Aug 17) | 0.015 | negative |
| HL | 12.14 | 10.235 (Nov 25) | 34.17 (Jan 26) | 0.080 | low |
| AXS | 96.33 | 93.02 (Oct 2) | 119.99 (Jul 28) | 0.123 | low |
| USAS | 1.91 | 1.73 (Nov 25) | 10.50 (Jan 26) | 0.021 | low |
| NVR | 5318.78 | 5280.01 (Dec 10) | 8200.00 (Feb 12) | 0.013 | -0.022 |
| LPLA | 252.71 | 248.01 (Dec 11) | 400.16 (Feb 4) | 0.031 | -0.054 |
| MTB | 190.81 | 190.68 (Dec 11) | 255.95 (Aug 17) | 0.002 | -0.050 |
| COF | 169.67 | 168.79 (Dec 10) | 259.635 (Jan 6) | 0.010 | -0.050 |
| GPOR | 145.34 | 145.29 (Dec 11) | 220.825 (Mar 27) | 0.001 | -0.054 |
| NNI | 114.08 | 113.38 (Dec 11) | 144.38 (Apr 28) | 0.023 | -0.092 |
| BOKF | 109.55 | 109.21 (Dec 11) | 146.84 (Aug 17) | 0.009 | -0.119 |
| LOPE | 106.64 | 106.33 (Dec 10) | 182.155 (Jan 22) | 0.004 | -0.018 |

**Read:** a negative scanner R1 almost always means a fresh low this week (the scanner's weekly-bar low lags the daily low). TEVA's broken window looks like a one-off historicals gap. The daily-close recompute before any chain check stays in the process; there's no need to re-screen the whole negative pool.

## AXS (job 4)

- 7/6/0, low $104 vs $96.33 close. Q4 Wed Jan 27 2027 PM `verified: false` (LY Jan 28 PM). Chain months Dec18, Jan15, **Mar19**, Jun17. Mar19 is the first R2-clean month (Jan 28 + 21 = Feb 18).
- Print moves (PM reporter, report-day close to next-day close): Apr 30 '25 +1.14%, Jul 29 '25 -3.56%, Oct 29 '25 +5.95%, Jan 28 '26 +0.26%, Apr 29 '26 +2.50%, Jul 28 '26 -11.16%, Oct 28 '26 +1.21%. Median of 7 = **2.50%**, cap **3.75%**: BE no higher than ~$99.94.
- Mar19 $90C 8.40 / 11.60, OI 3: BE at mid $100.00 (+3.81%), at ask $101.60. $95C 5.60 / 8.90, OI 0: BE at mid $102.25 (+6.1%). $100C 3.00 / 6.40, OI 6: BE at mid $104.70 (+8.7%).
- **Killed R6** (best strike misses the cap even at mid) **+ R7** (OI 0-6, spreads 32-72% of mid). Paper-size only anyway.

## Sweep re-run (job 5)

| Scan | Window | Rows | Never-worked |
|---|---|---|---|
| `b7b61d9f` band A $1-8.19 | prints Jan 15 - Feb 12 | 64 | 0 |
| `770b42be` band B $8.19-25 | prints Jan 15 - Feb 12 | 136 | 1 (FRST) |
| `01ce0035` band A $1-8.19 | prints Feb 13 - Mar 20 | 186 | 0 |
| `fccfd39a` band B $8.19-25 | prints Feb 13 - Mar 20 | 207 (capped, min $8.55) | 0 visible |
| `c12d4877` band C $25-100 | prints Jan 15 - Feb 12 | 229 (capped, min $31.04) | 0 visible |
| `9387d873` band C $25-100 | prints Feb 13 - Mar 20 | 162 | 0 |
| **new `571e5096`** gap split $8.19-8.56 | prints Jan 15 - Mar 20 | 13 | 0 |

- **FRST** (Primis Financial): no analyst coverage. Q4 Jan 28 PM est. **Killed R3.**
- Not split: band C's $25-31 gap (Jan 15 - Feb 12 prints). Paper-size only; left for Monday EVENING 1.
- **Read:** every bottom-quartile name under $25 reporting Jan 15 - Mar 20 has now been worked at least once. New real-money candidates can only come from (a) names crossing into the bottom quartile on a down day (the daily crosser scans), (b) the April bands as they fill in January, or (c) a re-rate of a name that died on ratings (R3 / R4) or R7.

## Tally

17 names moved a stage: HL (gate, shut), 14 R1 recomputes (6 queue names + 8 negative-R1 names), AXS (killed R6 + R7), FRST (killed R3). 1 chained, 0 advanced, 1 search.

## GLOSSARY

- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry (21-day cushion after the later of the tool date and last year's date).
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven.
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid.
- **Capped band:** the scanner returns at most 200 rows; a band showing more has hidden rows, found by narrowing the price range (a split).
- **Gate (paper):** a parked name that only reopens on a specific event, here a newly dated Buy target.
- **PM reporter:** reports after the close, so the move is measured from that day's close to the next day's close.
