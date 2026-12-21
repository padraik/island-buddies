# Screening log: Mon Dec 21, 2026, EVENING 1 (6:00pm ET, VM)

*Session 1 of 3. Job from the queue: the daily crosser scans on Monday's close, a free ratings re-pull on the day's biggest decliners, the gated names, and the Monday passes.md un-staling. Inputs: 6 saved scans re-run ~23:05 UTC, 1 preview split for the capped band, 2 ratings calls (12 + 25 symbols), 3 earnings pulls, 1 daily-bar pull (STTK, VKTX, Apr 2025 - Dec 18 2026), 1 chain list, 1 instrument list, 4 option quotes, 1 quote call. 0 web searches.*

## 1. Scans re-run

| Scan | ID | Rows (total) | Never-worked |
|---|---|---|---|
| Crossers A $1-7 | `ba004a4f` | 63 | 1 (STTK) |
| Crossers B $7-18.04 | `997e8716` | 41 | 0 |
| Crossers C1 $18.04-39.73 | `3a2b6e3f` | 41 | 0 |
| Crossers C2 $39.73+ | `1c9033be` | 51 | 0 |
| Near window (prints Dec 2 - Jan 14) | `4ce5f377` | 37 | 0 |
| Band C $25-100, Jan 15 - Feb 12 | `c12d4877` | **253 (capped)**, 200 shown down to $32.69 | 0 |
| Band C split, $25-32.69 (preview, not saved) | | 54 | 0 |

Crossers went 172 (Fri) -> 196 across A-C2. Monday's decliners were bitcoin miners and crypto (MARA -8.9%, CLSK -6.4%, BTDR -8.3%, WULF -7.7%, CIFR -6.1%, HUT -5.2%, CSHR -7.3%), semi equipment again (AMAT, LRCX, KLAC, ONTO, NVMI, ACMR, UCTT, ICHR), and retail (BBWI -6.8%, FIVE -6.2%, M -5.3%, GAP -5.0%, RH -6.9%). Single-name events: **VKTX -27.7%** ($38.78 -> $28.03), **HEPS -37.3%**, IEP -12.6%, FMC -11.1%, OIO -14.0%, ALMS -10.5%.

Diff: whole-word grep of all 418 tickers against every Baxter .md file plus research_queue.md and the journal. **1 never-worked name: STTK.** Every other ticker has a verdict on file.

## 2. R3 / R4 proxy (free)

Never-worked plus a re-rate pull on the day's big decliners (a -10% day can move a target or a rating count):

| Ticker | Close | Ratings | Low | Verdict |
|---|---|---|---|---|
| STTK | $4.105 (-3.4%) | 11/0/0 | $14 (3.4x) | to R2 |
| VKTX | $28.03 (-27.7%) | 17/3/0 | $34 (1.21x), no stamp | to R2 (floor almost certainly pre-drop, see 4) |
| HEPS, IEP, OIO, HY, BWAY, CSHR, DJT | | no coverage | | R3 (unchanged) |
| FMC | $3.62 | 2/13/2 | $4 | R3 (unchanged) |
| MARA | $4.59 | 8/6/3 | $3 | R3 (3 Sells; unchanged verdict) |
| BBWI 6/12/2, RH 3/18/2, M 5/7/2 | | | | R3 (unchanged) |
| NBIS | $99.35 | 19/9/1 | $84 | R4 proxy (low under price) |
| FIVE | $182.91 | 22/9/1 | $235, stamp **2023-06-28** | stale target (Tab 6); verdict on file stands |
| CLSK, BTDR, WYFI, OCS, GLUE, ALMS, WULF, GPCR, TECX | | proxy passes | | earlier structural verdicts stand (CLSK, BTDR, GLUE R6; WULF R5 + R6; ALMS, WYFI R7; OCS, GPCR, TECX worked through the Apr16/May21 staging in week-09) |

Gated / parked re-pulls (same calls): HL 6/6/0 low $14; COGT 10/2/0 low $30; BAC 21/8/0 low $54 (stamp Dec 5); QFIN 4/3/1 low $3.21; DEC 11/1/0 low $14; USAS 10/0/0 low $4.15; PAYP 11/2/0 low $17 (stamp Nov 5); ESTA 10/0/0 low $90; SOUN 6/2/0 low $5. Paper: GOOGL 62/10/0 low $300 (Nov 7); NOW 46/3/1 low $70 (Oct 29). **Nothing changed. No gate opens.**

