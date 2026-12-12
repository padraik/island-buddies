# SCREENING LOG: Fri Dec 11, 2026, EVENING 2 (8:00pm ET, VM)

*Session 2 of 3. All Robinhood numbers pulled ~01:00-01:40 UTC Dec 12 (Friday closes; scanner prices are after-hours all-day trades). 0 web searches.*

## 1. Account

TAL $10C Feb19 x1 held, GTC sell $1.75 resting, cash $645.94 all settled, reconciled. R5 line at 3.5/5 = 10% x $645.94 / 100 = **$0.646**.

## 2. Why this session ran a sweep job

EVENING 2 writes research docs for names past the chain stage. EVENING 1 advanced nothing, so per the queue this session started Saturday's first job: the **no-date R1 preview bands, $15+ end** (the $1-15 pool was diffed Dec 10 EVENING 3). Then queue item 4 (TEVA's R6 gate).

## 3. No-date R1 preview, $15+ (cap > $300M, stock, R1 < 0.25, no earnings-date filter)

Saved scan: **`52e173d5-bfcf-4bbf-9127-d8de058e19a8`** ("Baxter Dec11 E2 no-date R1<0.25 band (price split)"); its active version is the last band run ($90+). Re-run any band by re-saving it with a new `Last` range.

| Band | Rows | Note |
|---|---|---|
| $15-25 | 192 | whole |
| $25-45 | 200 of 211 | cut at $25.85 |
| $25-26 | 12 | gap fill |
| $45-90 | 197 | whole |
| $90+ | 175 | whole |

**774 unique tickers.** Whole-word diff against every week folder, passes.md, paper_book.md, positions.md, research_queue.md and the journal: **21 never-worked.**

## 4. The 21

- **7 dropped, not operating companies:** ACP, FFA, FPF, HQL, NXG, PTA (closed-end funds); BXDC (Blackstone Digital Infrastructure Trust, rated anyway below).
- **15 rated in one free call:**

| Name | Last | R1 (scanner) | B/H/S | Low tgt | Prints on tool | Result |
|---|---|---|---|---|---|---|
| AGXI, APMD, ATTO, BXC, FOIL, FSBW, IMOS, NACB, SCSC | various | < 0.25 | none | - | - | **R3, no coverage** (9) |
| PFBC | 88.53 | 0.23 | 2/4/0 | 111 | - | **R3** (Buys < Holds) |
| AVEX | 17.02 | 0.24 | 10/1/0 | 15 | - | **R4 proxy** (low under the stock) |
| ODTX | 16.56 | 0.11 | 8/0/0 | 27 | 3 (next Feb 12 PM est.) | **R6 unverifiable** (< 4 prints). Feb print is its 4th: IPO re-look list |
| VYLR | 67.03 | 0.16 | 17/2/1 | 75 (stamp Nov 12) | 1 (next Feb 7 est.) | **R6 unverifiable**. IPO re-look list. Paper-size anyway ($46B) |
| BXDC | 15.04 | 0.06 | 7/6/0 | 16 | 2 (next Feb 19 est.) | **R6 unverifiable**, and a trust. Off |
| **FBP** | 22.17 | 0.25 | **5/3/0** | **27** | 7 + Jan 26 AM est. | **Chained, killed R6 + R7** (below) |

**FBP (First BanCorp, Puerto Rico).** Chain months: Dec18, Jan15, **Mar19**, Jun17 (no Feb). Mar19 is the first that clears R2 (Jan 26 / LY Jan 27 + 21 = Feb 17). Print-day closes (AM reporter, prior close to print-day close): Apr 24 '25 +0.10%, Jul 22 '25 -2.42%, Oct 23 '25 -2.63%, Jan 27 '26 +5.22%, Apr 22 '26 -1.54%, Jul 22 '26 +4.41%, Oct 22 '26 -0.11%. Median of 7 = **2.42%**, cap **3.64%**: BE no higher than ~$23.19 on the $22.38 close.

| Contract | ID | Bid / Ask | OI | BE at ask | Needs | Result |
|---|---|---|---|---|---|---|
| Mar19 $22.5C | `a9141afd` | 0.00 / 2.65 | 9 | $25.15 | +12.4% | R5, R6, R7 |
| Mar19 $25C | `7e50f333` | 0.25 / 0.55 | 69 | $25.55 | +14.2% | **R6** (vs 3.64%), R7 (OI) |

