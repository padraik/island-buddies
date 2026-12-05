# Screening log: Fri Dec 4, 2026, EVENING 3 (10:00pm ET, VM)

**Session job:** the refill. Every Jan 15 - Apr 30 print window was already pulled and EVENING 2 emptied the chain line. Two sources tonight: the May 1-31 print window (new) and the Oct 5 sweep's Tier B (93 names) re-rated as returners. Plus the crossers scan split fix. 0 searches.

**R5 line (real money):** 10% x $715.96 / 100 = **$0.716/share**.

**Quote caveat:** market closed. Option quotes are Friday's 3:59pm closing quotes. OI fails are real; spread fails get a live re-quote before anything is final.

## 1. May 1-31 print window (two previews)

R1 < 0.25, market cap > $300M, stock, prints May 1-31 2027 (scanner `earningsYmd`).

- Last $1-25: **27 rows.** Last > $25: **2 rows** (BGSI, IRLA). 29 total.
- Out of universe (closed-end funds, SPACs, BDC blanks): EOI, AEXA, KRSP, SAAQ, BDCI, VHCP, NAC, NAN, NRK, EIM, HIO.
- Operating names: PPTA, TLK, CNL, QBTS, GSBD, ISOU, IE, SLSR, RGC, CD, SMR, CDZI, ASPI, PUSA, NFGC, TRON, BGSI, IRLA. Only **IRLA** was never worked before (whole-word grep of week folders).

**The finding:** most of these "May" names actually print in Feb-Mar. The scanner's `earningsYmd` holds a stale or wrong date (IE's says May 7; the tool says Feb 22). So the Jan 15 - Apr 30 band scans never saw them. Tonight closes that hole for every R1 < 0.25 name with a scanner date in May.

## 2. Jun 1 - Dec 31 2027 scanner dates (one preview)

67 rows: 66 closed-end funds / interval funds plus **WSE** (Wise Group PLC). Nothing usable. WSE unrated (one name, Saturday).

## 3. Free ratings re-rate (2 calls, 111 symbols)

All 93 Tier B names plus the 18 May operating names.

- **No coverage (15):** WRN, TRTX, UPBD, ATMU, FNF, PPTA, CNL, GSBD, ISOU, RGC, CD, CDZI, ASPI, PUSA, TRON (CNL through TRON are May names).
- **R3 fails:** ENVX (2 Sells), TBLA, MBUU, MNTN, KRUS, MLCO, RKT, FCPT, PFSI, FIS, SMR (4 Sells).
- **R4 proxy fails (lowest target of any rating < 10% over last):** 45 of the R3 passers, including TLK (+5.9%), AMRC, INDI, BXMT, HLMN, CWK, AHCO, TNL, EYE, PAR, STEP, ULS, PBH, MP, GXO, AGI, AKR, PSN, PRVA, PLNT, EPRT, IRT, KVYO, ONT, AA, VICI, NTST, VLRS, HDB, CMG, SRAD, FE, CPRI, NHI, ALLY, FLG, VNT, IP, LKQ, plus stale stamps (ENOV 2022, WY 2025, CX 2020, LPX 2025).
- **Pass R3 + R4 proxy (33).** 18 were seen in a week-09 log since Nov 20, with verdicts on file (PHAR, LASR, NG, TPB, BKSY, CENX, RITM, TKC, DX, SGI, RRR, ADNT, LADR, TFPM, MDU, GLXY, HBAN, and BRSL below the line). **15 not seen since Nov 20** went to the next stage below.

## 4. The 15: R1 (52-week range, fundamentals) and Rule 2 dates (tool)