## 3. R2

| Ticker | Next print (tool) | LY | Listed expiries | First expiry passing R2 | Verdict |
|---|---|---|---|---|---|
| STTK | Thu Mar 4 2027 AM est. | Mar 5 | Jan15, Feb19, Mar19, Jun17 | **Jun17** (Mar 5 + 21 = Mar 26, Mar19 fails; no Apr/May listed) | to R6 |
| VKTX | Wed Feb 10 2027 PM est. | Feb 11 | | Mar19 (Feb 11 + 21 = Mar 4; 10-K due ~Mar 1) | to R6 |

## 4. R6 on daily bars (absolute print-day moves; AM prints: prior close to print-day close; PM prints: print-day close to next close)

| Ticker | Moves (%) | Median | Cap (1.5x) | Verdict |
|---|---|---|---|---|
| VKTX | -0.50, +0.30, +7.96, +6.80, -0.48, -0.96, +5.91 | 0.96 | 1.44 | **KILLED** R6 structural (no call with premium fits 1.44%). Today's -27.7% was a non-earnings event; the $34 low is very likely a pre-drop target too (Tab 6). |
| STTK | -7.81, +6.13, -3.92, +7.82, -6.29, +0.56, -12.82 | 6.29 | 9.44 | to the chain (BE line $4.49 on the $4.105 close) |

## 5. Chained (1): dead

R5 line for real money: 10% x $646.97 reserve / 100 = **$0.647** (3.5/5 tier).

### STTK (Shattuck Labs): Jun17. KILLED R7 + R5 + R6.
Stock $4.105 regular close ($3.88 after hours). R6 line: breakeven <= $4.49.

| Contract | ID | Bid / Ask | OI | BE at ask | Verdict |
|---|---|---|---|---|---|
| Jun17 $2C | `f3b5d218` | 0.10 / 4.90 | 0 | $6.90 | R5, R6, R7 |
| Jun17 $3C | `adcf7fd8` | 0.50 / 4.90 | 0 | $7.90 | R5, R6, R7 |
| Jun17 $4C | `eb5ff037` | 0.00 / 4.50 | 200 | $8.50 | R5, R6, R7 |
| Jun17 $5C | `2f70ec63` | 0.00 / 4.20 | 4 | $9.20 | R5, R6, R7 |

No market: placeholder asks of $4.20-4.90 on a $4 stock, zero or token bids, OI 0-200. Even a real book couldn't help: six months of time value on a 9.4% reachability cap. Not close.

## 6. Tally

25 moved (STTK never-worked, to the chain; VKTX re-worked to R6; 23 decliners re-rated, no verdict changed) plus 11 gated re-pulls, 1 chained, 0 advanced, 0 searches. Real-money pipeline: still nothing past the chain stage. passes.md un-staled (Monday): Keep Watching empty; NIO $3C Dec18 expired worthless ($2.67 Dec 18 close), scorecard row FINAL.

## GLOSSARY

- **Crosser:** a stock that fell into the bottom quarter of its 52-week range on the day the scan ran.
- **R1 (range percentile):** where the stock sits in its 52-week range. 0 = at the low, 1 = at the high. Calls need the bottom 20-25%.
- **R2:** an earnings print proven to land before expiry: (a) 21-day cushion after the later of the tool date and last year's date, and (b) the SEC filing deadline for that quarter at least 5 trading days before expiry. 6-K filers (foreign issuers) need both dates.
- **R3:** at least 3 Buys, Buys at least equal to Holds, at most 1 Sell.
- **R4 (bear floor):** lowest Buy target above the call's breakeven. "R4 proxy" = low target vs the stock price, before any chain. A target older than 60 days, or published before the drop, isn't a floor.
- **R5 (chain filter):** one contract's ask x 100 must fit the conviction tier's share of reserve ($0.647/share at 3.5/5 tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints.
- **R7 (liquidity floor):** open interest at least 250 and spread no more than 25% of mid.
- **Breakeven (BE):** strike plus premium paid.
- **OI (open interest):** contracts currently open on that strike; updated overnight.
- **Re-rate pull:** a free ratings call on names already worked, to catch a changed rating count or target after a big move.
- **Capped band:** the scanner returns at most 200 rows; a band showing more has hidden rows, found by narrowing the price range (a split).
