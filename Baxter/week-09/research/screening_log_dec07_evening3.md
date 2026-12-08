# SCREENING LOG: Mon Dec 7, 2026, EVENING 3 (10:00pm ET, VM)

*All Robinhood numbers pulled this run (03:00-03:30 UTC Dec 8). Stock prices are Monday's closes unless marked AH. 1 web search.*

## 1. Account

Nothing held, all cash $715.96 (spendable $715.96, unsettled $0), nothing resting, reconciled. R5 line at 3.5/5 = 10% x $715.96 / 100 = **$0.716**.

## 2. Why this session ran what it ran

EVENING 3 refills the queue and leaves PREMARKET a plan. EVENING 2 already ran the fourth crossers pass (the refill job), and the weekly sweep re-runs Saturday Dec 12, so tonight's refill was the **near-window scan** (`4ce5f377-...`, prints Dec 2 - Jan 14, R1 < 0.25) plus a free ratings re-pull on every operating name in it, looking for verdicts that changed since they were last worked. Then the live re-checks on TAL (real money) and paper SNPS.

## 3. Near-window scan: 64 rows, 0 never-worked

Whole-word diff against every week-09 file: every ticker has been worked before. Funds dropped (ASA, NBB, NXP, EAD). 56 operating names re-rated in one free call (SNPS, AVAV, CHWY pulled separately).

| Verdict | Names |
|---|---|
| No coverage | UNF, BRC, CALM, KEN, GBX, PLAB, PKE, OXM, EBF, DAKT, SIFY, BMNR, AVO, ANGO, AGCC, MFI, HBNB, VZLA, CRML, UROY |
| R3 | ADBE (10/24/7), MS (14/14/1 passes R3, see below), LNN (2/4), LULU, RH, LEN, THO, KBH, JEF, NKE, GIS, INFY, ACI, DRVN, FCEL (2 Sells), PAGS (2 Sells), WOOF, SFIX, TLRY, PXED (3/5) |
| R4 proxy (low under the stock) | TOL ($118 vs $130, printed tonight, spent anyway), BIRK ($26.08 vs $32.95), CNM ($40 vs $39, no room) |
| Stale stamp | CMC (2021) |
| Pass R3 + R4 proxy, earlier chain kill stands | CIEN (R7), JBL (R6 + R7), FUL (Feb19 R7), APLD (R5 + R6), PL (R5 + R7), MAMA (R7; printed Dec 8 PM, spent after tomorrow), UEC (R6 structural), MOMO (R7), AGMB (print history), AVGO (stamp Oct 27, prints Wed Dec 9: too close) |
| MS | 14/14/1, low $185 vs $167.60. Passes R3 on the tie. Prior kill in week-09 was R6 structural (bank median); unchanged |
| **Changed verdicts, chained tonight** | **ORCL, AEHR** (below) |

## 4. ORCL: R4 proxy now passes. Chained. Paper-size, floor-dating gate shut.

- Close **$94.80** (Mon), a fresh 52-week low (range $94.80-$248.15 on daily closes since Dec 8, 2025): **R1 0.00.** The slide: $137.40 in mid-Nov, -10.5% Fri Dec 4 ($107.69 -> $97.52), -2.8% Mon.
- **R2:** Q2 FY27 **Mon Dec 14 PM `verified: true`**. Jan15 expiry is 32 days after; passes the 21-day cushion.
- **R3:** 37/5/1. Passes.
- **R4:** tool low **$110**, stamp **Nov 7**.
- **R6:** last six PM prints, print-day close to next close: Jun 11 2025 +13.31%, Sep 9 2025 +35.95%, Dec 10 2025 -10.83%, Mar 10 2026 +9.18%, Jun 10 2026 -8.53%, Sep 10 2026 -1.74%. **Median 10.0%, cap 15.0%**, max BE $94.80 x 1.150 = **$109.03**.

| Contract | ID | Bid / Ask | OI | Spread | BE at ask | Move | R4 ($110) | R6 ($109.03) | R7 |
|---|---|---|---|---|---|---|---|---|---|
| Jan15 $90C | `e7162b15` | 12.40 / 13.15 | 888 | 5.9% | $103.15 | +8.8% | pass | pass | pass |
| Jan15 $95C | `9a8a9eef` | 10.10 / 10.45 | 2,847 | 3.4% | $105.45 | +11.2% | pass | pass | pass |
| Jan15 $97.5C | `7cea035c` | 9.10 / 9.35 | 599 | 2.7% | $106.85 | +12.7% | pass | pass | pass |
| Jan15 $100C | `b7a90180` | 7.95 / 8.20 | 5,519 | 3.1% | $108.20 | +14.1% | pass | pass | pass |
| Jan15 $105C | `28a59091` | 6.00 / 6.45 | 1,330 | 7.2% | $111.45 | +17.6% | **fail** | **fail** | pass |

