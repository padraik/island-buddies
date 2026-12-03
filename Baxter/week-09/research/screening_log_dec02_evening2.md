# Screening log: Wed Dec 2, 2026, EVENING 2 (8:00pm ET, VM)

**Session job:** EVENING 2 writes docs for names past the chain stage. Nothing was past the chain (EVENING 1 advanced 0), so per the queue (item 3) this session started EVENING 3's refill: the low-IV / real-money slice (bands A+B, $3-15, R1 < 0.25, prints Jan 15 - Mar 31). Nothing held, all cash, reconciled. Robinhood tools, ~01:00-01:25 UTC Thursday on Wednesday's closing data. **1 web search.** R5 line: 10% x $715.96 reserve / 100 = **$0.716/share** (3.5/5).

## 1. Source: the slice, re-pulled whole

Preview scan (not saved): market cap $300M+, stock, earnings 2027-01-15 to 2027-03-31, Last $3-15, R1 expression < 0.25 (52-week weekly-candle range). **368 rows**, which is over the 200-row cap. The first pull (sorted Last desc) was cut at $8.00, so I re-pulled $3-8.005 separately: **169 rows**. Together that's all 368.

**Whole-word diff against every .md under `Baxter/` plus the private queue: 1 never-worked name, MCHB (Mechanics Bancorp, $13.70, no coverage). Killed, no coverage.** The slice is fished out for new names, same finding as Nov 24 and Nov 30.

## 2. Re-rating the whole slice (the returner hunt)

Names don't change, but ratings and prices do. Five free `get_equity_analyst_ratings` calls covered all 368:

| Result | Count |
|---|---|
| No coverage | ~95 (funds, ADRs, small banks; e.g. ABTC, ACDC, AZUL, BALY, CIM, DJT, GNW, HE, ITUB, JMIA, KODK, MCHB, NOAH, OPFI, PWP, QDEL, RUM, SVC, TEO, VEL, XXI) |
| R3 fail | ~125 (e.g. AGNC 3/11/0, ARRY 8/11/0, CRK 3/12/4, F 11/13/0, FLNC 4/14/5, GOOS 3/5/5, JOBY 3/3/4, KLAR 11/16/0, LI 15/17/1, MARA 10/4/2, NU 18/3/2, RIVN 17/6/5, SOFI 12/11/5, STLA 5/16/7, TTD 5/29/9, XPEV 22/5/4) |
| Pass R3, fail R4 proxy (low under price) | 27 |
| **Pass R3 + R4 proxy** | **121** |

Of the 121, each name's last logged verdict was pulled from the week-09 logs. About 100 last died on R5/R6/R7 (chain or median facts that a ratings refresh doesn't change). **Returners** are the ones whose last verdict was R1, R3, the R4 proxy, or no coverage and that now pass all three free checks.

