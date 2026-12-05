# Screening log: Fri Dec 4, 2026, EVENING 2 (8:00pm ET, VM)

**Session job:** EVENING 2 writes docs for names past the chain stage. None exist (EVENING 1 killed or staged everything), so per the queue this session starts Saturday's chain line early: the chain names (AXTI, UCTT, FN, ACMR, AROC, LGN, AAOI), the weekly re-quote line (CE, WMS, RRX, TER, IDCC, SANM, FORM, NSSC, BFAM, SPXC, SNDX, USAR, ETOR), DAVE and MDB (queue items 3-4), plus the HL / BAC gate re-pull. 0 searches.

**R5 line (real money):** 10% x $715.96 / 100 = **$0.716/share**. Every contract below asks $2.73 or more, so all of it is paper-book size. The real-money answer tonight is no before any rule gets checked.

**Quote caveat:** market closed. Every option quote below is the Friday 3:59pm closing quote (updated 20:59 UTC). Closing spreads run wide, so an R7 spread fail here is re-checked on a live quote before anything is final. OI fails are real.

## 1. Ratings (one free call, 25 symbols)

Unchanged from the last pull on every name: no count moved, no low moved. HL 6/6/0 low $15 no stamp, **gate shut**. BAC 21/8/0 low $54 stamp Nov 7, **gate shut**. MDB 36/7/0 low $300 stamp Dec 2. ETOR low $19 (EVENING 1's cut stands).

Friday's selloff hit the semis hard (vs Thursday's close): AXTI -11.2%, AAOI -10.2%, FN -10.4%, ACMR -9.4%, UCTT -8.6%, LGN -9.4%, FORM -7.9%, TER -7.6%, SANM -7.1%, SHAZ -13.7%. That widened R4 room on the names with high floors and did nothing for R6: IV went up with the drop (AXTI 118%, AAOI 113%, ACMR 90%, LGN 89%).

## 2. Earnings / expiry checks (3 tool calls)

| Name | Tool date | LY | Contract month |
|---|---|---|---|
| AXTI | Thu Feb 18 PM (f) | Feb 19 PM | Mar19 (Feb 19 + 21 = Mar 12); 10-K timing still unconfirmed, as before |
| UCTT | Mon Feb 22 PM (f) | Feb 23 PM | Mar19 (Mar 16); same 10-K caveat |
| AAOI | Thu Feb 25 PM (f) | Feb 26 PM | Mar19 is exactly 21 days but fails the 10-K leg unless large accelerated, so **Apr16** |
| FN | (on file) | | **Apr16**. FN lists no Mar19 at all (chain: Dec18, Jan15, Apr16, Jul16...). The queue note "Mar19" was wrong; corrected here. |
| USAR | Mar 29 AM (f) | Mar 30 | no May21 listed (chain: Mar19, Jun17), so **Jun17** |

## 3. Chains (Friday closing quotes, BE at the ask)