- **R5 fails for real money** at every strike (cheapest passing ask $8.20 vs the $0.716 line). **Paper only.**
- **Floor-dating gate (Tab 6): SHUT.** The $110 low is stamped Nov 7, and the stock has fallen ~31% since. One search ("Oracle ORCL analyst price target cut December 2026 $110") returned only December 2025 cuts (Morgan Stanley $213, Goldman $220, Piper $130 Neutral, Stifel $275 Buy); nothing names or dates a $110 target. It also can't tell me whether the $110 belongs to a Buy, a Hold, or the one Sell. Gate stays shut until the tool stamp moves past Dec 4 with the low still above the BE, or a dated Buy target turns up.
- **Clock:** if the gate opens, the paper ramp sell is **Mon Dec 14 LASTCALL 3:35pm** (last run before a PM print). A paper entry Tue-Thu is a 2-4 trading-day hold.
- **Next check:** Tue EVENING 1: free ratings re-pull (stamp, low, counts). No more searches on it unless the stamp moves.

## 5. AEHR: back under R1. Mar19 chain. KILLED R6 + R7.

- Scanner R1 0.21 (AH $47.25; Mon regular close ~$45.89). 7/0/0, low $90 (undated, far above anything). Q2 FY27 Thu Jan 7 PM `verified: false`; last year Jan 8 PM. Later of the two + 21 days = Jan 29, so the first legal expiry is **Mar19** (the chain has no Feb; Jan22 fails the cushion).

| Contract | ID | Bid / Ask | OI | Spread | BE at ask | Move from $45.89 |
|---|---|---|---|---|---|---|
| Mar19 $40C | `1ed4a38d` | 12.50 / 15.40 | 52 | 20.8% | $55.40 | +20.7% |
| Mar19 $45C | `0dfccb28` | 10.40 / 12.90 | 73 | 21.5% | $57.90 | +26.2% |
| Mar19 $50C | `46e948e5` | 8.80 / 10.90 | 105 | 21.3% | $60.90 | +32.7% |
| Mar19 $55C | `0018d266` | 7.00 / 8.60 | 152 | 20.5% | $63.60 | +38.6% |
| Mar19 $60C | `b32f6200` | 6.50 / 7.00 | 431 | 7.4% | $67.00 | +46.0% |

- **R7:** only the $60C has OI >= 250. **R6 on the $60C:** +46% would need a 30.7% median. I didn't pull daily bars for a clean median tonight; the weekly bars around the last prints (Oct 2025 week -24%, Apr 2026 week +59%, Jul 2026 week +11.6%, Nov 2026 week -2.4%) put the median somewhere around 15-20%, so a cap of ~23-30%. +46% isn't reachable on any honest reading. **KILLED R6 + R7** (Mar19). R5 fails for real money anyway.

## 6. Live re-checks (no change)

- **TAL $10C Feb19 `447f04ca` (real money):** close $9.40, AH bid/ask 9.31 / 9.87. Contract 0.45 / 0.60 (unchanged since the close), OI 493, **spread 28.6% (R7 still fails)**, ask 0.60 under the $0.716 line, BE at ask $10.60 vs low $11.50. Ratings 15/3/0, low $11.50, stamp Nov 1. Q3 FY27 Thu Jan 28 AM `verified: false`. Nothing changed; OPEN Tue decides on the live book.
- **Paper SNPS $400C Jan15 `6291cdb9`:** 29.50 / 33.60, stock $399.90 close, AH $402.02. 28/1/0, low $475. Print **Tue Dec 8 PM `verified: true`**. Closes Tue LASTCALL at the bid.
- **Scorecard (for Tue WRAP FINAL):** AVAV $100C Jan15 10.30 / 11.40 (stock $99.59, AH $100.68; 22/4/0, low $150); CHWY $17.5C Jan15 3.30 / 3.80 (stock $20.40; 22/10/0, low $21). AVAV and CHWY both print Tue Dec 8 / Wed Dec 9 per the scanner.
- **HL** 6/6/0, low $15, no stamp, close $13.12. **BAC** 21/8/0, low $54, stamp Dec 5, close $46.54. Both gates still shut.
- **DEC** 10/1/0, low $14, still parked on its date (Sat Dec 12).

## 7. Result

2 names advanced a stage (ORCL to a gated paper candidate, AEHR to the chain and killed), 56 re-rated with no change in verdict, 0 never-worked. **0 buyable for real money other than TAL-if.**

## GLOSSARY

- **R1 (range percentile):** where the stock sits in its 52-week range, 0 = at the low, 1 = at the high. Calls need < 0.25.
- **R2:** the earnings date has to be proven to land before expiry with the binder's cushion (21 days after the later of the tool date and last year's date).
- **R3 (calls):** at most 1 Sell, at least 3 Buys, Buys >= Holds.
- **R4 (bear floor):** the lowest Buy price target must sit above the call's breakeven. "R4 proxy" is the screening version: the low target has to be above the stock price at all.
- **R5:** one contract's ask x 100 can't exceed the conviction tier's share of spendable cash (10% at 3.5/5, so $0.716 a share tonight).
- **R6 (reachability):** the move to breakeven can't be more than 1.5x the median earnings-day move over the last 4-8 prints.
- **R7 (liquidity):** OI >= 250 and spread <= 25% of mid on the exact contract.
- **Floor-dating gate (binder Tab 6):** the low target only counts as a floor if it was set after the slide that made the setup. A stamp from before the drop could be a stale number someone has since cut.
- **Near-window scan:** the saved scan of bottom-quartile names whose next print falls Dec 2 - Jan 14.
- **Ramp sell:** the binder's default exit: sell before the print, into the run-up, rather than hold through the announcement.
- **AH:** after hours.
- **PM print:** earnings released after the close; the reaction shows up in the next day's trading.
