# Screening log, Tue Dec 1 2026, EVENING 3 (10:00pm ET)

*Session 3 of 3. Job: refill the queue and leave PREMARKET a plan. Queue item 1 (AVAV floor-dating gate) is due Wed EVENING 3, not tonight. Queue item 2: re-run the near-window scan, then refill if under 10 live names. Nothing held. Spendable $715.96: the 3.5/5 R5 line is **$0.716/share**, transitional lock $1.00, 20% screen line $1.43.*

## 1. Near-window scan re-run

Saved scan `4ce5f377-cf29-491d-bbe3-128f9a674ed3` (market cap > $300M, prints Dec 2 - Jan 14, Last > $1, R1 < 0.25): **66 rows** (64 Monday, 67 at 6pm). Whole-word grep of all 66 tickers against every week-09 log: **0 never-worked.** Instead of stopping there, all 65 non-duplicate tickers (LEN.B dropped) were re-rated in one free ratings call to catch rating or target changes since their last kill.

## 2. Free ratings screen (65 names, 1 call)

| Result | Names |
|---|---|
| No coverage (27) | HOV, BRC, CALM, KEN, ASA, GBX, REX, VLGEA, PLAB, BBW, OXM, PHOE, DAKT, NBB, BMNR, NXP, SIFY, YB, ANGO, AVO, EAD, DBI, HIX, VZLA, VFS, UROY, OIO (funds and uncovered names) |
| R3 fail | ADBE 10/24/7, RH 7/13/2, LULU 3/27/7, LNN 2/4/0, DCI 2/8/0, LEN 3/9/11, THO 5/11/1, COO 6/13/1, JEF 2/3/1, NKE 12/23/10, GIS 3/15/4, KRUS 4/5/0, HUBG 2/6/0, PXED 3/5/0, CAG 1/12/5, INFY 21/24/7, ACI 4/14/4, DRVN 3/6/2, FCEL 7/3/2, CSIQ 2/6/3, SFIX 1/5/0, WOOF 2/8/3 |
| R4 proxy fail | AGX 4/3/0 low $274 < $305; CNM low $40 < $42.90; BIRK low $26.36 < $34.02 |
| Stale stamp | CMC (2021 stamp) |
| Pass R3 + R4 proxy, earlier chain kill stands | CIEN (R7, Nov 30), JBL (R6 + R7, Nov 30), FUL (Feb19 R7), APLD (Feb19 R5 + R6, Nov 30), PL (R5 + R7, Nov 30), MAMA (R7, queued), NNE (parked, Apr16 R7), UEC (R6 structural, median 5.42%), MOMO (R7, adjusted), AVAV (paper, floor-dating gate) |
| **Changed verdict, chained tonight** | **ORCL** 37/5/1, low $110, now **$107.71** (was $112 on Nov 30, R4 proxy). **CHWY** 22/10/0, low $21, now **$19.55** (was $20.18 Nov 30; "no Jan15 BE under $21" then). |

## 3. Chain stage

R2 from `get_earnings_results`:

| Name | Tool date | LY date | Jan15 passes R2? |
|---|---|---|---|
| ORCL | **Mon Dec 14 PM, `verified: true`** (scan field still says Dec 10) | Dec 10 2025 PM | Yes: Dec 14 + 21 = Jan 4 |
| CHWY | Wed Dec 9 AM, `verified: true` | Dec 10 2025 AM | Yes: Dec 10 + 21 = Dec 31 |

Tuesday closing quotes (20:59 UTC), Jan15 calls:

| Contract | Bid / ask | OI | Spread % mid | BE at ask | R4 (low) | Verdict |
|---|---|---|---|---|---|---|
| ORCL $80C `764afcea` | 30.85 / 31.25 | 407 | 1.3% | $111.25 | $110 | **R4** |
| ORCL $85C `d923b1f2` | 26.60 / 27.00 | 723 | 1.5% | $112.00 | $110 | **R4** |
| ORCL $90C `e7162b15` | 22.70 / 23.05 | 857 | 1.5% | $113.05 | $110 | **R4** |
| ORCL $95C `9a8a9eef` | 19.05 / 19.35 | 2,468 | 1.6% | $114.35 | $110 | **R4** |
| ORCL $100C `b7a90180` | 15.75 / 16.15 | 3,558 | 2.5% | $116.15 | $110 | **R4** |
| CHWY $12.5C `348fc2ff` | 6.90 / 8.30 | 56 | 18% | $20.80 | $21 | **R7** |
| CHWY $15C `cec4d3e6` | 4.30 / 5.35 | 106 | 22% | $20.35 | $21 | **R7** |
| **CHWY $17.5C `6588c403-3999-4895-b9b9-8aa725e93277`** | **2.70 / 2.88** | **1,067** | **6.5%** | **$20.38** | **$21** | **passes R4, R6, R7 (paper)** |
| CHWY $20C `c034546e` | 1.35 / 1.48 | 3,342 | 9.2% | $21.48 | $21 | **R4** |

- **ORCL: killed R4** on every liquid strike (BE $111.25 and up vs the $110 low; the extrinsic alone is ~$3.50 at the $80C). Deeper strikes ($55-75C) might get a BE under $110, but the $110 low is stamped Nov 7, before ORCL's slide from ~$128 (Nov 12) to $107.71, so the floor-dating gate is shut anyway. Not queued past a free stamp check.
- **CHWY $17.5C Jan15 (paper): advances.** R1 0.108. R3 22/10/0. R4: $20.38 BE vs $21 low, $0.62 cushion. R6: +4.25% to BE vs median print 10.91% (Oct 7 log: -10.98, -16.60, +1.52, +13.30, -2.06, -10.83), cap 16.36%. R7: OI 1,067, spread 6.5%. R5 fails for real money (2.88 vs $0.716), so paper only. No real-money CHWY strike can pass: anything cheap enough sits over the $21 low.
- **CHWY floor-dating:** tool stamp Oct 1. CHWY closed ~$18.2 the week of Sep 28 (weekly bars), so the $21 low was set on a stock **lower** than today; it ran to $22.56 (Nov 6), then slid to $19.50 (week of Nov 16). One search: **Stifel initiated Nov 17 2026, target $22** (aggregator snippet; the rating isn't stated), range $22-36, avg $28.31 "late November". If Stifel's $22 is a Buy, it's a dated floor over the $20.38 BE, dated in the slide's last week. Not confirmed tonight: rating unverified.

## 4. Refill step (b), not run

The low-IV slice / Tier B pull was not run tonight. The queue holds AVAV (gate Wed), CHWY (new, paper, gate), MAMA, AVGO, and the Saturday chain line of ~20 contracts; real-money supply is still zero. Saturday Dec 5 re-runs the nine band scans in full.

## Summary

66 rows, 0 never-worked; 65 re-rated in 1 call; 2 changed verdicts chained (ORCL killed R4; **CHWY $17.5C Jan15 advances to the paper doc stage behind a floor-dating check**). 0 buyable for real money. 1 search.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds. No coverage = fail.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium). **R4 proxy:** at the screen, the low target has to sit above the stock price at all.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share). Dropped for the paper book.
- **R6:** the move to breakeven at the ask can be no more than 1.5x the median earnings-day move over the last 4-8 prints.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Floor-dating gate:** the Buy target that sets the R4 floor has to be dated (named firm, known date) and not stale against a later slide in the stock.
- **Stamp:** the `updated_at` on the tool's ratings record.
- **BE (breakeven):** strike + premium paid. **OI:** open interest. **Extrinsic:** option price minus intrinsic value.
- **`verified: true`:** company-announced earnings date.
