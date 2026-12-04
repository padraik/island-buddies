# Screening log: Thu Dec 3, 2026, EVENING 3 (10:00pm ET, VM)

**Session job (queue order):** session 3 refills the queue and leaves PREMARKET a plan. EVENING 2 already pulled every price slice of the Jan 15 - Mar 31 window under $100, so tonight re-runs the stale sweep scans: the Apr 1-30 print bands (last run Nov 24 / Nov 28) and the $100+ band of Jan 15 - Mar 31 (last run Nov 27). Then the returner hunt on the whole pool, and medians plus chains for the names that had sat STAGED with no median since Nov 27. Nothing held, all cash $715.96, nothing resting, reconciled. Robinhood tools, ~03:00-03:15 UTC Friday, on Thursday's closing data. **0 web searches.** R5 line: 10% x $715.96 / 100 = **$0.716/share** (3.5/5). Everything over ~$20 below is paper size.

## 1. Source: three saved scans re-run

| Scan | Window | Rows |
|---|---|---|
| `42772e1a` bands A+B $1-25 | prints Apr 1-30 | 17 (11 closed-end funds) |
| `f6919fee` bands C+D $25+ | prints Apr 1-30 | 1 (ASA, closed-end fund) |
| `52c79307` band D $100+ | prints Jan 15 - Mar 31 | 94 |

**Whole-word diff against every .md under `Baxter/` plus the private queue: 3 never-worked names.** CDNS (real), MQY and MYI (BlackRock muni closed-end funds, no coverage, no earnings mechanism). Everything else has been touched before.

Note: the scanner's `Last` column is the all-session price, so it carries Thursday's after-hours moves (GOOGL $286.63, -1.7%; STRL $315.53 vs a $327.63 close). Everything below uses the official close.

## 2. Re-rating (two free calls, 103 symbols)

| Result | Names |
|---|---|
| No coverage | SEB, TPL, WINA, ESE, IESC, ENVA, VICR, ALG, WRLD, NNI, FRPH, PSNY, ASA, ECAT, KALU, UAN, LOPE, VRTS, SII, MQY, MYI (and the other muni / preferred CEFs) |
| R3 fail | NVR 1/3/4, GS 13/15/1, FICO 11/11/3, LII 2/18/1, WSO 4/12/1, INTU 19/15/2, GPI 9/2/2, HUBS 7/26/3, SCCO 1/9/10, AMR 0/5/1, DKS 16/12/3, NVDA 57/14/2, CAR 0/6/3, PODD 13/16/0 (Buys < Holds), BOKF 1/10/1, MAA 6/18/2, JKS 3/2/2, EVO 3/6/0, AGCO 8/7/3, LEA 7/12/0, CAMT 8/3/2, MZTI 3/3/0 |
| R4 proxy fail (low at or under price) | MELI $1,468 vs $1,482.50, NVMI $320 vs $343, LHX $252, MKSI $195, VRT $187, DY $180, BA $157, KLAC $145, CRUS $95, XYL $90 vs $100, TFII $101 vs $100.77 (+0.2%), NBIS $84 |
| Stale stamp | CRS (2021), BURL (2023), EVO (2025) |
| Pass R3 + R4 proxy, earlier verdict stands | R6 structural / R6 on file: AMAT 2.7%, CI 3.0%, COF 2.4%, SXI 2.5%, PLD 2.2%, LPLA 4.6%, CEG (R6 Oct), AXSM (R6 Nov 28), ENS 4.45%, LAD 5.0%, LRCX (R6 + R7), CMI 4.9% (and +2.0% room). R7 on file / parked for Mar19 OI: CLS, OSIS, TSEM, NVT, BWXT (May21), MTZ (Apr16), TER, WMS, IDCC, FN, MOD, ONTO (timing), GLW (R6 + R7 Nov 2), NTES (R7 Oct 27), CRDO (floor gate on file). Paper held: GOOGL. Queue: MDB. |

**Moved tonight (9):**

| Name | Last verdict | Tonight | Next |
|---|---|---|---|
| CDNS | never worked | 25/2/0, low **$300**, stamp **Dec 3** (fresh), scanner Last $300.19 (all-session, -2.0%) | **killed, R4 proxy** (no room under the low) |
| MQY, MYI | never worked | no coverage (muni CEFs) | **killed, no coverage** |
| STRL | STAGED Mar19 (Nov 27), no median | 12/0/0, low $565 (no stamp), close $327.63 | median |
| FTAI | STAGED Mar19 (Nov 27), no median | 14/0/0, low $250 (no stamp), close $184.50 | median |
| SPXC | STAGED Mar19 (Nov 27), no median | 15/0/0, low $190 (no stamp), close $152.47 | median |
| AXON | STAGED Mar19 (Nov 27), no median | 20/3/1, low $380 (stamp Nov 6), close $354.95 | median |
| PODD | STAGED Mar19 (Nov 27), no median | 13/16/0, low **$135** vs $134.78 close | **killed, R3 (Buys < Holds) + R4 proxy ($0.22 room)** |
| SFD | R6 (Oct 8, Oct print) | 5/3/0, low $20 vs $18.93 (+5.7%) | date + chain (only real-money-priced returner) |

## 3. Medians (earnings-day close to close; PM = print day to next close, AM = prior close to print day; 5 prints Oct 2025 - Nov 2026)

