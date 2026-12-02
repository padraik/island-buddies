# Screening log, Tue Dec 1 2026, EVENING 2 (8:00pm ET)

*Session 2 of 3. Job: write research docs for every name past the chain stage. None is (AVAV $100C Jan15 is paper and still at its floor-dating gate, last look Wed EVENING 3). So the session started EVENING 3's refill, queue item 2: re-rate the crossers scan rows whose earlier week-09 verdict may no longer hold. Nothing held. Spendable $715.96: the 3.5/5 R5 line is **$0.716/share**, the transitional lock is $1.00, the 20% screen line is $1.43.*

## 1. Crossers scan re-run

Saved scan `1c9033be-96e0-4109-8043-8db133e94eb8` (R1 < 0.25, down more than 1.5% on the day, prints Jan 15 - Mar 31, all-day price): **46 rows** tonight (167 at 6pm; the all-day % change filter shrank as after-hours prices settled). Every one of the 46 was diffed against the week-09 logs (whole-word grep, last log that names it). **0 never-worked.** None had a plain R1 kill as its last verdict; most are standing R3 / no-coverage / R4-proxy / chain kills, and several were STAGED for spring chains in the Nov 17-18 sessions. Instead of re-checking only the R1 kills, all 46 were re-rated in one free ratings call.

## 2. Free ratings screen (46 names, 1 call)

| Result | Names |
|---|---|
| No coverage (13) | VICR, VPG, WOLF, ADEA, MFI, CIM, IVR, RYAM, SGML, BUR, RLMD, GSM, TUYA |
| R3 fail (11) | ARE 2/10/5, RF 7/15/3, VOYG 7/0/2, BLSH 7/8/0, CC 5/8/0, PRTA 4/1/1 (and low $8 < $8.46), UPWK 3/6/0, EVCM 2/4/2, GTM 3/13/6, PLTK 3/9/0, LAC 2/7/0 |
| R4 proxy fail, low target at or under the stock (8) | SNDK $85 < $91.69, PRIM $64 < $64.47, ALK $33 < $37.29 (stamp 2019), RARE $16 < $17.63, EQPT $17 < $17.22, GDS $13.19 < $13.30, VNET $1.90 < $2.09, INDI $1.55 < $1.80 |
| Pass R3 + R4 proxy (14) | FN 10/2/0 $364 vs $356; ACMR 8/1/0 $60 vs $46.36; AAOI 6/2/0 $45 vs $42.68; UCTT 6/1/0 $65 vs $39.53; AXTI 6/1/0 $43 vs $39.38; LGN 16/1/0 $50 vs $37; AROC 8/0/0 $40 vs $28.04; SHAZ 8/0/0 $45 vs $25.60; GTX 6/0/0 $30 vs $20.91; AUPH 4/2/0 $16 vs $14.30; WULF 27/1/0 $14 vs $12.55; CGEM 10/0/0 $23 vs $11.25; LUNR 13/0/1 $13 vs $11.22; ALMS 9/1/0 $9 vs $4.55 |

(RARE passes R3 at 11/11/0 and fails the proxy.)

## 3. Chain stage, the six cheap enough to matter for real money

R2 from `get_earnings_results` (all next dates `verified: false`):

| Name | Tool date | LY date | Earliest expiry passing R2 | Expiry chained |
|---|---|---|---|---|
| WULF | Thu Feb 25 PM | Feb 26 PM | Mar 19 (exactly 21 days; large accelerated, 10-K due Mar 1) | Mar19 |
| GTX | Thu Feb 18 AM | Feb 19 AM | Mar 12 | Mar19 |
| AUPH | Thu Feb 25 AM | Feb 26 AM | Mar 19 (no Mar19 listed) | Apr16 |
| CGEM | Tue Mar 9 AM | Mar 10 AM | Mar 31 | Apr16 |
| ALMS | Thu Mar 18 PM | Mar 19 PM | Apr 9 | Apr16 |
| LUNR | Thu Mar 18 AM | Mar 19 AM | Apr 9 (no Apr16/May21 listed) | not chained: Jun17 only, Nov R6 kill structural |

Tuesday closing quotes (20:59 UTC):

