# Screening log: Tue Dec 22, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue (item 4): the daily crosser scans on Tuesday's close, a free ratings re-pull on the day's biggest decliners, the gated names. Inputs: 6 saved scans re-run ~23:05 UTC, 2 ratings calls (12 + 28 symbols), 3 earnings pulls, 1 daily-bar pull (CGEM, ONDS, May 2025 - Nov 2026), 2 chain lists, 1 instrument list, 3 option quotes, 1 quote call. 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 104 | 0 |
| Crossers B $7-18.04 | `997e8716` | 83 | 0 |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 71 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 96 | 0 |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 38 | 0 |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **249 (capped)**, 200 shown down to $32.10 | 0 |

Crossers went 196 (Mon) -> **354** across A-C2: a broad down day. Semis and semi equipment again (CDNS -13.4%, AXTI -14.4%, NVMI -8.5%, TSEM -8.3%, ACLS -8.1%, TER -7.7%, VECO -7.7%, ONTO -7.3%, CAMT -9.5%, AOSL -10.3%, PDFS -9.3%), quantum and space (RGTI -10.9%, IONQ -8.9%, LUNR -8.9%, ASTS -7.6%, RKLB -7.1%), biotech single-name drops (CGEM -17.5%, DRUG -14.0%, LEGN -13.0%, DNA -11.9%).

Band C split not run: the 200 rows shown reach $32.10, and the $25-32.10 tail was fully worked through Monday's $32.69 split (54 rows, nothing new). Diff: whole-word grep of all 555 unique tickers against every Baxter .md file plus research_queue.md and the journal, with a structured-mention re-check on 57 short or word-like tickers (C, MS, ON, AI, OPEN, RUN, FUN, POST, ROAD, STEP, ...). **0 never-worked names.** The Jan 15 - Mar 31 bottom quartile stays fully worked.

## 2. R3 / R4 proxy (free): 28 decliners re-rated

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| MRAM, BALY, DNA, AGNT, AOSL, AMSF, BBAI, DJT, OIO | | no coverage | | R3 (unchanged) |
| SDHC | | 0/5/1 | $8 | R3 |
| FMC | $3.36 | 2/13/2 | $4 (stamp May 12) | R3 |
| ACLS | $96.61 | 2/4/1 | $105 | R3 |
| CAMT | $81.02 | 8/4/2 | $100 | R3 (2 Sells) |
| RGTI | $11.39 | 9/5/1 | $7.12 | R4 proxy |
| NRGV | $3.14 | 4/1/1 | $2.50 | R4 proxy |
| CDNS | $277.59 (-13.9% vs $322.41) | 24/3/0 | $300, stamp Dec 5 | proxy now passes (was killed R4 proxy at ~$300), but the floor is pre-drop (Tab 6) and any CDNS call is far over the R5 line. Real money dead (R5). Paper only, see 5. |
| AXTI | $34.82 | 6/1/0 | $43 | earlier staging verdict stands (R5 line on a $35 stock) |
| DRUG | $32.26 | 9/0/0 | $37 | R6 structural on file, stands |
| LEGN | $17.00 | 11/6/0 | $20 | R7 on file, stands |
| PDFS | $34.37 | 7/1/0 | $39 | R6 structural on file, stands |
| WYFI | $8.99 | 11/2/0 | $12 | R7 on file, stands |
| IONQ | $33.00 | 15/2/1 | $37.90 | R6 on file (cap 9.69%), stands |
| LUNR | $10.20 | 12/1/1 | $11 | R6 structural on file, stands |
| NVMI | $287.14 | 7/3/0 | $320 | R6 structural on file, stands |
| AVBP | $10.58 | 10/0/0 | $22 | R6 structural on file, stands |
| TSEM | $134.32 | 8/2/0 | $190 | R6 structural on file, stands |
| **CGEM** | $7.465 (-15.7%) | 11/0/0 | $18 (2.4x) | to R2 (target almost certainly pre-drop) |
| **ONDS** | $4.705 (-8.6%) | 11/0/0 | $13 (2.8x) | to R2 (last verdict PARK R6 on the Dec18 $8C) |

