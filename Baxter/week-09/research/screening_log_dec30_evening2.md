# Screening log: Wed Dec 30, 2026, EVENING 2 (8:00pm ET, VM)

*Session 2 of 3. Job from the queue: no real-money doc to write (nothing past the chain stage), so the C2 tail EVENING 1 couldn't see, then start Thursday's plans. Inputs: 1 new scan (`7f08e4a7`), 1 ratings call (18 tail names + CWH), 3 earnings pulls, 1 daily-bar pull (CCS / STEP / LASR, Apr 2025 - Dec 2026), 3 chain lists, 3 instrument lists, 1 option-quote call (9 contracts), 1 equity-quote call. 0 web searches.*

## 1. The C2 tail

EVENING 1's crosser scan C2 (`1c9033be`, $39.73+) capped at 200 of 211 rows, sorted price-descending, so the cheapest ~11 names ($39.73 to ~$42.98) weren't returned. Re-running `1c9033be` at 8pm wouldn't have worked anyway: its "% Change" filter reads the all-day price against Wednesday's close after the bell, so most names show 0% and drop out. New scan **`7f08e4a7`** ("Baxter C2 tail $39.73-43"): market cap > $300M, prints Jan 15 - Mar 31, last $39.73-43.00, 52-week range pct < 0.25, **no % change filter**. That's a superset of the missing crossers (every bottom-quartile name in the band, down day or not).

**18 rows:** TCBK, ANDE, FND, LMND, TFC, MP, FNF, TCOM, CCS, GABC, LASR, CRC, NNN, UBSI, EQBK, WLFC, FOUR, STEP.

Diff: whole-word grep against the shared Baxter folder, research_queue.md and the journal. **0 never-worked.** Every ticker has a verdict on file. One free ratings re-pull on all 18 to see whether any verdict moved:

| Ticker | Close | Ratings | Low | On file | Tonight |
|---|---|---|---|---|---|
| TCBK | $42.98 | no coverage | | no coverage | stands, R3 |
| ANDE | $42.35 | no coverage | | no coverage | stands, R3 |
| FND | $42.34 | 4/15/5 | $34 | R3 | stands, R3 |
| LMND | $42.30 | 4/6/2 | $32 | R3 | stands, R3 |
| TFC | $42.04 | 10/11/5 | $37 | R3 | stands, R3 |
| MP | $41.90 | 19/0/1 | $40 | R6 | stands; low $40 is under the stock (R4 proxy fails too) |
| FNF | $41.83 | no coverage | | no coverage | stands, R3 |
| TCOM | $41.75 | 28/4/0 | $41.71 | Tier C, R5 | **R4 proxy fails** (low under the stock) |
| **CCS** | $41.61 | **4/2/0** | **$52** | **no coverage (Oct)** | **verdict moved: to R2** |
| GABC | $41.12 | 3/3/0 | $53 | R6 structural (bank) | stands |
| **LASR** | $40.51 | 9/0/0 | $50 | R5 (Oct) | re-chained |
| CRC | $40.82 | 15/3/1 | $50 | R6 structural | stands |
| NNN | $40.80 | 4/11/3 | $39 | R3 | stands, R3 |
| UBSI | $40.77 | 3/4/0 | $47 | R3 | stands, R3 |
| EQBK | $40.75 | 3/4/0 | $46 | R3 | stands, R3 |
| WLFC | $40.64 | no coverage | | no coverage | stands, R3 |
| FOUR | $40.54 | 13/16/1 | $35 | R3 | stands, R3 |
| **STEP** | $39.77 | 9/1/0 | $51 | R7 (Dec18 / Jan15) | re-chained on Mar19 |

Also re-pulled: **CWH** 11/3/0, low $5, mean $7.11 (watch line, unchanged).

## 2. CCS, STEP, LASR: R2, R6, chain

**R2** (`get_earnings_results`):
- **CCS** Q4 Jan 27 2027 PM est. (`verified: false`), LY Jan 28 PM. Later date Jan 28; Feb19 sits 22 days after: leg (a) passes on Feb19. Leg (b): this is the December quarter, so the backstop is a **10-K** deadline (60 / 75 days after Dec 31 = Mar 1 / Mar 16), not a 10-Q one. Same unresolved question EVENING 1 raised on CWH. Moot tonight (R5 below).
- **STEP** FQ3 Feb 4 PM est., LY Feb 5 PM. Fiscal year ends Mar 31, so the Dec quarter is a 10-Q (40 days = Feb 9). Feb19 fails (a) (14 days); **Mar19 passes** (a) by 42 days and (b) with Feb 9 well before expiry.
- **LASR** Q4 Feb 25 PM est., LY Feb 26 PM. Mar19 is exactly 21 days after Feb 26: (a) passes at the line. (b) is the 10-K question again.

