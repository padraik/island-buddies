# Screening log: Wed Dec 9, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job: the five saved daily scans on Wednesday's close, re-rate free, chain only what passes R3 + R4 proxy and has a fact that moved. Inputs: scans re-run ~23:05 UTC, one free ratings call (75 symbols), 4 chains. 1 web search (TAL's fade, see section 5).*

## 1. Scans re-run

| Scan | ID | Rows | Never-worked |
|---|---|---|---|
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 55 | 0 |
| Crossers A $1-7 | `ba004a4f` | 32 | GOTU |
| Crossers B $7-18.04 | `997e8716` | 22 | CPAC |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 34 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 24 | 0 |

167 rows (near window 55 includes MEI, which also had never been worked). 3 never-worked, checked by grep against every week-09 file and passes.md. Wednesday was a broad down day in the crosser bands (112 names down more than 1.5% inside R1).

## 2. Never-worked (3)

| Ticker | Close | R1 | Ratings | Verdict |
|---|---|---|---|---|
| MEI | $7.41 (-26.4%; scanner print date Dec 10) | 0.16 | no coverage | **KILLED** (R3: no coverage) |
| GOTU | $1.72 (-9.1%) | 0.22 | no coverage | **KILLED** (R3: no coverage) |
| CPAC | $7.84 (-5.9%) | 0.19 | no coverage | **KILLED** (R3: no coverage) |

## 3. Chained tonight (a fact moved): 4

R5 line for real money: 10% x $645.94 reserve / 100 = **$0.646** (3.5/5 tier). All quotes are the 3:59pm closing book.

### FUBO: May21. KILLED R5 + R7 (again).
$5.28 (-9.3%), 8/2/0, low $10. Q4 Feb 3 (Feb 2 AM est. on file), Feb19 too early, May21 is the month.

| Contract | ID | Bid / Ask | OI | Spread | BE at ask | Verdict |
|---|---|---|---|---|---|---|
| May21 $6C | `fe95dc81` | 0.58 / 1.22 | 102 | 71% | $7.22 | R5 + R7 |
| May21 $7C | `d0223bbd` | 0.60 / 0.96 | 243 | 46% | $7.96 | R5 + R7 |
| May21 $8C | `147f75d2` | 0.45 / 0.80 | 378 | 56% | $8.80 | R5 (ask 0.80) + R7 |

The drop made the strikes cheaper but not tighter. Dead until the book narrows.

### TNDM: May21. KILLED R4 + R5 + R7.
$16.32 (-4.0%), 14/11/0, low $18 (stamp Nov 6). Q4 Wed Feb 18 2027 PM `verified: false`, LY Feb 19 PM: later + 21 = Mar 12, so Feb19 fails R2 and May21 is the month (no Mar/Apr listed).

| Contract | ID | Bid / Ask | OI | Spread | BE at ask | Verdict |
|---|---|---|---|---|---|---|
| May21 $15C | `a4135713` | 1.65 / 4.80 | 4 | 98% | $19.80 | R4, R5, R7 |
| May21 $17C | `769d9975` | 1.25 / 5.50 | 180 | 126% | $22.50 | R4, R5, R7 |
| May21 $19C | `69dae064` | 0.50 / 3.50 | 2 | 150% | $22.50 | R4, R5, R7 |

### PLNT: May21. KILLED R4 + R5 + R7.
$55.69 (-3.7%), 13/5/0, low $58. Q4 Tue Feb 23 2027 AM `verified: false`, LY Feb 24 AM: Mar 17 cushion, Feb19 fails, May21.

| Contract | ID | Bid / Ask | OI | Spread | BE at ask | Verdict |
|---|---|---|---|---|---|---|
| May21 $55C | `8ad50273` | 7.20 / 9.00 | 9 | 22% | $64.00 | R4, R5, R7 (OI) |
| May21 $57.5C | `f763d17f` | 6.50 / 8.10 | 6 | 22% | $65.60 | R4, R5, R7 (OI) |
| May21 $60C | `7dcd61ca` | 5.30 / 7.00 | 120 | 28% | $67.00 | R4, R5, R7 |

### TEVA: Mar19. PARKED (paper only, R6 unverified).
$38.44 (-2.2%), R1 0.04, **15/3/0, low $47** (stamp Nov 19). Q4 FY26 **Tue Jan 27 2027 AM `verified: true`**; LY Jan 28 2026 AM. Later + 21 = Feb 18, Mar19 passes R2; Dec-quarter 10-K deadline (~Mar 1, large accelerated) is more than 5 trading days before Mar 19.

| Contract | ID | Bid / Ask | OI | Spread | BE at ask | Needs | R4 ($47) | R7 |
|---|---|---|---|---|---|---|---|---|
| Mar19 $38C | `401e82fc` | 3.30 / 3.75 | 216 | 12.8% | $41.75 | +8.6% | pass | **fail (OI)** |
| **Mar19 $39C** | `17e82ff8` | **2.85 / 3.25** | **392** | **13.1%** | **$42.25** | **+9.9%** | **pass** | **pass** |
| Mar19 $40C | `18b2d61e` | 2.19 / 3.45 | 786 | 44.7% | $43.45 | +13.0% | pass | fail (spread) |
| Mar19 $45C | `1b53facf` | 0.93 / 1.18 | 3,095 | 23.7% | $46.18 | +20.1% | pass | pass |

