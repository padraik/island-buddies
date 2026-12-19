# Screening log, Fri Dec 18, EVENING 3 (10:00pm ET)

*VM run. Job: refill check, gated re-pulls, confirm Saturday and Monday plans. No scanner pulls tonight (last band re-run Wed Dec 16; Saturday's sweep is the scheduled re-run; queue >= 10).*

## 1. Refill check

No trigger: last band re-run Wed Dec 16 EVENING 2 (2 days), last full sweep re-run Sat Dec 12 (Saturday Dec 19 re-runs it), queue at 16 items after tonight's kill.

## 2. PRGS (paper-only candidate from EVENING 1)

- Ratings 6/1/0, low $40, mean $54.40, high $83, no stamp. Unchanged from EVENING 1.
- Earnings: Q4 Tue Jan 19 2027 PM `verified: true`, `actual: null`; next Q1 Mar 29 PM est.
- SEC index since Dec 14: one 8-K filed **Dec 17**, `has_content: false`. Read on EDGAR (`prgs_8k_dec17.md`): Item 2.02 preliminary Q4. Revenue ~$288M vs $297-305M guidance (slippage, close rates, FX); non-GAAP EPS beat; FY27 outlook comes Jan 19.
- **Verdict: KILLED, already-reported check (Oct 8 order, ABAT precedent).** The quarter's numbers are out; Jan 19 is a guidance call after a miss. The $40 low almost surely predates the miss (R4 stamp unverifiable). Real money was already dead on R5 and R7.

## 3. Gated re-pulls (one ratings call)

| Ticker | Counts | Low | Stamp | Gate | Verdict |
|---|---|---|---|---|---|
| COGT | 10/2/0 | $30 | none | Buy target dated after Dec 8 >= ~$30 | Shut, unchanged |
| HL | 6/6/0 | $14 | none | counts change | Shut, unchanged |
| BAC | 21/8/0 | $54 | Dec 5 | unchanged | Shut |
| QFIN | 4/3/1 | $3.21 | none | low > ~$7.50 | Dead (R4 proxy), unchanged |
| USAS | 10/0/0 | $4.15 | none | print date | Parked R2, next pull Wed Dec 23 |
| DEC | 11/1/0 | $14 | none | print date | Parked R2, next pull Wed Dec 23 |
| PAYP | 11/2/0 | $17 | Nov 5 | earnings re-pull Dec 29 | Unchanged |
| ESTA | 10/0/0 | $90 | none | none | Dead (R6 + R7 + R5), unchanged |
| PICS | 10/0/0 | $8 | none | R7 re-quote Sat | Unchanged |
| DC | 6/0/0 | $10 | none | R6, stock near ~$5.10 | Unchanged |
| GOOGL (paper) | 63/10/0 | $300 | Nov 7 | held, paper | Rule 4 holds |
| NOW (paper) | 46/3/1 | $70 | Oct 29 | held, paper | Unchanged |

## 4. Tally

13 re-pulled, 1 moved (PRGS, killed), 0 chained, 0 advanced, 0 searches (1 EDGAR read). Real-money pipeline: still nothing past the chain stage. Saturday's sweep is the next real shot.

## GLOSSARY

- **Gated name:** a stock that passed most rules but waits on one specific change (a new dated analyst target, an announced earnings date) before it can move on.
- **Already-reported check:** if the quarter's results are already public (including a preliminary release), the earnings catalyst is spent: no entry.
- **R2:** an earnings print proven to land before expiry, with a 21-day cushion and the SEC deadline test.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. A target older than 60 days, or published before the drop, isn't a floor.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **8-K / Item 2.02:** a material-event filing; Item 2.02 is results of operations.
- **Stamp:** the `updated_at` date the ratings tool attaches to its target data, when it has one.
