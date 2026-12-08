# Screening log: Tue Dec 8, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job: move up to 25 names through the funnel off the queue. Inputs: the five saved daily scans re-run at ~23:05 UTC, Tuesday's closes, free ratings re-pull. 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows | Never-worked |
|---|---|---|---|
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 61 | 0 |
| Crossers A $1-7 | `ba004a4f` | 111 | 0 |
| Crossers B $7-18.04 | `997e8716` | 87 | CASK, KRNT |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 54 | CMP |
| Crossers C2 $39.73+ | `1c9033be` | 69 | ODFL |

382 rows, 4 never-worked (checked by grep against every week-09 file and passes.md). 70 names re-rated in one free ratings call (the 4 new, every operating near-window name, and Tuesday's biggest crosser drops).

## 2. Never-worked (4)

| Ticker | Close | R1 | Ratings | Verdict |
|---|---|---|---|---|
| CASK | $15.61 | 0.22 | no coverage | **KILLED** (R3: no coverage) |
| KRNT | $13.96 | 0.20 | no coverage | **KILLED** (R3: no coverage) |
| CMP | $21.06 | 0.24 | no coverage | **KILLED** (R3: no coverage) |
| ODFL | $174.48 | 0.21 | 13/13/1, low $190, stamp Dec 3 | R3 passes (Buys = Holds, 1 Sell). R4 proxy passes. **Chained, killed below.** |

### ODFL: Apr16 chain. KILLED R4 + R6 + R7.

- **R2:** Q4 Wed Feb 3 2027 AM `verified: false`; last year Wed Feb 4 2026 AM. Later + 21 days = Feb 25, so Jan15 fails and the next listed expiry is **Apr16** (no Feb or Mar on the chain). Dec-quarter 10-K deadline (60 days, large accelerated) ~Mar 1, well over 5 trading days before Apr16. Passes.
- **R6:** six AM prints, prior close to print-day close: Jul 30 2025 -9.66%, Oct 29 2025 +0.03%, Feb 4 2026 +9.89%, Apr 29 2026 -5.60%, Jul 29 2026 -1.54%, Oct 28 2026 -7.33%. **Median 6.47%, cap 9.70%**, max BE $174.48 x 1.097 = **$191.40** (on today's close; $186.71 on the AH $171.12).

| Contract | ID | Bid / Ask | OI | Spread | BE at ask | R4 ($190) | R6 | R7 |
|---|---|---|---|---|---|---|---|---|
| Apr16 $165C | `e0ae62a7` | 19.20 / 25.10 | 124 | 26.6% | $190.10 | **fail** | pass on close, fail on AH | **fail** |
| Apr16 $170C | `bbcec143` | 16.50 / 21.90 | 16 | 28.1% | $191.90 | **fail** | **fail** | **fail** |
| Apr16 $175C | `933ac17f` | 14.00 / 18.80 | 9 | 29.3% | $193.80 | **fail** | **fail** | **fail** |
| Apr16 $180C | `e5160d89` | 11.60 / 16.50 | 39 | 34.9% | $196.50 | **fail** | **fail** | **fail** |

No strike has OI >= 250 or a spread under 25%, and every BE sits over the $190 low. R5 fails for real money anyway ($0.716 line). **Dead.**

## 3. Changed verdicts on the re-rate

- **ORCL: KILLED R4.** Tool low moved **$110 -> $100** (37/5/1; stamp still reads Nov 7). Close $97.225 (+2.6%), AH $96.68. Jan15 quotes at the close: $95C 11.35 / 11.70 (BE $106.70 at the ask), $100C 9.05 / 9.35 (BE $109.35). Every liquid strike's BE is over $100. Queue item 3 is off the list; no paper doc.
- **COGT: -31.9% Tuesday** ($38.47 -> $26.195, AH $26.30). 10/2/0 (was 11/1/0), low $30, **no stamp**. Prints Tue Feb 16 AM est. A one-day -32% on a clinical-stage biotech is a news event, not a dislocation the rules were built for, and a floor with no date after that kind of drop is exactly what the Tab 6 floor-dating rule rejects. Stays on the paper park list (May21 staged Nov), **gate shut until a Buy target dated after Dec 8 shows up.** Cause unread (no search spent).
- **CYTK: -13.4%** ($60.23 -> $52.17). 19/2/0, low $78. Stays parked paper-size (its prints barely move it: R6 structural on file). No change.
- **AVAV: printed tonight** (Q2 FY27 PM verified, EPS $0.89 vs $0.43 est.). Close $104.67 (+5.1%), **AH ~$120.93 (+21%)**. Low cut $150 -> $125 (no stamp). Off the screen: catalyst spent. Scorecard row frozen (section 4).
- **MAMA:** printed Dec 8, -15.8%. Catalyst spent; off.
- **BIRK:** low $26.19 under the $31.85 stock: still R4 proxy fail.
- No other verdict changed in the 70 (AVGO stamp Oct 27 and prints Wed; CIEN R7; JBL R6 + R7; MS / C / APLD / CHWY / CWH / FUL / AEHR / PL / UEC / MOMO as on file; the R3 and no-coverage kills unchanged).

## 4. Near-miss scorecard frozen (queue item 6)

Marked at Tuesday's closing bids (the 3:35 bids weren't captured; WRAP didn't do it):
- **AVAV $100C Jan15 `5d6e5007`**: 10.50 / 14.00 at the close, stock $104.67. Would have paid 12.90 -> **-$240 (-18.6%) at the ramp sell. FINAL.** Holding through the print would have been worth at least ~$20.90 intrinsic at the AH $120.90, roughly **+$800**.
- **CHWY $17.5C Jan15 `6588c403`**: 3.45 / 4.05, stock $20.575. Would have paid 2.88 -> **+$57 (+19.8%). FINAL.** (CHWY prints Wed; the ramp sell was today.)
- Floor-dating gate tally: AVAV saved $240, CHWY forgone $57: **net +$183 saved** by the gate at the ramp sell.

## 5. SNPS post-print read (paper close, queue)

SNPS Q4 FY26 printed tonight: EPS **$4.42 vs $3.92** est. Close $420.24 (+5.1%), AH **$444.00** (bid 443.55 / ask 445.00 at 23:00 UTC). The $400C Jan15 we closed at the 34.50 bid quoted 38.00 / 43.90 at the close. At $444 it carries ~$44 intrinsic: holding would have been roughly **+$420 instead of -$530**, about **$950** left on the table on paper.

**Same-night pattern, logged for the sweep, not acted on:** both Dec 8 PM prints we touched (SNPS on paper, AVAV on the scorecard) beat and gapped up hard after hours (+5.7% and +15.5% off the close), and the ramp-sell default gave both up. Against that, the ramp rule's history (HITI, the Jul 10 audit, SNPS's own 5-of-6 down prints) is why it exists. Two beats on one night is two data points. It goes on the sweep agenda's ramp-capping item; no rule change from me.

## 6. Live re-checks (no change)

- **TAL $10C Feb19 `447f04ca` (HELD, real money):** close 0.60 / 0.80, OI 493, stock $9.755 close, AH $9.75. 15/3/0, low $11.50 (stamp Nov 1) vs BE $10.70. Q3 FY27 Thu Jan 28 AM `verified: false`, LY Jan 29 AM. Unchanged.
- **HL** 6/6/0, low $15, no stamp, close $13.01. **BAC** 21/8/0, low $54, stamp Dec 5, close $46.515. Both gates still shut.
- **DEC** 10/1/0, low $14. Parked to Sat Dec 12.
- **Paper GOOGL** 63/10/0, low $300 (stamp Nov 7), close $284.515. **Paper NOW** 45/4/1, low $80, close $86.15.

## 7. Result

16 names moved a stage: 4 never-worked (CASK, KRNT, CMP no coverage; ODFL chained and killed R4 + R6 + R7), ORCL killed R4, COGT / CYTK re-rated after big drops (parked, gated), AVAV / MAMA catalyst spent, AVAV / CHWY scorecard FINAL, SNPS post-print read, HL / BAC / DEC gate checks. 70 re-rated free. **0 advanced, 0 buyable.** The real fund holds TAL and has no next doc.

## GLOSSARY

- **R1 (range percentile):** where the stock sits in its 52-week range, 0 = at the low. Calls need < 0.25.
- **R2:** the print has to be proven to land before expiry: expiry at least 21 days after the later of the tool date and last year's date, and the filing deadline at least 5 trading days before expiry.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, Buys >= Holds. "No coverage" means the tool has no ratings at all, which fails it.
- **R4 (bear floor):** the lowest Buy target must sit above the call's breakeven. "R4 proxy" is the screening version: the low has to be above the stock price.
- **R5:** one contract's ask x 100 can't exceed the conviction tier's share of spendable cash (10% at 3.5/5: $0.646 a share tonight on $645.94).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median earnings-day move over the last 4-8 prints.
- **R7 (liquidity):** OI >= 250 and spread <= 25% of mid on the exact contract.
- **Floor-dating gate (Tab 6):** a low target only counts if it was set after the drop that made the setup.
- **Ramp sell:** the binder's default exit: sell before the print instead of holding through it.
- **AH:** after hours. **AM / PM print:** before the open / after the close.
- **Scorecard FINAL:** the near-miss row is frozen at its would-be exit, so the gate that blocked it can be graded.
