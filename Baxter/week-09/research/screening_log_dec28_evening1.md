# Screening log: Mon Dec 28, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Monday's close (item 4), a free ratings re-pull on the day's biggest decliners, the gated names, the eight missing R7 instrument IDs (Saturday's add), USAS / DEC date pulls (item 5), and the Monday passes.md un-staling. Inputs: 5 saved scans re-run ~23:05 UTC, 2 ratings calls (12 + 25 symbols), 4 earnings pulls, 1 daily-bar pull (FDMT, May 2025 - Nov 2026), 1 chain list, 9 instrument lookups, 2 option-quote calls (3 + 10 contracts), 1 equity-quote call. 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 97 | 0 |
| Crossers B $7-18.04 | `997e8716` | 78 | 1 (FDMT) |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 51 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 54 | 0 |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 26 | 0 |
| Band C $25-100 | `c12d4877` | **not run tonight** | |

**Band C was not re-run.** Saturday's full sweep ran it (plus the `31f26969` split) on Thursday's close two days ago with 0 never-worked names, and the four crosser scans already catch any name that fell into the bottom quartile today on a 1.5%+ drop. A name that drifted in on a smaller move would be missed, so the re-run goes to EVENING 2 (it has no doc to write).

Crossers went 117 (Thu) -> 280 across A-C2. The first full session after Christmas was a broad down day: China ADRs (BILI -7.8%, LU -10.8%, KC -6.5%, XPEV -5.7%, NIO -4.5%, BIDU -3.9%, QFIN -7.9%), crypto-linked (DJT -9.2%, XXI -5.7%, MSTR -3.4%, COIN -3.5%), space (LUNR -5.8%, ASTS -4.4%, RKLB -3.9%, BKSY -4.5%), mREITs (TRTX -7.5%, IVR -5.5%). Single-name events: **PDX -17.6%** (PIMCO closed-end fund, R1 -0.48, below its 52-week low), **DJCO -5.7%**, **DAVE -6.6%**.

Diff: whole-word grep of all 306 tickers against every Baxter .md file plus research_queue.md and the journal. **2 never-worked names: FDMT, PDX.** Every other ticker has a verdict on file.

## 2. R3 / R4 proxy (free)

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| **FDMT** | $9.10 (-4.0%) | 11/1/0 | $18 (1.98x), no stamp | to R2 |
| **PDX** | $16.64 (-17.6%) | no coverage | | **KILLED R3** (closed-end fund) |
| LU, DJT, PHOE, PSIX, XXI, DJCO, GYRE, IVR | | no coverage | | R3 (unchanged) |
| GT | $2.94 | 2/6/1 | $4 | R3 (unchanged) |
| PROK | $1.18 | 4/1/1 | $1.00 | R4 proxy (low under price) |
| XPEV | $9.08 | 19/5/4 | $7.96 | R3 (4 Sells) + R4 proxy |
| BILI | $12.34 | 39/2/0 | $11.35 (Dec 3) | R4 proxy (low under price) |
| QFIN | $6.64 | 4/3/1 | $3.21 | R4 proxy (unchanged kill) |
| CINT, TRTX, EVEX, DAVE, KC, LUNR, PONY, WRBY, WYFI, LEGN | | proxy passes | | earlier verdicts stand (KC, LUNR, PONY R6; DAVE R6 + R7; WRBY R4 + R5 Dec 10; WYFI R7; CINT, TRTX, EVEX, LEGN worked Oct, structural) |

Gated / parked re-pulls (same calls): HL 5/6/0 low $14; COGT 10/2/0 low $30; BAC 21/8/0 low $54 (stamp Dec 5); QFIN as above; DEC 10/1/0 low $14; USAS 10/0/0 low $4.158; PAYP 11/2/0 low $17 (stamp Nov 5); SOUN 7/2/0 low $3.40; ONDS 11/0/0 low $13. Paper: GOOGL 62/10/0 low $280.25 (stamp Nov 7; was $300 at WRAP, see note); NOW 45/3/1 low $70 (Oct 29). **No gate opens.**

*Note on GOOGL:* the tool's low read $300 at today's 4:15 WRAP and $280.25 tonight, same Nov 7 stamp. Paper BE is $285.95, so the paper position's Rule 4 floor now reads $5.70 under breakeven. The odd number ($280.2533, not a round target) looks like a currency-converted target or a data artifact, so one read doesn't close anything. Paper only: EVENING 2 and PREMARKET re-pull it; if PREMARKET still reads under $285.95, OPEN closes the paper position at the bid (Tab 4a).

## 3. R2 and dates

- **FDMT:** Q4 2026 **Mar 17 2027 PM**, `verified: false`; last year Mar 18 PM. Later date Mar 18 + 21 = Apr 8, so **Apr16** is the first passing expiry (10-K deadline ~Mar 16 for a large filer, well before). Passes R2 on Apr16.
- **USAS:** tool shows no upcoming quarter (last Q3 Nov 13 2026). Still parked R2. Next pull Mon Jan 4.
- **DEC:** tool shows no upcoming quarter (last Q3 Nov 4 2026 PM). Still parked R2. Next pull Mon Jan 4.

## 4. FDMT: R6 and chain

Print-day moves (close before -> close after, by timing):

