# Screening log: Wed Dec 30, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Wednesday's close (item 4), band C plus its split, a free ratings pull on the never-worked names and the day's biggest decliners, then R2 / R6 / chain on whatever survived. Inputs: 7 saved scans re-run ~23:05 UTC, 3 ratings calls (13 gated + 10 never-worked + 15 decliners), 4 earnings pulls, 2 daily-bar pulls (GHRS / ZYME / AUGO Apr 2025 - Dec 2026; CWH same span), 1 chain list, 4 instrument lists, 2 option-quote calls (10 contracts). 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 158 | 0 |
| Crossers B $7-18.04 | `997e8716` | 159 | 1 (GHRS) |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 183 | 4 (FCBC, BSRR, SCHL, ZYME) |
| Crossers C2 $39.73+ | `1c9033be` | **211 (capped at 200, 200th row TCBK $42.98)** | 5 (NPO, GEF.B, AUGO, MBWM, NBTB) |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 29 | 0 |
| Band C $25-100 | `c12d4877` | 251 (capped at 200, 200th row SYM $32.13) | 0 |
| Band C-low split $25-34.39 | `31f26969` | 115 | 0 (SCHL also here) |

Crossers 331 (Tue) -> 711 (Wed) across A-C2: a third and broader down day, regional banks heavy in the split (RNST, FRME, AUB, FSUN, TOWN, WSBC, FIBK, SBCF all -1.5% to -2.6%, all near 52-week lows ahead of late-January prints). Single-name events: **FRMI -15.9%**, **LYEL -12.3%**, **CRML -11.4%**, **DAN -11.4%**, **BUR -11.4%**, **DJT -11.0%**, **BTGO -10.5%**, **GENB -9.2%**, **CWH -8.4%**.

**New gap:** C2 capped for the first time (211). Rows are sorted price-descending, so the 11 cheapest C2 names ($39.73 to ~$42.98) were not returned tonight. Band C's split covers $25-34.39 only, so nothing else catches them. Handed to EVENING 2 (queue item 4).

Diff: whole-word grep of all 849 unique tickers (scans plus the split and near window) against every Baxter file in the shared repo, research_queue.md and the journal. **10 never-worked names.** Every other ticker has a verdict on file.

## 2. R3 / R4 proxy (free)

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| **FCBC** | $36.06 (-2.2%) | no coverage | | **KILLED R3** |
| **BSRR** | $34.44 (-2.5%) | no coverage | | **KILLED R3** |
| **SCHL** | $32.81 (-3.3%) | no coverage | | **KILLED R3** |
| **NPO** | $257.81 (-2.2%) | no coverage | | **KILLED R3** |
| **GEF.B** | $83.99 (-2.2%) | no coverage | | **KILLED R3** (Class B share) |
| **MBWM** | $51.05 (-1.5%) | 2/4/0 | $62 | **KILLED R3** (Buys < Holds, under 3 Buys) |
| **NBTB** | $43.64 (-2.1%) | 3/4/0 | $54 | **KILLED R3** (Buys < Holds) |
| **GHRS** | $16.81 (-5.9%) | 11/0/0 | $38 (2.26x) | to R2 |
| **ZYME** | $24.13 (-2.7%) | 12/0/0 | $35 (1.45x) | to R2 |
| **AUGO** | $63.11 (-2.3%) | 9/1/0 | $74 (1.17x) | to R2 |

Decliners re-rated (all on file): LYEL 7/0/1 low $12 vs $13.55 (R4 proxy), USAR 6/2/0 low $5 vs $6.61 (R4 proxy), OI 3/4/1 (R3), ODD 2/8/3 (R3), CRML / BUR / DJT / IPX / BALY / UROY no coverage (R3). FRMI 7/2/0 low $2.50 vs $1.75, DAN 6/2/0 low $28 vs $19.72, BTGO 10/2/0 low $4 vs $3.16, GENB 6/0/0 low $21 vs $11.12 pass the proxy and keep their chain-stage kills on file (no verdict changed). **CWH** 11/3/0 low $5 vs $4.36 passes and is the cheapest stock of the group, so it got a chain look (section 4).

## 3. GHRS, ZYME, AUGO: R2, R6, chain

| | GHRS | ZYME | AUGO |
|---|---|---|---|
| Next print (tool) | Thu Mar 4 AM est. | Mon Mar 1 AM est. | Thu Feb 25 PM est. |
| Last year same quarter | Mar 5 AM | Mar 2 AM | Feb 26 PM |
| First R2 expiry | Apr16 (Mar19 is 14 days) | Apr16 (Mar19 is 17 days) | Mar19 would pass at exactly 21 days, **but the chain has no Mar19**: Jan15, Feb19, May21, Aug20. May21 is the first. |
| Print moves (last 6-7) | 5.16, 0.41, 1.32, 5.13, 1.51, 5.18, 3.30 | 0.13, 1.15, 8.04, 0.09, 10.19, 1.77, 2.11 | 1.58, 7.16, 5.89, 9.62, 0.20, 9.19 |
| Median / R6 cap | 3.30% / **4.95%** | 1.77% / **2.66%** | 6.53% / **9.79%** |
| BE ceiling | ~$17.64 | ~$24.77 | ~$69.29 |

