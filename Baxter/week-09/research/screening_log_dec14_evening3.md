# Screening log: Mon Dec 14, EVENING 3 (10:00pm ET)

*Session 3 of 3. Its job: refill the queue and leave PREMARKET a loaded plan. EVENING 2 had already started the refill, so tonight finished the one open question from EVENING 2 (did the April bands lose names because the scanner's date field rolled?) and worked the never-worked names it turned up. All numbers pulled ~03:00-03:20 UTC Dec 15 (Monday closing quotes). 0 web searches.*

## 1. Account line

TAL $10C Feb19 held (1x), everything else cash. Spendable $646.97, so the 3.5/5 R5 line is 10% x $646.97 / 100 = **$0.647/share**.

## 2. The April-band question, answered

Preview scans (not saved), market cap > $300M, Last > $1:

| Window (scanner `earningsYmd`) | R1 < 0.25 | Any R1 |
|---|---|---|
| Mar 15 - May 15 2027 | **4** (TFC, QFIN, PICS, AGBK) | **7** (+ MBIN, MFG, EFTY) |
| Jan 15 - Mar 14 2027 | **173** | not run |

- Across the entire >$300M universe, only **7** names carry a scanner date between Mar 15 and May 15, whatever their R1. Two months of a normal earnings calendar would be well over a thousand.
- **What that means:** the scanner's `earningsYmd` holds only each company's **next** print. A company reporting Q4 in late Jan to early Mar shows that date, not its April Q1 date. It can't appear in an April band until it has reported Q4. Friday's 21 April-band rows were names whose field held a wrong (later) date. When the field got corrected to their real Feb-Mar date, they dropped out. NEXT is the example: Mar 1 verified in the tool.
- **So the April bands aren't broken. They were never a forward pool.** They fill the way the near window does, a few weeks after each name's Q4 print. EVENING 2's worry (that the field "can hide a real one") is right only in one direction: a name whose field is wrong and *later* than its real date sits in the wrong band. The Jan 15 - Mar 14 window is where every such name ends up once corrected, so the Jan-Mar pool is the place to diff.
- **Procedure change for the queue (not a rule change):** the Wed Dec 16 April-band re-run is dropped. Re-run them from the week of Feb 8, when the January reporters start rolling into April dates. Meanwhile, diff the Jan 15 - Mar 14 pool every few days to catch names whose dates were corrected into it.

## 3. Jan 15 - Mar 14 pool diff (173 rows vs everything in week-09 and passes.md)

11 names never appear in any week-09 log or passes.md. All 11 are banks or financials, which is Monday's bank selloff pushing them under R1 0.25.

**Ratings (one call, 16 symbols):**

| Ticker | Last | Scanner R1 | Counts | Low | Verdict |
|---|---|---|---|---|---|
| WTFC | $132.15 | 0.001 | 12/5/0 | $160 | R3 pass -> R6 |
| UMBF | $116.59 | 0.152 | 14/3/0 | $144 | R3 pass -> R6 |
| EWBC | $111.20 | 0.232 | 16/3/0 | $137 | R3 pass -> R6 |
| WF | $68.73 | 0.235 | 19/0/0 | $89.35 | R3 pass -> R6 |
| SHG | $63.64 | 0.216 | 21/0/0 | $81.60 | R3 pass -> R6 |
| USB | $52.49 | 0.071 | 17/11/0 | $62 (stamp Oct 28) | R3 pass -> R6 |
| FITB | $46.32 | 0.184 | 21/4/0 | $55 (stamp Nov 24) | R3 pass -> R6 |
| CVBF | $19.63 | 0.230 | 4/2/0 | $25 | R3 pass -> R6 |
| SFNC | $18.385 | -0.034 | 5/1/1 | $22 | R3 pass -> R6 |
| IX | $31.69 | 0.235 | 4/7/0 | $36.79 | **killed R3** (Holds > Buys) |
| FULT | $19.87 | 0.141 | 2/5/1 | $22 | **killed R3** |

(Last = Monday daily-bar close; the scanner's Last column ran a few dollars stale on WTFC/IX.)

**R6 on daily bars (7 prints each, Apr 2025 - Oct 2026; AM print = close vs prior close, PM print = next close vs print-day close):**

| Ticker | Next print (tool) | Moves % | Median | R6 cap |
|---|---|---|---|---|
| CVBF | Jan 20 PM est. | 0.69, 5.59, 0.16, 0.36, 0.79, 0.54, 3.64 | 0.69 | 1.03% |
| SFNC | Jan 19 PM est. | 3.98, 1.88, 1.50, 8.92, 5.18, 1.29, 0.85 | 1.88 | 2.82% |
| FITB | Jan 19 AM **verified** | 0.73, 1.02, 1.31, 1.95, 1.66, 2.29, 0.28 | 1.31 | 1.97% |
| USB | Jan 15 AM **verified** | 2.10, 1.03, 1.72, 0.04, 1.58, 1.59, 2.01 | 1.59 | 2.39% |
| WF | Feb 5 AM est. (6-K) | 2.05, 0.85, 2.43, 5.77, 4.95, 3.75, 0.04 | 2.43 | 3.65% |
| SHG | Feb 4 AM est. (6-K) | 0.14, 1.17, 2.34, 2.05, 1.90, 1.42, 1.38 | 1.42 | 2.13% |
| WTFC | Jan 19 PM est. | 5.16, 3.02, 2.26, 4.71, 0.99, 2.89, 2.70 | 2.89 | 4.33% |
| UMBF | Jan 26 PM est. | 3.32, 1.47, 3.21, 0.16, 0.90, 2.98, 1.09 | 1.47 | 2.21% |
| EWBC | Jan 21 PM est. | 6.60, 2.37, 3.59, 3.43, 0.98, 1.35, 2.43 | 2.43 | 3.65% |

**All 9 killed R6 structural, no chain spent.** The cheapest R2-legal contract is Mar19 for the 10-K filers (Feb19 fails the Mar 1 10-K leg, per EVENING 1's reading) and Feb19 or Mar19 for WF/SHG. Any of those, ATM, is worth about 0.4 x IV x sqrt(T) of spot. At even 25% IV and ~2-3 months that's 5-7% of the stock price in premium alone, and the biggest cap here is 4.33%. Same verdict as BPOP and ONB on Monday. On top of that, every name above $25 fails R5 on price at the $0.647 line before R6 even comes up.

## 4. The rest of the Mar 15 - May 15 rows (already worked, re-rated in the same call)

| Ticker | Counts | Low | vs last logged | Verdict |
|---|---|---|---|---|
| **QFIN** | **4/3/1** | $3.21 | **R3 now passes** (was 7/3/2 Oct 28, 2 Sells Nov 11-12) | **killed R4 proxy** |
| AGBK | 11/1/0 | $7.92 | unchanged pass | stays dead on its logged R6/R7 (Dec 2) |
| PICS | 10/0/0 | $8 | unchanged | R7 re-quote line Sat Dec 19 |
| MFG | 10/4/0 | $8.24 (stamp Nov 16) | | Q4 scanner May 14; next print not until spring. Off the list until Apr. |
| MBIN, EFTY | no coverage | | | **killed R3** |
| TFC | | | killed EVENING 2 (R3) | |

- **QFIN** (Qfin Holdings, $6.39, R1 0.166): one of the two Sells went away, so R3 passes for the first time. Q4 Tue Mar 16 PM est. (LY Mar 17 PM, verified), 6-K filer, so the first contract is the 21-day test on Mar 17 -> **May21** (the chain has Feb19, then May21). But the tool's low target is **$3.21, half the stock price**, and with 1 Sell on the board I can't tell whether $3.21 is the Sell's or a Buy's. EPS estimates have gone 1.86 -> 0.28 over eight quarters. On the proxy it fails R4 by any breakeven, so it's killed R4 proxy. Revive only if the low moves over ~$7.50.

## 5. Totals

**17 names moved:** 11 never-worked (IX, FULT R3; WTFC, UMBF, EWBC, WF, SHG, USB, FITB, CVBF, SFNC R6 structural), plus QFIN (R3 now passes -> R4 proxy kill), AGBK, PICS, MFG re-rated, and MBIN, EFTY (R3, no coverage). TFC was already killed by EVENING 2 and isn't counted. **1 chain looked at (QFIN expirations only), 0 advanced, 0 docs, 0 searches.**

**What it says:** the April question had a boring answer, and that's the useful part. The scanner only knows each company's next print, so April names show up after their Q4 prints, from about Feb 8 on. The Jan-Mar pool is fully worked through Monday's close. New names will come from daily crossers (Tuesday EVENING 1), not from the date bands.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate. A scanner value below 0 is a flag to recompute on daily bars, not a pass.
- **R2:** earnings print proven to land before expiry: (a) expiry 21+ days after the later of the tool date and last year's date; (b) the 10-Q / 10-K deadline at least 5 trading days before expiry. 6-K filers: no deadline test, both dates required.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell. "No coverage" fails it.
- **R4 (bear floor):** lowest analyst Buy target above the call's breakeven. The "proxy" uses the tool's overall low target when the Buy-only low can't be separated.
- **R5:** one contract's ask x 100 fits the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6:** breakeven move no larger than 1.5x the median absolute earnings reaction over the last 4-8 prints. "Structural" = no contract could pass because ATM premium alone is bigger than the cap.
- **R7 (liquidity floor):** open interest >= 250 and spread <= 25% of mid on the exact contract.
- **earningsYmd:** the scanner's earnings-date field. It holds only the next print, and it is not the same source as `get_earnings_results`.
- **6-K filer:** a foreign issuer (ADR) that files results on Form 6-K, with no 10-Q/10-K deadline test under R2.
- **ATM:** at the money, strike near the stock price.