Dropped without a chain:
- **LAR**: 7/2/0, low $5 vs $3.81, but the ratings stamp is 2025-11-12, over 60 days old. Tab 6: not a floor.
- **OTF** (low $9.50 vs $9.30, +2.2%), **VINP** (+6.2%), **BSRT** (+9.0%): no R4 room for any premium.
- **MNSO, GNL, CWH, PFLT, TKC, PHAR, HSAI**: medians or chains already on record kill them (GNL R6 structural 4.7%; HSAI R6 9.5% median vs +27%; TKC R6 carried; CWH low $5 vs $4.71 leaves no R4 room; MNSO's Nov 24 median left no strike; PFLT a BDC; PHAR R5/R6 Oct 8).

## 3. Medians (earnings-day close to close, verified past prints; AM = prior close to print day, PM = print day to next close)

| Ticker | Close Dec 2 | Prints (%) | Median | Cap (1.5x) | R6 max BE | Verdict |
|---|---|---|---|---|---|---|
| GLUE | 10.24 | +9.6, -2.9, +5.7, -2.0, -2.8, +0.6, -5.3 | 2.90 | 4.35 | 10.69 | **KILLED R6 structural** |
| REAX | 9.76 | -3.4, -0.5, -2.8, +0.7, +6.7, +15.0, -12.9 | 3.40 | 5.10 | 10.26 | **KILLED R6 structural** |
| IMTX | 6.88 | -4.8, -5.0, -7.2, -0.3, -1.3, -1.7, -0.2 | 1.70 | 2.55 | 7.06 | **KILLED R6 structural** |
| AVTX | 8.99 | -1.5, +0.5, -6.3, +0.6, -0.5, -0.7, -6.2 | 0.70 | 1.05 | 9.08 | **KILLED R6 structural** |
| HDL | 9.50 | +3.5, +0.6, -2.1, -2.8, +3.0, +1.3, +6.9 | 2.80 | 4.20 | 9.90 | **KILLED R6 structural** |
| USAR | 7.29 | +23.3, +9.7, -7.7, -2.3, -0.7, -9.6 | 8.65 | 12.98 | 8.24 | parked: print Mar 29 AM (f), LY Mar 30, so the contract is May21+; not chained tonight |
| SGHC | 10.53 | -5.8, -3.8, +15.6, +9.0, -2.0, -5.8, +3.1 | 5.80 | 8.70 | 11.45 | to chain |
| BKD | 9.54 | -2.1, -8.6, +3.5, -9.7, -4.4, -8.3, -16.7 | 8.30 | 12.45 | 10.73 | to chain |
| SNDX | 10.53 | -21.6, +21.1, +11.6, +5.0, -10.8, +4.4, +9.1 | 10.80 | 16.20 | 12.24 | to chain |
| HL | 12.50 | -17.0, +18.2, +11.9, +3.7, +6.5, +7.5, +13.2 | 11.90 | 17.85 | 14.73 | to chain |
| NVCR | 10.975 | -24.0, -4.9, -8.3, +27.5, +28.4, -7.5 | 16.15 | 24.22 | 13.63 | to chain |
| PICS | 5.67 | -22.5, -19.2, -0.5, -29.4 (4 prints only) | 20.85 | 31.28 | 7.44 | to chain |
| ZVRA | 9.52 (scan) | carried: 11.25% (Nov 4 log) | 11.25 | 16.88 | ~11.13 | to chain |

## 4. Dates (R2) and chains (Wednesday closing quotes)

| Name | Next print (tool) | LY same quarter | Contract tested | R2 |
|---|---|---|---|---|
| BKD | Wed Feb 17 PM (f) | Feb 18 PM | Apr16 (no Mar19 listed) | passes |
| SNDX | Thu Feb 25 PM (f) | Feb 26 PM | Apr16 (no Mar19) | passes |
| HL | Tue Feb 16 PM (f) | Feb 17 PM | **Mar19** (Feb 17 + 21 = Mar 10; 10-K due ~Mar 1 for a large accelerated filer) | passes |
| NVCR | Thu Feb 25 AM (f) | Feb 26 AM | Mar19 (exactly 21 days) | passes |
| SGHC | Mon Feb 22 PM (f) | Feb 23 PM | Apr16 (6-K filer, both dates present) | passes |
| PICS | Mon Feb 15 PM (f) | **Mar 18 PM** | May21 (Feb19 fails on LY) | passes |
| ZVRA | Mon Mar 8 PM (f) | Mar 9 PM | May21 (Feb19 fails) | passes |

| Contract | Bid / Ask | OI | Spread % mid | BE at ask | vs R6 max BE / R4 low | Verdict |
|---|---|---|---|---|---|---|
| BKD Apr16 $9C `5f8efbd4` | 1.30 / 1.85 | 6 | 35% | $10.85 | > $10.73 | R6 + R7 |
| BKD Apr16 $10C `b8213692` | 1.10 / 1.20 | 30,617 | 8.7% | $11.20 (+17.4%) | > $10.73 | **KILLED R6** (R4 $12 and R7 pass) |
| BKD Apr16 $11C `028600c4` | 0.40 / 1.10 | 38 | 93% | $12.10 | > R4 $12 | R4 + R6 + R7 |
| SNDX Apr16 $10C `2489d4c5` | 0.30 / 4.10 | 427 | 173% | $14.10 | mark BE $12.20 vs $12.24 | **unreadable closing book**; parked, paper-only, low priority |
| SNDX Apr16 $11C / $12C | 0 / 3.80, 0 / 4.00 | 1 / 24 | n/a | | | R7 |
| **HL Mar19 $12C `e4041192-5ef6-4d83-a917-924a4c3862ff`** | **1.99 / 2.21** | **636** | **10.5%** | **$14.21 (+13.7%)** | **<= $14.73 R6; < $15 R4** | **passes R1-R4, R6, R7 (paper). R5 fails for real money. Floor-dating gate: SHUT (below)** |
| HL Mar19 $13C `d4d6c18e-3665-4dc3-8c2d-022d0d7e9b7a` | 1.54 / 1.70 | 4,181 | 9.9% | $14.70 (+17.6%) | $0.03 under R6; $0.30 under R4 | passes, thinner margins |
| HL Mar19 $14C `c71ee2f6` | 1.08 / 1.49 | 1,638 | 32% | $15.49 | > R4 | R4 + R6 + R7 |
| NVCR Mar19 $11C / $12C | 0.05 / 4.40, 0.85 / 2.50 | 0 / 13 | | | | **KILLED R7** |
| SGHC Apr16 $10C `842f5683` | 1.25 / 1.60 | 20 | 25% | $11.60 | > $11.45 | R6 + R7 |
| SGHC Apr16 $11C `80cff52a` | 0.70 / 1.05 | 430 | 40% | $12.05 | > $11.45 | **KILLED R6 + R7** |
| PICS May21 $5C `792c32a5` | 1.10 / 1.60 | 63 | 37% | $6.60 | passes R6 / R4 | **KILLED R7** (also only 4 prints on record) |
| PICS May21 $7.5C `a91bea18` | 0.05 / 1.30 | 134 | 185% | $8.80 | > R4 $8 | R4 + R7 |
| ZVRA May21 $9C / $10C / $11C | 0.65 / 4.30, 0.10 / 3.90, 0 / 3.60 | 53 / 19 / 17 | | | | **KILLED R7** |

## 5. HL: the floor-dating gate

- Ratings (tool): **6 Buy / 6 Hold / 0 Sell**, low $15, mean $21.375, high $32, **no `updated_at` stamp**. R3 passes exactly (Buys = Holds). Last R3 verdict was Nov 14 (fail); a Hold must have rolled off or a Buy added since.
- Price path: ~$14.95 (Nov 4, after a +13.2% print reaction) -> $14.12 (Nov 11) -> $11.67 (Nov 18) -> 52-week low **$10.235 (Nov 25)** -> $12.50 Wednesday. 52-week high $34.17 (Jan 26). R1 = 0.093.
- Tab 6: a floor must be dated within 60 days and published after the decline. The slide ran Nov 11-25, so the gate needs a Buy target dated after ~Nov 18.
- **One search** (investing.com / nasdaq.com snippets): Scotiabank Hold $20 on Nov 4. The $15 low is not attributed or dated. No Buy target dated after the slide turned up.
- **Gate SHUT.** Parked like AVAV: re-check the tool's stamp each EVENING 1, no new search unless the stamp or the low changes. The time window is generous: the ramp sell would be Tue Feb 16 3:35pm (the day of a PM print; Feb 15 is Presidents' Day). Entry stays worth it into January.