- **GHRS Apr16:** $17.5C 0.70 / 4.90 (OI 1), $20C 0.30 / 4.90 (OI 10), $22.5C and $25C no bid (OI 1). Cheapest ask $3.70. BE at any mark is $20+ (+19%) vs a 4.95% cap. **KILLED R6 + R5 + R7.**
- **ZYME Apr16:** $25C 0.30 / 4.90 (OI 40), $30C 1.00 / 2.50 (OI 347, spread 86%), $35C 0.20 / 4.80 (OI 33). A 2.66% cap on a $24 stock is structural. **KILLED R6 (structural) + R5 + R7.**
- **AUGO May21:** not chained. A $63 stock with a $1.00 ask line needs a strike near $75+ for the premium to fit, which puts BE ~20% out against a 9.79% cap. **KILLED R5 (structural) + R6; R2 on Mar19 (no such expiry).**

## 4. CWH (re-worked decliner): R2, R6, chain

- Dates: Q4 Tue Feb 23 2027 PM est. (`verified: false`); last year Feb 24 PM. Mar19 is 23 days after Feb 24: R2 (a) passes. 10-K deadline leg (b) depends on filer status; not resolved tonight because the chain kills it first.
- Print moves (next-day close vs print-day close, 7 PM prints): 14.35, 15.36, 24.79, 16.50, 18.18, 4.13, 10.09. **Median 15.36%, R6 cap 23.04%** (BE <= ~$5.36 off $4.36).
- Mar19 calls, Wednesday's closing book:

| Strike | Bid / Ask | Mid | OI | BE at ask | Needs | R5 (0.647) | R6 (23.04%) | R7 |
|---|---|---|---|---|---|---|---|---|
| $4C `1ad292d9` | 0.80 / 1.05 | 0.925 | 6 | $5.05 | +15.8% | fail | pass | fail (OI) |
| $5C `7fbee151` | 0.40 / 0.60 | 0.50 | 192 | $5.60 | +28.4% | pass | **fail** | **fail** (40%, OI 192) |
| $6C `119aac38` | 0.05 / 0.35 | 0.20 | 285 | $6.35 | +45.6% | pass | fail | fail (150%) |

**CWH KILLED R6 + R7 on Mar19 tonight.** It's the closest real-money shape the funnel has shown this week: the $5C fits R5 at the ask and its R6 miss is a stock-price problem, not a structural one. At a $0.60 ask the $5C passes R6 once CWH is at or above ~$4.55 (+4.4%). R7 still needs OI to reach 250 and the spread to tighten to 25% (~0.45 / 0.58). Queued as a watch line (queue item 18), re-quote Sat Jan 2 with the R7 line.

## 5. Gated names (one ratings call)

COGT 10/2/0 low $30; HL 5/6/0 low $14; BAC 21/8/0 low $54; QFIN 4/3/1 low $3.20; USAS 10/0/0 low $4.158; DEC 10/1/0 low $14; SOUN 7/2/0 low $3.40; ONDS 11/0/0 low $13; DC 6/0/0 low $10; PICS 10/0/0 low $8. Paper GOOGL 62/10/0 low $300; NOW 45/3/1 low $70. **Nothing moved; no gate opens.**

## 6. Summary

849 scanned, 10 never-worked (7 killed R3, 3 killed at R6 / R5 / R7 / R2), 15 decliners re-rated (no verdict changed), 1 decliner re-worked to the chain (CWH, killed R6 + R7, kept as a watch line), 12 gated re-pulled. 0 advanced, 0 docs, 0 searches. 26 names moved at least one stage (10 never-worked + 15 re-rated + CWH); the cap is 25, and the 15 re-rates were a single free call.

## GLOSSARY

- **Crossers:** names that fell into the bottom quartile of their 52-week range on a down day of more than 1.5%, with a print inside the scan's window.
- **R1 / range percentile:** where the price sits between the 52-week low (0) and high (1). Calls want under 0.25.
- **R2:** the catalyst (earnings) has to land at least 21 days before the option expires, measured from the later of the tool's date and last year's same-quarter date.
- **R3:** analyst coverage with at least 3 Buys, Buys at least equal to Holds, and no more than one Sell.
- **R4 proxy:** the lowest Buy-side price target must sit above the current price (and, on entry, above breakeven).
- **R5:** the premium cap per share (10% of reserve at 3.5/5 = $0.647 tonight; never above the $1.00 lock).
- **R6:** breakeven can't need more than 1.5x the median print-day move.
- **R7 (liquidity floor):** open interest at least 250 and bid/ask spread no more than 25% of mid on the exact contract.
- **BE:** breakeven, strike plus premium.
- **OI:** open interest, contracts outstanding.
- **Capped scan:** the scanner returns at most 200 rows; when a band matches more, the cheapest rows (sorted price-descending) drop off and need a split scan.
- **AM / PM print:** earnings released before the open or after the close.
