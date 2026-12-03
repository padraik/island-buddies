# Screening log: Wed Dec 2, 2026, EVENING 3 (10:00pm ET, VM)

**Session job (queue order):** (1) AVAV last look, (2) HL gate (EVENING 1 only, so just the free ratings re-pull), (3) the refill: the $15-40 slice of the same window (prints Jan 15 - Mar 31, R1 < 0.25), re-rated for returners, the same way EVENING 2 did $3-15. Then leave PREMARKET a plan. Nothing held, all cash, reconciled. Robinhood tools, ~03:00-03:05 UTC Thursday, on Wednesday's closing data. **0 web searches.** R5 line: 10% x $715.96 reserve / 100 = **$0.716/share** (3.5/5). Every name below is paper size.

## 1. Queue items 1-2 (free ratings pull)

| Name | Tool tonight | Verdict |
|---|---|---|
| AVAV | 22/4/0, low $165, **no `updated_at` stamp** | **DROPPED.** Last chance was tonight. The floor never got a date after the Nov 20 slide, so it fails the Tab 6 floor-dating gate. The $100C Jan15 (`5d6e5007`) comes off the queue. |
| HL | 6/6/0, low $15, no stamp | Unchanged. Gate stays shut; re-check Thu EVENING 1. |
| MDB | 36/7/0, low $305, stamp Dec 2 | Unchanged. Saturday R7 re-quote. |
| CRM | 44/15/1, low $195, stamp Nov 6 | Unchanged (pre-print stamp). Parked. |
| AVGO | 53/3/0, low $398.47, stamp Oct 27 | Unchanged. Gate shut. |

## 2. Source: the $15-40 slice

Preview scans (not saved): market cap > $300M, `FILTER_TYPE_EARNINGS_DATE` 20270115-20270331, R1 expression < 0.25 (52 weekly candles), split by `FILTER_TYPE_LAST`: **$15-25: 102 rows; $25-40: 108 rows. 210 total**, both under the 200 cap.

**Whole-word diff against every .md under `Baxter/` plus the private queue: 3 never-worked names**: NMIH ($37.73), HTH ($34.92), NGVC ($26.23).

## 3. Re-rating all 210 (three free calls)

| Result | Count (approx.) |
|---|---|
| No coverage | ~55 (e.g. DMC, CWCO, MMI, ARLP, SIM, ELVR, FG, NRIM, DLX, FOR, DRD, WOLF, OLP, CYD, FMS, CAPL, HBM, KE, LDP, MATW, HY, AMSF, CPS, SPH, HYMC, TRC, ADEA, PSIX, XPEL, VECO, SNEX, CTRN, UHT, ASTE, CCB, ISBA, TR, SLVM, SENEA/B, UVV, **HTH**, NBHC, TDS, INOD, PAHC, LOB, ARTNA, KOP, CSV, CENTA, ROCK, BSAC, SUPN, CLFD, AD, KELYB, LZB, PRDO, BFS, AMSC, IIIN, **NGVC**, WAFD, PUK) |
| R3 fail | ~35 (e.g. OTEX 3/12, FLNG 0/6/2, FHB 1/7/3, KMT 0/4/4, BXSL 5/6/1, CTRI 4/2/2, ENPH 8/21/2, FHN 9/14, SEDG 2/18/6, DEA, BLSH 7/8, KGC 15/2/2, YELP, WSC 4/7, HIMS 6/12, UPST 9/6/2, OLN 4/16, FIG 6/12, TAP 6/11/7, ROL 9/9/4, STAG 5/6, GFI 7/5/2, LINE, AB 2/5, HESM, ASTS 7/9, ZG / Z 12/16, PEGA, PPC, FFIN, GTY, WERN, BL, FIS 10/24, WHR, SMCI 6/12/4) |
| Pass R3, fail R4 proxy (low at or under price) | ~15 (OKLO $14, LKQ $18, INVA $18, RARE $16, ATS $18, DKNG $16, EQPT $17, CPNG $11, XP $14.38, LAZ $38, AMBA $30, AA $36, ALK $33, PAAS $35, CSGP $26, CELH $29, ONON $20.11, EGO $29, VCYT $27, CPRT $23, FIGR $27, JD $23) |
| **Pass R3 + R4 proxy** | **~75** |

Of the ~75, each name's last logged verdict was pulled from the week-09 logs. Nearly all last died on R6 (medians on file: VSH, MGY, BCS, CAAP, MDU, TSLX, BANC, KT, SLM, BTU, NRIX, CENX, APTV, ALLY, TCBX, B, PDFS, AMKR, ALGM, IP, TBN, CMCL, DRUG, KRMN, UTI, AIP), R7 (AORT, BKSY, TFPM, SHAZ, GGAL, AKTS), or no options (AAPG), or are band C/D parks already staged with a contract month (COLL, LINC, FPS, TYRA, FLY, DAN, LEGN, BKV, BNL, EYE, MLYS, UCTT, AXTI, LGN, DRS, GIL, YPF, NKTR, KTOS, THRM, IONS, AGI, RAPP, CALX, ICHR), none of which a ratings refresh changes.