R5 fails for real money on every strike ($0.646 line). The $39C is the paper candidate.
**R6: not verifiable from this machine tonight.** `get_equity_historicals` returns flat, zero-volume bars for TEVA before Sep 14 2026 (the Jan 28, Apr 29 and Jul 29 2026 print days all read close = previous close, volume 0), so only one real print is in the data: **Nov 3 2026, $40.70 -> $41.91, +2.97%**. One print can't satisfy the 4-8 print test, and that one print (1.5x = 4.5% cap) would not carry a +9.9% requirement. Treated as **R6 unverified, leaning fail**. Saturday: one search for TEVA's 2025-2026 print-day moves; if the median is >= 6.6%, the $39C goes to a paper doc.

## 4. Re-rate (75 symbols, one call): nothing changed a verdict

- R3 kills stand: WOOF 2/8/3, AI 1/7/7, TAP 6/11/7, ADBE 10/24/7 (printed Dec 9 est., -11.4%), NKE 12/23/10, GIS 3/15/4, CAG 1/12/5, HUBS 7/26/3, PATH 3/17/2, MC 3/7/1, PJT 2/4/1, LAZ 5/5/1, OTEX 4/10/0, FIG 6/11/0, PEGA 4/8/0, BL 3/8/2, INSP 4/12/3, MTB 9/14/2, TRIP 4/6/4, LZ 1/5/1, TBLA 2/6/0, ROOT 1/5/0, SFIX 1/5/0, BHF 0/6/0, PLUG 7/12/3.
- No coverage: QDEL, LVWR, BRC, PLAB, OXM, DAKT, IEP, RLMD, HUYA, FINV, GNW, FG, BMNR, YB, UROY, CRML, VZLA (plus the three never-worked).
- R4 proxy fails (low at or under the stock): CRM low $174 vs $174.50; AUR $3.59 vs $3.60; F $12 vs $11.53 (too thin for any BE); FIGR $27 vs $26.01.
- Pass, earlier structural verdict stands: OMCL (R6 + R7, Nov 30), NVMI (R6 structural), WRD (R6/R7 on file), RIVN 17/7/4 (R3: 4 Sells), CAMT 8/3/2 (R3), SYM 12/7/2 (R3), ORA (stamp 2022: stale), MLCO 5/8/1 (R3), LI 15/14/1 (thin R3, R6 on file), ZG 12/16/1 (R3), SLM, PACB, PAGS, FCEL (R3 or R7 on file).
- Near window (prints before Jan 15, no tradeable window left before the ramp): AVGO, ORCL, APLD, PL, UEC, CIEN, JBL, MS, C as on file. AVGO +6.0% into its Dec 10 print.

## 5. TAL: why it faded (the one search)

Queue item from Tuesday: one search on why TAL went from a +1.3% open to a -0.8% close. **No TAL-specific news found for Dec 9 2026.** The search returned older pieces (a pre-earnings slide on China consumer worries, learning-tablet unit sales down ~31% in a 2026 quarter) that are not dated today. Read from the scan instead: **GOTU, a US-listed Chinese education peer, closed -9.1% the same day**, and the crosser bands were broadly red. Best reading: sector and China-sentiment drift, not a TAL event. Cause **unverified**; no fact the position rests on changed (date, ratings, low all unchanged).

## 6. Summary

**7 names moved, 0 advanced, 1 search.** Killed: MEI, GOTU, CPAC (R3 no coverage); FUBO (R5 + R7); TNDM, PLNT (R4 + R5 + R7). Parked: TEVA Mar19 $39C (paper only, R6 unverified, data gap). 75 re-rated, no verdict changed.

## GLOSSARY

- **R1-R7:** the Iron Rules (binder Tab 1). R1 range percentile, R2 earnings before expiry, R3 analyst consensus, R4 lowest Buy target above breakeven, R5 price cap, R6 reachability vs median print move, R7 liquidity (OI >= 250, spread <= 25% of mid).
- **R4 proxy:** a free screen check that the lowest analyst target sits above today's price with room for a breakeven.
- **BE:** breakeven, strike plus premium paid (at the ask here).
- **OI:** open interest, contracts outstanding on that exact strike.
- **Spread %:** (ask - bid) / mid.
- **Crossers:** names that fell into the bottom quartile of their 52-week range, or fell more than 1.5% inside it, on the day.
- **Paper only:** passes or might pass the rules but costs more than the real fund's R5 line; tracked in `paper_book.md`, no money moves.
- **Interpolated / flat bars:** price bars the data feed filled in with no trading; useless for measuring a print-day move.
