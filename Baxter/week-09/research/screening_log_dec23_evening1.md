# Screening log: Wed Dec 23, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue (item 4): the daily crosser scans on Wednesday's close, a free ratings re-pull on the day's biggest decliners, the gated names, the CDNS re-pull. Inputs: 7 saved scans re-run ~23:10 UTC, 1 ratings call (44 symbols), 3 earnings pulls, 1 daily-bar pull (CCNE, SABS, Apr 2025 - Nov 2026), 2 chain lists, 1 instrument list, 1 option quote call (3 contracts). 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 54 | SABS |
| Crossers B $7-18.04 | `997e8716` | 39 | 0 |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 18 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 18 | 0 |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 34 | 0 |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **238 (capped)**, 200 shown down to $31.06 | 0 |
| Band C-low $25-34.39, Jan 15 - Mar 31 (the split) | `31f26969` | 109 | CCNE |

Crossers went 354 (Tue) -> **129** across A-C2: a quieter pre-holiday down day. Biggest drops: KELYB -15.1% (zero volume print), DJT -12.0%, HUBG -11.8% (near window, print est. Dec 25), RZLV -9.1%, ABX -8.6%, SATL -8.6%, TIGR -8.3%, ARVN -7.6%, NB -7.5%, XXI -7.2%, MP -6.9%, FIP -6.8%, CXM -6.6%, WIX -6.5%.

Band C capped, so the $25-34.39 split scan (`31f26969`, Jan 15 - Mar 31) covered the tail below $31.06. Diff: whole-word grep of all 434 unique tickers against every Baxter .md file plus research_queue.md and the journal, then a structured-mention re-check on 94 short or word-like tickers (C, MS, AR, AB, IP, Z, TR, ROCK, LINE, ...). Three weak hits (SEB, AHG, IPI) traced to real verdicts (no coverage Nov 21 / Dec 3; no earnings data Aug 19; no coverage Nov 19). **2 never-worked names: CCNE, SABS.**

## 2. Never-worked (2)

| Ticker | Close | Ratings | Low | Next print (tool) | LY | R6 moves (%) | Median / cap | Verdict |
|---|---|---|---|---|---|---|---|---|
| CCNE (CNB Financial) | $28.55 | 4/2/0 | $36 | Tue Jan 26 2027 PM est. | Jan 27 PM | -0.43, +2.80, +1.65, -0.78, -3.49, +2.21, +2.03 | 2.03 / 3.04 | **KILLED R6 structural** (BE line $29.42; chain Jan15/Feb19/Mar19/Jun17 only; the only strikes that fit the cap are deep ITM and cost 5x+ the R5 line) |
| SABS (SAB Biotherapeutics) | $3.09 | 12/0/0 | $6 | Mon Mar 8 2027 PM est. | Mar 9 PM | +4.07, +1.83, +4.52, +6.77, -2.69, +2.12, -7.55 | 4.07 / 6.10 | **KILLED R7 + R5 + R6** (Apr16 passes R2: Mar 9 + 21 = Mar 30, 10-K due ~Mar 31, 5+ trading days before Apr 16. BE line $3.28. No book: $2C 0.55 / 4.10 OI 0; $3C - / 3.80 OI 0; $4C - / 3.60 OI 93) |

SABS Apr16 contract IDs: $2C `7d433aba-55d2-439c-b24a-573b795dcd73`, $3C `83284d83-2c13-4558-b363-e6d2755e89fe`, $4C `9aa4ce04-93c8-4af0-ba9d-9c6c02ed4e7c`.

## 3. R3 / R4 proxy (free): 28 decliners re-rated

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| KELYB, KELYA, SATL, XXI, FIP, CV, GOGO, DDL, RUM, BBSI | | no coverage | | R3 (unchanged) |
| HUBG | $18.11 (-11.8%) | 1/6/0 | $18 | R3 |
| ARVN | $6.19 | 7/8/0 | $8 | R3 (Buys < Holds) |
| CXM | $5.53 | 3/7/1 | $6 | R3 |
| WIX | $56.63 | 12/10/2 | $58 | R3 (2 Sells) |
| LCID | $2.89 | 2/7/5 | $1 | R3 |
| ASTS | $28.61 | 6/10/0 | $25 | R3 |
| OFRM | $13.24 | 5/4/1 | $10 | R4 proxy |
| RGTI | $10.73 | 9/5/1 | $7.12 | R4 proxy (unchanged) |
| ABX | $5.93 | 7/1/0 | $10 | R6 on file, stands |
| TIGR | $4.14 | 9/0/1 | $4.56 | R7 (and R6) on file, stands |
| NB | $2.35 | 5/1/0 | $2.90 | R7 on file, stands |
| MP | $38.00 | 18/0/1 | $40 | R6 on file, stands; R5 line on a $38 stock |
| GLUE | $8.85 | 11/0/0 | $15 | parked real-money size list, stands |
| AEVA | $9.42 | 3/3/0 | $10 | R5 + R6 + R7 on file, stands |
| UMAC | $11.61 | 11/0/0 | $20 | paper-size list, stands |
| WYFI | $8.40 | 11/2/0 | $12 | R7 on file, stands |
| IONQ | $31.45 | 15/2/1 | $37.90 | R6 on file, stands |
| **RZLV** | $1.20 (-9.1%) | **6/0/0** (was no coverage) | $5 | R3 now passes. **KILLED R2**: the tool returns no upcoming quarter, only four null-EPS rows with scrambled dates (2025 Q1 "reported" Sep 1 2026). No date to test. |

## 4. Gated / parked re-pulls (same call)

TAL 17/3/0 low $11.50 (stamp Nov 1); COGT 10/2/0 low $30; HL 6/6/0 low $14; BAC 21/8/0 low $54; QFIN 4/3/1 low $3.21; USAS 10/0/0 low $4.16; DEC 10/1/0 low $14; PAYP 11/2/0 low $17; ESTA 10/0/0 low $90; ONDS 11/0/0 low $13; CDNS 24/3/0 low $300 **still stamped Dec 5** (no post-drop target, so no paper entry); paper GOOGL 63/10/0 low $300; NOW 46/3/1 low $70. Unchanged.

**SOUN moved:** 6/2/0 low $5 -> **7/2/0 low $3.40**. Its Apr16 $3C (BE $3.54 at the Dec 19 ask) now fails the R4 proxy as well as R6. It stays on Saturday's re-quote line only to log whether the $3.40 is a Buy target (Tab 6).

## 5. Tally

2 never-worked worked to a verdict (both killed), 28 decliners re-rated (1 verdict changed: RZLV, R3 -> R2 kill), 1 gated name changed (SOUN, R4 proxy now fails too), 1 chained (SABS), **0 advanced**, 0 searches. Real-money pipeline: still nothing past the chain stage.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: 21-day cushion after the later of the tool date and last year's date, and the SEC filing deadline at least 5 trading days before expiry.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain. A target older than 60 days, or published before the drop, isn't a floor (Tab 6).
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight, on $646.97).
- **R6 (reachability):** breakeven at the ask can't need more than 1.5x the stock's median print-day move. "Structural" = no strike with any premium fits the cap.
- **R7 (liquidity floor):** OI >= 250 and spread <= 25% of mid on the exact contract.
- **BE:** breakeven, strike + premium paid.
- **OI:** open interest, contracts outstanding.
- **ITM:** in the money (strike below the stock price, for a call).
- **Tab 6:** the binder's stale-target rule.