| Ticker | Close Dec 3 | Next print | Prints (%) | Median | Cap (1.5x) | R6 max BE |
|---|---|---|---|---|---|---|
| STRL | 327.63 | Wed Feb 24 PM (f), LY Feb 25 | -2.6, -4.8, +52.2, -11.4, -3.9 | 4.8 | 7.2 | 351.22 |
| FTAI | 184.50 | Wed Feb 24 PM (f), LY Feb 25 | -3.1, +2.7, +17.2, +0.1, +17.3 | 3.1 | 4.65 | 193.08 |
| SPXC | 152.47 | Tue Feb 23 PM (f), LY Feb 24 | +12.6, -6.7, -4.9, +10.2, -4.4 | 6.7 | 10.05 | 167.79 |
| AXON | 354.95 | Tue Feb 23 PM (f), LY Feb 24 | -9.4, +17.6, +10.6, -14.3, -18.2 | 14.3 | 21.45 | 431.09 |

R2: all four land Feb 23-25, so Mar19 is the month (Feb 25 + 21 = Mar 18; 10-K deadlines ~Mar 1 for large accelerated filers).

## 4. Chains (Mar19 calls, closing book)

| Contract | Bid / Ask | OI | Spread | BE at ask | R6 / R4 | Verdict |
|---|---|---|---|---|---|---|
| STRL $290C | 72.30 / 80.50 | 8 | 10.7% | 370.50 | fail (max 351.22) / ok | R6, R7 |
| STRL $310C | 62.30 / 70.30 | 142 | 12.1% | 380.30 | fail / ok | R6, R7 |
| FTAI $160C | 35.60 / 41.60 | 15 | 15.5% | 201.60 | fail (max 193.08) / ok | R6, R7 |
| FTAI $175C | 26.00 / 29.50 | 29 | 12.6% | 204.50 | fail / ok | R6, R7 |
| AXON $300C | 82.70 / 91.40 | 39 | 10.0% | 391.40 | ok / **fail** (low $380) | R4, R7 |
| AXON $360C | 48.90 / 58.00 | 115 | 17.0% | 418.00 | ok / fail | R4, R7 |
| SPXC $130C | 27.60 / 30.90 | 1 | 11.3% | 160.90 | ok / ok | R7 |
| **SPXC $140C** `c5c3d52d-46b8-41ce-9fd6-93d37869ae95` | **21.00 / 24.00** | **108** | **13.3%** | **164.00** | **ok ($3.79) / ok ($26)** | **R7 only (OI 108)** |
| SPXC $145C `2318bade-efdc-4b9e-bc17-8c191e669800` | 17.90 / 21.00 | 153 | 15.9% | 166.00 | ok ($1.79) / ok | R7 only (OI 153) |
| SPXC $150C | 14.90 / 18.00 | 13 | 18.8% | 168.00 | fail by $0.21 / ok | R6, R7 |

SFD (Q4 Tue Mar 23 AM (f), LY Mar 24; Mar19 fails R2, so Jun17 is the only month):

| Contract | Bid / Ask | OI | Spread | BE at ask | R4 (low $20) | Verdict |
|---|---|---|---|---|---|---|
| SFD $15C Jun17 | 2.80 / 5.70 | 200 | 68% | 20.70 | fail | R4, R7 |
| SFD $17.5C Jun17 | 1.40 / 3.10 | 41 | 76% | 20.60 | fail | R4, R7 |
| SFD $20C Jun17 | 0.75 / 4.30 | 267 | 140% | 24.30 | fail | R4, R5, R7 |

**STRL KILLED R6** (4.8% median; no Mar19 premium fits inside 7.2%). **FTAI KILLED R6** (3.1% median). **AXON KILLED R4 + R7** (the high median makes R6 easy, but every near-money breakeven is over the $380 low, and OI is 14-115). **SFD KILLED R4 + R7** (a $20 floor can't hold a 6-month premium on an $18.93 stock). **SPXC to the weekly re-quote line**: the $140C and $145C pass R1-R6 on paper and die only on OI (108 / 153 vs 250); floor has no stamp, so it would also need floor dating.

## 5. Result

**~103 names re-rated free, 9 moved a stage:** CDNS (R4 proxy), MQY / MYI (no coverage), PODD (R3 + R4 proxy), STRL / FTAI (R6), AXON (R4 + R7), SFD (R4 + R7), SPXC (R7, re-quote line). **0 docs, 0 entries, 0 real-money candidates.**

## What it means

The sweep re-run found what EVENING 2 predicted: the April bands are almost all closed-end funds, and the $100+ band had one never-worked name, which died on its fresh floor. Nothing in the Jan 15 - Apr 30 print window is new anymore. Supply from here is the same three sources as last week: floor-dating gates (HL, BAC), spring OI building on the re-quote line (SPXC joins ETOR, SNDX and the Saturday list), and the daily R1 crossings. For the real fund, nothing under the $0.716 line has cleared R4 + R6 + R7 together since TAL on Nov 24.

## GLOSSARY

- **R1-R7:** the binder's Iron Rules: range percentile, earnings before expiry, analyst consensus, bear floor, price cap, reachability, liquidity.
- **R4 proxy:** the free screen version of Rule 4: is the lowest analyst target above today's stock price at all.
- **Returner:** a name that failed a free check before and passes it now.
- **STAGED:** a name that passed the free screens and had its expiry month picked, but hasn't had its median or chain checked yet.
- **Median print move:** the middle absolute one-day move on the stock's recent earnings days. Rule 6 caps breakeven at 1.5x that move.
- **R6 structural:** the median is so small that no contract's time value fits inside 1.5x of it.
- **Floor dating (Tab 6):** the lowest Buy target only counts if published within 60 days and after the stock's fall.
- **(f):** the earnings date is the tool's estimate, not company-confirmed (`verified: false`).
- **LY:** last year's same-quarter report date.
- **Closed-end fund (CEF):** a listed fund; its "earnings" date is a distribution report, not a business print, so Rule 2 has no mechanism.
- **AH:** after-hours trading price.
- **OI:** open interest, contracts open on that strike. Rule 7 needs 250+.
