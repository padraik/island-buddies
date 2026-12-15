# Screening log: Mon Dec 14, EVENING 2 (8:00pm ET)

*Session 2 of 3. Session 2's job is research docs for names past the chain stage. Nothing real-money or paper is past the chain stage, so there's no doc to write, and the session started EVENING 3's refill early: the April bands, the IPO re-look dates, a re-rate of the parked and gated names, and the Rule 2 10-K-leg audit that EVENING 1 flagged. All numbers pulled ~01:00-01:10 UTC Dec 15 (Monday closing quotes). 0 web searches.*

## 1. Account line

TAL $10C Feb19 held (1x), everything else cash. Spendable $646.97, so the 3.5/5 R5 line is 10% x $646.97 / 100 = **$0.647/share**.

## 2. April bands (cap > $300M, prints Apr 1-30 2027, R1 < 0.25)

| Band | Scan | Rows | vs Dec 11 |
|---|---|---|---|
| $1-25 | `42772e1a` | **0** | **-21** |
| $25+ | `f6919fee` | 1 (TFC) | +1 |

- **The $1-25 band emptied without the names moving.** Spot checks on four of Friday's 21: NEXT closed $5.74 (it was $5.8 area Friday, still near its low) and the tool has its Q4 on **Mar 1 AM, verified**. MAMA $8.92, with its last print Dec 8 and no upcoming date in the tool. INFQ $8.48, Q4 Feb 28 PM est. MIY $11.26. None of them left the bottom quartile by price. **My read: the scanner's `earningsYmd` field rolled.** It was carrying an April date for names whose next print the tool puts in Feb-Mar, and that has now been corrected or shifted. This is unverified, since I only spot-checked four of the 21.
- **TFC** (Truist, $41.16, scanner R1 -0.043, scanner print Apr 16): the tool has Q4 on **Wed Jan 20 2027 AM, verified**, so the scanner's April date is the quarter after next. The same field drift again. Ratings **10/11/5**, low $43 (stamp Dec 5). **Killed R3** (5 Sells; Holds outnumber Buys). Banks are R6-structural anyway (EVENING 1).
- **What it means for the refill:** the April bands can't be trusted as a print-date filter right now. Wednesday's re-run should confirm each row's date with `get_earnings_results` before reading anything into a row count.

## 3. IPO re-look list: print counts (R6 needs 4+ prints)