| Name | Last | R1 | B/H/S | Low | Room | Tool date (LY) | Verdict |
|---|---|---|---|---|---|---|---|
| IE | 5.92 | 0.05 | 7/0/0 | 14 | +136% | **"Dec 15 PM (f)" is bogus**: Q3 10-Q filed Nov 5 (SEC index). Next Q4 ~Feb 22 PM (LY Feb 23) | chain Apr16 (no Mar19 listed) |
| ATEC | 7.11 | 0.03 | 12/2/0 | 8 | +12.5% | Feb 23 PM (f) (LY Feb 24) | chain Apr16 (no Mar19 listed) |
| QBTS | 9.51 | 0.13 | 15/2/1 | 10.88 | +14.4% | Feb 25 AM (f) (LY Feb 26) | chain Mar19 (exactly 21 days) |
| NFGC | 1.495 | 0.15 | 6/0/0 | 2.99 | +100% | no upcoming row; LY Q4 Mar 25 AM. 6-K/40-F filer: R2 needs both dates | chain Apr16 (R2 open) |
| SLSR | 5.32 | 0.10 | 5/1/0 | 13.33 | +150% | no upcoming row; LY Q4 Mar 26 PM | chain Jun17 (Mar19 too early) |
| EFC | 11.18 | 0.165 | 6/1/0 | 13 | +16% | Feb 24 PM (f) (LY Feb 25) | chain Apr16 (no Mar19 listed) |
| BGSI | 76.26 | 0.08 | 13/2/0 | 87.78 | +15% | Mar 17 AM (f) | **KILLED: no options listed** |
| IRLA | 53.61 | n/a (909 high, reverse split) | 10/0/0 | 65 | +21% | LY Q4 Apr 10 | **KILLED: no options listed** |
| DEC | 12.565 | 0.05 | 10/1/0 | 15 | +19% | no upcoming row; no LY Q4 in tool | **PARKED: R2 can't be proven** (re-check tool date Sat) |
| SUZ | 9.15 | 0.40 | 12/0/0 | 10.29 | +12% | Feb 9 PM (f) | **KILLED R1** |
| VYX | 9.76 | 0.71 | 7/2/0 | 11 | +13% | Feb 25 AM (f) | **KILLED R1** |
| GRNT | 5.44 | ~0.53 | 4/3/0 | 6 | +10.3% | Mar 4 PM (f) | **KILLED R1** (52w high Nov 12) |
| ARLO | 14.11 | 0.52 | 7/0/0 | 17 | +20% | Feb 25 PM (f) | **KILLED R1** |
| CWEN | 32.735 | 0.34 | 12/1/0 | 38 | +16% | Feb 22 PM (f) | **KILLED R1** |
| SMG | 59.94 | 0.44 | 6/3/0 | 67 | +12% | Jan 27 AM (f) | **KILLED R1** |

R1 = (last - 52w low) / (52w high - 52w low), from `get_equity_fundamentals`.

## 5. Medians (R6) and chains (Friday closing quotes, BE at the ask)

Median earnings-reaction move = |close-to-close| across the print (AM: prior close to that day's close; PM: that day's close to the next), last 7 prints, from daily bars.

| Name | Moves (last 7) | Median | R6 cap (1.5x) |
|---|---|---|---|
| NFGC | -2.3, -3.3, -1.2, +0.5, 0.0, +4.2, 0.0 | **1.25%** | 1.87% |
| IE | +2.6, -1.4, -3.2, +5.1, +1.3, +3.0, +7.8 | **2.99%** | 4.49% |
| QBTS | +51.2, -2.3, -8.5, +2.5, -7.0, -9.3, -8.6 | **8.48%** | 12.72% |