| Contract | Bid / ask | OI | Spread % mid | BE at ask | Verdict |
|---|---|---|---|---|---|
| WULF $13C Mar19 `1b9657e4` | 2.39 / 2.72 | 21,996 | 13% | $15.72 (+25.3%) | **R5** (and R6) |
| WULF $14C Mar19 `9b4d66e6` | 1.93 / 2.34 | 3,733 | 19% | $16.34 (+30.2%) | **R5 + R6** |
| WULF $15C Mar19 `d2130e11` | 1.75 / 1.87 | 99,958 | 6.6% | $16.87 (+34.4%) | **R5 + R6** |
| GTX $21C Mar19 `98a3002b` | 1.40 / 4.30 | 0 | 102% | $25.30 | **R7** + R5 |
| GTX $22C Mar19 `f0609372` | 0.90 / 3.90 | 0 | 125% | $25.90 | **R7** + R5 |
| GTX $23C Mar19 `ba477bb9` | 0.55 / 3.20 | 0 | 141% | $26.20 | **R7** + R5 |
| AUPH $15C Apr16 `72d01a8d` | 0.70 / 1.75 | 51 | 86% | $16.75 | **R7** + R5 |
| AUPH $16C Apr16 `0bdb5943` | 0.00 / 4.90 | 384 | no bid | n/a | **R7** |
| CGEM $12C Apr16 `1bdd1c9b` | 1.75 / 4.60 | 23 | 90% | $16.60 | **R7** + R5 |
| CGEM $13C Apr16 `7340cc64` | 0.40 / 4.90 | 0 | 170% | $17.90 | **R7** + R5 |
| ALMS $5C Apr16 `be3725ea` | 0.55 / 4.30 | 142 | 155% | $9.30 | **R7** + R5 |
| ALMS $6C Apr16 `dc3686df` | 0.05 / 1.30 | 25 | 185% | $7.30 | **R7** + R5 |

**WULF** is the only one with a real chain, and it's the wrong shape: the cheapest strike that fits the $0.716 line would sit around $20+, a +60% move, against a median print move near 10% (Nov 4 log: 10.18% R6 cap). R6 kills it on paper too: the liquid $15C needs +34.4%. **GTX, AUPH, CGEM, ALMS** have nothing tradeable in the spring months: OI 0-142 on the near strikes and spreads of 86-185%.

## 4. Paper-sized passers, not chained tonight (EVENING 3 / Saturday)

FN ($356, Mar19; Dec18 died R6 + R7), ACMR ($46.36, May21 staged; Dec18 died R7), AAOI ($42.68, low $45 margin only 5%), UCTT ($39.53, Mar19-if-LA else Jun17; Nov20 died R6 at +14.1% vs 9.87%), AXTI ($39.38, Mar19-if-LA else Apr16), LGN ($37, May21; died R7 OI 13), AROC ($28.04, May21 staged), SHAZ ($25.60, R7 structural). None can be real money at these prices. Queued for the Saturday re-quote line, AXTI and UCTT first (closest to a listed spring month).

## Summary

46 names re-rated (1 call). 32 die at the free screen (13 no coverage, 11 R3, 8 R4 proxy). 14 pass. 5 chained, all killed (WULF R5 + R6; GTX, AUPH, CGEM, ALMS R7). LUNR stays structurally dead (R6, Jun17 only). 8 paper-sized passers go to Saturday. **0 advanced, 0 buyable.** 0 searches.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date, and the 10-Q/10-K deadline at least 5 trading days before expiry.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds. No coverage = fail.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium). **R4 proxy:** at the screen, the low target has to sit above the stock price at all.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share). Dropped for the paper book.
- **R6:** the move to breakeven at the ask can be no more than 1.5x the median earnings-day move over the last 4-8 prints.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Staged:** has a dated R2 verdict and a listed expiry, waiting for its spring chain to be checked.
- **Mar19-if-LA:** Mar19 passes R2 only if the company is a large accelerated filer (10-K due 60 days after year end).
- **BE (breakeven):** strike + premium paid.
- **OI (open interest):** contracts currently open on that exact strike and expiry.
- **Crosser:** a name under R1 0.25 that fell more than 1.5% on the day.
- **(f) / `verified: false`:** the tool's date is estimated, not company-announced.