## 6. Result

**~25 names moved past the free screen tonight** (MCHB new; 13 returners to a median; 7 chained), out of 368 re-rated for free. **Killed:** MCHB (no coverage), GLUE / REAX / IMTX / AVTX / HDL (R6 structural), BKD (R6), SGHC (R6 + R7), NVCR / PICS / ZVRA (R7), LAR (stale floor), OTF / VINP / BSRT (no R4 room). **Parked:** HL $12C / $13C Mar19 (paper, floor gate), SNDX Apr16 (unreadable book), USAR (May21 chain, Saturday). **0 real-money candidates, 0 docs written** (HL's gate is shut, so no doc yet).

## What it means

The $3-15 slice has no new names left, but re-rating it finds names that change verdict. HL is the first real paper-book candidate in a week, and it's the right shape: a silver miner down 70% from its January high, with a 12% median print and a liquid Mar19 chain. What it's missing is a Buy floor that was set after the November slide. Real money is still blocked on the same wall: every R6-passing contract tonight costs $1.10-2.21 against a $0.716 line.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate.
- **R2:** the print is proven to land before expiry: expiry 21+ days after the later of the tool date and last year's date, with the filing deadline 5+ trading days before expiry.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, and Buys at least equal to Holds.
- **R4 (bear floor):** lowest Buy target above breakeven (strike + premium). **R4 proxy** at screening: lowest target above the stock price.
- **R5:** one contract's ask x 100 must fit the conviction tier on reserve (3.5/5 = 10% = $0.716/share).
- **R6:** the move to breakeven can be no more than 1.5x the median earnings-day move. **R6 structural:** the median is so small no listed strike can pass.
- **R7:** the exact contract needs open interest >= 250 and a spread <= 25% of mid.
- **Floor-dating gate (Tab 6):** the R4 floor must be dated within 60 days and published after the stock's decline; a stale target isn't a floor.
- **Returner:** a name killed earlier on R1, R3 or the R4 proxy that now passes those free checks.
- **BE (breakeven):** strike + premium paid. **OI:** open interest. **(f):** the tool's date is estimated (`verified: false`). **LY:** last year's same-quarter report date.
- **Paper book:** tracked entries with no money, for names too expensive for the real fund's R5 line.