| Contract | Bid / Ask | OI | Spread | Stock | BE | Needs | R6 cap | R4 (low) | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| TER Mar19 $220C `c17f40fe` | 44.10 / 51.20 | 12 | 14.9% | 235.57 | 271.20 | +15.1% | 20.1% | **fail** ($260) | **KILLED R4 + R7** |
| IDCC Mar19 $260C `c45b486d` | 31.00 / 34.30 | 2 | 10.1% | 267.84 | 294.30 | +9.9% | not on file | pass ($425) | R7 (re-quote line) |
| WMS Mar19 $115C `9afaf198` | 11.30 / 15.40 | 1 | 30.7% | 120.08 | 130.40 | +8.6% | 11.2% | pass ($145) | R7 (re-quote line) |
| NSSC Mar19 $30C `cb60c11a` | 2.75 / 6.20 | 1 | 77.1% | 31.73 | 36.20 | +14.1% | not on file | pass ($42) | R7 (re-quote line) |
| BFAM Mar19 $45C `d588a1a9` | 5.50 / 10.00 | 0 | 58.1% | 49.07 | 55.00 | +12.1% | 27.1% | pass ($57) | R7 (re-quote line) |
| SANM Apr16 $150C `c6f02583` | 27.70 / 30.70 | 60 | 10.3% | 153.90 | 180.70 | +17.4% | 25.5% | pass ($210, no stamp) | R7 (re-quote line) |
| FORM Apr16 $75C `fba780c3` | 16.20 / 20.10 | 25 | 21.5% | 79.78 | 95.10 | +19.2% | 26.0% | pass ($102) | R7 (re-quote line) |
| RRX May21 $160C `3ef5e4b8` | 26.00 / 29.60 | 1 | 12.9% | 164.61 | 189.60 | +15.2% | 17.7% | pass ($195, no stamp) | R7 (re-quote line) |
| SPXC Mar19 $140C `c5c3d52d` | 16.20 / 19.10 | 109 | 16.4% | 146.05 | 159.10 | +8.9% | 10.05% | pass ($190, no stamp) | R7 (OI 108 -> 109) |
| SPXC Mar19 $145C `2318bade` | 13.70 / 16.50 | 153 | 18.5% | 146.05 | 161.50 | +10.6% | 10.05% | pass | R6 by 0.55 pts + R7 |
| MDB Apr16 $230C `80832ace` | 55.60 / 59.70 | 181 | 7.1% | 260.20 | 289.70 | +11.3% | not on file | pass ($300, Dec 2) | R7 (OI 181); R4 room now $10.30 (was $0.35 Wed) |
| CE Mar19 $45C `08d66630` | 6.40 / 7.40 | 58 | 14.5% | 47.49 | 52.40 | +10.3% | 11.25% | **fail by $0.40** ($52) | R4 + R7 (re-quote line; one tick from R4) |
| AROC May21 $30C `735542a3` | 1.60 / 3.40 | 14 | 72.0% | 28.57 | 33.40 | +16.9% | not on file | pass ($40) | R7 (re-quote line) |
| ACMR May21 $40C `e6223dee` | 9.50 / 12.30 | 5 | 25.7% | 41.61 | 52.30 | +25.7% | 17.69% | pass ($60) | **KILLED R6 + R7** |
| LGN May21 $35C `e97fdf65` | 7.40 / 9.90 | 7 | 28.9% | 35.06 | 44.90 | +28.1% | 14.2% | pass ($50) | **KILLED R6 + R7** |
| UCTT Mar19 $35C `888a9edf` | 6.10 / 10.20 | 51 | 50.3% | 36.93 | 45.20 | +22.4% | 9.87% | pass ($65) | **KILLED R6 + R7** |
| AXTI Mar19 $35C `4660042f` | 9.30 / 10.60 | 48 | 13.1% | 36.72 | 45.60 | +24.2% | not on file | **fail** ($43) | **KILLED R4 + R7** (deeper ITM strikes carry more premium; BE can't get under $43 at IV 118%) |
| AAOI Apr16 $40C `c847eb71` | 9.70 / 11.20 | 124 | 14.4% | 39.26 | 51.20 | +30.4% | not on file | **fail** ($45) | **KILLED R4 + R7** |
| FN Apr16 $310C `54d76105` | 69.10 / 77.20 | 11 | 11.1% | 323.27 | 387.20 | +19.8% | 13.68% | **fail** ($364) | **KILLED R4 + R6 + R7** |
| SNDX Apr16 $10C `2489d4c5` | 0.40 / 4.40 | 427 | 167% | 10.44 | 14.40 | +37.9% | 11.89% | pass ($17) | **KILLED R6 + R7** |
| DAVE Apr16 $210C `9ed0e41f` | 47.10 / 52.80 | 1 | 11.4% | 226.95 | 262.80 | +15.8% | 9.9% | pass ($280) | **KILLED R6 + R7** (every strike $210-240 needs +15.8% or more vs a 9.9% cap; OI 0-1) |
| USAR Jun17 $7C `5cf241a1` | 2.05 / 2.73 | 689 | 28.5% | 7.51 | 9.73 | +29.6% | 9.04% | **fail** ($9) | **KILLED R4 + R6 + R7** |
| ETOR Mar19 $16C `2ee16aa3` | 2.60 / 4.90 | 0 | 61.3% | 18.37 | 20.90 | +13.8% | 12.3% | **fail** ($19) | **KILLED R4 + R6 + R7** |
| ETOR Mar19 $17.5C `880ac01a` | 1.80 / 3.70 | 0 | 69.1% | 18.37 | 21.20 | +15.4% | 12.3% | **fail** ($19) | (same) |
| HL Mar19 $12C `e4041192` | 1.86 / 2.78 | 705 | 39.7% | 13.00 | 14.78 | +13.7% | (doc) | pass ($15, no stamp) | gate shut; R7 spread on the close |
| BAC Mar19 $45C `4af4166a` | 3.95 / 4.25 | 420 | 7.3% | 46.75 | 49.25 | +5.4% | (doc) | pass ($54, stamp Nov 7) | gate shut (floor dating) |

R6 caps are the logged 1.5x medians from earlier week-09 logs, not recomputed tonight. "Not on file" = the median has never been pulled; those names sit on R7 anyway.

## 4. Summary

**24 names moved** (22 chained + 2 gates). **Killed 11:** TER, AXTI, AAOI (R4 + R7), FN, USAR, ETOR (R4 + R6 + R7), ACMR, LGN, UCTT, SNDX, DAVE (R6 + R7). **Re-quote line, R7 only (11):** IDCC, WMS, NSSC, BFAM, SANM, FORM, RRX, SPXC $140C, MDB $230C, CE (also R4 by $0.40), AROC. **Gates shut:** HL, BAC. SHAZ not quoted (R7 structural on file).

**What it means:** a 7-14% selloff in the semis didn't make one of them reachable. Their floors are $43-$65 and their IVs jumped to 90-118%, so breakeven sits 22-30% away against 10-18% caps. The R7-only names are all $50-$300 stocks whose spring calls nobody trades yet. **0 real-money candidates, 0 docs to write.**

**Correction logged:** FN has no Mar19 expiry; prior queue lines saying "FN Mar19" were wrong. Its month is Apr16 (and it's dead tonight anyway).

## GLOSSARY

- **R1-R7:** the binder's Iron Rules: range percentile, earnings before expiry, analyst consensus, bear floor, price cap, reachability, liquidity.
- **R5 line:** the most a real-money contract can cost per share: tier percent x spendable cash / 100.
- **Re-quote line:** names that pass everything but Rule 7 (open interest or spread); re-checked weekly as spring OI builds.
- **Median print move:** the middle absolute one-day move on the stock's recent earnings days. Rule 6 caps breakeven at 1.5x that move.
- **IV:** implied volatility, the market's priced-in yearly move; high IV = expensive time value.
- **Floor dating (Tab 6):** the lowest Buy target only counts if published within 60 days and after the stock's fall.
- **10-K leg (Rule 2b):** the SEC annual-report deadline must land at least 5 trading days before expiry.
- **(f):** the earnings date is the tool's estimate, not company-confirmed (`verified: false`).
- **LY:** last year's same-quarter report date.
- **BE:** breakeven, strike plus premium paid.
- **OI:** open interest, contracts open on that strike. Rule 7 needs 250+.
- **Spread:** (ask - bid) / mid. Rule 7 needs 25% or less on a live quote.