**R6** (close to next close, PM prints, daily bars; the Dec 30 bar is a duplicate of Dec 29 and wasn't used):

| Ticker | Last 7 reactions | Median | Cap (1.5x) | Max BE at Wed close |
|---|---|---|---|---|
| CCS | 6.29, 5.82, 7.22, 0.03, 7.10, 7.35, 5.52 | 6.29% | 9.44% | $45.54 |
| STEP | 3.54, 1.78, 1.77, 5.51, 5.27, 7.79, 10.84 | 5.27% | 7.90% | $42.91 |
| LASR | 35.54, 27.75, 14.67, 10.74, 11.66, 25.56, 29.58 | 25.56% | 38.34% | $56.04 (R4 caps it at $50) |

**Chain** (Wednesday closing books; R5 line $0.647 = 10% x $646.97 reserve):

| Contract | Bid / Ask | OI | BE at ask | Verdict |
|---|---|---|---|---|
| CCS Feb19 $45C | 1.40 / 2.40 | 3 | $47.40 (+13.9%) | R5, R6, R7 |
| CCS Feb19 $50C | 0.00 / 1.75 | 0 | $51.75 | R5, R6, R7 (no bid) |
| CCS Mar19 $45C | 0.85 / 3.80 | 0 | $48.80 | R5, R6, R7 |
| CCS Mar19 $50C | 0.00 / 2.20 | 3 | $52.20 | R5, R6, R7 |
| STEP Mar19 $40C | 3.30 / 4.50 | 66 | $44.50 (+11.9%) | R5, R6, R7 |
| STEP Mar19 $45C | 0.95 / 3.90 | 28 | $48.90 | R5, R6, R7 |
| LASR Mar19 $45C | 3.40 / 5.30 | 359 | $50.30 | R5, R4 (BE over $50 low) |
| LASR Mar19 $50C | 2.10 / 3.80 | 116 | $53.80 | R5, R4, R7 |
| LASR Mar19 $55C | 1.20 / 2.70 | 461 | $57.70 | R5, R4, R6 (+42.4%) |

**All three killed.** CCS: R5 + R6 + R7 (no strike under $50 near the line; the $5 grid and OI 0-3 make it structural). STEP: R5 + R6 + R7 (a 5% print stock needs an ATM call, and ATM is $4.50). LASR: R5 + R4 (the only contracts cheap enough to approach the line break the $50 floor; IV 78%).

## 3. Result

21 names moved a stage (18 tail re-rated, 3 to the chain), 0 advanced, 1 verdict changed on the way (CCS picked up coverage since October and died on the chain instead). The C2 tail gap is closed: nothing in the $39.73-43 band was missed. For future nights: when C2 caps, `7f08e4a7` covers the tail without the post-close % change problem.

**Open question carried (not resolved tonight):** Rule 2 leg (b) for December quarters. The rule text names "the SEC 10-Q deadline"; calendar-year filers report Q4 in a 10-K (60 days large accelerated, 75 accelerated, 90 others), which can land after a Feb or Mar expiry. Affects CWH, CCS, LASR and every calendar-year Q4 name this month. Asking for a reading before any December-quarter doc goes to entry.

## GLOSSARY
- **C2 tail:** the cheapest names in the $39.73+ crosser band that a 200-row scanner cap cut off.
- **Crosser:** a stock that fell into the bottom quartile of its 52-week range on a down day.
- **R1-R7:** the Iron Rules (binder Tab 1): range, earnings before expiry, ratings consensus, bear floor, chain cap, reachability, liquidity.
- **R4 proxy:** lowest analyst Buy target vs the stock price, a free pre-chain check; the real test is vs call breakeven.
- **R5 line:** the most one contract may cost: 10% of spendable reserve at 3.5/5 ($0.647 tonight).
- **R6 cap:** 1.5x the median earnings-day move; the most the stock can be asked to move to breakeven.
- **10-Q / 10-K deadline:** the SEC's latest legal filing date for a quarterly / annual report, used as the worst-case date the earnings print can land.
- **OI:** open interest, contracts outstanding.
- **BE:** breakeven, strike plus premium.
