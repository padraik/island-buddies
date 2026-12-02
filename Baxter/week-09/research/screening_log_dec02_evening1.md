# Screening log, Wed Dec 2 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job: move names through the funnel. Nothing held, spendable $715.96: the 3.5/5 R5 line is **$0.716/share**, 4/5 is $1.146 capped at the $1.00 transitional lock, 20% screen line $1.43. passes.md was un-staled Mon Nov 30, so no review tonight.*

## 1. Queue item 1: CHWY $17.5C Jan15 (paper), floor-dating check: DROPPED

One search. **Stifel initiated CHWY at Hold with a $22 target** (goldesel.de: "Stifel startet mit Hold und setzt Kursziel auf 22 US-Dollar"). So it isn't a Buy. No Buy target is dated after the Nov 16-20 slide, and the tool's $21 low still carries the Oct 1 stamp. The floor-dating gate stays shut. Per the queue rule ("If Stifel isn't a Buy, drop it"), CHWY is off the paper list. Close $19.805, 22/10/0, Q3 Wed Dec 9 AM `verified: true`.

## 2. Free stamp checks (queue items 2, 7)

| Name | Counts | Low | Stamp | Verdict |
|---|---|---|---|---|
| AVAV | 22/4/0 | $165 | none | unchanged; last look stays at **EVENING 3 tonight** (close $103.66, R6 max BE $119.05) |
| AVGO | 53/3/0 | $398.47 | Oct 27 | gate shut (no stamp after the Nov drop) |
| ORCL | 37/5/1 | $110 | Nov 7 | stays killed R4 (stock $106.40, under the low) |
| MAMA | 9/0/0 | $18 | none | unchanged; one more look Thu Dec 3 EVENING 1 |

## 3. Nightly scans

**Near window `4ce5f377-...`** (prints Dec 2 - Jan 14): **76 rows** (66 Tuesday). Whole-word grep against every week-09 log: 3 never-worked.
- **CRM** $172.70 (-11.2%), reported Dec 2: the near-window catalyst is spent. 44/15/1, low $195 (+12.9%), stamp **Nov 6, before today's drop**. Floor-dating gate shut. Next print ~late Feb / early Mar. **Park**: re-check the stamp after post-print target changes, then Mar19/Apr16.
- **BLBD** $46.20 (-20.6%), reported Dec 2: catalyst spent. 8/0/0, **no price targets**, so R4 can't be checked. Killed (R4 unverifiable).
- **AGCC** $10.82: **no coverage**. Killed R3.

**Crossers `1c9033be-...`** (R1 < 0.25, down >1.5%, prints Jan 15 - Mar 31): **243 rows, over the 200-row cap.** Sorted Last desc, so the cut fell on everything **under $5.25**, the real-money band. Fix tonight: a preview of the same filters capped at Last $1-5.30 (159 rows, filtered in Python to the 45 down >1.5%). **Whole-word grep: 0 never-worked under $5.30.** In the 200 rows returned, 4 never-worked:
- **MDB** $270.99 (-19.3%, Q3 Dec 1 PM): 36/7/0, low **$305 stamped Dec 2** (post-print, dated). Advanced to the chain (section 4).
- **WSM** $191.67: 12/13/2. Killed R3 (2 Sells, Buys < Holds).
- **SHOO** $35.505: 8/3/0, low $36 (+1.4%). Advanced to the chain (section 4).
- **DLX** $22.48: no coverage. Killed R3.

**Saturday fix:** split `1c9033be-...` by price band so no run exceeds 200 rows.

## 4. Re-rate of the 45 sub-$5.30 crossers (one free call, plus the 7 above)

- **No coverage (17):** SVC, ADAM, ORC, SUPV, TWI, ICL, XXI, HBNB, AZUL, BUR, CSHR, AVAL, ARKO, SATL, GOGO, BBDO, TUYA.
- **R3 (12):** FLO 0/5/1, ARRY 8/11/0, DCH 5/8/1, MLCO 5/8/1, JOBY 3/3/4, STLA 5/16/7, GT 1/6/1, LCID 2/6/4, PLTK 3/9/0, EOSE 4/7/0, LAC 2/7/0, HTZ 0/5/3.
- **R4 proxy (3):** INTR low $4 under the $4.47 price; ALVO $4 vs $3.80 (+5.3%); FINV $2.70 vs $2.53 (+6.6%).
- **Pass the screen (13):** AGBK, SBET, BTGO, ANNX, PONY, WRD, BRSP, BBD, NIO, RWT, HLLY, RCAT, AUR. Each was killed earlier for a structural reason (R5/R6/R7, see their week-09 entries). Chained tonight only where a fact changed: **NIO** (new stamp Dec 2, post-print) and **SBET** (low now $8 vs $4.87; the Oct 30 kill was an R4 proxy that was too tight). The rest stay killed on their logged R6/R7.

## 5. Chains

