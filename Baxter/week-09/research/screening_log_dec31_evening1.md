# Screening log: Thu Dec 31, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Thursday's close (item 4), band C plus its split, the C2 tail scan, a free ratings pull on the never-worked names, the day's biggest decliners and the gated names, then R2 / R6 / chain on whatever survived. Inputs: 8 saved scans re-run ~23:05 UTC, 1 ratings call (33 symbols), 3 earnings pulls, 3 chain lists, 1 daily-bar pull (OCS / RDNT / FMBH, Apr 2025 - Dec 2026), 1 option quote (CWH Mar19 $5C), 2 equity quotes. 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 89 | 0 |
| Crossers B $7-18.04 | `997e8716` | 87 | 0 |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 80 | 1 (YORW) |
| Crossers C2 $39.73+ | `1c9033be` | 99 (not capped) | 2 (RDNT, MLR) |
| C2 tail $39.73-43, no % change filter | `7f08e4a7` | 20 | 1 (FMBH; MLR also here) |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 28 | 0 |
| Band C $25-100 | `c12d4877` | 258 (capped at 200, 200th row PDFS $32.62) | 0 |
| Band C-low split $25-34.39 | `31f26969` | 127 | 0 (YORW also here) |

Crossers 711 (Wed) -> 355 (Thu) across A-C2: a quieter last session of the year. C2 did not cap, so the tail scan was run as a cross-check only (20 rows, one new name, FMBH, which was down only 0.5%). Band C capped again (258); its 200th row is $32.62, inside the split's $25-34.39 range, so the split covers the gap.

**Scanner note:** the `% Change` column runs on `tradeAllDay.price`, so after-hours trades count. OCS shows -15.7% on the crosser scan, but its regular session closed $7.875 (-0.9%); the drop is an after-hours print at $6.70 (22:45 UTC). Cause not looked up (it dies on R6 regardless, below).

Diff: whole-word match of all 632 unique tickers (eight scans) against every Baxter file in the shared repo, research_queue.md and the journal. **4 never-worked names.** Every other ticker has a verdict on file.

## 2. R3 / R4 proxy (free)

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| **YORW** | $29.79 (-1.8%) | no coverage | | **KILLED R3** |
| **MLR** | $41.53 (-1.8%) | no coverage | | **KILLED R3** |
| **RDNT** | $58.17 (-1.6%) | 9/0/0 | $83 (1.43x) | to R2 |
| **FMBH** | $41.53 (-0.5%) | 4/3/0 | $46 (1.11x) | to R2 |

Decliners re-rated (all on file, no verdict changed): OCS 11/0/0 low $17.06 vs $6.70 AH (passes the proxy, re-worked in section 3 as the day's biggest mover); EVCM 2/4/2 (R3); JBLU 2/10/5 (R3); MPT 2/3/2 (R3); YSS 5/8/0 (R3, Buys < Holds); ALK 16/2/1, low $33 under the $34.33 stock (R4 proxy); FRMI 7/2/0 low $2.50 vs $1.59 and DRUG 9/0/0 low $37 vs $32.51 keep their chain-stage / R6 kills; SPRY, YB, DAKT, SIM, GYRE, IEP, CRNC, MFA no coverage (R3).

Gated / watch names re-pulled in the same call, nothing moved: CWH 11/3/0 low $5; COGT 10/2/0 $30; HL 5/6/0 $14; BAC 21/8/0 $54; QFIN 4/3/1 $3.20; USAS 10/0/0 $4.158; DEC 10/1/0 $14; SOUN 7/2/0 $3.40; ONDS 11/0/0 $13; DC 6/0/0 $10; PICS 10/0/0 $8. Paper: GOOGL 62/10/0 $300; NOW 45/3/1 $70.

## 3. RDNT, FMBH, OCS: R2, R6

| | RDNT | FMBH | OCS |
|---|---|---|---|
| Next print (tool) | Mon Mar 1 AM est. | Thu Jan 28 AM est. | Mon Mar 1, `verified: true`, timing null |
| Last year same quarter | Mar 2 AM | Jan 29 AM | Mar 3 PM |
| Expiries | Jan15, Feb19, Mar19, Jun17 | Jan15, Feb19, Apr16, Jul16 | Jan15, Feb19, May21, Aug20 |
| First R2 expiry | Jun17 (Mar19 is 17 days after Mar 2) | Feb19 (21 days after Jan 29, leg (a) at the line; leg (b) unanswered for December quarters) | May21 (no Mar or Apr expiry) |
| Print moves (last 7) | 2.31, 16.19, 3.24, 7.75, 3.94, 6.76, 3.13 | 3.02, 0.08, 2.87, 1.45, 2.12, 3.20, 1.21 | 0.64, 0.28, 0.10, 0.54, 6.86, 2.42, 4.59 |
| Median / R6 cap | 3.94% / **5.91%** | 2.12% / **3.18%** | 0.64% / **0.96%** |

- **RDNT:** a $58 stock, Jun17 the first legal expiry (five and a half months of premium), 5.91% cap. A strike cheap enough for the $0.647 R5 line sits far more than 6% out. **KILLED R6 + R5 (structural); not chained.**
- **FMBH:** regional bank, 3.18% cap on a $41.53 stock means BE <= ~$42.85: a $42.5 strike would have to cost $0.35 or less with 7 weeks to run. Leg (b) is also open. **KILLED R6 (structural); not chained.**
- **OCS:** 0.96% cap. Its print day doesn't move the stock; its news days do (today's after-hours -15%). **KILLED R6 (structural) + R2 timing (May21 first).** Its Dec date-staging park (Apr16) is superseded: the chain has no Apr16.

## 4. CWH watch line (item 18), quoted on Thursday's close

- CWH $4.43 (-0.7%). Mar19 $5C **0.35 / 0.55** (mark 0.45, spread 44% of mid), OI 192, IV 79.1%.
- R6: BE at the ask $5.55 needs +25.3% vs the 23.04% cap ($5.45 max BE): fails by 10c. R7: spread 44% > 25%, OI 192 < 250: fails both legs. R5: 0.55 under the $0.647 line: passes.
- No change. Saturday re-quote as planned.

## 5. Result

4 never-worked names, 4 killed (YORW, MLR on R3; RDNT, FMBH on R6 structural), OCS re-worked and killed (R6 structural). 0 advanced, 0 chained, 0 searches. Nothing for EVENING 2 to write a doc on.

## GLOSSARY

- **Crossers:** stocks in the bottom quarter of their 52-week range that fell more than 1.5% on the day and report between Jan 15 and Mar 31. The daily scan for names that just entered the CALLS zone.
- **Never-worked:** a ticker with no verdict anywhere in the repo or journal.
- **R1 / range percentile:** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = CALLS zone.
- **R2:** the print has to land, with a 21-day cushion, before the option expires (Tab 1 Rule 2, Oct 8 wording).
- **R3 (calls):** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 proxy:** lowest analyst target vs the stock price. The real Rule 4 uses breakeven, which is always higher.
- **R5:** max premium per share, a percentage of reserve by conviction tier (3.5/5 = 10% of $646.97 = $0.647).
- **R6:** breakeven can't need more than 1.5x the median print-day move.
- **R6 structural:** the cap is so small no contract on that chain can pass, whatever the price.
- **R7:** liquidity floor, OI >= 250 and spread <= 25% of mid.
- **Leg (b):** the 10-Q / 10-K filing-deadline backstop inside Rule 2; open question for December quarters.
- **AH:** after-hours trading.
- **OI:** open interest. **BE:** breakeven (strike + premium).