| Contract | Bid / Ask | OI | Spread | Stock | BE | Needs | Cap | R4 (low) | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| NFGC Apr16 $1C `e2d93ed3` | 0.40 / 0.60 | 1,318 | 40% | 1.495 | 1.60 | +7.0% | 1.87% | pass ($2.99) | **KILLED R6 (structural)** + R7 spread on close. The only real-money-priced contract tonight ($0.60 < $0.716 line). |
| NFGC Apr16 $1.5C `9c6855c1` | 0.05 / 0.75 | 532 | 175% | 1.495 | 2.25 | +50% | 1.87% | pass | KILLED R6 + R7 |
| IE Apr16 $5C `2393cf36` | 1.40 / 1.75 | 295 | 22% | 5.92 | 6.75 | +14.0% | 4.49% | pass ($14) | **KILLED R6 (structural)** |
| IE Apr16 $6C `a14e6eae` / $7.5C `3e17a6fa` | 1.00 / 1.25; 0.50 / 1.00 | 47; 66 | 22%; 67% | | 7.25; 8.50 | +22%; +44% | | | KILLED R6 + R7 |
| ATEC Apr16 $7.5C `1daad30a` | 0.70 / 1.40 | 301 | 67% | 7.11 | 8.90 | +25% | not pulled | **fail** ($8) | **KILLED R4** (every strike's BE is over the $8 low: $5C 8.60, $10C 10.75) |
| QBTS Mar19 $5C-$12C | e.g. $7C 2.85 / 4.25 (OI 526); $9C 2.12 / 2.53 (OI 1,037) | | 15-38% | 9.51 | 11.15-13.89 | $5C 11.15 (+17.2%), $7C 11.25 (+18.3%), $6C 11.85, $8C 11.75, $9C 11.53 (+21.2%), $10C 12.38, $12C 13.89 | 12.72% | **fail** on every strike (BE over the $10.88 low) | **KILLED R4 + R6** (best is $5C at +17.2% vs 12.72%) |
| EFC Apr16 $10C `3e593f86` / $12.5C `5d3c1858` | 1.05 / 1.80; 0.15 / 0.25 | 16; 384 | 53%; 50% | 11.18 | 11.80; 12.75 | +5.5%; +14% | REIT, median not pulled (mortgage REITs on file run 1-3%) | pass ($13) | **KILLED R6 (structural, mREIT) + R7** |
| SLSR Jun17 $5C `278b3c1e` / $7.5C `cd93c504` | 0 / 2.45; 0 / 0.60 | 24; 2 | no bid | 5.32 | | | | | **KILLED R7** (no market) |

(QBTS row: every strike's BE at the ask is listed; all fail both R6 and R4.)

## 6. Crossers scan split (fix done)

The single crossers scan `1c9033be-96e0-4109-8043-8db133e94eb8` hit 396 rows on Friday and cut at 200. Now three saved scans, same filters otherwise (R1 < 0.25, down > 1.5%, prints Jan 15 - Mar 31, cap > $300M):

| Scan | ID | Rows tonight |
|---|---|---|
| A, Last $1-7 | `ba004a4f-5024-4635-a1b7-fbf77bfc18b4` (new) | 33 |
| B, Last $7-18.04 | `997e8716-9438-4e4c-93ea-89aa5c6ef850` (new) | 31 |
| C, Last > $18.04 | `1c9033be-96e0-4109-8043-8db133e94eb8` (same ID, new config version) | 62 |

Tonight's rows reflect Friday's session (already worked by EVENING 1); not re-worked.

## 7. Summary

**Moved past the free screen: 15** (IE, ATEC, QBTS, NFGC, SLSR, EFC, BGSI, IRLA, DEC, SUZ, VYX, GRNT, ARLO, CWEN, SMG). **111 re-rated free.** **Killed 14:** NFGC, IE (R6, chains), QBTS (R4 + R6, chains), EFC (R6 structural + R7), ATEC (R4), SLSR (R7), BGSI, IRLA (no options), SUZ, VYX, GRNT, ARLO, CWEN, SMG (R1). **Parked 1:** DEC (no provable print date). **0 advanced, 0 real-money candidates.**

What it means: the scanner-date hole was real (seven live names the band scans never saw) and it still produced nothing. The cheap names in it (NFGC, IE) are miners whose earnings barely move the stock (medians 1.25% and 2.99%), so Rule 6 can't pass at any strike. The queue for Saturday is the stale-past-date version of the same hole.

## GLOSSARY

- **R1 (Rule 1):** stock in the bottom quarter of its 52-week range: (price - 52w low) / (52w high - 52w low) < 0.25.
- **R2 (Rule 2):** a dated earnings print lands before expiry, with the expiry at least 21 days past the later of the tool date and last year's same-quarter date.
- **R3 (Rule 3):** analyst mix: 3+ Buys, Buys at least equal to Holds, 0-1 Sells.
- **R4 (Rule 4):** the lowest Buy target sits above the contract's breakeven. The free screen uses a proxy: lowest target of any rating at least 10% over the price.
- **R5 (Rule 5):** one contract's ask must fit the conviction tier's share of reserve (3.5/5 = 10% of $715.96 = $0.716/share).
- **R6 (Rule 6):** the move to breakeven must be no more than 1.5x the stock's median earnings-day move.
- **R7 (Rule 7):** open interest 250+ and spread no more than 25% of mid on the exact contract.
- **BE (breakeven):** strike + ask paid.
- **OI (open interest):** contracts outstanding on that strike.
- **Median earnings move:** middle value of the absolute one-session moves across the last several prints.
- **(f):** the tool's date is unverified (forecast).
- **Scanner date (`earningsYmd`):** the screener's own earnings date field, often stale or wrong; real decisions use `get_earnings_results`.
- **Structural R6 kill:** the stock's median print move is so small that no affordable strike can pass.
- **6-K / 40-F filer:** a foreign issuer with no 10-Q deadline; Rule 2 needs both the tool date and last year's date.