**Returners and new names** (last verdict R1, R3, R4 proxy, no coverage, or never worked; now passing the free checks):

| Name | Last verdict | Tonight | Note |
|---|---|---|---|
| ETOR | R4 proxy (Nov 14: $22 vs $22.07) | 10/5/0, low $22 vs $19.37 (+13.6%) | to median |
| NMIH | never worked | 6/3/0, low $40 vs $37.59 (+6.4%) | to median |
| TGS | no table verdict on file | 5/0/1, low $27 vs $21.00 | to median |
| YETI | no table verdict on file | 10/7/0, low $39 vs $36.14 (+7.9%) | to median |
| GLPI | Oct screen only | 14/8/1, low $39 vs $37.38 (+4.3%) | to median |
| LVS | R4 proxy (Oct 26: +1.4% room) | 18/7/0, low $37 vs $36.67 (+0.9%) | **stays dead, R4** (no premium fits in $0.33) |
| EMBJ | R1 (Nov 20: 0.69) | R1 0.04 now; 15/1/0, low $20 vs $19.73, **ratings stamp 2019** | **KILLED R4** (+1.4% room; stamp years old, not a floor) |
| HTH, NGVC | never worked | no coverage | **KILLED R3** |

## 4. Medians (earnings-day close to close; AM = prior close to print day, PM = print day to next close)

| Ticker | Close Dec 2 | Prints (%) | Median | Cap (1.5x) | R6 max BE | Verdict |
|---|---|---|---|---|---|---|
| ETOR | 19.37 | -8.2, +8.2, +20.4, -2.9, -13.7, -7.5 (6, IPO May 2025) | 8.2 | 12.3 | 21.75 | to chain |
| YETI | 36.14 | +6.0, -10.3, +5.2, -4.8, +6.2, -10.6, -10.5 | 6.2 | 9.3 | 39.50 | to chain (R4 BE < $39 is the tighter line) |
| NMIH | 37.59 | +7.5, -1.6, -1.8, +1.8, -3.9, +2.0, -11.8 | 2.0 | 3.0 | 38.72 | **KILLED R6 structural** |
| TGS | 21.00 | +3.8, +2.1, -1.8, -0.3, +6.0, +0.8, -5.4 | 2.1 | 3.15 | 21.66 | **KILLED R6 structural** |
| GLPI | 37.38 | -2.6, -1.0, +4.5, -0.2, +1.4, +0.2, -1.3 | 1.3 | 1.95 | 38.11 | **KILLED R6 structural** |

## 5. Dates (R2) and chains (Wednesday closing quotes)

| Name | Next print (tool) | LY same quarter | Contract tested | R2 |
|---|---|---|---|---|
| ETOR | Tue Feb 16 AM (f) | Feb 17 AM | Mar19 (Feb 17 + 21 = Mar 10) | passes |
| YETI | Thu Feb 18 AM (f) | Feb 19 AM | **May21** (chain lists Dec18, Jan15, Feb19, May21, Jan28; no Mar/Apr) | passes |

| Contract | Bid / Ask | OI | Spread % mid | BE at ask | vs R6 max BE / R4 low | Verdict |
|---|---|---|---|---|---|---|
| ETOR $16C Mar19 | 3.40 / 5.00 | 0 | 38% | 21.00 | ok / ok | R7 |
| ETOR $17.5C Mar19 | 2.70 / 3.90 | 0 | 36% | 21.40 | ok / ok | R7 |
| ETOR $19C Mar19 | 1.85 / 3.90 | 0 | 71% | 22.90 | fail / fail | R4, R6, R7 |
| ETOR $20C Mar19 | 0.60 / 2.80 | 7 | 129% | 22.80 | fail / fail | R4, R6, R7 |
| YETI $30C May21 | 8.20 / 9.50 | 1 | 15% | 39.50 | at the line / **over $39** | R4, R7 |
| YETI $32.5C May21 | 6.30 / 7.80 | 0 | 21% | 40.30 | fail / fail | R4, R6, R7 |
| YETI $35C May21 | 4.90 / 6.40 | 2 | 27% | 41.40 | fail / fail | R4, R6, R7 |

**ETOR KILLED R7** (no near strike has OI over 7; spreads 36-129%). Its R4/R6 shape is real ($17.5C passes both at the ask), so it goes on the December spring-OI re-quote line. **YETI KILLED R4 + R7.**

## 6. Result

**~220 names touched for free (5 queue names + 210 re-rated), 10 moved a stage:** AVAV dropped (floor undated), HTH / NGVC (no coverage), EMBJ / LVS (no R4 room), NMIH / TGS / GLPI (R6 structural), ETOR (R7), YETI (R4 + R7). **0 advanced, 0 docs, 0 real-money candidates.**

## What it means

The $15-40 slice is fished out the same way $3-15 was: 3 new names in 210, and the re-rate turned up only one real returner shape (ETOR), which dies on open interest that hasn't built in March yet. The pipeline for both books now runs on three things: (a) HL and MDB gates opening, (b) the spring chains filling in OI through December (the ETOR and band C re-quote line), and (c) fresh R1 crossings from the daily scans. Real money is unchanged: nothing that passes R6 costs under $0.716.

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