A 2-3% print mover can't carry any strike we can afford. **Killed R6 + R7.**

## 5. TEVA (queue item 4): R6 gate opened, then R1 killed it

The Dec 9 note said `get_equity_historicals` showed flat, zero-volume TEVA bars before Sep 14 2026. **Tonight the same call returns real bars back to Dec 2024** (full volume, `interpolated` null). So R6 got settled from bars, free, with no web search:

Print-day closes (AM reporter): Jan 29 '25 -13.89%, May 7 '25 +9.18%, Jul 30 '25 +1.78%, Nov 5 '25 +20.23%, Jan 28 '26 +2.09%, Apr 29 '26 +11.89%, Jul 29 '26 +9.60%, Nov 3 '26 +2.97%. Median of 8 = **9.39%**, cap **14.08%** (last 4 only: 6.29%). Mar19 $39C `17e82ff8` closing book 2.08 / 2.81 (OI 391), BE at ask $41.81 = +12.3% from $37.225: **R6 passes on 8 prints.** R4 passes (15/3/0, low $47, stamp Nov 19). R7 fails on the closing book (spread 29.9% of mid), most likely the bell widening.

**But R1 fails on the repaired data.** 52-week daily closes: low **$28.35 (Mar 30 2026**, volume 4.98M, a real bar), high **$44.50** (Nov 13 2026). At $37.225: (37.225 - 28.35) / (44.50 - 28.35) = **0.55**. The scanner tonight shows TEVA at **-0.216**, which can only happen if its 52-week low sits above the stock. The scanner's 52-week window for TEVA is missing the March low (the same pre-Sep 14 gap the historicals had on Dec 9). Since Sep 14 TEVA's closes run $37.22-44.50, so on a truncated window it looks like it's at the bottom. It isn't. TEVA never belonged in the R1 pool. **Killed R1.** No paper doc.

**Process note (not a rule change):** a scanner R1 below 0 is a flag, not a pass. 122 of tonight's 774 rows read negative. Most are probably real new lows on an after-hours print under the regular-session weekly low (banks and energy at the bottom after Thursday and Friday's selloff). TEVA shows it can also mean a broken window. Any name that reaches the chain stage gets its R1 recomputed from daily closes first (the doc template already does this; TEVA got chained on the scanner number before that step).

## 6. Result

**21 never-worked moved + TEVA = 22 moved, 2 chained (FBP, TEVA re-quote), 0 advanced, 0 searches.** Killed: AGXI, APMD, ATTO, BXC, FOIL, FSBW, IMOS, NACB, SCSC (R3, no coverage); PFBC (R3); AVEX (R4 proxy); FBP (R6 + R7); TEVA (R1, on repaired data). To the IPO re-look list: ODTX (after the Feb 12 print), VYLR. Off: BXDC, 6 funds. Nothing is past the chain stage for real money or paper.

## GLOSSARY

- **R1 (range percentile):** where the stock sits in its 52-week range, 0 = at the low, 1 = at the high. Calls need < 0.25.
- **R2:** the earnings date must land before expiry with the binder's 21-day cushion.
- **R3 (calls):** at most 1 Sell, at least 3 Buys, Buys >= Holds.
- **R4 (bear floor):** the lowest Buy target must sit above the call's breakeven. "R4 proxy" (screening): the low target has to be above the stock at all.
- **R5:** one contract's ask can't exceed the tier line (10% of reserve at 3.5/5, $0.646 tonight).
- **R6 (reachability):** the move to breakeven can't exceed 1.5x the median print-day move over the last 4-8 prints.
- **R7 (liquidity):** OI >= 250 and spread <= 25% of mid on the exact contract.
- **No-date pass:** the R1 scan with no earnings-date filter, to catch names whose scanner date is missing or wrong.
- **Bell widening:** market makers pull the option bid in the last minutes of the session, so closing books read wider than daytime ones.
- **AM reporter:** results before the open; the move is the prior close to the print-day close.
- **IPO re-look list:** recent listings with fewer than 4 prints; R6 can't be checked until the 4th.