| Ticker | Prints so far | Next print (tool) | 4th print lands |
|---|---|---|---|
| RMIX | 3 | Thu Feb 11 AM est. | Feb 11 |
| ODTX | 3 | Fri Feb 12 PM est. | Feb 12 |
| MAIR | 3 | Sun Feb 14 AM est. (weekend date, so it's a placeholder) | ~Feb 15 |
| FRVO | 3 | Fri Feb 19 AM est. | Feb 19 |
| XE | 3 | Sun Feb 21 PM est. (weekend placeholder) | ~Feb 22 |
| KLRA | 3 | Tue Feb 23 PM est. | Feb 23 |
| PAYP | 3 | **Mon Dec 28 AM est.**, then Feb 14 | **Dec 28 if real** |
| INFQ | 2 | Sun Feb 28 PM est. | ~May |
| CSQR | 2 | Sat Feb 20 PM est. | ~May |
| KARD | 2 | Mon Feb 22 PM est. | ~May |
| INIO | 2 | Wed Feb 17 AM est. | ~May |
| SIND | 2 | Mon Feb 22 PM est. | ~May |
| TRLV | 2 | Wed Feb 10 AM est. | ~May |
| VYLR | 1 | Sun Feb 7 AM est. | ~Aug |

- None of them is workable before mid-February. Once a name gets its 4th print, the play would be the print after that (May), so these are spring names. The six 3-print names get re-looked the week of Feb 22.
- **PAYP anomaly:** the tool lists two upcoming quarters, a "Q3" on Dec 28 (unverified) and a Q4 on Feb 14. Its last print was Nov 3. A print eight weeks after the last one doesn't fit its cadence, so I read Dec 28 as a phantom. Re-pull Tue Dec 29. If Dec 28 actually reports, PAYP has 4 prints and moves up the list.

## 4. Parked and gated re-rates (free, one ratings call)

| Name | Counts | Low | vs last | Verdict |
|---|---|---|---|---|
| USAS | 10/0/0 | $4.91 | unchanged | parked R2, pull Wed Dec 16 |
| DEC | 11/1/0 | $14 | unchanged | parked R2, pull Wed Dec 16 |
| COGT | 10/2/0 | $30 | unchanged | gate shut |
| HL | 6/6/0 | $14 | unchanged | gate shut |
| BAC | 21/8/0 | $54 (stamp Dec 5) | unchanged | gate shut |
| PICS | 10/0/0 | $8 | unchanged | R7 re-quote line Sat Dec 19 |
| NEXT | 3/3/0 | $7.50 | unchanged | stays dead (R6) |
| MAMA | 9/0/0 | $12 | unchanged | stays dead (no date; R4/R5/R7 chain) |
| INFQ | 6/1/0 | $12 | unchanged | under 4 prints |

## 5. Rule 2 10-K-leg audit (EVENING 1 flag)

The question: did any earlier "Feb19 passes R2" verdict on a Q4 (calendar-year) reporter skip leg (b), which requires the 10-K deadline (Mar 1 for large accelerated filers) at least 5 trading days before expiry?

- **Live and gated names:** BAC was put on Mar19 on Dec 3 with the note "Feb19 fails the 10-K backstop, Mar 1". HL was on Mar19 on Dec 2 ("10-K due ~Mar 1"). COGT, USAS and DEC are gated or parked on other grounds. **Nothing live rests on a Feb19 that fails leg (b).**
- **Paper book:** GOOGL $200C Mar19 (Q4 Feb 3 PM est.) and NOW $70C Mar19 (Q4 Jan 27 PM est.). The 10-K is due Mon Mar 1 2027, 14 trading days before Mar 19. **Both pass.**
- **Real money:** TAL is a 6-K filer (no deadline test, both dates required: Jan 28 est., LY Jan 29, Feb 19 expiry, 21+ days after the later date). Not affected.
- Dead names: not re-audited. A wrong R2 pass on a name already killed on another rule changes nothing.

## 6. Totals

**22 names moved** (TFC new; 14 IPO names dated; 7 parked/gated re-rated: USAS, DEC, COGT, HL, BAC, PICS, plus the 3 April-band spot checks NEXT, MAMA, INFQ counted once), **0 chained, 0 advanced, 0 docs, 0 searches.** One new kill: **TFC (R3)**. The optional NOW search was skipped: it's paper, the $80 low is the inferred Sell and not a Buy floor, and no answer would change a decision.

**What it says:** the pipeline is dry until January. The April bands are unreliable as a date filter right now, the IPO names are spring names, and every parked or gated name sits exactly where it sat Friday. That's the honest read: the next real candidate most likely comes from Tuesday's crossers, or from the April bands once the scanner's dates settle.

## GLOSSARY

- **R1 (range percentile):** (price - 52-week low) / (52-week high - 52-week low). Under 0.25 = calls candidate. A scanner value below 0 is a flag to recompute on daily bars, not a pass.
- **R2:** earnings print proven to land before expiry: (a) expiry 21+ days after the later of the tool date and last year's date; (b) the 10-Q / 10-K deadline at least 5 trading days before expiry. 6-K filers: no deadline test, both dates required.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell. "No coverage" fails it.
- **R4 (bear floor):** lowest analyst Buy target above the call's breakeven.
- **R5:** one contract's ask x 100 fits the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6:** breakeven move no larger than 1.5x the median absolute earnings reaction over the last 4-8 prints. Needs 4+ prints ("R6 unverifiable" below that).
- **R7 (liquidity floor):** open interest >= 250 and spread <= 25% of mid on the exact contract.
- **earningsYmd:** the scanner's earnings-date field. It is not the same source as `get_earnings_results`, and tonight they disagree.
- **Gate shut:** a paper candidate waiting on a dated analyst floor before it can enter.
- **Phantom date:** an estimated earnings date that doesn't fit the company's reporting cadence.