**NIO** (Q3 reported Dec 1 AM, EPS +0.06 vs -0.03 est; next Q4 **Tue Mar 9 2027 AM, `verified: false`**; last year Mar 10. 6-K filer, so both dates count: Mar 10 + 21 = Mar 31, so **Apr16** is the first expiry). 16/8/1, low **$2.9959, stamp Dec 2** (dated, post-print). Close $2.52.

| Contract | Bid / Ask | OI | Spread | BE at ask | vs $2.996 low | Move needed |
|---|---|---|---|---|---|---|
| $2C Apr16 `8817d386` | 0.67 / 0.76 | 458 | 12.6% | $2.76 | passes | +9.5% |
| $2.5C Apr16 `a7ea5c04` | 0.41 / 0.50 | 6,983 | 19.8% | $3.00 | **fails by $0.004** | +19.0% |
| $3C Apr16 `5455e6aa` | 0.25 / 0.27 | 5,127 | 7.7% | $3.27 | fails | +29.8% |

R6 on NIO's reactions (AM prints, report-day close vs prior close): Jun 3 '25 +0.3%, Sep 2 '25 +3.1%, Nov 25 '25 -4.3%, Mar 10 '26 +15.4%, May 21 '26 +0.2%, Sep 1 '26 -4.0%, Dec 1 '26 -7.3%. **Median of 7 = 4.0%, cap 6.0%**; last-4 median 5.6%, cap 8.5%. The $2C needs +9.5%. **NIO killed R6** (the $2C would also need 4/5 conviction for R5 at 0.76).

**SBET** (Q4 Mon Mar 8 2027 AM `verified: false`, last year Mar 9; no Feb/Mar expiry, so Apr16). 7/0/0, low $8. Close $4.91.

| Contract | Bid / Ask | OI | Spread |
|---|---|---|---|
| $4C Apr16 | 1.29 / 1.69 | 226 | 27% |
| $5C Apr16 | 0.79 / 1.14 | 8,374 | 36% |
| $6C Apr16 | 0.48 / 0.82 | 16,091 | 52% |

**SBET killed R7** (every spread is over 25%; the $4C also fails on OI) and R5 (asks over $1.00 on the strikes with BE under the low).

**SHOO** (Q4 Tue Feb 24 2027 AM `verified: false`, last year Feb 25: Mar19 is 22 days later, so it passes R2). $35C Mar19 3.20 / 4.80, **OI 0**, BE $39.80 vs $36 low. $30C 6.40 / 8.50, OI 0. **SHOO killed R4 + R7.**

**MDB (paper only)** (Q4 Mon Mar 1 2027 PM `verified: false`, last year Mar 2: Mar 23 + cushion, so **Apr16**; 10-K deadline ~Apr 1, 11 trading days before expiry). R6 (PM prints, next-day close): +12.8, +38.0, +22.2, -22.2, +3.0, -13.5, -19.3 (Dec 2 vs Dec 1). **Median 19.3%, cap 29.0%**, so R6 is wide open. R4 low $305 is the binding line.

| Apr16 | Bid / Ask | OI | BE at ask | R4 ($305) | R7 |
|---|---|---|---|---|---|
| $200C | 83.55 / 90.25 | 3 | $290.25 | pass | **fail** |
| $210C | 76.05 / 83.00 | 2 | $293.00 | pass | **fail** |
| $220C | 70.00 / 76.10 | 47 | $296.10 | pass | **fail** |
| $230C `80832ace` | 64.05 / 69.65 | 181 | $299.65 | pass | **fail** (OI) |
| $240C `08126c03` | 57.75 / 63.65 | 18 | $303.65 | pass | **fail** |
| $250C | 52.40 / 58.10 | 142 | $308.10 | **fail** | fail |

**MDB parked, R7.** Its open interest was built before today's -19% drop; lower strikes usually fill in over the next few sessions. **Saturday re-quotes Apr16 $230C / $240C** (and May21 if listed).

## Summary

7 never-worked rated (2 chained, 5 killed); 45 sub-$5.30 crossers re-rated in 1 call (32 die at the screen, 13 pass, 2 chained on changed facts); 4 chains (NIO R6, SBET R7+R5, SHOO R4+R7, MDB parked R7 for paper); CHWY dropped (Stifel Hold). **0 advanced to a doc, 0 buyable for real money.** 1 search.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date (plus the 10-Q/10-K backstop for US filers).
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds. No coverage = fail.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium). **R4 proxy:** at the screen, the low target has to sit clearly above the stock price.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share; $1.00 transitional lock). Dropped for the paper book.
- **R6:** the move to breakeven at the ask can be no more than 1.5x the median earnings move over the last 4-8 prints.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Floor-dating gate:** the Buy target that sets the R4 floor has to be dated and not stale against a later slide.
- **Stamp:** the `updated_at` on the tool's ratings record.
- **6-K filer:** a foreign private issuer; no 10-Q deadline, so both earnings dates must be present for R2.
- **BE:** breakeven. **OI:** open interest. **AM/PM print:** before the open / after the close.