Gated / parked re-pulls (same calls): TAL 17/3/0 low $11.50; COGT 10/2/0 low $30; HL 6/6/0 low $14; BAC 21/8/0 low $54; QFIN 4/3/1 low $3.21; USAS 10/0/0 low $4.15; DEC 10/1/0 low $14; PAYP 11/2/0 low $17; ESTA 10/0/0 low $90; SOUN 6/2/0 low $5. Paper: GOOGL 63/10/0 low $300; NOW 46/3/1 low $70. **Nothing changed. No gate opens.**

## 3. R2

| Ticker | Next print (tool) | LY | First expiry passing R2 | Verdict |
|---|---|---|---|---|
| CGEM | Tue Mar 9 2027 AM est. | Mar 10 | Apr16 (Mar 10 + 21 = Mar 31; 10-K due ~Mar 16) | to R6 |
| ONDS | Mon Mar 22 2027 AM est. | Mar 23 | Apr16 (Mar 23 + 21 = Apr 13; 10-K due ~Mar 1) | to R6 |

## 4. R6 on daily bars (AM prints: prior close to print-day close)

| Ticker | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|
| CGEM | +0.91, -10.79, +0.55, -2.61, -1.80, +1.93, -4.26 | 1.93 | 2.90 | **KILLED** R6 structural (BE line $7.68 on $7.465; no call with premium fits). Today's -15.7% is a non-earnings event. |
| ONDS | -2.19, +25.07, +19.06, +8.35, +26.52, -8.80, -7.16 | 8.80 | 13.20 | to the chain (BE line **$5.33** on the $4.705 close) |

## 5. Chained (1)

R5 line for real money: 10% x $646.97 reserve / 100 = **$0.647** (3.5/5 tier).

### ONDS (Ondas): Apr16. PARK, R6 + R5.
Stock $4.705 regular close ($4.72 / $4.75 after hours).

| Contract | ID | Bid / Ask | OI | BE at ask | Needs | Verdict |
|---|---|---|---|---|---|---|
| Apr16 $4C | `41f06f57-698c-4bca-a30d-a1ff412c1428` | 1.02 / 1.34 | 5,381 | $5.34 | +13.5% vs 13.2% cap | R6 (by 0.3 pt) + R5 (1.34 vs 0.647); R7 spread 27% of mid also fails |
| Apr16 $5C | `8a7a900e-7d59-40b3-98b8-c4c21048e15b` | 0.86 / 0.90 | 4,273 | $5.90 | +25.4% | R6 + R5 |
| Apr16 $6C | `c1305cb4-9e71-4593-9f10-cc21239f18f9` | 0.51 / 0.65 | 8,741 | $6.65 | +41.3% | R6 + R5 (0.65 > 0.647); spread 24% of mid |

Closest real-money look this week, and still not close: the only strike inside the R6 line on a good day is the $4C, which costs twice the R5 line. ONDS goes on the watch line: a lower stock doesn't help (BE line moves with it); what would help is a $4C ask near $0.65, which the IV (77%) won't give before March.

**CDNS (paper note):** -13.9% on the day to $277.59 against a $300 Dec 5 low. Q4 date not pulled tonight. Possible paper-book candidate for EVENING 2: one search on the cause, then Tab 6 (is the $300 pre-drop?) before any paper entry.

## 6. Tally

28 decliners re-rated (no verdict changed except CGEM and ONDS moving to R2), 2 to R6, 1 chained, **0 advanced**, 0 searches, plus 12 gated re-pulls. Killed: CGEM (R6 structural). Parked: ONDS Apr16 (R6 + R5). Real-money pipeline: still nothing past the chain stage.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: 21-day cushion after the later of the tool date and last year's date, and the SEC filing deadline at least 5 trading days before expiry.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain. A target older than 60 days, or published before the drop, isn't a floor (Tab 6).
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6 (reachability):** breakeven at the ask can't need more than 1.5x the stock's median print-day move.
- **R7 (liquidity floor):** OI >= 250 and spread <= 25% of mid on the exact contract.
- **BE:** breakeven, strike + premium paid.
- **OI:** open interest, contracts outstanding.
- **Tab 6:** the binder's stale-target rule.