| Print | Timing | Before | After | Move |
|---|---|---|---|---|
| May 8 2025 | PM | 3.24 | 3.08 | 4.94% |
| Aug 11 2025 | AM | 5.63 | 5.53 | 1.78% |
| Nov 10 2025 | AM | 10.50 | 10.17 | 3.14% |
| Mar 18 2026 | PM | 8.56 | 8.98 | 4.91% |
| May 7 2026 | PM | 9.93 | 10.14 | 2.11% |
| Aug 13 2026 | PM | 11.65 | 12.19 | 4.64% |
| Nov 12 2026 | PM | 12.115 | 12.23 | 0.95% |

Median 3.14%, R6 cap 4.71%: breakeven can't be above ~$9.53 on a $9.10 stock. A clinical-stage biotech whose prints don't move it; its catalysts are trial readouts, which Rule 2 doesn't count.

Apr16 calls (closing book, Dec 28):

| Strike | Bid / Ask | OI | BE at ask | Move needed |
|---|---|---|---|---|
| $8C | 1.50 / 4.90 | 3 | $12.90 | +41.8% |
| $9C | 0.75 / 4.90 | 0 | $13.90 | +52.7% |
| $10C | 0.90 / 4.90 | 1 | $14.90 | +63.7% |

**FDMT KILLED R6 + R5 + R7.** No real book (placeholder $4.90 asks, OI 0-3), and even at the mid ($2.83-3.20) no strike reaches breakeven inside 4.71%. Structural: the print doesn't move the stock.

## 5. R7 re-quote line (queue item 10), full IDs resolved

Saturday's add asked for full instrument IDs; resolved tonight and quoted on Monday's closing book (the first full-day book since Dec 23, so a pass could count):

| Contract | Full ID | Stock | Bid / Ask | Spread % mid | OI | R7 | R5 (3.5/5 $0.647, lock $1.00) |
|---|---|---|---|---|---|---|---|
| FUBO May21 $7C | `d0223bbd-8e54-4782-910a-759ea688b34c` | $6.34 (+10.3%) | 0.90 / 1.35 | 40% | 641 | fail (spread) | fail |
| ALHC May21 $7.5C | `f09966ce-b4ec-4be9-89fd-d2f5163d5179` | $6.95 | 0.65 / 1.50 | 79% | 144 | fail | fail |
| PUMP Mar19 $7.5C | `d4bc10d0-e35b-4923-abb4-c207416e5537` | $7.035 | 0.50 / 0.90 | 57% | 350 | fail (spread) | over 3.5/5, under lock |
| WVE Apr16 $3C | `7d420d0f-bd69-4e3b-9142-406a3e6dcd3c` | $2.577 | 0.25 / 1.05 | 123% | 9 | fail | fail |
| SANA Apr16 $2.5C | `efbef8c6-45b3-4644-bc4d-028e0644a4ad` | $2.54 | 0.45 / 1.30 | 97% | 598 | fail (spread) | fail |
| CTMX May21 $2C | `b026e6dc-59f9-4bd9-97f6-2c445de6cf86` | $2.02 | 0.15 / 1.15 | 154% | 254 | fail (spread) | fail |
| ALLO May21 $1C | `c199dd02-a48f-46ac-9104-a86901395811` | $0.732 | 0.10 / 0.35 | 111% | 1,278 | fail (spread) | pass |
| ZURA Jun17 $1C | `2c109ace-53ea-4dd8-8d8a-89a9642548c6` | $0.927 | 0.15 / 0.60 | 120% | 2,857 | fail (spread) | pass |
| PICS May21 $5C | `792c32a5-8b7e-4449-8a9b-abbae89bae2c` | $5.075 | 0.80 / 1.20 | 40% | 63 | fail | fail |
| ONDS Apr16 $4C | `41f06f57-698c-4bca-a30d-a1ff412c1428` | $4.945 | 1.45 / 1.66 | 13.5% | 5,873 | **pass** | **fail** (1.66 vs 1.00 lock) |

ONDS Apr16 $4C on R6: at the ask, BE $5.66 = +14.5% vs the 13.2% cap (fails by 1.3 points); at the mid, BE $5.555 = +12.3% (passes). R5 kills it either way. Everything else still dies on R7 spread. **0 advanced.** SOUN wasn't re-quoted (its kill is R6 + R4 proxy, not R7; low still $3.40).

## 6. Summary

306 tickers diffed, 2 never-worked (FDMT killed R6 + R5 + R7; PDX killed R3), 23 decliners re-rated free (no verdict changed), 12 gated re-pulls (no gate opens), 10 R7 re-quotes (0 pass both R5 and R7), 8 IDs resolved, USAS / DEC still no date. **0 advanced, 0 docs for EVENING 2.**

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) the SEC filing deadline for that quarter at least 5 trading days before expiry. 6-K filers (foreign issuers) need both dates.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain. A target older than 60 days, or published before the drop, isn't a floor.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight), and never above $1.00/share until the unlock milestone.
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid.
- **OI (open interest):** contracts currently open on that strike; updated overnight.
- **Re-rate pull:** a free ratings call on names already worked, to catch a changed rating count or target after a big move.
- **Closed-end fund:** a pooled fund that trades like a stock (PDX); no analyst coverage, so it can't pass R3.
- **Capped band:** the scanner returns at most 200 rows; a band showing more has hidden rows, found by narrowing the price range (a split).
